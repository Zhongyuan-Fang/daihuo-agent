# 输出字段定义

所有能力的输出都是 JSON 到 stdout。本文件定义每个字段的含义、取值范围和使用建议。

---

## ① intent — 列表，按 `score` 降序

| 字段 | 类型 | 说明 |
|---|---|---|
| `query` | string | 原始搜索词 |
| `score` | float 0~0.99 | 购买意向分。≥0.55 高价值；0.35~0.55 待观察；<0.35 建议过滤 |
| `category` | string | 推断品类：数码 3C / 家用电器 / 厨房电器 / 家居日用 / 运动户外 / 服饰鞋包 / 美妆个护 / 宠物用品 / 母婴用品 / 汽车用品 / 食品饮料 / 图书文创 / 其他 / 未分类 |
| `buy_signals` | string | 命中信号组合，如 `"商品词 + 对比词 + 决策词"`；全未命中为 `"弱信号"` |
| `angle` | string | 建议内容角度，六选一（见下） |
| `hits` | array | `[{cat, words: []}]`，逐类命中的具体词 |
| `neg` | array[string] | 命中的非购物信号词 |

`angle` 六个取值：

- `多品牌横评 + 参数表` — 对比型搜索
- `深度实测 + 优缺点` — 想看真实体验
- `避坑指南 + 不适合人群` — 有疑虑/怕踩坑
- `分档推荐 + 购买决策树` — 在找推荐
- `价格带横评 + 省钱攻略` — 关注价格
- `清单推荐` — 兜底

---

## ② hot — 列表，按 `heat` 降序

| 字段 | 类型 | 说明 |
|---|---|---|
| `name` | string | 商品名（已截断掉价格/销量等后缀） |
| `price` | float | 价格（元） |
| `sales` | float | 销量；带「万」会自动换算 |
| `rate` | float 0~1 | 佣金率，0.18 = 18% |
| `heat` | int 0~100 | 批内归一化热度，最高者为 100 |
| `selling` | string | 核心卖点短语 |
| `audience` | string | 目标人群 |
| `angle` | string | 建议内容角度 |
| `risk` | string | 合规风险；空串表示无风险 |

`risk` 两个取值：

- `医疗功效宣称风险` — 名称含治疗/疗效/降血压/减肥/美白针/处方
- `极限词风险` — 名称含 最/第一/顶级/国家级

---

## ③ select — 列表，按 `total` 降序

继承 ② 的全部字段，另加：

| 字段 | 类型 | 说明 |
|---|---|---|
| `total` | float 0~100 | 综合分 = 需求匹配×40% + 佣金效率×25% + 热度×20% + 价格匹配×15% |
| `demand` | float 0~1 | 需求匹配度（带 0.25 下限） |
| `comm` | float 0~1 | 佣金效率（佣金率/0.35，上限 1） |
| `price_fit` | float | 价格匹配：1.0 区间内 / 0.25 区间外 |
| `commission_est` | int | 月佣金估算（元）= 月销 × 1% × 售价 × 佣金率 |
| `passed` | bool | 是否过门槛 |
| `reason` | string | 通过原因或未通过原因 |

`reason` 四种形式：

- `需求匹配100% · 佣金18%` — 通过
- `佣金率 8% 低于门槛` — 佣金不够
- `价格不在目标区间` — 价格错配
- `极限词风险` / `医疗功效宣称风险` — 合规问题

---

## ④ content — 对象

| 字段 | 类型 | 说明 |
|---|---|---|
| `title` | string | 主推标题（= candidates[0]） |
| `candidates` | array[string] | 4 个标题候选，可 A/B 测试 |
| `body` | string | 完整 Markdown 正文，8 段结构 |
| `word_count` | int | 正文字数（不计空白与 Markdown 符号） |
| `tags` | array[string] | 建议标签 |
| `persona` | string | 使用的人设 |
| `tone` | string | 该人设的语气说明 |
| `outline` | array[string] | 段落大纲，8 项 |
| `compliance` | object | 合规检查结果 |

`compliance` 结构：

```json
{
  "passed": false,
  "warnings": [
    {
      "word": "最好",
      "context": "这是同价位最好的选择",
      "suggest": "改为可验证的表述，如「同价位中偏低」「实测约为」"
    }
  ]
}
```

`passed === false` 时**不可直接交付**，按 `suggest` 改写后重新检查。

---

## ⑤ comment — 对象

