# daihuo-agent · Six-Capability E-commerce Toolkit

[简体中文](README.md) · [English](README.en.md)

The full e-commerce promotion (带货) workflow, packaged as six capabilities that run locally. Text in, structured JSON out — **no network, no API key, no LLM calls**.

```
queries ──①intent──┐
                   ├──③select──→ ranked picks ──④content──→ review article
products ─②hot─────┘                                            │
                                                                ↓
   ⑥diagnose ←── real metrics ── publish ──←── ⑤comment ←── comments
```

## Why

Picking products, drafting copy, answering comments, reading analytics — the judgment behind all four can be written down as rules. The payoff is **reproducibility**: the same product with the same parameters scores identically today and tomorrow. No drift, no lottery, no answering differently just because the model changed.

The cost is equally clear: this is a rules engine, not a category expert. Marketing intuition, trade slang, platform-specific quirks — it doesn't know them. Use it as a **stable, transparent, auditable pre-filter and draft generator**. That's where it shines.

## The six capabilities

| Stage | Capability | Command | Question it answers |
|---|---|---|---|
| Input | ① Search intent scoring | `intent` | Which queries actually signal a purchase, and how should I angle content? |
| Input | ② Product heat scoring | `hot` | Which of these products is worth promoting? Heat, selling points, audience? |
| Decide | ③ Selection matching | `select` | Of demand and supply combined, which few to pick, ranked and why? |
| Produce | ④ Rational content generation | `content` | A complete, compliance-checked review article |
| Operate | ⑤ Comment concierge | `comment` | Classify comments: which to reply, how, which to escalate? |
| Review | ⑥ Attribution diagnosis | `diagnose` | Metrics are weak — which stage is the bottleneck, and what to fix? |

## Quick start

Requires **Python 3.8+**. Zero third-party dependencies, no `pip install`, no keys to configure.

```bash
git clone https://github.com/<your-username>/daihuo-agent.git
cd daihuo-agent

# See all six capabilities at once
python3 scripts/engine.py demo
```

### ① Search intent

```bash
python3 scripts/engine.py intent --input assets/sample-queries.txt
```

One query per line. Returns `score` (0–1), `category`, `buy_signals`, `angle`, and per-category `hits`.

Bands: **≥0.55 high value** / 0.35–0.55 watch / <0.35 filter out. Feed the ≥0.55 set into later stages.

### ② Product heat

```bash
python3 scripts/engine.py hot --input assets/sample-products.txt
```

One product per line, needs **price, sales, commission rate**. The parser accepts mixed formats:

```text
Dyson V15 Detect cordless vacuum ¥4299 sold3200 conv4.8% commission12%
Roborock H7 cordless vacuum,2699,8900,18
Xiaomi Mijia 2 | 899 | 21000 | 8%
```

Returns `heat` (normalized within the batch, top scorer = 100), plus `selling`, `audience`, `angle`, and `risk`.

### ③ Selection

```bash
python3 scripts/engine.py select \
  --queries assets/sample-queries.txt --hot assets/sample-products.txt \
  --audience "families with kids" --budget "1000-3000" --min-rate 15
```

Four weighted dimensions: **demand match 40% + commission efficiency 25% + heat 20% + price fit 15%**.

`passed = rate ≥ threshold AND price within range AND no compliance risk`. Also returns `commission_est` (sales × 1% conversion × price × rate). Sorted by `total` descending.

### ④ Content generation

```bash
python3 scripts/engine.py content \
  --product "Roborock H7 Cordless Vacuum" --price 2699 \
  --params params.txt --competitors comps.txt \
  --persona "rational review" --audience "families with kids" --angle "multi-brand comparison + spec table"
```

`--params`: one `name:value` per line. `--competitors`: one `name reference info` per line. `--persona` accepts 理性测评 / 亲和种草 / 专业拆解 / 犀利避坑.

Produces an 8-section Markdown body (~850–900 characters of Chinese), 4 title candidates, and tags. **Built-in compliance scan** flags superlatives (`最好/第一/顶级/绝对/100%/根治/治疗/疗效/零风险`) and medical claims, returning the surrounding context plus suggested rephrasing. If `compliance.passed` is `false`, do not publish as-is.

### ⑤ Comment concierge

```bash
python3 scripts/engine.py comment --input comments.txt \
  --product "Roborock H7 Cordless Vacuum" --price "¥2699"
```

Nine intents, matched by priority (first match wins): `negative` (escalate) → `comparison` → `scenario fit` → `price ask` → `link request` → `spec question` → `after-sales` → `already purchased` → `no purchase intent` (no reply).

`escalate: true` means a human must take over. An empty `reply` means don't reply. Both are deliberate — don't route around them.

### ⑥ Attribution diagnosis

```bash
python3 scripts/engine.py diagnose --input assets/sample-stats.txt
```

One row per article: `title,reads,clicks,orders,commission`. Baselines: **CTR 7.1% / CVR 4.2%**.

Returns a health score (base 78), the bottleneck stage, each problem with measured-vs-baseline delta, P0/P1 suggestions, and `row_stats` sorted ascending so the worst performer stands out.

### Conventions

- `--input <file>` reads a file; `--input -` reads stdin
- Uniform JSON on stdout — pipe into `jq` or the next stage
- Multi-line inputs are line-delimited; within a line, comma, tab, and `|` all work, and you can mix them
- Unsure about format? Run `demo` and look at the built-in samples

## Install as a Skill

This repo is also a spec-compliant Agent Skill. Drop the whole directory into a Skill path:

```bash
git clone https://github.com/<your-username>/daihuo-agent.git \
  ~/.workbuddy-ai/skills/daihuo-agent
```

`~/.workbuddy-ai/skills/` makes it available globally; `<project>/.workbuddy-ai/skills/` ships it to a team along with the repo.

The structure must not nest an extra level — it has to be `skills/daihuo-agent/SKILL.md`. Verify with:

```bash
python3 ~/.workbuddy-ai/skills/daihuo-agent/scripts/engine.py demo
```

Six JSON blocks, `1_intent` through `6_diagnose`, means it's installed.

What triggers the Skill is the `description` field in `SKILL.md`'s frontmatter — it decides *when* to auto-load. Every trigger phrase in this repo deliberately uses wording real users would say (pick a product, comment overload, numbers look bad) rather than internal jargon.

## Just the engine, no Skill

`scripts/engine.py` is a fully self-contained single file importing only `re / sys / json / argparse`. Copy it out and run it:

```bash
python3 engine.py demo
```

## Known limitations

Easy to miss in the docs, hard to miss in practice:

- **Scores are relative.** Intent and total scores are only meaningful within one batch. Comparing absolute values across batches tells you nothing.
- **Heat is batch-normalized** — the top scorer is always 100. It is not absolute sales volume.
- **Diagnosis baselines are generic e-commerce reference values.** Adjust `BASE` in `engine.py` for verticals that differ significantly.
- **Commission estimates are a conservative model**, built for comparison, not financial forecasting.
- **A rules engine doesn't parse meaning.** Sarcasm, dialect, new slang, and image-only comments will misfire. It pre-screens; you sign off.
- **Generated content is a structured draft.** Do a pass in your own voice before shipping. Machine-written long-form is obvious.
- **Take the `risk` field seriously.** Products with superlatives or medical claims shouldn't be promoted directly — that's compliance, not style.

Algorithm details, weight design, and tuning: [`references/methodology.md`](references/methodology.md). Full field definitions: [`references/output_schema.md`](references/output_schema.md).

## License

[MIT](LICENSE)
