---
name: paperroom-wechat-studio
description: 赛博净弘公众号工作台全流程 Skill：开工前先在浏览器弹出20套真实排版风格模板画廊供输入编号或名称锁定固定模板，随后创建与管理公众号账号（提炼去AI味专属文风、设计个人IP形象与正文配图方案、可选绑定社群静态IP密钥）、基于话题写稿或参考文章/链接洗稿改写、调取个人IP自动配图落位，并在确认标题/作者/摘要/封面后一键直推微信公众号草稿箱（或导出富文本一键复制）。当用户提到公众号工作台、选公众号排版模板、建公众号账号/IP、公众号写稿、洗稿改写、文章配图排版、推公众号草稿箱或绑定公众号静态IP时使用。
---

# 赛博净弘公众号工作台（`paperroom-wechat-studio`）

把微信公众号从「建号立人设与 IP → 选题写稿 / 原文洗稿改写 → 按 IP 配图 → 20 套主题排版与推送草稿箱」串成一条严谨、可控的四步流水线。兼容 **反重力（Antigravity）、Claude Code、Codex、WorkBuddy、豆包工作台、Trae、Cursor** 等所有主流 Agent 宿主。

所有脚本操作统一通过本 Skill 目录下的零依赖单文件 CLI 执行（无需 `npm install`）：
- CLI 相对路径：`scripts/paperroom.mjs`（执行前先解析为当前已安装 Skill 目录下的绝对路径 `<SKILL_DIR>/scripts/paperroom.mjs`）。

---

## 每次启动必做（环境与状态自检）

开始任何任务前，先独立运行一次环境自检：

```bash
node "<SKILL_DIR>/scripts/paperroom.mjs" env check
```

根据返回的 JSON 判断当前状态（日常回复用自然中文沟通，不向用户裸贴原始 JSON）：
- **存储目录**：默认使用跨 Agent 全局共享库 `~/.paperroom/`（在反重力等不同宿主间切换无需重复建号；若当前处于严格只读沙箱且未授权主目录，CLI 会自动无感回退到当前工作区 `./.paperroom/`）。
- **固定排版风格模板（`activeAccount.themeConfirmed` / `defaultTheme`）**：**项目开始前必须先选好一套固定的排版风格模板！** 若当前尚未选定确认过固定模板（`themeConfirmed` 为 `false` 且无 `defaultTheme`），或用户准备新建账号 / 想更换模板，立即先执行「前置定调：弹出选模板页面」。
- **当前账号（`activeAccount`）**：确认是否已有定稿的公众号档案与 IP（`ipStatus: "confirmed"`），以及是否已绑定社群静态 IP 授权码（`staticIpAuth.configured`）。

---

## 前置定调 + 四步主工作流路由

### 第 0 步（开工前置必做）· 弹出可视化选模板页，锁定固定排版风格模板

当新项目启动尚未锁定固定风格模板（`themeConfirmed: false`）、新建公众号账号前、或用户要求挑选/更换排版风格模板时，**先不要急着索要文章或照片**，立即执行：

```bash
node "<SKILL_DIR>/scripts/paperroom.mjs" theme-gallery --out "./theme-gallery.html"
```

- 该命令会生成包含 **20 套工作台真实公众号排版效果（编号 `#01` ~ `#20`）** 的可视化画廊网页并自动尝试在系统默认浏览器中弹出（在反重力等沙箱型宿主中，若标准沙箱拦截了唤醒外部浏览器导致返回 `openedInBrowser: false`，可申请一次沙箱外执行将该页面弹出，同时在回复中附上可点击的 `theme-gallery.html` 文件链接与简要分类提示）。
- 用**弹窗**只向用户询问这一件事（提问卡见 00 号交互规范「第 0 步」）：**“已为你弹出 20 套公众号排版风格模板预览页，请选定一套作为固定风格”**，选项给 3~4 个推荐编号 + 「其他」（输入 `01`~`20` 编号或模板名称，如 `03` / `清晰指南`、`19` / `鸢尾方法簿`）。
- 用户回复编号或名称后，立即执行锁定：
  ```bash
  node "<SKILL_DIR>/scripts/paperroom.mjs" select-theme "<用户输入的编号或名称>"
  ```
  锁定后，该公众号后续所有文章默认统一沿用此固定风格模板，无需每篇重选。

