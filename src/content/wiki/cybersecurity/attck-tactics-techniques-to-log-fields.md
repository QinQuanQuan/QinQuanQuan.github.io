---
title: ATT&CK 的战术与技术怎么落到日志字段
description: 从一条告警反查 ATT&CK 战术的路径：战术、技术、子技术与数据组件的层级关系，九条技术的字段清单，Sigma 规则逐行读，Python 与 Go 的字段映射实现，以及 4624 加 5145 的三种解释。
createdAt: '2026-12-09'
updatedAt: '2026-12-09'
tags: [ATT&CK, 检测工程, 日志分析, Sigma]
isPinned: false
growthStage: seedling
---

## 一句话定义

ATT&CK（Adversarial Tactics, Techniques, and Common Knowledge，对抗战术、技术与常识库）是一张按「攻击者想达到什么」和「他靠什么手段达到」两级编排的编号表：14 个战术（Tactic）写目的，几百个技术（Technique）与子技术（Sub-technique）写手段，每个技术下面再挂数据组件（Data Component），说明「要观察到它，日志里必须存在哪些字段」。它既不是日志格式，也不是检测规则；把一条告警映射到技术编号，实质是一次字段投影：用日志里已有的字段，去命中某个数据组件的判定条件。

平时说的 TTP（Tactics, Techniques, and Procedures，战术、技术与过程）里，只有最后一个 P 是「这一次具体怎么干的」，前两层都是分类。分类不能直接观测，能观测的只有过程，所以映射永远从字段出发、往编号收敛，而不是反过来。

## 组成与角色

| 层 | 编号形式 | 回答什么问题 | 日志里能否直接看到 |
|---|---|---|---|
| 战术 Tactic | TA0001～TA0043，企业版共 14 个 | 这一步的目的是什么（初始访问、执行、持久化…） | 不能，只能由技术推断 |
| 技术 Technique | T1059 | 达成目的的手段属于哪一类 | 不能，要靠字段组合 |
| 子技术 Sub-technique | T1059.001 | 手段的具体实现 | 能，字段证据最强 |
| 过程 Procedure | 无编号 | 某一次具体用法 | 能，就是那条日志本身 |
| 数据源 Data Source | DS0009 Process | 观测面（进程、命令、网络流量…） | 是日志来源的分类，不是日志 |
| 数据组件 Data Component | Process Creation | 观测面上的一个动作 | 对应一类事件 |
| 检测策略 Detection Strategy | DET0xxx | 用哪些组件组合来判定 | 规则的上层描述，不含字段 |

关键在最后两行。ATT&CK 早年的技术页面上直接写着 Detection 段落，后来拆成独立的 Detection Strategy 与 Analytic（分析器），目的就是让「用什么数据、看什么字段」和「这是哪个技术」分开维护。写规则的人改字段，不改编号；做统计的人改编号，不动规则。

## 一次反查的四个阶段

从告警回到战术，不是查表，是一条四段流水线：

```
Sysmon EID 1        ─┐
Security 4688       ─┼→ ① 归一化 → ② 组件判定 → ③ 技术匹配 → ④ 战术聚合
Zeek conn/http.log  ─┘     ECS 字段      Process       T1059.001      TA0002
```

① 归一化：把 `Image`、`NewProcessName`、`process.executable` 三种写法压成同一个字段名。ECS（Elastic Common Schema，Elastic 通用字段规范）和 OCSF（Open Cybersecurity Schema Framework，开放网络安全字段框架）做的是同一件事，选一个用到底，否则每条规则都要写三份。

② 组件判定：字段齐不齐决定这条事件能支持哪些数据组件。有 `process.command_line` 才有 Process Creation，只有 `process.pid` 就只能算 Process 的元数据。

③ 技术匹配：在组件上跑字段条件，得到候选技术列表，每个候选带一个置信度。

④ 战术聚合：技术到战术是多对多，取交集还是取链上位置，取决于你想回答的是「这次攻击到了哪一步」还是「这条告警属于哪个阶段」。

