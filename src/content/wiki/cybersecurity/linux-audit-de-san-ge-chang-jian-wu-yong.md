---
title: Linux audit 的三个常见误用
description: 从规则过宽、字段缺失、日志没人看三条误用讲起：-w 与 dir 的递归差异、auid 与 uid 的区别、backlog 与 disp_qos 两层丢弃点、EXECVE 拆分与十六进制 proctitle，附配置逐行注释与 Python、Go 解析代码。
createdAt: '2026-12-06'
updatedAt: '2026-12-06'
tags: [Linux audit, 主机审计, 日志分析, 检测工程]
isPinned: false
growthStage: seedling
---

## 一句话定义

Linux audit 是内核自带的系统调用审计子系统：内核在 syscall（系统调用）的入口与退出、文件访问、任务创建这些钩子上按规则生成结构化记录，经 netlink 套接字交给用户态守护进程 auditd（audit daemon，审计守护进程）落盘。它输出的不是一段日志文本，而是一组共享 `msg=audit(<epoch 秒>.<毫秒>:<序号>)` 的记录行——执行一次 `cat /etc/shadow` 会产生 SYSCALL、CWD、PATH、PROCTITLE 四条，只有序号相同才算同一件事。

## 组成与角色

| 组件 | 所在层 | 职责 | 失效后的表象 |
|---|---|---|---|
| 审计子系统 | 内核 | 按规则匹配 syscall，生成记录 | 规则过宽，缓冲区被瞬时填满 |
| kauditd | 内核线程 | 排队并经 netlink 发送 | backlog 满，dmesg 打 `audit: backlog limit exceeded` |
| auditd | 用户态 | 接收、格式化、写 `audit.log`、分发插件 | 分发队列满，记录被静默丢弃 |
| audisp 插件 | 用户态 | 转发到远程 syslog、SIEM（Security Information and Event Management，安全信息与事件管理系统） | 插件阻塞，反压回内核 |
| auditctl / augenrules | 配置 | 把 `rules.d/*.rules` 编译成规则灌进内核 | 顺序写错，后半段规则加载失败 |
| ausearch / aureport | 查询 | 按 key、消息类型、时间检索与汇总 | 规则没有 key，只能按时间 grep |

## 一条记录要走的路

```
用户进程 cat /etc/shadow
   |  ① syscall 进入内核，audit 钩子先比对规则：arch / syscall / path / perm / uid
   v
内核 audit 缓冲区（-b 决定容量，单位是 buffer 数）
   |  ② kauditd 通过 netlink 组播，发给已注册的 auditd
   v
auditd 主队列（q_depth）-> 分发队列（disp_qos）
   |  ③ 按 log_format 写 audit.log，同时交给 audisp 插件
   v
/var/log/audit/audit.log -> 轮转 -> 远端 syslog / SIEM
```

三个丢记录的位置就在 ② 与 ③ 之间：内核 backlog、auditd 分发队列、远端链路。内核侧丢了还能在 dmesg 里看到计数，后两者通常连痕迹都没有，这是「日志没人看」经常查不出原因的地方。

## 关键机制

**1. `-w` 只是语法糖，递归看尾斜杠。** `-w /etc/passwd -p wa` 展开后等价 `-a always,exit -F path=/etc/passwd -F perm=wa`。`perm` 的四个字母分别是 r（读）、w（写）、x（执行）、a（属性变更，对应 chmod/chown/setxattr）。挂在目录上时，带尾斜杠 `-w /etc/` 会转成 `-F dir=/etc/`，监控整棵子树；不带斜杠 `-w /etc` 只盯目录自身的 inode——日志里出现的是 `name="/etc"`，目录里改文件一条都不会有。这条差异是「我明明监控了 /etc，却没看到改密码」最常见的原因。

**2. syscall 规则必须写 `-F arch=`。** x86_64 内核同时接受 64 位与 32 位兼容 ABI（Application Binary Interface，应用二进制接口），两套 syscall 号完全独立：64 位 `openat` 是 257，32 位是 295。只写 `-F arch=b64` 就会漏掉静态链接的老二进制、部分容器镜像里的 i386 程序。日志里 `arch=c000003e` 表示 x86_64，`c0000032` 表示 i386，出现后者说明有一条 32 位程序在跑，对应的 b32 规则也得补。

