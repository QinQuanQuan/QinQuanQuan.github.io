---
title: Sysmon 里最值得监控的十二个事件
description: 按攻击链而不是事件编号排列的十二类 Sysmon 事件：从进程创建到回连的可观测点、ProcessGuid 关联、EventFiltering 规则逻辑、lsass 访问与 DLL 侧加载的日志逐行读，附 Python 与 Go 解析代码。
createdAt: '2026-12-03'
updatedAt: '2026-12-03'
tags: [Sysmon, 终端检测, 事件日志, 攻击链]
isPinned: false
growthStage: seedling
---

## 一句话定义

Sysmon（System Monitor，系统监视器）是 Windows 上的一组内核驱动加一个用户态服务：驱动挂在进程创建、镜像加载、网络连接、注册表修改这些内核回调上，服务把回调内容整理成结构化事件，写进 `Microsoft-Windows-Sysmon/Operational` 日志通道，编号 1 到 29。它的价值不取决于事件编号大小，而取决于事件落在攻击链的哪一段——同样是 EID（Event ID，事件编号）1，可能是用户双击 Excel，也可能是钓鱼文档拉起 PowerShell，差别在 `ParentImage`、`IntegrityLevel` 和 `CommandLine` 的组合上。

## 组成与角色

按攻击链从「执行」走到「回连」，十二类事件的位置如下。这张表不按编号排，编号只说明微软加它的先后顺序。

| 阶段 | 事件 | 必看字段 | 排在这里的理由 |
|---|---|---|---|
| 执行 | 1 ProcessCreate | Image、CommandLine、ParentImage、ParentProcessGuid、IntegrityLevel、OriginalFileName | 后续动作的起点，也是唯一能拿到完整命令行的常规来源 |
| 落地 | 11 FileCreate | TargetFilename、CreationUtcTime、Image | 载荷写盘的那一刻，比进程启动更早暴露「写了个可执行文件」 |
| 持久化 | 13 RegistryEvent（SetValue） | TargetObject、Details、EventType | Run/RunOnce、Services、IFEO（Image File Execution Options，映像劫持）都靠写值 |
| 持久化 | 12 RegistryEvent（CreateKey/DeleteKey） | EventType、TargetObject | 只建键不写值也是准备动作，删键则是清理痕迹的信号 |
| 持久化 | 19/20/21 WmiEvent | Name、Query、Destination、Consumer、Filter | 无文件持久化的三件套，缺一条就拼不出链路 |
| 凭据 | 10 ProcessAccess | TargetImage、GrantedAccess、CallTrace、SourceImage | 读 LSASS（Local Security Authority Subsystem Service，本地安全认证子系统服务）内存必然走这里 |
| 注入 | 8 CreateRemoteThread | SourceImage、TargetImage、StartAddress、StartModule | 跨进程写代码并执行的最小可观测点 |
| 模块 | 7 ImageLoad | ImageLoaded、Signed、SignatureStatus、Hashes | 白加黑与侧加载的落点：进程没变，加载了不该加载的 DLL |
| 规避 | 25 ProcessTampering | Image、Type | 唯一直接告警「镜像被替换或被锁」的事件 |
| 横向 | 17/18 PipeEvent | PipeName、Image | PSEXESVC、win32_remote 这类工具都要建命名管道 |
| 回连 | 3 NetworkConnect | DestinationIp、DestinationHostname、DestinationPort、Initiated | 出站连接的主干证据 |
| 回连 | 22 DNSQuery | QueryName、QueryStatus、QueryResults | 域名比 IP 稳定，隧道与 DGA（Domain Generation Algorithm，域名生成算法）只能在这里看 |

## 一条链在时间轴上的样子

同一个 `ProcessGuid` 串起来的六条事件，才是「看见了一次攻击」，单独任何一条都只是噪声：

