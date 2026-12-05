---
name: daihuo-agent
description: 电商带货 Agent 全链路六能力工具包。当用户需要做带货选品、搜索词意向分析、热品抓取打分、理性带货内容生成（测评/横评/选购指南）、评论区导购自动回复、带货数据归因诊断与优化建议时使用；也适用于「该带什么货」「这类品能不能带」「评论回不过来」「数据不好看」等口语化带货诉求。覆盖从「发现需求」到「复盘优化」的完整闭环，基于本地确定性算法计算，不需要外部 API 或 AI 密钥。
---

# 带货 Agent · 六能力工具包

## 这个 Skill 是什么

把「AI 带货 Agent」的完整工作流封装成六个可执行能力。每个能力都是**确定性算法**在本地跑，输入文本 → 输出结构化 JSON，不依赖网络、API Key 或大模型调用。

六能力对应带货的三个阶段：

| 阶段 | 能力 | 命令 | 解决什么问题 |
|---|---|---|---|
| 输入 | ① 搜索电商意向识别 | `intent` | 一堆搜索词里，哪些是真想买的？该怎么写内容？ |
| 输入 | ② 电商热品抓取 | `hot` | 这批商品哪个值得带？热度、卖点、人群是什么？ |
| 决策 | ③ 第三方选品对接 | `select` | 结合需求和供给，最终带哪几个？排第几？为什么？ |
| 生产 | ④ 理性带货内容生成 | `content` | 写成一篇结构完整、合规的测评长文 |
| 运营 | ⑤ 评论区导购助手 | `comment` | 评论怎么分类？哪些该回、怎么回、哪些要转人工？ |
| 复盘 | ⑥ 带货归因诊断 | `diagnose` | 数据不达标，问题出在哪个环节？怎么改？ |

## 何时使用

出现以下需求时加载本 Skill：

- 「帮我分析这批搜索词的购买意向」「哪些词值得做内容」
- 「这几个商品哪个更适合带货」「选品打分」「帮我排个带货清单」
- 「写一篇 XX 的测评/横评/选购指南」「生成带货文案」
- 「评论怎么回」「帮我回复这些评论」「评论意图分类」
- 「带货数据怎么诊断」「转化率低怎么办」「归因分析」「优化建议」
- 「跑一遍完整带货流程」「从选品到复盘」

## 前置要求

- Python 3.8+
- 零第三方依赖（只用标准库 re / json / argparse / sys）

## 使用方法

脚本位置：`scripts/engine.py`（相对于本 Skill 目录）。

### 通用约定

- 输入用 `--input <文件>` 传入，写 `-` 表示从 stdin 读
- 输出统一为 JSON 到 stdout，可直接 `| jq` 或管道给后续处理
- 多行输入按行分隔（能力 1/2/5/6）；行内字段用逗号、制表符或 `|` 分隔
- 不确定输入格式时，先跑 `python3 scripts/engine.py demo` 看内置样例的格式

### ① 搜索电商意向识别

```bash
python3 scripts/engine.py intent --input queries.txt
```

输入：每行一个搜索词。

```text
无线吸尘器哪个牌子好
戴森V15 和 追觅V16 对比
有娃家庭 除螨仪 推荐
什么是量子力学
```

输出字段：

- `score` 0~1 意向分（≥0.55 高价值 / 0.35~0.55 待观察 / <0.35 建议过滤）
- `category` 推断品类（数码 3C / 家用电器 / 美妆个护 / 宠物用品 …）
- `buy_signals` 命中的信号类型组合（商品词 / 品牌词 / 对比词 / 决策词 / 价格词 / 场景词）
- `angle` 建议的内容切入角度
- `hits` 逐类命中的具体词；`neg` 命中的非购物信号

使用时把 `score ≥ 0.55` 的词交给能力 ③ 或 ④。

### ② 电商热品抓取与打分

```bash
python3 scripts/engine.py hot --input products.txt
```

输入：每行一个商品，需含价格、销量、佣金率。解析器对以下写法都兼容：

```text
戴森V15 Detect 无线吸尘器 ¥4299 月销3200 转化4.8% 佣金12%
石头H7 无线吸尘器,2699,8900,18
小米米家 无线吸尘器2 | 899 | 21000件 | 8%
```

解析优先级：价格优先取 `¥`／「价格」／「元」后的数字；佣金率优先取「佣金」后的百分比，否则取最后一个 `%`；销量优先取「月销/销量/已售/付款」后的数字。

输出字段：`heat` 0~100 热度、`price`、`sales`、`rate` 佣金率、`selling` 卖点、`audience` 目标人群、`angle` 内容角度、`risk` 合规风险（极限词/医疗宣称）。

### ③ 第三方选品对接

```bash
python3 scripts/engine.py select \
  --queries queries.txt --hot products.txt \
  --audience "有娃家庭" --budget "1000-3000" --min-rate 15
```

四维加权打分：需求匹配 40% + 佣金效率 25% + 热度 20% + 价格匹配 15%。

输出字段：`total` 0~100 综合分、`passed` 是否过门槛、`reason` 过/不过的原因、`commission_est` 月佣金估算（月销 × 1% 带货转化 × 售价 × 佣金率），以及 `demand`/`comm`/`price_fit` 各维度得分。

