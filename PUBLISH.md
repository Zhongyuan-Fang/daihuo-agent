# 发布步骤 · 照着做就行

作者已填好：**Jennifer_Fang**，仓库地址用的是 **Zhongyuan-Fang**。

> 为什么两个名字不一样？GitHub 用户名不允许下划线（`_`），所以 `Jennifer_Fang` 只能用来当显示名和版权署名，网址里必须是 `Zhongyuan-Fang`。如果你的 GitHub 用户名其实是别的，告诉我，改起来只要一分钟。

下面三步都要用你自己的 GitHub 账号操作。

---

## 第 1 步 · 新建空仓库

1. 浏览器打开 <https://github.com/new>
2. **Repository name** 填：`daihuo-agent`
3. **Description** 填：`六能力带货 Agent 工具包 · 本地确定性算法 · 零依赖零密钥`
4. 选 **Public**
5. ⚠️ 下面三个勾**全部不要勾**（Add a README / Add .gitignore / Choose a license）——东西都已经有了，勾了会冲突
6. 点绿色按钮 **Create repository**

出来的页面会显示一堆命令，**不用管**，直接用下面的第 2 步。

---

## 第 2 步 · 上传代码

打开终端（Mac 上按 `Command + 空格`，输入 `终端` 或 `Terminal`），把下面整段复制进去，回车：

```bash
cd "/Users/fangzhongyuan/WorkBuddy AI/2026-12-05-21-02-37/daihuo-agent"
git remote add origin https://github.com/Zhongyuan-Fang/daihuo-agent.git
git push -u origin main
```

推送时会要求登录：

- **Username**：填 `Zhongyuan-Fang`
- **Password**：⚠️ 不是你的登录密码，要填 **Personal Access Token**

没配过 token 的话，去这里生成一个：<https://github.com/settings/tokens> → **Generate new token (classic)** → 勾选 `repo` → 生成后**立刻复制**（只显示一次），粘贴到 Password 那里。

![](assets/image-20261205-211331-4a7b9452.png)

推送成功后刷新网页，就能看到文件了。

---

## 第 3 步 · 发版（把安装包挂上去）

压缩包我已经做好了，在这里：

```
/Users/fangzhongyuan/WorkBuddy AI/2026-12-05-21-02-37/daihuo-agent-v1.0.0.zip
```

1. 网页上打开你的仓库 → 右侧 **Releases** → **Create a new release**
2. **Choose a tag** 填 `v1.0.0` → 点 `Create new tag`
3. **Release title** 填 `v1.0.0 — 首个公开版本`
4. 描述框里粘贴：

```
六能力带货工具包首个公开版本。

安装：下载 daihuo-agent-v1.0.0.zip，解压后把 daihuo-agent 文件夹放进
~/.workbuddy-ai/skills/ ，然后运行：
python3 ~/.workbuddy-ai/skills/daihuo-agent/scripts/engine.py demo
输出六段 JSON 即安装成功。

环境：Python 3.10+，零第三方依赖，无需 API Key。
```

1. 把那个 zip 文件**拖进**页面下方的附件框
2. 点 **Publish release**

---

## 做完之后检查一下

网页上点 **Actions** 标签，应该能看到一个 `verify` 正在跑（黄色小圆点转圈）。

- 变成 **绿色 ✓** = 一切正常，可以对外分享了
- 变成 **红色 ✗** = 点进去看哪一步出错，把报错发我

---

## 常见问题

**推送报 `Authentication failed`**  
→ 密码那里要填 token，不是登录密码，见第 2 步。

**推送报 `remote origin already exists`**  
→ 说明加过一次了，跳过 `git remote add` 那行，只跑 `git push -u origin main`。

**推送报 `src refspec main does not match any`**  
→ 目录不对，确认 `cd` 到了 `daihuo-agent` 这个文件夹里（`ls` 应该能看到 `SKILL.md`）。

**想改回自己的名字**  
→ 告诉我正确的用户名，我重新生成一遍。
