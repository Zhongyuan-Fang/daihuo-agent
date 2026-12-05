# daihuo-agent · 带货 Agent 六能力工具包

[简体中文](README.md) · [English](README.en.md)

电商带货的完整工作流，封装成六个可以在本地跑的能力。输入文本，输出结构化 JSON，**不依赖网络、API Key 或大模型调用**。

```
搜索词 ──①intent──┐
                   ├──③select──→ 选品清单 ──④content──→ 测评长文
商品清单 ─②hot────┘                                        │
                                                           ↓
     ⑥diagnose ←── 真实数据 ── 发布 ──←── ⑤comment ←── 评论区
```

## 为什么用它

选品、写稿、回评论、看数据，这四件事的判断标准其实都可以写成规则。写成规则的好处是**结果可复现**：同一个商品、同一组参数，今天和明天的打分完全一样，不飘、不用抽卡、不会因为换个模型就换一套说法。

代价也很明确：它是规则引擎，不是「懂行的人」。营销直觉、品类黑话、平台暗规则，它不懂。把它当成一个**稳定、透明、可审计的初筛器和底稿生成器**，效果最好。

## 六个能力

| 阶段 | 能力 | 命令 | 解决什么问题 |
|---|---|---|---|
| 输入 | ① 搜索电商意向识别 | `intent` | 一堆搜索词里，哪些是真想买的？该怎么写内容？ |
| 输入 | ② 电商热品抓取 | `hot` | 这批商品哪个值得带？热度、卖点、人群是什么？ |
| 决策 | ③ 第三方选品对接 | `select` | 结合需求和供给，最终带哪几个？排第几？为什么？ |
| 生产 | ④ 理性带货内容生成 | `content` | 写成一篇结构完整、合规的测评长文 |
| 运营 | ⑤ 评论区导购助手 | `comment` | 评论怎么分类？哪些该回、怎么回、哪些要转人工？ |
| 复盘 | ⑥ 带货归因诊断 | `diagnose` | 数据不达标，问题出在哪个环节？怎么改？ |

## 快速开始

需要 **Python 3.10+**，零第三方依赖，不需要 `pip install`，不需要配置任何密钥。

```bash
git clone https://github.com/Zhongyuan-Fang/daihuo-agent.git
cd daihuo-agent

# 一次看全六个能力的输出
python3 scripts/engine.py demo
```

### ① 搜索词意向识别

```bash
python3 scripts/engine.py intent --input assets/sample-queries.txt
```

每行一个搜索词。输出 `score`（0~1 意向分）、`category`、`buy_signals`、`angle` 和逐类命中的 `hits`。

意向分分档：**≥0.55 高价值** / 0.35~0.55 待观察 / <0.35 建议过滤。把 ≥0.55 的词喂给后面的能力。

### ② 热品抓取与打分

```bash
python3 scripts/engine.py hot --input assets/sample-products.txt
```

每行一个商品，需要含**价格、销量、佣金率**。解析器对多种写法都兼容：

```text
戴森V15 Detect 无线吸尘器 ¥4299 月销3200 转化4.8% 佣金12%
石头H7 无线吸尘器,2699,8900,18
小米米家 无线吸尘器2 | 899 | 21000件 | 8%
```

输出 `heat`（批内归一化热度，最高者 100）、`selling` 卖点、`audience` 人群、`angle` 内容角度、`risk` 合规风险。

### ③ 选品对接

```bash
python3 scripts/engine.py select \
  --queries assets/sample-queries.txt --hot assets/sample-products.txt \
  --audience "有娃家庭" --budget "1000-3000" --min-rate 15
```

四维加权：**需求匹配 40% + 佣金效率 25% + 热度 20% + 价格匹配 15%**。

`passed = 佣金率 ≥ 门槛 且 价格在区间内 且 无合规风险`。顺带给出 `commission_est` 月佣金估算（月销 × 1% 带货转化 × 售价 × 佣金率）。结果按 `total` 降序。

### ④ 内容生成

```bash
python3 scripts/engine.py content \
  --product "石头H7 无线吸尘器" --price 2699 \
  --params params.txt --competitors comps.txt \
  --persona "理性测评" --audience "有娃家庭" --angle "多品牌横评 + 参数表"
```