```
10:41:02.118  EID 1   Image=C:\Program Files\...\WINWORD.EXE   ParentImage=explorer.exe
                      CommandLine="...\WINWORD.EXE" /n "D:\发票.docm"   IntegrityLevel=Medium
10:41:06.402  EID 11  Image=WINWORD.EXE   TargetFilename=C:\Users\q\AppData\Local\Temp\upd.dll
10:41:06.513  EID 7   Image=WINWORD.EXE   ImageLoaded=...\Temp\upd.dll   Signed=false
10:41:07.001  EID 8   SourceImage=WINWORD.EXE   TargetImage=explorer.exe   StartModule=...\Temp\upd.dll
10:41:07.220  EID 22  Image=explorer.exe   QueryName=api.sync-cdn.top   QueryStatus=0
10:41:07.284  EID 3   Image=explorer.exe   Initiated=true   DestinationPort=443   DestinationHostname=api.sync-cdn.top
```

时间差也是信息：写盘到加载 111 毫秒，加载到建远程线程 488 毫秒，这种「快到不像人操作」的间隔本身就是特征。

## 关键机制

**1. `ProcessGuid` 才是关联主键。** 每个进程启动时生成一个 `{8-4-4-4-12}` 的 GUID，退出后不复用；`ProcessId` 会回绕，开机早期 PID 4 可能被别的进程短暂占用。跨事件关联用 PID 会把两条不相干的链拼在一起。父进程同理：`ParentProcessGuid` 指向真正的父亲，`ParentImage` 只是它当时的镜像路径，可以被重命名为 `explorer.exe` 伪造。

**2. 过滤发生在驱动里，不在查询时。** `EventFiltering` 中被 `exclude` 掉的事件根本不会写入日志。所以「日志里没有」永远有两种解释：没发生，和被过滤。排查前先 `sysmon64 -c` 打印当前生效配置，确认规则在不在、有没有被后来的配置覆盖。

**3. 规则是两层逻辑。** 同一规则元素（如一个 `<ProcessAccess>`）内部的多个条件节点是 AND；`RuleGroup` 的 `groupRelation="or"` 只在同一事件类型写了多条规则元素时生效。一个组里同时有 `onmatch="exclude"` 和 `onmatch="include"` 时，exclude 优先，与书写顺序无关。

**4. 三个默认值会拖慢端点。** `CheckRevocation` 默认 `true`，每次验签都要查证书吊销状态，可能走网络；`DnsLookup` 默认 `true`，每条 EID 3 都反向解析目标地址，超时按秒算；`HashAlgorithms` 默认 `SHA1`，要 `SHA256` 必须显式写。生产端点常见组合是 `CheckRevocation=false`、`DnsLookup=false`、`HashAlgorithms=SHA256`，域名信息改用 EID 22 补。

**5. EID 10 的 `GrantedAccess` 是掩码不是编号。** `0x1010` = `PROCESS_QUERY_LIMITED_INFORMATION | PROCESS_VM_READ`，读内存的典型组合；`0x1410` 多一个 `PROCESS_QUERY_INFORMATION`；`0x1F0FFF`、`0x1FFFFF` 是全权限，调试器和部分备份软件也用。判读落在 `SourceImage` 和 `CallTrace` 上：`CallTrace` 是从栈顶往下的「模块+偏移」序列，出现 `dbgcore.dll`、`dbghelp.dll` 再加一段模块外地址（形如 `0x00007ff6...`），基本就是手工读内存。

**6. EID 7 是流量最大的一类。** 一个 Office 进程启动能产生几百条 ImageLoad，全量采集会把 SIEM 写入打满。可行做法是只留 `Signed=false`、`SignatureStatus` 非 `Valid`、或 `ImageLoaded` 落在 `%TEMP%`、`%APPDATA%`、`C:\ProgramData` 的记录。

**7. EID 25 的覆盖面很窄。** 它只报两种 `Type`：`Image is replaced`（进程镜像被整体换掉）和 `Image is locked for access`（有人拿独占句柄锁住镜像）。APC 注入、线程劫持不产生这条事件，25 没报不等于没注入。

**8. 17 和 18 要成对看。** 17 是管道被创建，18 是有人连上去。只有 17 说明工具起了服务端但没人连；只有 18 说明连的是别人预先建好的管道。`PipeName` 里的 `\PSEXESVC`、`\win32_remote`、`\RemCom_communicaton` 是现成强特征，工具改名后会换成随机串，这时改看 `Image` 是不是 `services.exe` 拉起的。