## 关键机制

**1. 战术是结论，不是字段。** 没有任何一条日志字段写着「这是持久化」。`T1547.001`（Registry Run Keys）之所以归到 Persistence，是因为写 `Run` 键的代码会在下次登录时被执行——这是行为语义，不是日志内容。所以规则里的 `attack.persistence` 标签是人填的注释，删掉它规则照样命中。

**2. 一个事件命中多个技术是常态，不是错误。** `powershell.exe -enc <base64>` 拉起后从远端下载文件，同时落在 `T1059.001`（PowerShell）、`T1105`（Ingress Tool Transfer，入站工具传输）上，前者属 Execution，后者属 Command and Control。映射表用集合存，不要用单值字段。

**3. 子技术要有字段证据，没有就退回父技术。** 「启动了 powershell」只支持 `T1059`；出现 `-enc`、`-EncodedCommand`、`IEX`、`DownloadString` 才够 `T1059.001` 的区分度。硬映射到子技术会让覆盖率好看，让排班的人误判。

**4. 数据组件不等于产品。** 同一个 Process Creation，Sysmon 给 `Image` + `ParentImage` + `ProcessGuid`，Security 4688 给 `NewProcessName` + `ParentProcessName` + `SubjectLogonId`，但没有 `ProcessGuid`。GUID 缺失直接影响跨事件关联，只能退回 `(PID, 时间窗)` 这种弱关联，误拼率明显上升。

**5. 时序本身是判定条件。** `4624 LogonType=3` 单独出现说明不了什么，但「同一源主机 60 秒内 4624 成功后紧跟 5145 访问 `ADMIN$`，随后 4688 出现 `PSEXESVC.exe`」就是一条能站住的链。字段给名词，时序给动词。

**6. 编号会迁移，映射表要带版本。** `T1071`（Application Layer Protocol）在 2020 年被拆成 `.001` Web Protocols、`.004` DNS 等子技术，一批老规则还挂着父编号。映射表里存 `attck_version`，做统计时先按版本对齐再聚合，否则同一批告警在两个季度里的分布不可比。

## 字段清单：九条技术各自要什么

这张表是反查时最常用的对照物。左边是编号，中间是它依赖的数据组件，右边是落到具体日志源后的字段名——同一个组件在不同源里字段名不同，判读要点才是真正区分技术的东西。