---

根据用户意图进入对应阶段，并**按需只读取当前阶段的参考文件**（渐进式加载，节省上下文）：

1. **阶段一 · 创建/切换公众号档案（定位文风 + 个人 IP 形象 + 配图方案 + 可选绑静态 IP）**
   - 触发条件：选完固定风格模板后首次建号、用户要求新建/修改公众号或 IP、切换公众号、或绑定公众号 `AppID / AppSecret` 与静态 IP 授权码。
   - 必读：[references/01-account-and-ip.md](references/01-account-and-ip.md)
   - 快速体验捷径：若用户暂无照片想先零门槛跑通全流程，可询问并一键启用内置原创角色「邮差小岚」（`account enable-preset xiaolan`，同样可用 `select-theme` 绑定用户刚选好的固定模板）。

2. **阶段二 · 话题写稿 / 参考文章洗稿改写**
   - 触发条件：用户给出话题/提纲要求写公众号文章，或给出文章文本、本地文件、网页/公众号链接要求洗稿二创、润色改稿或原文直排。
   - 必读：[references/02-write-and-rewrite.md](references/02-write-and-rewrite.md)
   - 若用户要求写稿/配图但本地尚无任何账号档案：先提示可「3 分钟建立专属公众号与 IP」或「先启用内置邮差小岚快速开写」，不要在无账号状态下盲目生图。

3. **阶段三 · 调取个人 IP 规划分镜与自动配图**
   - 触发条件：稿件正文（`article.md`）已获用户确认定稿，进入配图环节；或用户对已有成稿要求按当前账号 IP 配图。
   - 必读：[references/03-illustrate.md](references/03-illustrate.md)

4. **阶段四 · 20 套主题排版预览、四要素确认与推送公众号草稿箱**
   - 触发条件：正文与配图已就绪，准备排版预览、生成标题/摘要/封面并推送草稿箱（或导出富文本）。
   - 必读：[references/04-layout-and-publish.md](references/04-layout-and-publish.md)

---

## 交互总则：每次需要用户回答，一律用弹窗（结构化选项）提问

用户不知道此刻该回答什么，所以**任何需要用户做决定、确认或提供信息的节点，都必须调用宿主的弹窗 / 结构化提问工具**（反重力 `ask_question`、Claude Code `AskUserQuestion` 等；宿主没有则用固定格式的「编号菜单」降级），**禁止只在聊天里抛一段话让用户猜怎么回**。

- **一次只完成一个问题**：每个弹窗只问一件事；用户答完 → 立刻执行并一句话复述结果 → 再引导进入下一个问题（标注进度如「第 2/7 步」）；当前问题没完成，不预告、不抛出后面的问题，更不要把多个问题塞进同一个弹窗或同一条消息；
- 每个问题带选项，**首项为「（推荐）」**，并保留「其他」自由输入；
- 能从 `env check` / 账号档案读出来的信息不要问；
- 选项要写清「选完会发生什么」；用户答完先用一句话复述结果再继续；
- `AppSecret` / 生图 `API Key` 不通过选项回显，按 `--secret-stdin` 或临时 JSON 收取，用完即删。

**开始任何环节前，先读 [references/00-interaction-protocol.md](references/00-interaction-protocol.md)**：里面有第 0~4 步每个节点的标准提问卡（问题 + 选项），直接照用。

---

## 五道硬性确认门禁（严禁跳步）