**9. 19/20/21 必须三条一起读。** 19 是过滤器（`EventNamespace` + `Name` + `Query`，`Query` 是 WQL（Windows Management Instrumentation Query Language）语句，常见形如 `SELECT * FROM __InstanceModificationEvent WITHIN 60 WHERE TargetInstance ISA 'Win32_PerfFormattedData_PerfOS_System'`）；20 是消费者（`Type` 取值 `Script` 或 `ExeFile`，`Destination` 给脚本内容或程序路径）；21 只做绑定，`Consumer` 与 `Filter` 两个字段填的是前两条的 `Name`。没有 21，你手上只有一堆互不相干的过滤器和消费者，看不出「每 60 秒触发一次、执行这段脚本」的完整逻辑。

## 配置逐行读

```xml
<Sysmon schemaversion="4.90">
  <HashAlgorithms>SHA256</HashAlgorithms>              <!-- 默认 SHA1，SHA256 才能直接进情报比对 -->
  <CheckRevocation>false</CheckRevocation>             <!-- 关掉联网验吊销，否则验签可能阻塞数秒 -->
  <DnsLookup>false</DnsLookup>                         <!-- 关掉 EID 3 反查，域名改用 EID 22 -->
  <ArchiveDirectory>SysmonArchive</ArchiveDirectory>   <!-- EID 23 删文件时把内容留档到这里 -->
  <EventFiltering>
    <RuleGroup name="noise" groupRelation="or">
      <ImageLoad onmatch="exclude">
        <Signed condition="is">true</Signed>            <!-- 只留未签名模块，签名有效的直接丢 -->
      </ImageLoad>
    </RuleGroup>
    <RuleGroup name="lsass-read" groupRelation="or">
      <ProcessAccess onmatch="include">
        <TargetImage condition="is">C:\Windows\system32\lsass.exe</TargetImage>
        <GrantedAccess condition="is">0x1010</GrantedAccess>   <!-- 两个条件 AND -->
      </ProcessAccess>
    </RuleGroup>
  </EventFiltering>
</Sysmon>
```

- `schemaversion` 必须与 Sysmon 版本匹配，4.90 对应 v13.x。写高了旧版本会拒绝加载整份配置，表现是「服务在跑，事件全停」。
- `HashAlgorithms` 只影响之后产生的事件，改配置不回溯旧记录。
- `ArchiveDirectory` 相对 `%SystemRoot%` 解析（也接受绝对路径），只在 EID 23 触发时写文件，目录会持续增长，要单独做容量告警。
- `RuleGroup` 的 `name` 会原样进入事件的 `RuleName` 字段，这是唯一能把「哪条规则命中」带进日志的机制，命名要一眼看出意图。
- 第二个组里两个条件节点写在同一个 `<ProcessAccess>` 内，所以是 AND：只留目标为 lsass 且掩码恰好为 `0x1010` 的访问。想让 `0x1410` 也命中，得再加一条规则元素。

## 一条 EID 10 的原始日志

```xml
<Event>
  <System>
    <EventID>10</EventID>
    <TimeCreated SystemTime="2026-12-03T02:41:07.913Z"/>
  </System>
  <EventData>
    <Data Name="SourceImage">C:\Windows\System32\werfault.exe</Data>
    <Data Name="TargetImage">C:\Windows\system32\lsass.exe</Data>
    <Data Name="GrantedAccess">0x1410</Data>
    <Data Name="CallTrace">C:\Windows\SYSTEM32\ntdll.dll+9d4c4|C:\Windows\System32\KERNELBASE.dll+2f9c0|C:\Windows\System32\werfault.exe+1a2f3</Data>
  </EventData>
</Event>
```

逐行读：`0x1410` 含 `PROCESS_VM_READ`，确实有读内存权限；但 `CallTrace` 三段全部落在系统 DLL 和 `werfault.exe` 自身，没有一个模块外地址，说明这是崩溃上报进程在正常取上下文。反例：同样 `0x1410`，若 `SourceImage` 是 `C:\Users\q\AppData\Local\Temp\a.exe`，且 `CallTrace` 里混进 `0x00007ff6...` 这类非模块地址，才是外部进程手工调 API 读内存。