**3. `auid` 不是当前用户，是登录用户。** audit 记录里有五个身份字段：`auid`（audit user ID，即 loginuid）、`uid`（真实用户 ID）、`euid`（有效用户 ID）、`suid`（保存的用户 ID）、`fsuid`（文件系统操作使用的用户 ID）。`auid` 由 PAM（Pluggable Authentication Modules，可插拔认证模块）的 `pam_loginuid` 在登录时写入进程，之后 `su`、`sudo` 都不会改变它——所以 `uid=0 euid=0 auid=1000` 读作「1000 号用户提权后以 root 执行」。而 `auid=4294967295`（即 `(uid_t)-1`，未设置）表示这个进程不是从一次交互登录派生的：cron、systemd 服务、容器里没有 CAP_AUDIT_CONTROL 的进程都长这样。用 `-F auid>=1000` 或 `-F auid!=unset` 过滤，会把这类进程的动作全部排除在外，攻击者只要往 systemd timer 或 web 服务的子进程里塞命令，审计里就一条都没有。

**4. 丢记录分两层，参数完全不同。** 内核层：`-b 8192` 设 backlog 上限（单位是允许排队的记录条数，内核与发行版不同，默认值从 64 到 8192 都有，实际值用 `auditctl -s` 的 backlog_limit 看）；backlog 满时 `--backlog_wait_time`（毫秒，0 表示不等待）决定等待还是直接丢，之后 dmesg 出现 `audit: lost N messages` 或 `backlog limit exceeded`。用户态层：`/etc/audit/auditd.conf` 的 `q_depth`（主队列长度，默认 400 上下）与 `disp_qos`（`lossy` 或 `lossless`，多数发行版默认 lossy）决定队列满时是丢还是阻塞；`overflow_action` 取值 `IGNORE`/`SYSLOG`/`SUSPEND`/`ROTATE`。把 `-b` 调大只解决第一层，第二层要靠 `disp_qos=lossless` 加足够的 `q_depth`，代价是磁盘慢时会把内核堵住。

**5. 命令行会被拆行并转十六进制。** netlink 单条消息上限 `MAX_AUDIT_MESSAGE_LENGTH` 是 8970 字节，argv 总长超过预算时，内核把 `argc` 留下，其余参数按 `a2_len=... a2[0]="..."`、`a2[1]="..."` 的形式拆成多条 EXECVE 记录；参数里含不可打印字符时整体转成十六进制。PROCTITLE 则一律是十六进制编码、参数之间用 `00` 分隔。解析端只取 `a0` 或只取 `proctitle` 的第一个字段，可能只看到 `sh`，下载地址与后续命令全丢。

**6. PATH 的 `name` 可能是相对路径。** `openat` 带 dirfd 时记录的是相对 name，必须用同一 `msg=` 的 `type=CWD cwd=` 拼成绝对路径；`nametype` 区分 `PARENT`（走过的中间目录）、`NORMAL`（被操作的文件）、`CREATE`、`DELETE`。同一次 open 往往产生 2 到 3 条 PATH，按 `item=` 排序，别把 PARENT 当成操作对象。

**7. `-e 2` 必须是最后一行。** `-e` 取值 0（关闭）、1（开启规则）、2（不可变）。切到 2 之后连 root 也不能增删规则、不能停 auditd，只有重启才能回到 1。它同时是生效开关：规则文件里 `-e 2` 之后写的规则一律加载失败，`augenrules --load` 只在 stderr 留一行错误，退出码照样可能是 0。没有 `-e 2` 的主机，攻击者落地后第一条命令往往是 `auditctl -D`，后面所有动作都不会出现在日志里。

**8. 一条规则只给一个 `-k`。** `-k`（key）是写进记录的标签，供 `ausearch -k` 检索。同一条规则写多个 `-k` 时，历史内核把多个 key 当成 OR 处理，较新内核改成 AND，跨版本行为不一致；另外 `-k` 最长 31 个字符、不能含空格，超长会被截断，按前缀检索就会串到别的规则上。需要多维度归组，就写多条规则各带一个 key，在检索结果里再按 `comm`、`exe`、`auid` 收敛。