| 技术 | 数据组件 | 常见日志源 | 关键字段 | 判读要点 |
|---|---|---|---|---|
| T1059.001 PowerShell | Process Creation / Command Execution | Sysmon EID 1、Security 4688、PowerShell 4104 | Image、CommandLine、ScriptBlockText、ParentImage | `-enc` 后跟长串 base64、`-w hidden`、`-nop`；4104 里看 `ScriptBlockText` 而非 `CommandLine` |
| T1003.001 LSASS Memory | Process Access | Sysmon EID 10、Security 4656/4663 | TargetImage、GrantedAccess、CallTrace、SourceImage | `GrantedAccess=0x1010`（查询 + 读内存）是典型掩码，`0x1F0FFF` 是全权限；`CallTrace` 出现 `dbgcore.dll`、`dbghelp.dll` 加模块外地址基本是手工读内存 |
| T1053.005 Scheduled Task | Scheduled Job Creation | Security 4698、TaskScheduler/Operational 106、Sysmon EID 11 | TaskName、TaskContent、SubjectUserName、TargetFilename | `TaskContent` 里的 `<Command>`、`<Arguments>` 是任务真正执行的东西；只写 `C:\Windows\System32\Tasks\` 下的文件创建说明不了谁建的 |
| T1547.001 Registry Run Keys | Windows Registry Key Modification | Sysmon EID 13、Security 4657 | TargetObject、Details、EventType、Image | 目标路径落在 `\CurrentVersion\Run`、`RunOnce`、`\Policies\Explorer\Run`；`Details` 指向 `%APPDATA%`、`%TEMP%` 才是信号，指向已签名的更新程序是噪声 |
| T1021.002 SMB/Windows Admin Shares | Network Share Access / Logon Session | Security 5140、5145、4624 | ShareName、RelativeTargetName、AccessMask、LogonType、IpAddress | `ShareName` 为 `ADMIN$`、`C$`、`IPC$`；`AccessMask=0x2` 是写，`0x1` 是读；必须配 `LogonType=3` 才有意义 |
| T1071.001 Web Protocols | Network Connection Creation / Network Traffic Content | Sysmon EID 3、Zeek http.log、出口代理日志 | DestinationHostname、host、uri、user_agent、method | 看 `user_agent` 与业务不符（curl、python-requests、空 UA）、`uri` 是高熵路径；只有 IP 没有域名时用 SNI（Server Name Indication，服务器名称指示）补 |
| T1105 Ingress Tool Transfer | Network Traffic Content / File Creation | Zeek http.log、files.log、Sysmon EID 11 | resp_mime_types、orig_bytes、uri、TargetFilename | `resp_mime_types` 是 `application/x-dosexec` 却走了 443 明文；下载量与落地文件大小对得上才算证据 |
| T1136.001 Local Account | User Account Creation | Security 4720、4732/4728 | TargetUserName、SubjectUserName、MemberName、SubjectDomainName | 4720 建号、4732 加本地组、4728 加全局组，三条要连起来看；`SubjectUserName` 是机器账户（`xxx$`）比是真人更可疑 |
| T1562.001 Disable or Modify Tools | Service Metadata / Process Creation | Sysmon EID 1、Security 4657、Sysmon EID 13 | CommandLine、TargetObject、Image | `sc stop`、`sc config ... start= disabled`、`net stop`；注册表侧看 `HKLM\SYSTEM\CurrentControlSet\Services\<安全软件>\Start` 被改成 `4` |

## 一条 Sigma 规则逐行读

Sigma 是跨平台的检测规则描述格式，规则本身不含产品字段，靠后端把它翻译成对 Sysmon、Security 日志或 EDR（Endpoint Detection and Response，端点检测与响应）的查询。它的结构正好对应上面那条流水线：

```yaml
title: rundll32 从用户目录加载并外联
id: 8c1f0a52-4b7e-4d31-9d2a-5f0e6b7c9a10
status: experimental
level: high
logsource:
  category: process_creation        # 选管道，不是选文件
  product: windows
detection:
  selection:
    Image|endswith: '\rundll32.exe'
    CommandLine|contains:
      - '\AppData\Roaming\'
      - '\Users\Public\'
  filter:
    ParentImage|endswith: '\explorer.exe'
    CommandLine|contains: 'shell32.dll,Control_RunDLL'
  condition: selection and not filter
fields:
  - Image
  - CommandLine
  - ParentImage
  - User
falsepositives:
  - 部分打印机驱动安装包
tags:
  - attack.execution
  - attack.defense_evasion
  - attack.t1218.011
```

- `logsource.category: process_creation` 是后端选择管道的键：转 Sysmon 落到 EID 1，转 Windows 安全日志落到 4688，转 EDR 落到厂商自己的 schema。同一个 category 三种落点，字段名完全不同——Sysmon 是 `Image`，4688 是 `NewProcessName`，翻译这一步由 pySigma 的 backend 完成，规则不用改。

- `Image|endswith` 的 `|endswith` 是修饰符，比较前不做路径规整，所以带引号或尾部空格的路径会失配；`CommandLine|contains` 是子串匹配，Windows 后端默认大小写不敏感，Linux 后端不会自动忽略。

- `condition` 是布尔表达式，`not` 的优先级高于 `and`，写 `selection and not filter` 才是「命中且不落在白名单」，写成 `not filter and selection` 结果相同，写成 `selection and not filter and not selection2` 时要自己确认括号。

- `tags` 里的 `attack.t1218.011` 只给平台做聚合，不参与匹配。删掉它，规则命中行为一模一样，但覆盖率报表会少一条。反过来也成立：有 tag 不代表规则真能检出，它只是声明。

- 规则里没有一处判断「这是哪个战术」的逻辑。`attack.defense_evasion` 是人写的，这就是第一条机制的直接证据：战术靠人归类，字段只支持技术和过程。

## 把字段投影写成函数

用 Python 处理归一化后的事件字典，返回「技术 + 战术 + 置信度」三元组，置信度决定这条证据能不能单独出告警：

```python
# 输入是已归一化到 ECS 的事件字典，输出 (技术, 战术, 置信度)
WEAK = ("-enc", "-encodedcommand", "downloadstring", "invoke-expression", "iex(")