`passed = 佣金率 ≥ 门槛 且 价格在区间内 且 无合规风险`。结果按 `total` 降序。

### ④ 理性带货内容生成

```bash
python3 scripts/engine.py content \
  --product "石头H7 无线吸尘器" --price 2699 \
  --params params.txt --competitors comps.txt \
  --persona "理性测评" --audience "有娃家庭" --angle "多品牌横评 + 参数表"
```

- `--params` 每行 `参数名:数值`
- `--competitors` 每行 `竞品名 参考信息`
- `--persona` 可选：理性测评 / 亲和种草 / 专业拆解 / 犀利避坑

输出：`title` 主标题、`candidates` 4 个标题候选、`body` 完整 Markdown 正文（8 段结构，约 850~900 字）、`word_count`、`tags`、`outline`、`compliance`。

**合规自检**：自动扫描 `最好/第一/顶级/绝对/100%/根治/治疗/疗效/零风险` 等极限词与医疗宣称，命中即在 `compliance.warnings` 里给出上下文和替代表述。`compliance.passed` 为 false 时必须改写后再交付。

### ⑤ 评论区导购助手

```bash
python3 scripts/engine.py comment --input comments.txt \
  --product "石头H7 无线吸尘器" --price "¥2699"
```

输入：每行一条评论。

输出：`total`、`reply_needed`（需要回复的条数）、`escalate`（需转人工的条数）、`by_intent` 分布，以及 `results` 逐条 `{comment, intent, reply, escalate, note}`。

九类意图（按匹配优先级排序，先匹配先返回）：

`负面情绪`（转人工）→ `求对比` → `场景适配` → `询价` → `求链接` → `问规格` → `售后咨询` → `已购买` → `无购买意向`（不回复）

处理原则：

- `escalate: true` 的必须转人工，不要硬推
- `reply` 为空的不回复，避免刷屏
- 回复里不承诺具体优惠金额，一律用「以商品页显示为准」

### ⑥ 带货归因诊断

```bash
python3 scripts/engine.py diagnose --input stats.txt
```

输入：每行 `标题,阅读,点击,订单,佣金`。

```text
吸尘器横评｜2699价位怎么选,12000,940,52,138000
宠物毛清洁实测,8500,710,61,164000
```

基线：CTR 7.1%、CVR 4.2%。

输出：

- `score` 0~98 健康分（基准 78，各指标达标才加分，全面不达标会掉到 35）
- `bottleneck` 瓶颈环节（阅读→点击 / 点击→下单 / 无明显瓶颈）
- `problems` 逐条问题（含 `metric` 实测值、`baseline` 基线、`impact` 差距、`level`）
- `suggestions` 优化建议（`priority` P0/P1、`action` 动作、`reason` 原因、`effect` 预期效果）
- `row_stats` 单篇健康分升序，快速找到拖后腿的内容
- `dims` 三力评分：`attraction` 引流力 / `matching` 匹配力 / `conversion` 转化力

### 一键跑通全链路

```bash
python3 scripts/engine.py demo
```

用内置样例依次跑完六个能力，输出 `1_intent` ~ `6_diagnose`。用于验证环境、给用户演示，或作为输出格式的参考。

## 标准工作流

用户要求「跑一遍完整带货流程」时，按这个顺序执行：

1. `intent` 从搜索词里筛出 `score ≥ 0.55` 的高价值需求
2. `hot` 解析候选商品，看热度和风险
3. `select` 结合前两步，产出带排序和理由的选品清单，只推 `passed: true` 的
4. `content` 对排名第一的商品生成正文，检查 `compliance.passed`
5. `comment` 预置好评论回复话术，标注需转人工的
6. `diagnose` 发布后回填真实数据做归因

每一步的输出都是下一步的输入，不要跳步。中间产物建议落到临时文件（如 `/tmp/queries.txt`），避免重复粘贴长文本。

## 使用注意

- 意向分和综合分都是**相对值**，同一批数据内部比较有意义，跨批次绝对值不可直接对比
- 热度是批内归一化结果（最高者为 100），不代表绝对销量
- 诊断基线（CTR 7.1% / CVR 4.2%）是通用电商参考值，垂直品类差异较大时按需调整 `engine.py` 里的 `BASE`
- 佣金估算是保守模型，用于横向比较而非财务预测
- 输出中的 `risk` 字段务必重视：带极限词或医疗宣称的商品不要直接带货
- 内容生成产出的是**结构化底稿**，交付前建议按账号人设做一次口语化改写

## 参考资料

- `references/methodology.md` — 六个能力的算法原理、权重设计、参数调优说明
- `references/output_schema.md` — 各能力输出的完整字段定义
- `assets/sample-queries.txt` — 搜索词输入示例（含正负样本）
- `assets/sample-products.txt` — 热品清单示例，演示 6 种数据格式混写
- `assets/sample-stats.txt` — 带货数据示例（标题,阅读,点击,订单,佣金）

首次接触用户数据前，可先用 `assets/` 里的样例跑一遍，确认输出格式符合预期。