## 配置逐行读

```
## /etc/audit/rules.d/40-identity.rules
-D                                                   # 清空既有规则，保证反复加载结果一致
-b 8192                                              # 内核 backlog 上限，单位 buffer
--backlog_wait_time 60000                            # 满时最多等 60s，0 表示不等待直接丢
-f 2                                                 # 记录失败即 panic，关键主机才用
-w /etc/passwd -p wa -k identity                     # 只记写与属性变更，不记读
-w /etc/shadow -p wa -k identity
-w /etc/sudoers.d/ -p wa -k sudoers                  # 尾斜杠 = 递归整棵子树
-a always,exit -F arch=b64 -S openat -F path=/etc/shadow -F success=0 -k shadow_denied
-a always,exit -F arch=b64 -S execve -F auid>=1000 -F auid!=unset -k exec
-a always,exit -F arch=b32 -S execve -F auid>=1000 -F auid!=unset -k exec32
-a always,exit -F arch=b64 -S setuid,setgid,setresuid -F auid>=1000 -k priv_change
-e 2                                                 # 只能放在最后一行
```

几处选择的理由：`-p wa` 而不是 `rwxa`，因为读 /etc/passwd 的动作每分钟成千上万次，记下来只会把 backlog 填满；要知道「谁试图读 /etc/shadow」，用 `-F success=0` 只抓失败分支，量级从每小时上万条降到个位数——读成功本身就是正常行为，失败才值得看。`auid>=1000` 与 `auid!=unset` 是 AND 关系，前者其实已经把 `4294967295` 挡在外面，后者是显式写意图，避免后来有人把条件改成 `auid!=0` 时把 unset 放进来。代价是服务进程的动作全部落在规则外，要另写一条不带 auid 过滤、只按 `comm` 或 cgroup 区分的规则补齐。`-f 2` 是可用性换完整性的赌注：auditd 挂掉或磁盘写失败时内核直接 panic，用在不能接受断审的主机上，普通业务机用 `-f 1`（记录失败只打 syslog）。

## 日志逐行读

```
type=SYSCALL msg=audit(1733558401.412:8841): arch=c000003e syscall=257 success=no exit=-13 a0=ffffff9c a1=7ffe8b1c2900 a2=0 a3=0 items=1 \
  ppid=2211 pid=2237 auid=1000 uid=0 gid=0 euid=0 suid=0 fsuid=0 egid=0 sgid=0 fsgid=0 tty=pts0 ses=4 \
  comm="cat" exe="/usr/bin/cat" key="shadow_denied"
type=CWD msg=audit(1733558401.412:8841): cwd="/home/analyst"
type=PATH msg=audit(1733558401.412:8841): item=0 name="/etc/shadow" inode=1174 dev=fd:00 mode=0100640 \
  ouid=0 ogid=0 rdev=00:00 nametype=NORMAL
type=PROCTITLE msg=audit(1733558401.412:8841): proctitle=636174002F6574632F736861646F77
```


为便于阅读，长记录用反斜杠折行，实际每条是一整行，用 `ausearch -i` 可直接展开成可读字段。

第一行 `syscall=257` 在 x86_64 上是 `openat`；`exit=-13` 是 errno 的负值，13 对应 EACCES（权限不足），所以 `success=no`。`a0=ffffff9c` 是 dirfd 参数，`ffffff9c` 是 `AT_FDCWD`（-100）的无符号表示，表示以进程当前目录为基准解析路径；这条 PATH 给的是绝对路径，所以直接可用，若 name 是相对的，就得拼下一行 `cwd="/home/analyst"`。`auid=1000` 而 `uid=0 euid=0`，说明 1000 号用户通过 sudo 拿到了 root，`ses=4` 是会话号，`tty=pts0` 是本地的伪终端——三件事凑齐，能定位到人和终端。最后一行 `proctitle` 解十六进制：`636174` 是 `cat`，`00` 分隔，`2F6574632F736861646F77` 是 `/etc/shadow`。