def from_process(ev: dict) -> list[tuple[str, str, float]]:
    exe = (ev.get("process.executable") or "").lower()
    cmd = (ev.get("process.command_line") or "").lower()
    hits = []
    if exe.endswith("powershell.exe"):
        conf = 0.6                       # 只启动 powershell，不足以落到子技术
        if any(t in cmd for t in WEAK):
            conf = 0.9                   # 编码命令、下载执行才够 T1059.001
        hits.append(("T1059.001", "TA0002", conf))
    if exe.endswith(("rundll32.exe", "regsvr32.exe")) and "c:\\windows\\system32" not in cmd:
        hits.append(("T1218.011", "TA0005", 0.7))
    return hits

def from_access(ev: dict) -> list[tuple[str, str, float]]:
    tgt = (ev.get("process.target.executable") or "").lower()
    trace = (ev.get("process.target.ext.call_stack") or "").lower()
    mask = int(ev.get("winlog.event_data.GrantedAccess", "0"), 16)
    # 0x1010 = PROCESS_QUERY_LIMITED_INFORMATION | PROCESS_VM_READ
    if tgt.endswith("lsass.exe") and mask & 0x1010 == 0x1010:
        conf = 0.85 if any(m in trace for m in ("dbgcore", "dbghelp")) else 0.65
        return [("T1003.001", "TA0006", conf)]
    return []
```

同样的判定在 Go 里用位掩码写更贴近事件本身，常量名直接对应 Windows 的访问权限定义：

```go
package attack

import "strings"

// Hit 表示一条字段证据对某个技术的支持程度
type Hit struct {
	Tech   string
	Tactic string
	Conf   float64
}

const (
	procQueryLimitedInfo = 0x1000 // PROCESS_QUERY_LIMITED_INFORMATION
	procVMRead           = 0x0010 // PROCESS_VM_READ
	readMask             = procQueryLimitedInfo | procVMRead
)