## 第二个例子：签名有效也不等于安全

DLL 侧加载（side-loading）的日志长这样，字面上每一项都「正常」：

```
EID 7  Image=C:\Users\Public\svchost.exe   ImageLoaded=C:\ProgramData\Vendor\version.dll
       Signed=true   SignatureStatus=Valid   Company=<某输入法厂商>   OriginalFileName=user32.dll
```

四处对不上，任一处都足以起疑：加载者在 `C:\Users\Public`（用户可写目录，正常系统进程不住这儿）；`OriginalFileName` 写着 `user32.dll`，实际文件名是 `version.dll`（编译时的原始名暴露了伪装）；签名主体与加载者的厂商不一致；`ImageLoaded` 落在 `C:\ProgramData\Vendor`，而不是加载者自己的目录。判读顺序就是：目录 → 签名主体 → 原始文件名 → 加载者是谁。`Signed=true` 只说明这个文件确实被某个证书签过，不说明它该出现在这里。

## 解析：Python 与 Go

Python 侧用标准库就够，关键是把 `EventData` 摊平成字典，再按事件类型分流：

```python
import xml.etree.ElementTree as ET

NS = {"e": "http://schemas.microsoft.com/win/2004/08/events/event"}
READ_MEM = {"0x1010", "0x1410", "0x143a", "0x1f0fff", "0x1fffff"}  # 含 PROCESS_VM_READ 的常见掩码
OFFICE = ("winword.exe", "excel.exe", "outlook.exe")

def parse(xml_text: str) -> tuple[int, dict[str, str]]:
    root = ET.fromstring(xml_text)
    eid = int(root.findtext("e:System/e:EventID", namespaces=NS))
    data = {d.get("Name"): (d.text or "").strip()
            for d in root.findall("e:EventData/e:Data", NS)}
    return eid, data

def verdict(eid: int, d: dict[str, str]) -> str | None:
    img = (d.get("Image") or d.get("SourceImage") or "").lower()
    parent = (d.get("ParentImage") or "").lower()
    # 1) Office 进程拉起临时目录里的可执行文件：钓鱼文档执行链
    if eid == 1 and parent.endswith(OFFICE) and "\\temp\\" in img:
        return "T1204.002 文档执行子进程"
    # 2) 非系统进程读 lsass：凭据窃取
    if eid == 10 and d.get("TargetImage", "").lower().endswith("\\lsass.exe"):
        if d.get("GrantedAccess", "").lower() in READ_MEM and not img.startswith("c:\\windows\\"):
            return "T1003.001 LSASS 内存读取"
    # 3) Office/浏览器进程建远程线程：注入
    if eid == 8 and img.endswith(OFFICE + ("chrome.exe",)):
        return "T1055 跨进程注入"
    return None
```

Go 侧要注意 `GrantedAccess` 是十六进制字符串，按位判断比字符串比对可靠，因为同一权限集可能写成 `0x1010` 也可能写成 `0x00001010`：

```go
type SysmonEvent struct {
	System struct {
		EventID uint8 `xml:"EventID"`
		Time    struct {
			SystemTime string `xml:"SystemTime,attr"`
		} `xml:"TimeCreated"`
	} `xml:"System"`
	EventData struct {
		Data []struct {
			Name string `xml:"Name,attr"`
			Text string `xml:",chardata"`
		} `xml:"Data"`
	} `xml:"EventData"`
}

func (e *SysmonEvent) Fields() map[string]string {
	m := make(map[string]string, len(e.EventData.Data))
	for _, d := range e.EventData.Data {
		m[d.Name] = strings.TrimSpace(d.Text)
	}
	return m
}

const (
	vmRead    = 0x0010 // PROCESS_VM_READ
	queryInfo = 0x0400 // PROCESS_QUERY_INFORMATION
)

// IsLsassRead 判断是否为「非系统进程读 lsass 内存」
func IsLsassRead(e *SysmonEvent) bool {
	if e.System.EventID != 10 {
		return false
	}
	f := e.Fields()
	if !strings.EqualFold(filepath.Base(f["TargetImage"]), "lsass.exe") {
		return false
	}
	var ga uint32
	if _, err := fmt.Sscanf(f["GrantedAccess"], "0x%x", &ga); err != nil {
		return false
	}
	if ga&(vmRead|queryInfo) != vmRead|queryInfo { // 必须同时具备读内存与查询信息
		return false
	}
	return !strings.HasPrefix(strings.ToLower(f["SourceImage"]), `c:\windows\`)
}
```

