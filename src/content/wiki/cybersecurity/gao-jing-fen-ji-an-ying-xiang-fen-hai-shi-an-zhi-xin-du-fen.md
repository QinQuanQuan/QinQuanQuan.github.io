---
title: 告警分级：按影响分还是按置信度分
description: 影响与置信度是两个正交维度：前者查资产台账，后者只看证据并用 Wilson 下界标定；给出 5×3 查表矩阵、配置逐行读、Python/Go 实现，以及两种混用的失效机制。
createdAt: '2026-12-18'
updatedAt: '2026-12-18'
tags: [检测工程, 告警治理, 云安全运营]
isPinned: false
growthStage: seedling
---

## 一句话定义

告警分级（alert grading）是给每一条告警赋予「先看谁」次序的过程。它拆成两个互不替代的维度：**影响（impact）**回答「这件事如果是真的，坏到什么程度」，输入是资产重要性、暴露面、数据分类，属于事实；**置信度（confidence）**回答「检测到的这件事有多大概率真的发生」，输入是检测逻辑的确定性、证据数量、富化匹配结果，属于证据强度。最终优先级由二者构成的二维矩阵查表得到，既不把两者相乘，也不用其中一个去改写另一个。混用有两种典型形态——用影响抬高置信度、用置信度决定影响——两种都会让值班队列失去排序能力。

## 组成与角色

| 维度 | 回答的问题 | 输入字段 | 提供方 | 更新频率 | 刻度 | 典型错误来源 |
|---|---|---|---|---|---|---|
| 影响 impact | 事件成立会怎样 | `asset.criticality` 1–5、`asset.exposure`（public/internal/partner）、`data.class`、`business.tier` | 资产台账（CMDB，Configuration Management Database，配置管理数据库）、数据分类清单 | 日更 | 1–5 | 台账缺失把影子资产算成最低级；规则作者自填 |
| 置信度 confidence | 事件成立的概率 | 规则类型（签名/状态机/统计异常）、`ioc.match`、`baseline.deviation`、`signal_count`、历史核实率 | 检测引擎、富化服务、核实历史 | 小时到天 | 0.0–1.0 | 富化超时写 unknown 被当成 0；样本不足强行标定 |
| 优先级 priority | 谁先看、谁被自动处置 | 上面两列的查表结果 | 分级服务 | 每条告警 | P1–P4 | 混用维度、全部 P1、无上限 |
| 路由 route | 去哪、多久必须有人响应 | priority + 规则属性 | 值班系统 / SIEM（Security Information and Event Management，安全信息与事件管理）/ SOAR（Security Orchestration, Automation and Response，安全编排与自动化响应） | 每条告警 | 队列 + 时限 | 路由写死在规则里而非按权重 |

表里刻意没有 `severity`（规则严重级别）：它是规则作者在不知道实体是谁时填的**先验影响**，只能在资产台账缺字段时充当 impact 的初值并标注来源，不能进入置信度的表达式。把 severity 当最终分级，是最常见的一种混用。

## 两条打分线的时序

```
命中 hit {rule_id, entity, fields, severity}
   │
   ├─ A 影响线（查台账，不看检测逻辑）
   │    asset = cmdb.get(entity)                  # 200ms 超时
   │    impact = table(asset.criticality, asset.exposure, data.class)
   │    查不到 → impact=3, impact_source="unknown"   # 不给 0，不进最低桶
   │
   ├─ B 置信度线（只看证据）
   │    conf = rule_prior[rule_type]              # signature .80 / stateful .70 / statistical .40
   │    if ioc.match:        conf += 0.20         # 封顶 0.99
   │    if baseline.dev > 2: conf += 0.10
   │    if enrichment.status == "partial": conf *= 0.80
   │    conf = min(conf, wilson_lower(tp, n, 0.95))   # 历史核实率只能往下拉
   │
   └─ C 组合：查矩阵，不乘
        bucket = low(<0.5) | mid(0.5–0.8) | high(>=0.8)
        priority = MATRIX[impact][bucket]
        P1 超过日上限 → 落 P2，标 cap_hit=true
```

两条线的硬约束是**输入隔离**：A 线不读检测逻辑的字段，B 线不读资产字段。一旦某行代码写了 `if asset.criticality == 5: conf += 0.2`，两个维度就退化成一条隐式滑动阈值，之后再被问到「这条为什么是 P1」，只能回答「因为它重要」，审计要的恰恰不是这句话。

## 关键机制