// FromProcessAccess 处理 Sysmon EID 10 / Security 4656 一类的句柄事件
func FromProcessAccess(target string, granted uint32, callTrace string) []Hit {
	if !strings.HasSuffix(strings.ToLower(target), `\lsass.exe`) {
		return nil
	}
	// 只读内存的最小掩码组合；0x1410 会多出 PROCESS_QUERY_INFORMATION
	if granted&readMask != readMask {
		return nil
	}
	conf := 0.65
	if strings.Contains(strings.ToLower(callTrace), "dbgcore") ||
		strings.Contains(strings.ToLower(callTrace), "dbghelp") {
		conf = 0.85 // 调用栈里出现调试库，基本是手工读内存
	}
	return []Hit{{Tech: "T1003.001", Tactic: "TA0006", Conf: conf}}
}
```

两个实现都只做「命中/不命中 + 置信度」，不写战术判断。战术在汇总层按 `Tactic` 字段分组，一条告警可以同时进两个桶。

## 反例：同一条 4624 能读出三种结论

`4624 LogonType=3` 加一条 `5145` 访问共享，直接打 `T1021.002`（SMB/Windows Admin Shares）是常见误判。这条组合至少有三种解释：

| 解释 | 需要的额外字段 | 落到的技术 |
|---|---|---|
| 横向移动（PsExec 一类工具） | 5145 的 `ShareName=ADMIN$`、`RelativeTargetName=PSEXESVC.exe`，随后 4688 出现 `PSEXESVC.exe`，源主机与目标主机都没有运维记录 | T1021.002 |
| 运维脚本或备份账号 | `SubjectUserName` 是固定服务账号，目标路径是共享里的业务目录，`AccessMask=0x1` 只读 | 不落技术，落白名单 |
| 内网扫描 | 短时间大量 `5140` 失败 + `4625`，`ShareName` 遍历 `IPC$`、`ADMIN$`、`C$`，`RelativeTargetName` 为空 | T1046 Network Service Discovery |

区分靠的是 `ShareName`、`RelativeTargetName`、`AccessMask` 三个字段加上前后 60 秒的进程事件，而不是 `LogonType` 本身。同理，Sysmon EID 3 里一条到 443 端口的出站连接，光看 `DestinationPort` 判 `T1071.001` 会把所有浏览器都算进去；把 SNI 和 `user_agent` 拉进来，才分得清是更新检查还是 C2（Command and Control，命令与控制）回连。

## 五个技术性误解

**1. 编号是并列的。** 不是，`T1059` 与 `T1059.001` 是父子关系。同一批数据既按父编号统计又按子编号统计，会把 PowerShell 的量算两遍。

**2. 一条日志对应一个技术。** 一个事件命中几个技术，取决于字段能支持几个数据组件。把映射表做成 `event_id -> technique` 的单值字典，等于提前丢掉了 `T1105` 这类伴生技术。

**3. 覆盖率高就是检测强。** 覆盖率的分母按子技术算时，十几个子技术在单个平台上不可观测（比如容器内没有进程级遥测），计数会被虚高。统计前先剔除平台标记为不适用的条目。

**4. 数据源就是产品。** `DS0009 Process` 可以由 Sysmon、4688、EDR 三种实现，字段名和缺失情况各不相同。把数据源当成「装了 Sysmon 就有了」会导致规则上线后字段为空却不报错。

**5. 先定战术再找字段。** 顺序反了会写出「为了证明这是持久化而凑字段」的规则。正确顺序是字段 → 组件 → 技术 → 战术，战术是聚合结果。

## 边界条件

- **命令行字段可能天然为空。** Windows 4688 默认不含命令行，要开「审核进程创建」并启用「包含命令行」策略（注册表 `ProcessCreationIncludeCmdLine_Enabled=1`），否则所有进程类技术只剩进程名，`T1059.001` 直接失效。
- **加密流量只剩元数据。** TLS（Transport Layer Security，传输层安全）之后看不到 URI，只能靠 SNI、证书字段、JA4（一种 TLS 客户端指纹编号方案）和上下行字节比。这类证据支持 `T1071.001` 的弱判定，支持不了 `T1105`。
- **容器与云上字段更少。** Kubernetes 审计日志只有 `verb`、`objectRef.resource`、`user.username`、`sourceIPs`，进程级技术（`T1055` Process Injection）根本没有对应组件，只能标为不适用。
- **时钟偏移会断链。** 跨源关联窗口一般给 5 分钟，两台主机 NTP 偏差超过 2 分钟，`4624` 与 `5145` 就会排到反向，链拼不出来。
- **规则与编号要分别版本化。** 技术编号重组（`T1071` 拆子技术、`T1218` 系列重排）时，历史告警的 tag 不会自动更新，做同比之前先对齐 `attck_version`。

## 小结

映射的起点永远是字段，不是编号：字段决定能支持哪个数据组件，组件决定能落到哪个技术，技术才聚合出战术。
一条告警多标签是正常现象，置信度用来决定它能不能单独出告警，战术只用来分组。
规则里写的 `attack.*` 标签是声明而非证据，改字段比改标签更能提升检出。
