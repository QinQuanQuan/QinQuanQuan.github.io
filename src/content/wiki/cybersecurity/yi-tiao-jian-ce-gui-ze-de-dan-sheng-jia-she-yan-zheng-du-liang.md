---
title: 一条检测规则的诞生：假设、验证、度量
description: 检测规则的完整生命周期：可证伪假设的四元组、CloudTrail 数据契约、事件逐行读与 Sigma 规则、Python 与 Go 的 300 秒关联实现、混淆矩阵度量，以及四条绕过路径的实测表。
createdAt: '2026-12-12'
updatedAt: '2026-12-12'
tags: [检测工程, CloudTrail, Sigma, 云安全运营]
isPinned: false
growthStage: seedling
---

## 一句话定义

检测规则不是一条查询语句，而是一份工程产物：一个可证伪的行为假设，加上能证明它有命中的验证集，加上决定它留不留的度量指标。假设说「攻击者做什么，必然在哪个观测面上留下什么形态」；规则是这句话的可执行形式；度量回答「它值不值得占一个值班员的时间」。三者缺任何一项，写出来的东西都只算一段 SQL。

## 组成与角色

| 部件 | 具体内容 | 缺失后的表现 |
|---|---|---|
| 假设 Hypothesis | 主体 + 动作 + 观测面 + 时间约束 | 过几个月没人记得它想抓什么，改一行就可能废掉 |
| 数据契约 Data Contract | 字段名、类型、投递时延、保留期、是否采样 | 上线当天字段为空，命中数恒为 0 且不报错 |
| 规则逻辑 Logic | Sigma、后端查询、关联窗口 | 没有可执行形式，假设停在文档里 |
| 元数据 Metadata | ATT&CK 编号、severity、owner、version、test_set_hash | 无法追溯谁改的、改了之后是变好还是变坏 |
| 验证集 Test Set | 正例、反例、绕过样本各若干 | 只剩「我觉得应该能抓到」 |
| 度量 Metrics | precision、recall、日均告警量、MTTD | 规则越加越多，值班队列越来越长 |
| 处置手册 Runbook | 首三步核实动作、误报关闭条件 | 告警进来没人知道该看哪一行 |

把规则当成有生命周期的对象：draft（草稿）→ testing（验证）→ production（生产）→ deprecated（退役）。状态迁移要有条件，不能凭感觉：进 production 的条件是 precision ≥ 0.6 且日均告警 ≤ 10 条；从 production 退下去的条件是连续 30 天 TP（True Positive，真阳性，即规则命中且确实是攻击）= 0——注意是「确实没有」，不是「没人上报」。

## 一次从假设到上线的时序

```
1 假设      「非 root 身份在 5 分钟内既创建 IAM 用户，又给它挂管理员策略」
            主体=IAMUser 动作=CreateUser + AttachUserPolicy
            观测面=CloudTrail 管理事件 约束=同一 userName，300 秒内
              |
2 数据契约  字段在不在？时延多少？保留多久？——任一项不满足就停在这里，先补数据
              |
3 原型查询  单账户、单区域、回放 30 天
              |
4 标注      填入 TP / FP / FN / TN 四个格子，算 precision 与 recall
              |
5 调参      窗口 300s 与 900s 各跑一遍，是否排除服务账号，网格搜索
              |
6 上线      带 owner、runbook、test_set_hash
              |
7 绕过测试  换 API 路径、换主体类型、跨窗口慢速
              |
8 复审      数据源变更 / 30 天 TP=0 / 攻击面变化 → 改或退役
```

第 2 步多数人跳过，也是最贵的一步。以 CloudTrail（AWS 的 API 调用审计日志服务）为例：管理事件在 Event history 里只留 90 天，更早的要自己投递到 S3 或 CloudWatch Logs；投递延迟按官方口径通常在 15 分钟以内。于是一条窗口 300 秒的规则在实时链路上永远等不到第二个事件——两条事件到达时间差十几分钟，窗口早过去了。解法不是把窗口放大到 15 分钟（FP 跟着涨），而是把窗口算在 `eventTime` 上、由到达事件触发重算：实时性让位于正确性。