## 解析端必须做的三件事

audit.log 是给人看的，要拿它做检测就得自己拼。三件事：按 `msg` 里的序号分组、还原被拆分的 argv、用 CWD 把相对路径补全。下面是同一个逻辑的两份实现。

```python
import re
from collections import defaultdict

LINE = re.compile(r"type=(\w+) msg=audit\((\d+\.\d+):(\d+)\): (.*)$")
KV = re.compile(r"([\w\[\]]+)=(\"([^\"]*)\"|\S+)")

def parse(line):
    m = LINE.match(line)
    if not m:
        return None
    typ, ts, serial, rest = m.groups()
    fields = {k: (q or v) for k, v, q in KV.findall(rest)}
    return int(serial), typ, fields

def argv_of(recs):
    argc = int(recs[0].get("argc", 0)) if recs else 0
    parts = defaultdict(dict)
    for r in recs:
        for k, v in r.items():
            m = re.fullmatch(r"a(\d+)(?:\[(\d+)\])?", k)
            if m:
                parts[int(m.group(1))][int(m.group(2) or 0)] = v
    # a2_len 只是总长度，内容按 a2[0]、a2[1] 的顺序拼回去
    return ["".join(v for _, v in sorted(parts[i].items())) for i in range(argc)]

def resolve(path_recs, cwd):
    out = []
    for p in path_recs:
        name = p.get("name", "")
        if not name.startswith("/") and cwd:
            name = cwd.rstrip("/") + "/" + name
        out.append((p.get("nametype"), name))
    return out
```

```go
var (
    lineRe  = regexp.MustCompile(`type=(\w+) msg=audit\((\d+\.\d+):(\d+)\): (.*)$`)
    fieldRe = regexp.MustCompile(`([\w\[\]]+)=("([^"]*)"|\S+)`)
    argRe   = regexp.MustCompile(`^a(\d+)(?:\[(\d+)\])?$`)
)

type Record struct {
    Type   string
    Serial int
    F      map[string]string
}

func Parse(line string) (Record, bool) {
    m := lineRe.FindStringSubmatch(line)
    if m == nil {
        return Record{}, false
    }
    rec := Record{Type: m[1], F: map[string]string{}}
    for _, kv := range fieldRe.FindAllStringSubmatch(m[4], -1) {
        v := kv[2]
        if kv[3] != "" { // 带引号的值取内层，去掉引号
            v = kv[3]
        }
        rec.F[kv[1]] = v
    }
    fmt.Sscan(m[3], &rec.Serial)
    return rec, true
}

// Proctitle 把十六进制还原成参数：63617400... -> ["cat", "/etc/shadow"]
func Proctitle(hexStr string) []string {
    b, err := hex.DecodeString(hexStr)
    if err != nil {
        return nil
    }
    return strings.Split(string(b), "\x00")
}
```

两份代码在做同一件事：序号转成整数比较（`8841` 与 `08841` 不能混），`argc` 决定循环上界（少一位就截断），`nametype` 保留在输出里（否则 PARENT 与 NORMAL 分不清）。


## 第二个例子：记录都在，仍然拼不出发生了什么

一台机器上 execve 规则写的是 `-F auid>=1000`。某次排查里，web 服务的子进程执行了 `sh -c "curl ... | bash"`，audit.log 里只有它自己那条，父进程链断在服务启动处：

```
type=SYSCALL msg=audit(1733562000.021:9002): arch=c000003e syscall=59 success=yes exit=0 \
  ppid=1 pid=9102 auid=4294967295 uid=0 gid=0 euid=0 suid=0 fsuid=0 comm="sh" exe="/usr/bin/bash"
