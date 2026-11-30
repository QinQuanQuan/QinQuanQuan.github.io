---
title: 主机基线的下限与上限
description: 主机基线能自动消掉廉价攻击面，却挡不住有耐心的对手：账号、提权、服务面、内核参数、auditd 六域的取值与验证，附 sshd/audit 配置、日志逐行读，以及 Python 与 Go 两版断言判定。
createdAt: '2026-11-30'
updatedAt: '2026-11-30'
tags: [主机安全, 基线加固, 审计]
isPinned: false
growthStage: seedling
---

## 一句话定义

主机基线是一组可以用机器校验的配置不变量：账号怎么建、谁能提权、哪些端口在听、内核接受什么包、哪些系统调用被记录。它的**下限**是关掉公开的、能被批量扫描器直接命中的廉价入口；它的**上限**是让一个凭据泄漏之后的横向移动变贵。两者之间隔着的，正是基线做不到的事——不碰配置就能完成的攻击。

## 组成与角色

主机上真正决定"被拿走的难易度"的，是下面六个域。每个域都有明确的落点，也都有明确的盲区：

| 域 | 关键落点 | 下限取值 | 挡不住什么 |
|---|---|---|---|
| 账号与认证 | `/etc/shadow`、`/etc/login.defs`、`pam_faillock` | 口令最长 90 天、最短 12 位、失败 5 次锁 15 分钟 | 口令复用、钓鱼拿到的会话 |
| 提权路径 | `sudoers`、SUID/SGID 位、特权组 | 命令级白名单、SUID 清单与包数据库比对 | 内核漏洞提权 |
| 服务面 | systemd 单元、监听套接字 | 只听 127.0.0.1 或指定网卡、`NoNewPrivileges=yes` | 应用层漏洞 |
| 内核与网络 | `/etc/sysctl.d`、nftables | `kptr_restrict=2`、`ptrace_scope=1`、不转发、不接收重定向 | 合法流量里的恶意语义 |
| 审计 | `auditd` 规则、journald | `execve` 全量、关键文件写监控 | 不走系统调用的攻击（eBPF、内核模块） |
| 补丁与完整性 | 包版本、`dm-verity`、`IMA` | 高危漏洞补丁时限、只读根 | 0day 与供应链投毒 |

六个域里，前四个决定"进不来"，第五个决定"进来之后看不看得见"，第六个决定"改了能不能发现"。基线通常只做前四个，所以它天然是一条下限线。

## 一条基线从标准到生效

```
CIS Benchmark / 合规条款
  → 选级          Level 1 基础项（低误伤） / Level 2 加固项
  → 翻译成断言    item_id + 路径 + 键 + 算子 + 期望值
  → 采集          oscap / ansible_facts / 直接读文件与 /proc
  → 判定          pass | fail | notapplicable | error
  → 例外登记      owner + 到期日 + 补偿控制
  → 修复          幂等脚本，先 dry-run 再执行
  → 复检与漂移    每日全量扫描 + 关键路径实时监控
```

这条流水线上最容易被糊弄的是第二步。"应关闭不必要的服务"不是断言；"监听在 0.0.0.0 的端口集合包含于 {22, 9100}"才是断言。断言必须能被机器判真假，否则它只是愿望。

## 关键机制

**1. 下限只做零误伤、可幂等的项。** SSH 侧：`PermitRootLogin no`、`PasswordAuthentication no`、`MaxAuthTries 3`、`LoginGraceTime 30`、`ClientAliveInterval 300`。PAM 侧：`pam_faillock deny=5 unlock_time=900 even_deny_root`。口令策略写在 `/etc/login.defs` 与 `pam_pwquality`。这些项失败率低、回滚容易、对业务几乎无感，属于任何主机都该过的线。

**2. 上限的第一层是"清单外默认不合规"。** 基线扫的是已知项，攻击者用的是清单外的项。`authorized_keys`、`cron`、`systemd` 单元、`sudoers.d`、`/etc/ld.so.preload` 这五个位置必须纳入监控，而不只是做某个字段的取值比对。清单外的东西默认合规，是绝大多数"基线全绿但主机失陷"的直接原因。