## 关键机制

**1. 假设要写成可证伪的四元组。** 「有人提权」不可证伪；「非 root 的 IAM 用户在 300 秒内先 CreateUser 后 AttachUserPolicy，两次调用的 `requestParameters.userName` 相同」可以被一条日志链否证。缺了时间约束，规则就退化成「历史上任何人建过用户」，那是资产清单，不是检测。

**2. 先验数据契约，再写逻辑。** 确认三件事：字段真的在、时延在窗口之内、事件不丢。CloudTrail 的 `requestParameters` 在不同 API 下结构不同——`CreateUser` 里只有 `userName`，`AttachUserPolicy` 里是 `userName` 加 `policyArn`。字段名写错时规则不会报错，只会恒为 0 命中，这是检测工程里最常见的一种静默失效。

**3. 正例要能重复制造，反例要来自生产。** 云上做正例成本很低：开一次性 sandbox 账户跑一遍攻击路径，事件落盘就是回归样本。反例不要臆造，真实基线里的噪声（基础设施即代码流水线、应急脚本）猜不出来，只能用生产 30 天的真实事件流标注。

**4. 度量看混淆矩阵，不看命中数。** precision（精确率）= TP/(TP+FP)，recall（召回率）= TP/(TP+FN)。命中数同时坐在分子和分母里，单看它无法区分「抓得准」和「抓得多」。另有一条硬预算：一名值班员一天能认真处置 20 到 30 条，所以规则日均告警超过 10 条时，要么提精度，要么把它降级成富化字段（enrichment，只往别的告警上附加信息，不单独出告警）。

**5. 窗口和阈值是超参，要留保持集。** 用同一批数据调参、又在同一批数据上评估，precision 必然虚高。做法是 30 天里前 20 天调参、后 10 天只评估一次，评估完不再回改。窗口从 300 秒拉到 900 秒，正例几乎不变而反例成倍增长，因为正常运维本来就常在十几分钟内做一连串 IAM 操作。

**6. 绕过测试不是可选项。** 攻击者不按你写的路径走。同一个效果至少有四条 API 路径：`AttachUserPolicy` 直接挂策略、`AddUserToGroup` 加进已有管理员组、`CreatePolicy` 加 `AttachGroupPolicy` 新建策略挂到组上、以及对已有用户 `CreateAccessKey` 造新密钥。只覆盖第一条的规则，覆盖率数字好看，一问就穿。

**7. 规则要带版本与健康信号。** `version`、`changed_by`、`test_set_hash` 三个字段让「改了之后变差」可回溯；再给每条规则配一个阳性对照（positive control）：每天固定时间跑一次已知正例，失败就说明数据源断了，而不是「今天没有攻击」。没有阳性对照的规则，静默失效和风平浪静长得一模一样。

## 日志逐行读

一条完整的可疑链路在 CloudTrail 里长这样（略去无关字段）：

```json
{"eventTime":"2026-12-11T02:14:07Z","eventName":"CreateUser",
 "userIdentity":{"type":"IAMUser","arn":"arn:aws:iam::111122223333:user/deploy-bot"},
 "requestParameters":{"userName":"svc-backup"},"sourceIPAddress":"127.0.0.1",
 "userAgent":"aws-cli/2.15.30","errorCode":null,"eventID":"8f2c...a1"}

{"eventTime":"2026-12-11T02:16:41Z","eventName":"AttachUserPolicy",
 "userIdentity":{"type":"IAMUser","arn":"arn:aws:iam::111122223333:user/deploy-bot"},
 "requestParameters":{"userName":"svc-backup",
  "policyArn":"arn:aws:iam::aws:policy/AdministratorAccess"},
 "sourceIPAddress":"127.0.0.1","userAgent":"aws-cli/2.15.30","eventID":"1b9e...77"}
```