`--params` 每行 `参数名:数值`；`--competitors` 每行 `竞品名 参考信息`；`--persona` 可选 理性测评 / 亲和种草 / 专业拆解 / 犀利避坑。

产出 8 段结构、约 850~900 字的 Markdown 正文，外加 4 个标题候选和标签。**内置合规自检**会扫 `最好/第一/顶级/绝对/100%/根治/治疗/疗效/零风险` 等极限词与医疗宣称，命中就给出上下文和替代表述。`compliance.passed` 为 `false` 时不要直接发布。

### ⑤ 评论导购

```bash
python3 scripts/engine.py comment --input comments.txt \
  --product "石头H7 无线吸尘器" --price "¥2699"
```

九类意图，按优先级匹配（先匹配先返回）：`负面情绪`（转人工）→ `求对比` → `场景适配` → `询价` → `求链接` → `问规格` → `售后咨询` → `已购买` → `无购买意向`（不回复）。

`escalate: true` 的必须转人工，`reply` 为空的就是不该回——这两条是设计意图，不要绕过。

### ⑥ 归因诊断

```bash
python3 scripts/engine.py diagnose --input assets/sample-stats.txt
```

每行 `标题,阅读,点击,订单,佣金`。基线 **CTR 7.1% / CVR 4.2%**。

输出健康分（基准 78）、瓶颈环节、逐条问题（含实测值与基线差）、P0/P1 优化建议，以及按健康分升序的 `row_stats`——哪篇在拖后腿一眼能看到。

### 通用约定

- `--input <文件>` 传文件，`--input -` 从 stdin 读
- 输出统一 JSON 到 stdout，可以直接 `| jq` 或管道给下一步
- 多行输入按行分隔；行内字段用逗号、制表符或 `|` 分隔，混写也行
- 拿不准格式？先跑 `demo` 看内置样例

## 作为 Skill 安装

这个仓库同时是一个符合规范的 Agent Skill。整个目录放进 Skill 路径即可：

```bash
git clone https://github.com/Zhongyuan-Fang/daihuo-agent.git \
  ~/.workbuddy-ai/skills/daihuo-agent
```

放到 `~/.workbuddy-ai/skills/` 是个人全局可用；放到 `<项目>/.workbuddy-ai/skills/` 是随仓库分发给团队。

目录结构不能多套一层，必须是 `skills/daihuo-agent/SKILL.md`。验证：

```bash
python3 ~/.workbuddy-ai/skills/daihuo-agent/scripts/engine.py demo
```

打印出 `1_intent` 到 `6_diagnose` 六段 JSON 就算装好了。

触发这个 Skill 的是 `SKILL.md` frontmatter 里的 `description` 字段——它决定「什么时候自动加载」。仓库里所有关于触发场景的措辞都刻意用了真实用户会说的话（选品、意向、评论回不过来、数据不好看），而不是内部术语。

## 只想要能力，不想装 Skill

`scripts/engine.py` 是完全自包含的单文件，只用 `re / sys / json / argparse`。拷出来直接跑：

```bash
python3 engine.py demo
```

## 需要知道的局限

这些东西读文档时容易被忽略，但用起来会直接撞上：

- **分值是相对值**。意向分和综合分只在同一批数据内部比较有意义，跨批次比绝对值没意义。
- **热度是批内归一化**，最高者恒为 100，不代表绝对销量。
- **诊断基线是通用电商参考值**。垂直品类差异大时需要改 `engine.py` 里的 `BASE`。
- **佣金估算是保守模型**，用于横向比较，不是财务预测。
- **规则引擎不懂语义**。反讽、方言、新型黑话、图片型评论都会掉分或误判。它做初筛，你做终审。
- **内容产出是结构化底稿**，交付前请按账号人设做一次口语化改写。机器写的长文一眼能看出来。
- **`risk` 字段要当真**。带极限词或医疗宣称的商品别直接带，这是合规问题不是风格问题。

算法原理、权重设计和参数调优见 [`references/methodology.md`](references/methodology.md)，完整字段定义见 [`references/output_schema.md`](references/output_schema.md)。

## License

[MIT](LICENSE)