**1. 影响是查表，不是判断。** impact 由资产台账两个字段决定：`asset.criticality`（1=开发测试，3=一般业务，5=核心账务）与 `asset.exposure`（public 公网可达、internal 仅内网、partner 合作方可达）。二者做 5×3 查表：criticality=5 且 public 得 5，criticality=5 且 internal 得 4，criticality=1 无论暴露面都得 1。再叠加数据分类：含个人可识别信息（PII，Personally Identifiable Information）或等保三级系统上浮一档，封顶 5、下限 1。每条结果必须带 `impact_basis` 字符串（例如 `asset.criticality=5,exposure=public,data_class=PII`），台账改版后凭着它才能复现当年的排序；没有这个字段，分级结果会随台账数据变更而无法解释。

**2. 置信度只由证据构成。** 证据分四类。① 检测逻辑的先验：签名（signature）规则命中具体字符串或字段给 0.80，状态机（stateful）规则要求事件 A 之后出现事件 B 才报给 0.70，统计异常要求偏离基线给 0.40。② 富化匹配：命中失陷指标（IOC，Indicator of Compromise，失陷指标，如文件哈希、恶意域名、异常访问记录）加 0.20。③ 基线偏离：`deviation = log2(1 + 窗内计数 / 过去7天同时段中位数)`，大于 2 加 0.10，总分封顶 0.99。④ 核实历史：同一 `rule_id` 最近 30 天被人工核实为真阳性（TP，True Positive，确实发生且成立的告警）的比例，取 Wilson 95% 置信区间下界而不是点估计。

**3. 用下界防止小样本造神。** 新规则只发过 3 次、3 次都核实为真，点估计是 100%，但 Wilson 下界只有约 0.44；用点估计会让它第一周就进 P1，用下界则是「证据还不够」。样本到 30、TP 率 0.9 时下界约 0.73 才自然进高置信桶。公式为 `(p + z²/2n − z·sqrt(p(1−p)/n + z²/4n²)) / (1 + z²/n)`，z=1.96，n<30 时退回规则先验。

**4. 混用一：用影响抬置信度。** 典型写法是「核心资产上的任何告警都要人看」。后果是核心主机上一串被安全工具自身触发的低置信命中顶着 P1 进队列，真正的高影响高证据事件被稀释，值班员开始按「昨天见过这个」跳过——告警疲劳的机制不是条数多，而是排序失去了信噪比。可解释性同时崩掉：一条 `priority=P1` 的记录里 `confidence=0.42`，审计时无法自洽。

**5. 混用二：用置信度决定影响。** 「只报高置信告警」把置信度当入库门槛，直接丢弃低置信高影响事件。而高影响事件恰恰经常低置信：首次出现的特权账号登录、主机上第一个新开的公网监听端口、从未出现过的父子进程组合——它们可疑的理由正是历史上没有样本，无法支撑高置信，所以统计异常先验只有 0.40。正确处置是既不丢也不升 P1，而是落 P2 并挂一个只读验证动作（SOAR 跑查询，或转人工验证任务），验证结果本身就是补进来的证据。

**6. 优先级用矩阵，不用乘法。** `score = impact × confidence` 有三个硬伤：confidence=0（富化超时未赋值）会把 impact=5 打成 0，排序时沉底，而「不知道」不等于「无害」；刻度不可解释，`impact=5,conf=0.6` 与 `impact=3,conf=1.0` 同为 3.0 但处置路径不同；每日 P1 上限无法在乘积上表达。5×3 矩阵十五格，每格是写死的枚举值，能直接写成测试用例。P1 只在 impact≥4 且置信桶为 high 时出现；impact=5 且 mid 落 P2 并附验证动作；impact≤2 且 high 落 P4 走自动工单。每天第 6 条 P1 起落 P2 并标 `priority_cap_hit=true`，这个标记是分级容量失效的信号，不是噪声。

## 一份分级配置的逐行读法

```yaml
priority_matrix:                      # 行=impact 1..5，列=置信桶 low/mid/high
  "5": [P2, P2, P1]                   # 影响 5：低置信也不丢，落 P2 加验证
  "4": [P3, P2, P1]                   # 影响 4：只有高置信才是 P1
  "3": [P4, P3, P2]                   # 影响 3：最高到 P2
  "2": [P4, P4, P3]
  "1": [P4, P4, P4]                   # 影响 1：只留记录，走自动工单
confidence_sources:
  rule_prior: {signature: 0.80, stateful: 0.70, statistical: 0.40}
  ioc_match: 0.20                     # 命中则 +0.20，总分封顶 0.99
  baseline_log2_gain: 0.10            # deviation > 2.0 时加
  partial_enrichment_factor: 0.80     # 富化超时或部分失败时乘 0.80
calibration:
  window_days: 30                     # 核实历史样本窗口
  min_samples: 30                     # 不足 30 条退回 rule_prior
  interval: "wilson_lower_95"         # 取下界，不用点估计
daily_caps: {P1: 5, P2: 40}           # 第 6 条 P1 起落 P2 并标 cap_hit
impact_table:
  criticality: {1: 1, 2: 2, 3: 3, 4: 4, 5: 5}
  exposure_shift: {internal: -1, partner: 0, public: +1}   # 叠加后封顶 5，最低 1
  missing_asset_impact: 3             # 台账查不到：中间值 + impact_source=unknown
```