逐行判读：

- `eventTime` 是判定窗口的唯一依据。`02:14:07Z` 到 `02:16:41Z` 相差 154 秒，落在 300 秒窗口内；若改用投递时间，两条可能相差十几分钟，链就断了。
- `userIdentity.type` 决定规则是否适用。`Root` 直接建用户属于另一类规则（root 使用告警），不要混进这条；`AssumedRole` 的 `arn` 末尾带 session name，需要先归一化到 role 才能按主体聚合，否则同一角色换个会话就成两个主体。
- 两次调用的 `requestParameters.userName` 都是 `svc-backup`，这是连接两个事件的键。`AttachUserPolicy` 的字段名是 `userName`，不是某些文档里写的 `targetUserName`，跨 API 关联最容易在这里写错。
- `policyArn` 命中 `AdministratorAccess` 才算高权限；挂 `ReadOnlyAccess` 是常见运维动作，属于反例。
- `errorCode` 非空表示调用失败。失败事件要保留但不计入 TP——攻击者试错本身是有价值的信号，但它该进另一条规则（高频 AccessDenied），不是这条。
- `userAgent` 是低成本的白名单维度，`aws-cli`、`terraform` 各对应正常路径，但可伪造，只能用来降级排序，不能豁免。

对应的一条 Sigma 规则（Sigma 是厂商中立的检测规则描述格式，可转换成各家 SIEM 查询）：

```yaml
title: IAM 用户创建后短时间内被授予管理员策略
id: 3d7a1f52-9c04-4c1e-8a11-6b2f0c9e5d31
status: testing
logsource:
  product: aws
  service: cloudtrail
detection:
  create_user:
    eventName: CreateUser
  attach_admin:
    eventName: AttachUserPolicy
    requestParameters.policyArn|endswith: ':policy/AdministratorAccess'
  condition: create_user and attach_admin
fields:
  - requestParameters.userName
  - userIdentity.arn
falsepositives:
  - 基础设施即代码流水线在初始化时批量建号并挂策略
level: high
```

`status: testing` 不是装饰。Sigma 的 `status` 取值是 stable / test / experimental / deprecated，转换器与流水线按它决定是否进生产索引。`condition` 只写了「两个事件都存在」，因为 Sigma 本身不表达跨事件时间窗；窗口必须由后端（SIEM 的 join，或自研关联器）补上。直接把 Sigma 规则搬进生产的人，经常在这里丢掉时间约束，规则于是变成「建过号又挂过策略」的历史清单。

## 关联逻辑的两种实现

Python 版按事件时间排序后单遍扫描，复杂度 O(n log n)（排序占大头），内存与窗口内待配事件数成正比：

```python
from datetime import datetime, timedelta
from collections import defaultdict

WINDOW = timedelta(seconds=300)
ADMIN = ":policy/AdministratorAccess"

def find_chains(events):
    """events: 已按 eventTime 升序的 CloudTrail 事件列表。
    返回 [(userName, 建号时间, 授权时间)]。"""
    pending = defaultdict(list)      # userName -> 窗口内的建号时间
    chains = []
    for ev in events:
        if ev.get("errorCode"):      # 失败调用不进链，另立规则
            continue
        params = ev.get("requestParameters") or {}
        name = params.get("userName")
        if not name:
            continue
        t = datetime.fromisoformat(ev["eventTime"].replace("Z", "+00:00"))
        if ev["eventName"] == "CreateUser":
            pending[name].append(t)
        elif ev["eventName"] == "AttachUserPolicy" and \
                (params.get("policyArn") or "").endswith(ADMIN):
            # 清掉窗口外的建号记录，避免匹配到几天前的用户
            pending[name] = [c for c in pending[name] if t - c <= WINDOW]
            if pending[name]:
                chains.append((name, pending[name][0], t))
                pending[name].pop(0)  # 一条链只用一次
    return chains
```