**3. SUID/SGID 用白名单，不用黑名单。** 采集 `find / -xdev -perm -4000 -o -perm -2000` 的结果，与包管理器的文件清单比对（`rpm -Vf` 或 `dpkg -S`）；出现未登记项即告警，出现"文件属于某个包但内容被改过"同样告警。黑名单永远慢一步，因为新工具会带新的 SUID 二进制。

**4. 内核参数的价值是收敛信息与提高本地提权成本，不是防漏洞。** `kernel.kptr_restrict=2`、`kernel.dmesg_restrict=1`、`kernel.perf_event_paranoid=3`、`kernel.yama.ptrace_scope=1`、`fs.protected_hardlinks=1`、`fs.protected_symlinks=1`、`kernel.unprivileged_bpf_disabled=1`、`net.ipv4.conf.all.accept_redirects=0`。这些参数不会让漏洞消失，只会让利用链少几个可用原件。

**5. `auditd` 是最接近上限的一层。** 默认规则集几乎不记 `execve`，需要自己加；缓冲区 `-b 8192` 在高负载下不够；`failure_mode` 决定缓冲区满时的行为：0 丢日志、1 丢系统调用、2 让内核 panic。做安全审计要选 0 并同时监控 `lost` 计数，选 2 会把可用性押上去。规则集用 `-e 2` 锁定后，改规则必须重启。

**6. 基线是采样，不是持续状态。** 每日一次的扫描意味着平均 12 小时的漂移窗口。攻击者改配置、干活、改回去，静态扫描永远是 pass。要缩短这个窗口，靠的是 `inotify` 或 `audit` 对关键路径的实时 watch，不是把扫描频率从每天一次改成每小时一次——频率再高也只是把窗口从 12 小时缩到 30 分钟，仍然是窗口。

**7. 上限的尽头是不可变性与凭据寿命。** 只读根 + `dm-verity`、镜像按 digest 固定、证书 15 分钟过期、出站白名单。基线管"配置对不对"，不可变管"配置改不了"，行为审计管"配置对但动作不对"。这三件事不能互相替代。

## 真实配置与日志逐行读

SSH 与审计规则的下限配置：

```ini
# /etc/ssh/sshd_config.d/10-baseline.conf
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
MaxAuthTries 3
LoginGraceTime 30
ClientAliveInterval 300
ClientAliveCountMax 2
AllowTcpForwarding no
AllowAgentForwarding no
```

```ini
# /etc/audit/rules.d/10-exec.rules
-a always,exit -F arch=b64 -S execve,execveat -F auid>=1000 -F auid!=4294967295 -k exec
-w /etc/passwd -p wa -k identity
-w /etc/sudoers -p wa -k privilege
-w /root/.ssh/authorized_keys -p wa -k ssh_key
-e 2
```

`auid!=4294967295` 排除未登录进程（未设置 auid 时内核写 `0xFFFFFFFF`，换成十进制就是这个数），否则每条内核线程的命令执行都会灌进来。`-p wa` 表示监控写入与属性变更，即"打不开也要改"。`-e 2` 锁定规则集，改规则必须重启审计服务。

一条 `execve` 事件的真实形态：

```
type=SYSCALL msg=audit(1732896120.412:8842): arch=c000003e syscall=59
  success=yes exit=0 a0=55d0f2c1e010 a1=55d0f2c20b80 a2=55d0f2c1a400 a3=8
  items=2 ppid=1 pid=24188 auid=1003 uid=0 gid=0 euid=0 suid=0 fsuid=0
  egid=0 sgid=0 fsgid=0 tty=(none) ses=12 comm="curl" exe="/usr/bin/curl"
  key="exec"
```

逐字段读：