第 1 行的 `"5": [P2, P2, P1]` 是整份配置的核心决定：影响 5 的低置信事件不丢也不升级，落 P2。若写成 `[P1, P1, P1]`，就是前面说的混用一，日志里会出现成批 `confidence=0.4` 的 P1。第 11 行 `partial_enrichment_factor` 处理富化失败：折减而不置零，因为「没查到情报」不等于「情报证明无害」。第 17 行 `missing_asset_impact: 3` 同理，影子资产恰恰是没人管、没人知道的那一类，按 1 处理比按 3 危险得多。`exposure_shift` 用加减而非乘除，是为了让 criticality=1 的主机即使公网可达也只到 2，不至于让「测试机暴露公网」直接冲到 P1。

## 一条分级结果的日志逐行读

```json
{"ts":"2026-12-18T03:11:42Z","rule_id":"R-2310","entity":"host-0172",
 "impact":5,"impact_basis":"asset.criticality=5,exposure=public,data_class=PII",
 "confidence_evidence":0.84,
 "confidence_basis":"stateful:0.70,ioc_match:+0.20,baseline:+0.10,enrich:full",
 "wilson_lower_30d":0.72,"confidence_final":0.72,"bucket":"mid",
 "priority":"P2","cap_hit":false,"route":"queue:tier1","sla_min":30,"verify":"soar:Q-118"}
```

逐字段：`impact=5` 由 `criticality=5` 与 `exposure=public` 查表得 5，`data_class=PII` 只参与上浮判定不单独计分，`impact_basis` 把三项依据都写了下来。`confidence_evidence=0.84` 是 0.70 加 0.20 加 0.10 的结果，`enrich:full` 说明没有折减。`wilson_lower_30d=0.72` 是该规则 30 天的核实下界，分级函数取 `min(0.84, 0.72)=0.72`，所以 `confidence_final=0.72`、`bucket=mid`，矩阵第 5 行第 2 列得 `priority=P2`。`cap_hit=false` 表示当天 P1 计数未达 5 条，不是因为这条够不上 P1 而被压下去——这两个原因必须分开记，否则调权重时会把容量问题和分数问题混在一起。`route` 与 `sla_min` 来自路由表，与 priority 解耦，改时限不必动矩阵。`verify` 指到 SOAR 的只读查询单号，是 P2 低置信处置的落地凭证。

## 第二个例子：把 severity 当影响的反例

```yaml
# 反例：severity 直接当影响，再乘置信度
priority_score: 100 * severity_weight[severity] * confidence   # high 1.0 / medium 0.6 / low 0.3
```

三处具体错误。其一，`severity` 是规则作者在不知道资产是谁时填的先验影响，同一条 high 规则跑在测试机和核心库上得同一个分值，影响维度实际被抽空。其二，`low × 1.0 = 30` 与 `high × 0.3 = 30` 同分，但前者可能是签名规则命中的常规运维操作，后者可能是核心主机上的统计异常，处置路径完全不同，同分意味着排序把它们当成同类。其三，富化超时导致 `confidence` 未赋值时被默认成 0，所有「不知道」的条目沉底，而真实风险往往就在这批里。修法是把影响从分级函数的入参里拆出去：函数只接 `impact` 与 `confidence` 两个已解释的值，`severity` 仅在台账缺失时充当 impact 初值，并记 `impact_source="rule_prior"` 以便事后筛出这类记录。

## 分级函数：Python 与 Go

```python
# grade.py —— 查表 + Wilson 下界；函数签名里没有 severity
from math import sqrt

MATRIX = {5: ("P2", "P2", "P1"), 4: ("P3", "P2", "P1"),
          3: ("P4", "P3", "P2"), 2: ("P4", "P4", "P3"), 1: ("P4", "P4", "P4")}

def wilson_lower(tp: int, n: int, z: float = 1.96, prior: float = 0.5) -> float:
    """核实历史的下界。n<30 退回先验，避免小样本造神"""
    if n < 30:
        return prior
    p = tp / n
    denom = 1 + z * z / n
    center = p + z * z / (2 * n)
    margin = z * sqrt(p * (1 - p) / n + z * z / (4 * n * n))
    return max(0.0, (center - margin) / denom)

def bucket(conf: float) -> int:
    return 0 if conf < 0.5 else (1 if conf < 0.8 else 2)   # low / mid / high

def grade(impact: int, evidence: float, wilson: float,
          p1_used: int, p1_cap: int = 5) -> dict:
    conf = min(evidence, wilson)          # 历史核实只能往下拉
    row = MATRIX[max(1, min(5, impact))]
    prio = row[bucket(conf)]
    cap_hit = prio == "P1" and p1_used >= p1_cap
    return {"priority": "P2" if cap_hit else prio,
            "confidence": round(conf, 3), "cap_hit": cap_hit}
```