两个容易写错的地方。其一，`eventTime` 带 `Z` 后缀，Python 3.11 之前的 `datetime.fromisoformat` 不认，必须先换成 `+00:00`，否则整批事件解析失败。其二，`pending[name]` 必须在匹配前裁掉窗口外的项，否则同一用户几天前建的号会被算进今天的链——这类跨天误配是「窗口逻辑只写在内存里」最典型的 bug。

Go 版同样的逻辑，用 `time.Parse` 与切片裁剪：

```go
package detect

import "time"

const window = 300 * time.Second
const adminSuffix = ":policy/AdministratorAccess"

type Event struct {
	EventTime time.Time
	EventName string
	ErrorCode string
	UserName  string
	PolicyARN string
}

// FindChains 返回满足「建号后 300 秒内挂管理员策略」的用户名与授权时间。
// events 必须已按 EventTime 升序排列。
func FindChains(events []Event) [][2]string {
	lastCreate := map[string]time.Time{}
	var out [][2]string
	for _, ev := range events {
		if ev.ErrorCode != "" || ev.UserName == "" {
			continue
		}
		switch ev.EventName {
		case "CreateUser":
			lastCreate[ev.UserName] = ev.EventTime
		case "AttachUserPolicy":
			n := len(adminSuffix)
			if len(ev.PolicyARN) < n || ev.PolicyARN[len(ev.PolicyARN)-n:] != adminSuffix {
				continue
			}
			created, ok := lastCreate[ev.UserName]
			if !ok {
				continue
			}
			if ev.EventTime.Sub(created) <= window {
				out = append(out, [2]string{ev.UserName, ev.EventTime.Format(time.RFC3339)})
			}
			delete(lastCreate, ev.UserName) // 一条链只报一次
		}
	}
	return out
}
```

Go 版只存最近一次建号时间、命中即删，比 Python 版省内存，代价是同一用户重复建号时只认最后一次。单账户每天几百个 IAM 事件可以忽略这点差异；同一段逻辑搬到千万级事件流上，就得换成状态存储而不是进程内 map。

## 验证与度量：把四个格子填满

下面是一次示例回放的结果（示例为说明口径，不代表任何真实环境）：组织管理 200 个账户，30 天 CloudTrail 管理事件约 40 万条，其中 `CreateUser` 约 60 条、`AttachUserPolicy` 约 900 条。用 300 秒窗口跑一遍：

| | 实际是攻击 | 实际是正常运维 |
|---|---|---|
| 规则命中 | TP = 3 | FP = 17 |
| 规则未命中 | FN = 1 | TN ≈ 399,979 |

precision = 3/20 = 0.15，recall = 3/4 = 0.75。这个结果不该上线：日均 0.67 条告警看着不多，但 precision 0.15 意味着值班员每查看 7 次只有 1 次是真的，三次之后就开始批量关闭，第四条真攻击会跟着一起被关掉。17 条 FP 里通常十几个来自流水线（服务账号批量建号并挂策略），剩下两三条来自应急脚本。

调参走两个方向，结果不同：

- 加 `userIdentity.type: IAMUser` 并排除已知服务账号：FP 从 17 降到 4，TP 不变，precision 升到 0.43。
- 再把窗口从 300 秒压到 120 秒：FP 降到 2，但 FN 从 1 升到 2（慢速攻击者被放过），precision 0.6，recall 降到 0.5。

第二个方案看着「干净」，实际是拿召回换精度。选哪个取决于规则在覆盖面上的位置：若它是唯一覆盖 T1098.003（Additional Cloud Roles，附加云角色）的规则，recall 掉到 0.5 等于放弃一半；若下面还有一条基于角色信任策略变更的补充规则，压窗口就合理。

绕过测试的结果同样要单独列表。用同一个 sandbox 账户跑四条路径：

