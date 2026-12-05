# 发布清单 · daihuo-agent → GitHub

仓库已经在本地准备好了，`main` 分支有一次提交，CI 配置齐全。剩下三步需要你的 GitHub 账号，我这边没有凭据，所以交接给你。

---

## 第 0 步 · 先改掉三处占位符

搜索 `<YOUR NAME>` 和 `<your-username>`，各出现两次：

| 文件 | 要改的 |
|---|---|
| `LICENSE` 第 3 行 | `Copyright (c) 2026 <YOUR NAME>` → 你的名字或 ID |
| `pyproject.toml` | `authors = [{ name = "<YOUR NAME>" }]` |
| `pyproject.toml` | `Homepage = "https://github.com/<your-username>/daihuo-agent"` |
| `README.md` | 两处 `github.com/<your-username>/daihuo-agent`（快速开始 + Skill 安装） |
| `README.en.md` | 同上两处 |

改完重新提交：

```bash
cd "/Users/fangzhongyuan/WorkBuddy AI/2026-12-05-21-02-37/daihuo-agent"
git add -A && git commit -m "chore: fill in author and repo URL"
```

---

## 第 1 步 · 在 GitHub 建空仓库

**不要**勾选 Add README / .gitignore / license —— 仓库里已经有了，勾了会产生冲突。

建议设置：

- 名称：`daihuo-agent`
- 可见性：**Public**（选 B 方案就是要公开分发）
- Description：`六能力带货 Agent 工具包 · 本地确定性算法 · 零依赖零密钥`
- Topics：`agent-skill` `ecommerce` `python` `no-dependencies` `content-generation`

---

## 第 2 步 · 推送

```bash
cd "/Users/fangzhongyuan/WorkBuddy AI/2026-12-05-21-02-37/daihuo-agent"
git remote add origin git@github.com:<你的用户名>/daihuo-agent.git
git push -u origin main
```

如果没配 SSH key，改用 HTTPS，推送时会让你输 token：

```bash
git remote add origin https://github.com/<你的用户名>/daihuo-agent.git
git push -u origin main
```

> 注意：`gh` CLI 在这台机器上没装。想用 `gh repo create` 的话先 `brew install gh`，或者直接用网页建仓库。

---

## 第 3 步 · 发 Release（关键，B 方案的核心）

安装说明里承诺的是「下载 zip，解压到 skills 目录」。GitHub 会自动给每个 tag 生成 Source code zip，但那个 zip 解压后**多一层根目录**，新手容易套错层级。

自己打一个扁平化的包更稳妥：

```bash
cd "/Users/fangzhongyuan/WorkBuddy AI/2026-12-05-21-02-37"
# 从仓库目录内部打包，保证解压后第一层就是 SKILL.md
zip -r daihuo-agent-v1.0.0.zip daihuo-agent \
  -x "daihuo-agent/.git/*" -x "*.DS_Store"
```

然后网页上：**Releases → Draft a new release**

- Tag：`v1.0.0`，标题 `v1.0.0 — 首个公开版本`
- 把 `daihuo-agent-v1.0.0.zip` 拖进 Attachments
- 正文可以直接写：`

```
六能力带货工具包首个公开版本。

安装：下载 daihuo-agent-v1.0.0.zip，解压后把 daihuo-agent 文件夹放进
~/.workbuddy-ai/skills/ ，然后运行
python3 ~/.workbuddy-ai/skills/daihuo-agent/scripts/engine.py demo
输出六段 JSON 即安装成功。

环境：Python 3.8+，零第三方依赖，无需 API Key。
```

---

## 第 4 步 · 确认 CI 跑绿

推送后打开 **Actions** 标签，`verify` 工作流会自动跑。它检查四件事：

1. `demo` 在 Python 3.8 / 3.10 / 3.12 上都能输出六段合法 JSON
2. 三个样例文件都能被解析
3. `engine.py` 没有引入任何第三方库
4. `SKILL.md` frontmatter 完整、目录没多套一层

CI 绿了再对外分享链接。红了就看日志——大概率是 Python 3.8 的兼容问题（比如用了 3.9+ 的语法），改完重推即可。

---

## 关于你的原目录

原来那份 `~/.workbuddy-ai/skills/daihuo-agent/` **没有动过**，仍然带着 `agent_created: true`、`INSTALL-GUIDE.md` 完整可用。

两者关系建议这样处理：

- **原目录**：你日常在 WorkBuddy 里用的那份，保持原样
- **仓库**：对外发布的那份，`agent_created` 已去掉、`INSTALL-GUIDE` 拆进了 README

以后改算法，改仓库那份，然后同步回 skill 目录：

```bash
cp "/Users/fangzhongyuan/WorkBuddy AI/2026-12-05-21-02-37/daihuo-agent/scripts/engine.py" \
   ~/.workbuddy-ai/skills/daihuo-agent/scripts/engine.py
```

或者反过来，直接用仓库目录替换整个 skill 目录。

---

## 发布前最后自查

- [ ] 占位符全改完（`grep -rn "YOUR NAME\|your-username" .` 应该无输出）
- [ ] `git log` 确认提交历史里没有真实业务数据
- [ ] Release zip 解压后第一层就是 `SKILL.md`，没有 `daihuo-agent/daihuo-agent/`
- [ ] CI 绿
- [ ] 想清楚：算法权重表（40/25/20/15）公开是否 OK