| 字段 | 类型 | 说明 |
|---|---|---|
| `total` | int | 评论总数 |
| `reply_needed` | int | 需要回复的条数（`reply` 非空） |
| `escalate` | int | 需转人工的条数 |
| `by_intent` | object | 各类意图的条数分布 |
| `results` | array | 逐条结果 |

`results[]` 结构：

| 字段 | 类型 | 说明 |
|---|---|---|
| `comment` | string | 原始评论 |
| `intent` | string | 九类意图之一 |
| `reply` | string | 建议回复；空串表示不回复 |
| `escalate` | bool | 是否需转人工（仅负面情绪为 true） |
| `note` | string | 处理说明 |

`intent` 九个取值及处理策略：

| 意图 | 策略 | 说明 |
|---|---|---|
| `负面情绪` | 转人工 | 不硬推，安抚为主 |
| `求对比` | 回复 | 给「预算够就上 X」决策框架 |
| `场景适配` | 回复 | 确认场景匹配，引导看关键参数 |
| `询价` | 回复 | 给价格区间 + 活动说明，不承诺具体金额 |
| `求链接` | 回复 | 引导主页入口 + 搜索官方旗舰店 |
| `问规格` | 回复 | 指向正文参数表 + 反问使用场景 |
| `售后咨询` | 回复 | 官方保修政策 + 保留订单号 |
| `已购买` | 回复 | 开箱检查清单 |
| `无购买意向` | 不回复 | `reply` 为空，避免刷屏 |

另有 `泛咨询`（含问号但无明确意图）的兜底分类。

---

## ⑥ diagnose — 对象

| 字段 | 类型 | 说明 |
|---|---|---|
| `agg` | object | 聚合：`{views, clicks, orders, commission}` |
| `ctr` | float | 点击率 = clicks/views |
| `cvr` | float | 转化率 = orders/clicks |
| `aov` | float | 单均佣金（元）= commission/orders |
| `score` | int 35~98 | 健康分。78 为基准，达标加分、不达标扣分 |
| `bottleneck` | string | `阅读→点击` / `点击→下单` / `无明显瓶颈` / `数据不足` |
| `problems` | array | 问题列表 |
| `suggestions` | array | 建议列表 |
| `row_stats` | array | 单篇数据，按 `score` 升序 |
| `dims` | object | 三力评分 |
| `empty` | bool | 仅无有效数据时出现，值为 true |

### problems[] 结构

| 字段 | 说明 |
|---|---|
| `problem` | 问题描述 |
| `metric` | 实测值，如 `"CTR 6.6%"` |
| `baseline` | 基线值，如 `"基线 7.1%"` |
| `impact` | 差距，如 `"-0.5pt"` |
| `level` | `high` / `mid` |

### suggestions[] 结构

| 字段 | 说明 |
|---|---|
| `priority` | `P0` 立即修 / `P1` 结构性优化 |
| `action` | 具体动作 |
| `reason` | 为什么这么做 |
| `effect` | 预期效果，如 `"预计 CTR +0.3~0.6pt"` |

### row_stats[] 结构

继承输入行字段，另加：

| 字段 | 说明 |
|---|---|
| `ctr` | 单篇点击率 |
| `cvr` | 单篇转化率 |
| `score` | 单篇健康分 0~100；<60 判为低效 |

### dims 结构

| 字段 | 范围 | 含义 |
|---|---|---|
| `attraction` | 20~98 | 引流力，CTR 相对基线的表现 |
| `matching` | 30~96 | 匹配力，选品与人群是否对得上（受 aov 与 CVR 影响） |
| `conversion` | 20~98 | 转化力，CVR 相对基线的表现 |

---

## demo — 对象

`python3 engine.py demo` 输出六个 key：

```json
{
  "1_intent": [...],
  "2_hot": [...],
  "3_select": [...],
  "4_content": {...},
  "5_comment": {...},
  "6_diagnose": {...}
}
```

每个 key 的结构与该能力单独调用时完全一致。

---

## 错误与空数据

- 输入为空或无有效行时，`intent` / `hot` / `select` 返回 `[]`，`diagnose` 返回 `empty: true` 的对象
- `comment` 输入为空时返回 `{total: 0, reply_needed: 0, escalate: 0, by_intent: {}, results: []}`
- 脚本本身不会抛异常退出，除非文件路径不存在（此时 Python 报 `FileNotFoundError`）