| 攻击路径 | API 序列 | 300 秒窗口规则 | 说明 |
|---|---|---|---|
| 直接挂策略 | CreateUser → AttachUserPolicy | 命中 | 假设对应的路径 |
| 加进管理员组 | CreateUser → AddUserToGroup | 不命中 | 需把组的成员变更纳入判定 |
| 新建策略挂组 | CreatePolicy → CreateGroup → AttachGroupPolicy | 不命中 | 三个事件、跨三个 API |
| 复用已有用户 | CreateAccessKey | 不命中 | 主体不是新建用户，假设不适用 |

四条路径命中一条，按路径算是 25%，而这条规则自身的 precision 是 0.43 到 0.6。两个数字衡量的是不同东西，报告里必须分开写。把「规则精度」与「技术覆盖率」揉成一个「检测能力评分」，是这一行最常见的度量错误。

## 反例：被背景噪声淹没的阈值规则

同一条流水线上还常写另一条规则：「单 IP 一小时内失败登录超过 20 次」。在暴露 SSH 的云主机上，这条规则的日均告警量通常是几百条量级，因为互联网上的扫描是常态。问题不在阈值定得高低，而在假设本身：失败次数多并不蕴含攻击成功，它只蕴含「有人在扫」，而这个结论对处置毫无用处。

换成可证伪的假设就活了：「同一 IP 对同一账户，5 分钟内失败 ≥ 5 次之后出现成功登录」。噪声由此变成信号——扫描器会失败但不会成功，凭据填充成功的那次登录必然排在失败之后。同一份数据，只把「数量阈值」换成「失败到成功的有序对」，precision 的量级就差一到两个数量级。

推广一句：凡是只用一个计数的规则，先问这个计数在正常流量里的分布是什么。答不出来，规则就是在给值班员制造工作量。

## 几个技术性误解

**1. 命中多说明规则有效。** 反过来才对：命中多先怀疑 FP。规则的价值由 precision 和它覆盖的攻击路径共同决定，命中数只是副产品。

**2. ATT&CK 覆盖率等于检测能力。** 覆盖率是按编号计数：一条只抓 `powershell -enc` 的规则，和一条覆盖 T1059.001 全部执行方式的规则，在覆盖率表上都记 1。要报覆盖率，就得同时报每条技术下被测过的 procedure（过程，即具体用法）数。

**3. 规则上线即完成。** 字段改名、日志源迁移、云厂商改 API 行为都会让规则静默失效；缺阳性对照时，失效和「没有攻击」看不出区别。

**4. 窗口拉大召回就高。** 拉大窗口抬高的是 recall 的理论上限，实际增长常被 FP 淹没；对跨窗口的慢速攻击，拉窗口根本没用在点子上，需要的是状态化关联或按实体（用户、主机、IP）做长周期基线。

## 边界条件

- 事件时间可比：跨账户、跨区域聚合时各源时钟偏差要在秒级；偏差超过窗口的十分之一，关联结果就不可信。
- 至少一次投递：CloudTrail 投递到 S3 是 at-least-once（至少一次），同一 `eventID` 可能重复出现，关联前必须去重，否则一条链会被算成两条 TP。
- 业务日历：月初批量建号、大促期大批量变更会让 FP 周期性抬升，要按日历分层，而不是加永久白名单。
- 保留期决定回溯能力：Event history 只有 90 天，超期就没有调参数据；规则上线前先确认原始日志的落盘保留期。
- 隐私与授权：把 `userIdentity` 与人事数据关联前要确认授权范围，检测系统里的账号信息同样是敏感数据。

## 小结

规则是一个可证伪假设的可执行形式：验证集证明它抓得到，度量决定它留不留。
先验数据契约再写逻辑，先填混淆矩阵再谈阈值，绕过测试和阳性对照是上线后的常规动作，不是一次性验收。
精度与技术覆盖率是两个独立指标，混成一个，就会得到一条看起来漂亮、值班时没人愿意看的规则。
