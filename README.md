# 赛博净弘公众号工作台 Skill（`paperroom-wechat-studio`）

一套开箱即用、**零 `npm install` 依赖**的微信公众号全链路创作 Skill，支持在 **反重力（Antigravity）、Claude Code、Codex、WorkBuddy、豆包工作台、Trae、Cursor、Gemini CLI / Windsurf / Cline / OpenClaw** 等主流 Agent 中无缝运行。

👉 **新手从零上手完整图文说明（准备清单 / 获取 AppID 与 Secret / 全流程拆解）**：请直接阅读 **[USER_GUIDE.md](./USER_GUIDE.md)**。

---

## 核心工作流（前置选模板 + 四步成稿推草稿）

0. **开工前置定调 · 弹出 20 套真实排版模板页锁定固定风格**
   - 项目开始前自动生成并在浏览器弹出可视化选模板页面（`theme-gallery.html`），直观对比 20 套公众号真实标题、引用、列表与表格效果；
   - 回到对话框直接输入**编号（`01`~`20`）**或**模板名称（如 `清晰指南`、`鸢尾方法簿`）**即可锁定为该账号的长期固定排版风格。

1. **创建公众号四合一档案（多账号共享复用）**
   - **专属文风档案**：从你的历史样文或行文偏好中萃取「去 AI 味写作风格规范」，拒绝机械连接词与空话套话；
   - **12 种画风个人 IP 角色**：支持真人照片或虚拟形象建档（松弛线稿、水彩贴纸、清爽扁平、柔软黏土、拼豆像素等 12 种画风），锁定头像与纯白底全身干净角色母版；内置原创预设角色「**邮差小岚**」供零照片 1 秒开箱体验；
   - **正文配图画板与首尾名片**：3 类正文配图视觉方案（米白教学信息图 / 白底手绘 / 跟随头像画风）+ 开篇品牌名片 + 文末星标收尾卡（含 AI 大角色星标海报）；
   - **（可选）绑定社群专属静态 IP 直推通道**：填入社群专属授权码（`JHIP-XXXX-XXXX-XXXX`）与公众号 `AppID / AppSecret`，密钥在固定出口服务端加密托管（本地零明文落盘），动态返回固定白名单静态 IP，彻底告别家用宽带动态 IP `40164` 报错。

2. **话题写稿 / 文章洗稿改写**
   - 支持输入**一句话话题/提纲**、**本地文稿**或**微信公众号/网页链接**（内置自动抓取转 Markdown）；
   - 提供「**同题二创深度洗稿 / 自稿润色升级 / 原文一字不改直排**」三档模式；默认先确认差异化切入角度与提纲、询问真实个人案例，再按账号专属文风成稿。

3. **调取个人 IP 规划分镜与自动配图**
   - 生图前先输出结构化「**配图分镜确认表**」（自动区分对比图、流程图、结构图、类比图、时间线图，并自动识别需贴真实软件界面的截图位，绝不画假 UI）；
   - **三层生图自适应**：优先调用宿主原生生图能力（如**反重力内置 `image-generator` Nano Banana 子智能体**、**豆包工作台内置生图**）→ 无内置生图时调用本地自配生图 API Key（支持阿里云百炼 `qwen-image-3.0-pro`、火山方舟豆包 `Seedream`、通用 OpenAI 兼容网关）→ 未配 Key 时输出标准工作台提示词供手动贴图；
   - 自动校验完图完整性并将 WebP / 超大图收敛为微信合规尺寸（`< 1MB` PNG/JPG）落位正文。

4. **20 套主题排版预览与一键推送公众号草稿箱**
   - 完整内嵌工作台 **20 套公众号主题 + 22 套配色 + 6 种纸张底纹 + 原生流程步骤卡片**，离线生成 `wechat-preview.html`（支持手机/宽屏预览与**「一键复制公众号富文本」**按钮，未绑静态 IP 授权码也能直接复制粘贴进公众号后台）；
   - 推送前必审「**标题（≤32字）/ 作者（≤8字）/ 摘要（≤120字）/ 双安全区无文字封面**」四要素确认卡，确认后经社群静态 IP 一键推入微信公众号草稿箱（内置幂等防重发锁）。