## 五个技术性误解

**「全量开启最安全」。** EID 7 与 EID 11 全量在普通办公机上一天几十万条，采集、传输、存储三处都会先崩；更糟的是真信号被埋在噪声里，值班的人只能靠关键字跳着看。宁可用规则把 95% 的已知正常行为砍掉，也不要留下一个「什么都有」的库。

**「有 EID 3 就能看见 C2（Command and Control，命令与控制）」。** 浏览器、系统代理、`svchost.exe` 都会代发连接，`Image` 字段指向的是代发者，不是载荷；`DnsLookup=false` 时 `DestinationHostname` 为空，只剩 IP；TLS 内层看不到 URI。EID 3 能证明「这个进程连了哪里」，证明不了「连上去说了什么」。

**「出现 EID 8 就是注入」。** JVM、.NET 调试器、Chromium 的多进程模型、部分输入法都会调用 `CreateRemoteThread`。要配合 `StartModule`、`StartAddress` 判断：起始地址落在非模块区间、或落在刚写入 `%TEMP%` 的 DLL 里，才是注入。

**「Sysmon 等于 EDR（Endpoint Detection and Response，端点检测与响应）」。** 用户态直接系统调用（direct syscall）、内核态 rootkit、只在内存里跑的 shellcode 可以不产生这些事件；EID 6 只在驱动加载的那一瞬间记一条，之后驱动干什么都看不见。Sysmon 提供的是遥测，不是拦截。

**「`ParentImage` 可信」。** 父进程字段来自内核回调，但镜像路径可以被改名后的程序冒充，`ParentImage=explorer.exe` 不稀奇。要用 `ParentProcessGuid` 回查那条 EID 1，看它的 `CommandLine` 和 `User` 对不对得上。

## 边界条件

- **版本与事件**：EID 25 需要 v13.00 以上，27/28 需要 v13.30 以上，29 需要 v14.00 以上。`schemaversion` 与版本不匹配时整份配置拒绝加载，不是逐条忽略。
- **卸载即失明**：`sysmon64 -u` 之后一条事件都没有；服务被停只留一条 EID 4（`State=Stopped`），这是最后一份证据，之后全是黑的。
- **日志容量**：默认上限 64MB，滚动覆盖。高噪声端点几小时绕一圈，出事再查已经没了。用 `wevtutil sl Microsoft-Windows-Sysmon/Operational /ms:1073741824` 调到 1GB，同时开事件转发把副本送到中心。
- **时间基准**：`UtcTime` 是 UTC 毫秒（`2026-12-03 02:41:07.913`），和安全日志里的本地时间差 8 小时，序列对齐要先统一到 UTC。
- **`User` 不是登录用户**：它是进程令牌的用户，提权后可能显示 `NT AUTHORITY\SYSTEM`；要回溯是谁登录的，用 `LogonId` 去关联 4624 的 `TargetLogonId`。
- **EID 23 依赖存档目录**：没配 `ArchiveDirectory` 时只有被删文件的路径，内容不保留；配了则要接受磁盘持续增长。

## 小结

十二类事件值得监控，是因为它们各自卡在攻击链上绕不过去的一段，不是因为编号好看。按「执行→落地→持久化→凭据→注入→横向→回连」的顺序读，比从 1 顺着翻到 29 更容易拼出一次完整事件。真正的功夫只有两处：用 `ProcessGuid` 做关联，在 `EventFiltering` 里把噪声砍到信号能露出来。