type=EXECVE msg=audit(1733562000.021:9002): argc=3 a0="sh" a1="-c" a2[0]="curl -fsSL http://127.0.0.1:8080/"
type=EXECVE msg=audit(1733562000.021:9002): a2[1]="s.sh -o /tmp/.x; chmod +x /tmp/.x"
type=PROCTITLE msg=audit(1733562000.021:9002): proctitle=7368002D63006375726C...
```

三处缺失叠在一起。`auid=4294967295` 说明这个进程由 systemd 派生，不是登录用户起的，只要规则里带了 `auid>=1000` 它就不该出现——它出现，多半是有人为了「看得全」另加了一条不带 auid 的规则，于是同一台机器上两套口径并存，查的时候很容易只看一套。`a2` 被拆成两条记录，只取第一条会以为在下载一个目录。`proctitle` 截断成十六进制片段，不解码就是乱码。

反过来看规则过宽的代价。假设同时存在一条 `-w / -p rwxa`：单条记录 700 字节量级，一次 execve 产生 3 到 4 条记录，而 `-b 8192` 允许排队的也就 8192 条记录，折算下来只有两千多次 execve 的余量。业务高峰每秒几百次进程创建时，这段缓冲十几秒就满，随后开始丢弃。丢掉的那几秒恰好是攻击窗口，而事后的所有结论都建立在残缺的时间线上。判断依据只有一个：dmesg 或 `auditctl -s` 里的 `lost` 计数。只要它非零，就得说明哪段时间不可信。


## 五个技术性误解

**「`-w` 目录就是递归」**：不带尾斜杠只挂目录自身 inode，递归必须写 `-w /etc/` 或显式 `-F dir=/etc/`。

**「`auid` 就是当前用户」**：`auid` 是登录身份，`uid`/`euid` 是执行身份；`su`、`sudo` 之后 `auid` 不变，`auid=4294967295` 表示没有登录来源。

**「`success=yes` 说明操作被授权」**：它只说 syscall 返回值非负。写操作成功恰恰意味着权限检查已经通过，属于正常行为，不是异常信号；异常信号在失败分支、在非常规 `exe`、在 `auid` 与 `uid` 的不一致上。

**「audit 日志不可篡改」**：默认情况下一台 root 可控的主机上，`auditctl -D` 清规则、`systemctl stop auditd` 停服务、直接改写 `audit.log` 都可以做到，改动只留下 `auditd` 的一条重载记录。完整性来自三件事：`-e 2`、日志实时转发到独立主机、以及本机 `log_format=RAW` 不落可编辑的解析副本。

**「日志太多就把 `-b` 调大」**：`-b` 只管内核 backlog，auditd 的 `q_depth` 与 `disp_qos` 是第二个丢包点；磁盘写入慢时调大 `-b` 只是把丢弃从内核挪到用户态。

## 边界条件

- **只记元数据，不记内容**：open/openat 记录路径与权限检查结果，不记录读到或写入了什么字节；`sendto` 记录五元组，不记载荷。内容级审计要靠应用日志、eBPF（extended Berkeley Packet Filter，扩展伯克利包过滤器）抓取或文件完整性监控。
- **新 syscall 不在旧规则里**：`openat2` 是 437，`execveat` 是 322，`statx` 是 332。只写 `open`、`openat` 的规则对走 `openat2` 的程序完全无感。
- **容器共享宿主内核**：容器内加载规则需要 `CAP_AUDIT_CONTROL`，多数运行时默认不给；可行做法是在节点宿主统一加载，并注意记录里的 pid 是宿主命名空间视角，要按 cgroup 或 pid 映射回容器。
- **`-e 2` 之后不能热更新**：改规则必须重启，配置管理要预留重启窗口，文件里 `-e 2` 的上一行放变更开关而不是靠注释切换。
- **取证半径由轮转参数决定**：`max_log_file`（MB）乘 `num_logs` 是日志总量上限，再除以日均记录量才是能回查的天数；`space_left_action` 配成 `email` 而没有可用的邮件通道，等于什么都没配。

## 小结

audit 不是「打开就有」的功能，它由三段各自会失效的环节组成：规则决定看什么，缓冲区决定留多少，解析与检索决定能不能用。把规则收窄到具体文件与失败分支、按 `msg` 序号把字段拼全、把 `-e 2`、`-b`、`q_depth` 与轮转当成需要核算的参数而不是默认值，三件事缺任何一件，另外两件都白做。