- `auid=1003` 是登录时的审计锚点。`sudo` 之后 `uid` 变 0，`auid` 不变，所以追责看 `auid` 而不是 `uid`。
- `ppid=1` 说明父进程是 systemd，不是用户的交互 shell；这个进程不是人手敲出来的。
- `comm="curl"` 加 `tty=(none)`：一个没有终端的 `curl`，如果不是定时任务，就是脚本或 Web 进程派生的。
- `euid=0` 与 `auid=1003` 同时出现：一个普通登录用户借提权路径起了 root 进程，且用的是网络工具。
- `key="exec"` 对应规则里的 `-k`，`ausearch -k exec -ts today` 能一次捞回当天所有命令执行。

把这五项串起来，一条告警就成立：Web 服务进程（`ppid=1`）派生了以 root 运行的 `curl`，而发起人是一个运维账号。反过来只看 `command=curl` 是误报制造机，因为监控脚本自己就会调 `curl`。

## 第二个例子：全绿主机照样被拿走

一台部署机六域全 pass：部署账号 `svc_deploy` 的 shell 是 `/usr/sbin/nologin`，`/etc/shadow` 第二字段是 `!`（锁定），不在 `sudoers` 里，SSH 禁了密码登录，SUID 清单与包数据库一致。

它被拿走的路径是：`~svc_deploy/.ssh/authorized_keys` 里有一把 CI 的公钥，CI 的令牌泄漏，攻击者用同一把私钥登录。整条路径没有违反任何一条基线，因为那把 key 本身就是"合法配置"。

这暴露了基线的性质：它判定的是"配置是否等于期望清单"，不是"这份配置此刻被谁使用"。补救是三件事：

1. `authorized_keys` 用 `audit` 监控写入，并每日与"已批准指纹清单"做 diff；
2. 每把 key 加限制：`from="ci.internal.example",command="/usr/local/bin/deploy-wrapper",no-port-forwarding`；
3. CI 改用 SSH CA 签发的短期证书（有效期 5 分钟），把长期公钥从链路上彻底移除。

## 代码：把基线项写成可判定断言

Python 侧负责采集与判定，判定结果必须同时带期望值与实际值，否则事后无法复核为什么判 pass：

```python
# baseline_check.py —— 只读采集 + 可判定断言
import json, pwd
from dataclasses import dataclass

@dataclass(frozen=True)
class Item:
    item_id: str
    key: str
    expect: object
    op: str = "eq"          # eq / in / subset / ge

def uid0_accounts():
    return sorted(p.pw_name for p in pwd.getpwall() if p.pw_uid == 0)

def empty_password_accounts():
    out = []
    for line in open("/etc/shadow", encoding="utf-8"):
        name, field = line.split(":", 2)[:2]
        if field == "":      # 空才是空口令，"!" 与 "*" 都是锁定
            out.append(name)
    return out

def check(item, actual):
    if item.op == "eq":       ok = actual == item.expect
    elif item.op == "in":     ok = actual in item.expect
    elif item.op == "subset": ok = set(actual) <= set(item.expect)
    elif item.op == "ge":     ok = float(actual) >= float(item.expect)
    else: raise ValueError(item.op)
    return {"id": item.item_id, "ok": ok,
            "expect": item.expect, "actual": actual}

items = [
    ("os-uid0-unique", uid0_accounts(), Item("os-uid0-unique", "uid0", ["root"])),
    ("os-no-empty-passwd", empty_password_accounts(), Item("os-no-empty-passwd", "shadow", [])),
]
print(json.dumps([check(it, act) for _, act, it in items], ensure_ascii=False))
```

Go 侧同一套语义，供节点 agent 常驻执行，避免每次扫描都起一个解释器：