0. **开工固定风格模板门禁**：项目首次启动或新建账号前，若尚未锁定固定排版模板（`themeConfirmed: false`），必须先运行 `theme-gallery` 弹出 20 套可视化模板选择页，等用户输入**编号（`01`~`20`）或名称**锁定后再推进后续步骤。
1. **IP 定稿门禁**：新建或修改个人 IP 头像与角色参考图后，必须展示给用户明确确认（`confirm`），确认前不得拿草稿角色去批量生成文章配图。
2. **大纲与成稿门禁**：除用户明确说“直接写全文”外，写稿/洗稿先给 2~3 个切入方向与简明提纲（并询问有无真实个人案例补充，严禁编造虚假经历）；初稿落盘 `article.md` 后须经用户确认定稿，再进配图。
3. **配图分镜门禁**：生图前必须先输出结构化「配图分镜确认表」（标明章节落位、构图类型、画面动作，并把需展示真实软件界面的位置标为「请提供真实截图」），用户确认后再批量生图插入。
4. **推草稿四要素门禁**：调用 `wechat push-draft --confirmed` 前，必须先渲染 `wechat-preview.html` 并向用户展示完整的**「标题（≤32字）/ 作者（≤8字）/ 摘要（≤120字）/ 封面图 / 本地预览路径」确认卡**；未经用户明确点头，严禁传 `--confirmed` 推入公众号草稿箱。

---

## 跨宿主算力与生图三层自适应规范

- **所有文字能力零配置**：文风提炼、选题大纲、写稿/洗稿、分镜规划、标题与摘要文案，全部由**你（当前宿主对话大模型）**直接按各阶段参考规范生成，不调用任何付费文字网关，也不要求用户配置文字模型 Key。
- **生图采用三层自适应路由**（每次生图前先调 `node "<SKILL_DIR>/scripts/paperroom.mjs" prompt <task>` 获取标准工作台提示词与参考图绝对路径）：
  1. **第一优先级 · 宿主原生生图能力**：
     - **反重力（Antigravity）**：优先通过 `invoke_subagent` 委派内置 `image-generator`（Nano Banana）子智能体，在 Prompt 中附上 `paperroom.mjs prompt` 生成的完整提示词与本地参考图路径，生图完成后立即执行 `paperroom.mjs image prepare` 校验并转为微信合规尺寸。
     - **豆包工作台 / 带生图 MCP 的宿主**：优先调用宿主内置支持参考图的图像生成工具，随后执行 `image prepare` 收敛落盘。
  2. **第二优先级 · 本地自配生图 API Key**：
     - 在 Codex、Trae、WorkBuddy、Claude Code、Cursor 等无内置参考图生图工具的宿主中，若 `env check` 显示 `imageApi.configured: true`，直接运行 `paperroom.mjs image generate`（支持阿里云百炼 `qwen-image-3.0-pro`、火山方舟豆包 `Seedream`、OpenAI 兼容网关）。
     - 若未配置，引导用户提供一把百炼 / 火山 / 兼容网关生图 Key，通过 `--key-stdin` 安全保存。
  3. **第三优先级 · 免 Key 手动贴图降级**：
     - 若用户暂不配生图 Key 且宿主无生图工具，直接输出 `paperroom.mjs prompt` 生成的标准提示词与参考图路径，请用户在豆包/即梦生成后拖入文章 `images/` 目录，再用 `image prepare` 校验接入。

---

## Shell 执行、沙箱与密钥安全铁律

1. **命令保持单步前缀可审批形状**：每条 `node "<SKILL_DIR>/scripts/paperroom.mjs" <子命令> ...` 独立执行，**不要用 `&&`、`;` 串联多步，不要用 `$(...)` 命令替换，不要在命令前加临时环境变量前缀**。在反重力（Antigravity）等沙箱宿主中，`render`、`catalog`、`prompt`、`image prepare` 等纯本地命令直接在标准沙箱内运行；仅 `fetch-url`、`image generate`、`wechat` 联网命令或首次写入全局 `~/.paperroom` 按需单步申请权限。
2. **跨平台参数防乱码**：包含中文长文本、多行提示词或复杂对象的写操作（如 `account create/update`、`image generate`、`render`），优先先把无 BOM 的 UTF-8 JSON 写入临时或工作目录文件，再用 `--data @文件路径` 传入，兼容 macOS `zsh`、Linux `bash` 与 Windows `PowerShell`。
3. **敏感凭据零泄露**：公众号 `AppSecret` 与生图 `API Key` 严禁写入仓库文件、日志或聊天公开复述；配置时优先使用 `--secret-stdin` / `--key-stdin` 或用完即删的私有临时 JSON 文件传入。公众号 `AppSecret` 仅在服务端静态 IP 发布机加密托管，本地绝不落盘明文 `AppSecret`。
