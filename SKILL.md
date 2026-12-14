---
name: paperroom-wechat-studio
description: 赛博净弘公众号工作台极速出稿 Skill：支持两种快车道——已有成稿/文件直接锁模板配图发布；尚无文章则先选固定排版模板、可选粘贴3篇代表性公众号链接或历史文章提炼文风后直接写稿/洗稿。个人IP设计后置到配图环节按需单独创建，静态IP绑定后置到发布环节按需配置，最终一键直推微信公众号草稿箱或导出富文本复制。当用户提到公众号工作台、选公众号排版模板、公众号写稿、洗稿改写、文章配图排版、建公众号IP、推公众号草稿箱或绑定公众号静态IP时使用。
---

# 赛博净弘公众号工作台（`paperroom-wechat-studio`）

**核心目标：用最短路径帮用户快速产出可发布的微信公众号内容。** 前期交互极简，绝不在写稿前让用户填一堆冗长问卷；个人 IP 在**配图环节**按需决定与创建，静态 IP 授权码在**发布环节**按需绑定。

所有脚本操作统一通过本 Skill 目录下的零依赖单文件 CLI 执行（无需 `npm install`）：
- CLI 相对路径：`scripts/paperroom.mjs`（先解析为已安装 Skill 目录下的绝对路径 `<SKILL_DIR>/scripts/paperroom.mjs`）。

---

## 交互总则（必读）

**每一次需要用户做决定、确认或提供信息，都必须先遵循 [references/00-interaction-protocol.md](references/00-interaction-protocol.md)**：
- **弹窗优先**：调用宿主弹窗工具（反重力 `ask_question`、Claude Code `AskUserQuestion` 等；无弹窗工具则用固定编号菜单降级）；
- **一次只完成一个问题**：每个弹窗只问 1 件事，严禁合并多个问题；用户答完 → 立刻执行并一句话复述结果 → 再引导进入下一个问题；
- **首项放「（推荐）」并保留「其他」自由输入**；能从 `env check` 或用户上下文直接读到的信息绝不再问。

---

## 每次启动必做（环境自检 + 极速分流）

开始任何任务前，先独立运行一次环境自检：

```bash
node "<SKILL_DIR>/scripts/paperroom.mjs" env check
```

然后立刻判断用户手头有没有现成稿件，走对应快车道：

### 快车道 A · 用户已经有了现成文章或文件（直接排版配图发布！）
- **触发**：用户直接给了 `.md` / `.txt` 文件路径，或贴了写好的成稿要求「配图排版 / 推草稿」。
- **极简路径（跳过文风提炼、跳过写稿大纲、跳过建号问卷！）**：
  1. 若 `env check` 显示尚未锁定固定排版模板（`themeConfirmed: false` 且无 `defaultTheme`）→ 运行 `theme-gallery` 弹出 20 套模板页，弹 1 次窗锁定固定模板；**已锁过模板则直接跳过**；
  2. 直接进入 **阶段二 · 配图环节**（在配图时才决定：普通配图 / 用 IP 配图 / 单独新建 IP / 本篇不配图）；
  3. 直接进入 **阶段三 · 排版预览与发布**（四要素确认后直推草稿箱或复制富文本）。

### 快车道 B · 用户还没有内容（话题写稿 / 参考文章洗稿）
- **极简前期准备（能省则省，尽快开写！）**：
  1. **选固定排版模板**（仅首次未锁定时做）：运行 `theme-gallery --out "./theme-gallery.html"` 弹出 20 套真实排版画廊页 → 弹 1 次窗输入编号（`01`~`20`）或名称执行 `select-theme` 锁定；
  2. **定文章文风**（仅首次未配置文风时做）：弹 1 次窗询问文风来源——**建议用户粘贴 3 篇最有代表性的公众号文章链接**（自动 `fetch-url` 抓取提炼文风），也支持粘贴自己写过的历史文章，或先用默认「去 AI 味公众号实战风」直接开写；
  3. **立刻进入写稿 / 洗稿** → 成稿定稿 → 进入 **配图环节（按需决定要不要用 IP / 单独建 IP）** → 进入 **排版预览与推送草稿箱**。

---

## 阶段路由与按需加载

只读取当前阶段对应的参考文档（节省上下文）：

1. **文风提炼与（按需）单独建 IP / 账号管理**：[references/01-account-and-ip.md](references/01-account-and-ip.md)
   - *仅在「首次 1 步提炼文风」、用户明确要求「新建/切换公众号或单独建 IP」、或在配图环节选了「单独创建我的专属 IP」时读取。*
2. **话题写稿 / 参考文章洗稿改写**：[references/02-write-and-rewrite.md](references/02-write-and-rewrite.md)
   - *用户已有现成成稿文件直接要配图发布时，跳过本阶段，直接 `article init` 落盘后进阶段三。*
3. **配图环节（在此决定普通配图 / 用 IP / 单独建 IP / 不配图）**：[references/03-illustrate.md](references/03-illustrate.md)
4. **套用固定模板排版、四要素确认与草稿箱推送（按需绑定静态 IP）**：[references/04-layout-and-publish.md](references/04-layout-and-publish.md)

---

## 核心确认门禁（只保留必要门禁，不拖慢节奏）

1. **固定模板门禁（仅首次）**：未锁定固定排版模板时，先弹出 20 套可视化模板页，等用户回复编号（`01`~`20`）或名称锁定。
2. **成稿门禁（仅写稿/洗稿时）**：写完 `article.md` 经用户确认定稿后再配图；已有现成成稿直接跳过。
3. **配图方式与分镜门禁**：进入配图先确认「普通配图 / 用 IP / 单独建 IP / 不配图」；若需要配图，先展示分镜表确认再批量生图（若用户新建 IP，须确认 IP 形象定稿后再用它出图）。
4. **推草稿四要素门禁**：调用 `wechat push-draft --confirmed` 前，必审「标题（≤32字）/ 作者（≤8字）/ 摘要（≤120字）/ 封面图 / 本地预览页」。

---

## 跨宿主生图三层自适应 & Shell 安全铁律

- **所有文字能力零配置**：文风提炼、写稿/洗稿、分镜规划、标题摘要全部由当前宿主对话大模型直接生成。
- **生图三层自适应**（生图前先调 `paperroom.mjs prompt <task>` 获取标准提示词；无 IP 普通配图加 `--plain`）：
  1. **宿主原生生图优先**：反重力（Antigravity）委派内置 `image-generator`（Nano Banana）子智能体；豆包工作台或带生图 MCP 的宿主调原生生图工具；生图后均走 `paperroom.mjs image prepare` 校验收敛尺寸。
  2. **本地自配生图 Key**：Codex / Trae / WorkBuddy / Claude Code / Cursor 等无内置生图时，通过 `paperroom.mjs image generate` 调用用户自配百炼 / 火山 Seedream / OpenAI 兼容 Key。
  3. **免 Key 降级**：输出提示词请用户手动生图拖入 `images/`，再跑 `image prepare`。
- **命令单步执行 + 密钥安全**：每条 `node "<SKILL_DIR>/scripts/paperroom.mjs" ...` 独立执行（不拼接 `&&`、`$(...)` 或环境变量前缀）；长中文用 `--data @file.json`；`AppSecret` 与生图 `API Key` 走 `--secret-stdin` / `--key-stdin` 或用完即删的私有临时 JSON，本地绝不落盘明文 `AppSecret`。