```go
// baseline/eval.go —— 断言语义与 Python 版保持一致
package baseline

import (
	"fmt"
	"strconv"
)

type Item struct {
	ID     string
	Expect any
	Op     string // eq / in / ge
}

type Result struct {
	ID     string `json:"id"`
	OK     bool   `json:"ok"`
	Expect any    `json:"expect"`
	Actual any    `json:"actual"`
}

func Eval(it Item, actual any) (Result, error) {
	r := Result{ID: it.ID, Expect: it.Expect, Actual: actual}
	switch it.Op {
	case "eq":
		r.OK = fmt.Sprint(actual) == fmt.Sprint(it.Expect)
	case "in":
		want, ok := it.Expect.([]string)
		if !ok {
			return r, fmt.Errorf("%s: in 需要 []string", it.ID)
		}
		for _, w := range want {
			if w == fmt.Sprint(actual) {
				r.OK = true
				break
			}
		}
	case "ge":
		g, err1 := strconv.ParseFloat(fmt.Sprint(actual), 64)
		e, err2 := strconv.ParseFloat(fmt.Sprint(it.Expect), 64)
		if err1 != nil || err2 != nil {
			return r, fmt.Errorf("%s: 非数值", it.ID)
		}
		r.OK = g >= e
	default:
		return r, fmt.Errorf("%s: 未知算子 %q", it.ID, it.Op)
	}
	return r, nil
}
```

两版都要求 `Expect` 与 `Actual` 一起落盘。只存 `ok=false` 的扫描结果无法回答"是配置错了还是采集错了"，而这两种错误的处置完全不同。

## 几个技术性误解

**"基线满分就等于安全"。** 打分把高风险项和文案项等权：`/etc/motd` 里有没有横幅提示，和 `sudoers` 有没有 `NOPASSWD`，在很多扫描器里都是 1 分。CIS Level 1 的几百项中，真正落在入侵路径上的不到三成。看分数不如看 fail 列表里有没有那三类：认证、提权、监听。

**"禁了 root 登录就封了提权"。** `sudoers` 里一条 `ALL=(ALL) NOPASSWD: ALL`、把用户加进 `docker` 组、可写的 systemd 单元、`pkexec`，都能直接拿到 root，且都不违反"禁止 root 登录"。提权面要按"能改 root 执行的东西"来数，不是按登录方式数。

**"改了 sysctl 立即生效"。** 写进 `/etc/sysctl.conf` 不会即时生效，需要 `sysctl --system`；只写 `sysctl -w` 又不会持久化。容器内的 `net.*` 按 network namespace 隔离，宿主机的值不会继承进去，Pod 里只有被标记为 safe 的少数参数允许设置。

**"装了 auditd 就有审计"。** 默认规则只覆盖少数事件，`execve` 要自己加。缓冲区默认 `-b 8192`，高并发下几分钟就满，满了以后按 `failure_mode` 丢日志或丢系统调用，`ausearch` 里看不出任何异常，只能看 `/var/log/audit/audit.log` 里的 `lost` 计数。

**"补丁版本号能代表修复状态"。** 内核热补丁不改 `uname -r`，按版本字符串判定的扫描器会把它报成未修复；反过来，发行版 backport 过的老版本号也可能已经修了。判定要按 build-id 或发行版安全公告的元数据，不按版本号字面。

## 边界条件

- **容器与不可变主机**：配置在构建期定型，运行时只验镜像 digest 与签名（如 cosign），不再逐文件比对 `/etc`；容器内改 `/etc/passwd` 对攻击者价值有限，逃逸到宿主机才是目标，所以基线重心要移到宿主机与运行时。
- **合规映射不是一一对应**：一条合规控制项往往由多条技术项覆盖，反之一条技术项也可能同时支撑多个控制项。映射表要标"完全覆盖 / 部分覆盖 / 未覆盖"，不能按条数算覆盖率。
- **例外必须有到期时间**：没有到期日的例外等于把该项从基线里删掉，而且没人记得删过。例外记录至少要有 owner、原因、补偿控制、复核日期四个字段。
- **基线不覆盖行为**：配置全对、动作全错是最难查的一类，只能靠第五域的审计数据与出站流量做交叉。

## 小结

基线是下限工程：用可判定的断言消掉批量扫描就能拿到的入口，成本低、收益确定。
它的上限由不可变性、凭据寿命和行为审计决定，配置比对本身到不了那里。
扫描全绿只说明"没有明显的错"，不说明"没有被盯上"。