---

## 快速安装（需要 Node.js 18+）

### 方式一：克隆并一键安装到本机所有 Agent（反重力 / Claude Code / Codex / WorkBuddy / Trae / Cursor 等）

```bash
git clone https://github.com/Newdvn2025/paperroom-wechat-studio.git
cd paperroom-wechat-studio
node scripts/paperroom.mjs install
```

`install` 命令会自动检测本机已安装的宿主并将 Skill 同步到对应发现目录：
- 通用 Agent Skills 目录（反重力 / Codex / Gemini CLI / Windsurf / Cline / OpenClaw）：`~/.agents/skills/paperroom-wechat-studio`
- 反重力（Antigravity）：`~/.gemini/config/skills/paperroom-wechat-studio`
- Claude Code：`~/.claude/skills/paperroom-wechat-studio`
- Codex：`~/.codex/skills/paperroom-wechat-studio`
- Trae：`~/.trae/skills/paperroom-wechat-studio`
- WorkBuddy：`~/.workbuddy/skills/paperroom-wechat-studio`
- Cursor：`~/.cursor/skills/paperroom-wechat-studio`

### 方式二：使用 `skills` CLI 安装

```bash
npx skills add Newdvn2025/paperroom-wechat-studio
```

### 方式三：豆包工作台 / 扣子桌面端导入

下载本仓库源码 ZIP 包（或 Releases 中的 `paperroom-wechat-studio.zip`），直接在豆包工作台 / WorkBuddy 技能管理中导入即可。

---

## 在 Agent 中怎么用？

安装后直接在任意 Agent 对话框说：

- **首次建号或体验**：
  > “打开赛博净弘公众号工作台，帮我创建一个新的公众号账号并设计我的个人 IP 形象和配图方案”（或：“先启用邮差小岚预设带我跑一遍”）
- **绑定社群静态 IP 直推草稿箱（可选）**：
  > “帮我绑定公众号草稿箱，我的社群静态 IP 授权码是 `JHIP-XXXX-XXXX-XXXX`”
- **话题写稿或链接洗稿推草稿**：
  > “用我的公众号 IP，围绕【话题】写一篇公众号文章，配好图排版后推到草稿箱”
  > “帮我把这篇参考文章 `<链接或原文>` 按我的公众号文风洗稿重构，配上我的 IP 插图并推草稿”

---

## 目录结构

```text
paperroom-wechat-studio/
├── SKILL.md                          # 多 Agent 主控路由、四道确认门禁与三层生图自适应规范
├── agents/openai.yaml                # Codex 桌面端 / CLI 技能面板元数据
├── scripts/paperroom.mjs             # 零依赖单文件 CLI（内嵌 20 套主题排版渲染、生图适配、静态 IP 推送与安装器）
├── assets/
│   ├── presets/xiaolan/              # 内置原创角色「邮差小岚」预设档案与头像
│   ├── ip-portrait-styles/           # 12 种 IP 头像画风样图
│   ├── ip-style-examples/            # 3 类正文配图画风参考样图
│   └── ip-footer-templates/          # 文末星标引导海报参考模板
└── references/
    ├── 01-account-and-ip.md          # 阶段一：四合一建号向导与多账号管理
    ├── 02-write-and-rewrite.md       # 阶段二：话题起稿、链接抓取与三档洗稿改写
    ├── 03-illustrate.md              # 阶段三：配图分镜表、多宿主生图与完图质检
    └── 04-layout-and-publish.md      # 阶段四：20 套主题排版预览、四要素确认与草稿箱推送
```

## License

MIT