```go
package grade

// Matrix 行=impact(1..5) 列=置信桶(low/mid/high)；查表，不做乘法。
var Matrix = map[int][3]string{
	5: {"P2", "P2", "P1"},
	4: {"P3", "P2", "P1"},
	3: {"P4", "P3", "P2"},
	2: {"P4", "P4", "P3"},
	1: {"P4", "P4", "P4"},
}

type Result struct {
	Priority   string
	Confidence float64
	CapHit     bool
}

func Bucket(c float64) int {
	switch { // 与配置里的 confidence_bucket 边界一致
	case c < 0.5:
		return 0
	case c < 0.8:
		return 1
	default:
		return 2
	}
}

// Grade 只接收两个已解释的维度，severity 不在入参里。
func Grade(impact int, evidence, wilson float64, p1Used, p1Cap int) Result {
	if impact < 1 {
		impact = 1
	} else if impact > 5 {
		impact = 5
	}
	conf := evidence
	if wilson < conf {
		conf = wilson // 取历史下界，防止新规则凭 3 次命中进 P1
	}
	p := Matrix[impact][Bucket(conf)]
	if p == "P1" && p1Used >= p1Cap {
		return Result{Priority: "P2", Confidence: conf, CapHit: true}
	}
	return Result{Priority: p, Confidence: conf}
}
```

两侧逻辑一致：`min(evidence, wilson)` 与 `if wilson < conf` 都是只降不升；矩阵边界 clamp 到 1–5，防止台账字段溢出（例如 `criticality=9`）把索引打空。

## 技术性误解

1. **「severity 是 critical 就该进 P1」**——severity 是规则作者在不知道实体是谁时填的先验影响，必须先在台账里换成 impact 再进矩阵。
2. **「置信度高就是真阳性」**——置信度只描述检测逻辑的确定性。管理员每天跑同一条运维命令，签名规则命中照样是高置信，但它完全是假阳性（FP，False Positive，未发生的告警）。
3. **「核心资产的低置信告警直接升 P1」**——这是用影响抬置信度，产出的是不可解释的 P1 和随后的跳过行为；正确处置是 P2 加验证动作。
4. **「影响乘置信度得个分数就行」**——乘积把「未知」打成 0、让不同组合同分、无法表达每日上限；`priority` 只有四个枚举值才可测试。
5. **「低置信未核实就是误报」**——未核实只能写「尚未核实」。把它当误报移出队列，队列里就只剩已经出过事的类型，新出现的攻击面永远进不来。

## 边界条件

- **富化部分失败**：`enrichment.status=partial` 时置信度乘 0.80 并保留缺失字段标记，不得把缺失写成 0；影响线台账超时同理，取中间值 3 并记 `impact_source=unknown`。
- **台账查不到实体**：新上线主机、短生命周期容器（pod 名带随机后缀）都会查空，按 `impact=3` 处理并同时开一张台账补录工单。
- **样本不足**：`rule_id` 30 天核实数 <30 时 Wilson 无意义，退回 `rule_prior`；先验值放配置里，不散在代码里。
- **规则改版**：改标题不改 `rule_id`，改检测逻辑必须换新 `rule_id`，否则历史核实率与新逻辑混算，置信度标定失真。
- **P1 日上限**：第 6 条起落 P2 并标 `cap_hit=true`，同时输出「分级上限被触发」的统计事件；连续 3 天触发说明矩阵需要重标定，不是继续加人。
- **换日与窗口边界**：日上限按值班日切（例如本地 09:00 换日）而不是 UTC 零点；滚动窗口在边界会翻转，同一事件跨窗可能计两次，`first_seen`/`last_seen` 要按实体去重合并。

## 小结

影响查台账、按资产字段算，置信度看证据、用核实历史的下界压住；两者独立打分后查矩阵，不乘、不互相改写。高影响低置信进 P2 加验证动作，既不丢弃也不升 P1；每日 P1 上限溢出要留痕。可解释性靠 `impact_basis` 与 `confidence_basis` 两个字符串字段保住。
