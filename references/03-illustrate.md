> **交互要求**：本阶段所有需要用户回答的节点，一律按 [00-interaction-protocol.md](00-interaction-protocol.md) 的标准提问卡用**弹窗**一次只问一题（带推荐项与「其他」）。

# 阶段三 · 配图环节（按需决定普通配图 / 用 IP / 单独建 IP）

当文章正文 `article.md` 已就绪（无论是刚写好的定稿，还是用户直接发来的现成文章文件）后，进入本阶段。

---

## 一、 第一步：弹窗决定配图方式（在此决定要不要用 IP！）

先看 `env check` / `account show` 里当前账号是否已有已定稿的个人 IP（`ip.status === "confirmed"` 且存在 `cleanReferencePath` 或 `avatarPath`），然后用**弹窗单题**询问用户（提问卡见 `00-interaction-protocol.md` 第 5 题）：

- **选项 A · 普通配图 / 教学信息图（无固定角色，最快出图）**：
  - 不需要建 IP！生成提示词时一律加 `--plain` 参数（`paperroom.mjs prompt article-shot --plain --data @shot.json`），直接产出清爽高级的编辑信息图或具象隐喻横图。
- **选项 B · 用已有的个人 IP 配图 / 用内置「邮差小岚」配图**：
  - 若选小岚，先执行 `account enable-preset xiaolan`（注意保留用户先前锁定的固定排版模板！）；随后正常调用 `paperroom.mjs prompt article-shot` 带上角色母版出图。
- **选项 C · 现在单独创建我的专属个人 IP 再配图**：
  - 按 [01-account-and-ip.md](01-account-and-ip.md) 第二节「单独创建个人 IP」快速完成角色头像与干净参考图定稿，锁定后立即回到本节第二步规划分镜出图！
- **选项 D · 本篇不配图，直接去排版发布**：
  - 直接跳过本阶段，立刻进入 [04-layout-and-publish.md](04-layout-and-publish.md) 渲染预览与发布！

---

## 二、 第二步：规划 3~5 张配图分镜表（生图前必审）

阅读正文结构，按 6 类视觉语法挑出 **3~5 个最值得配图的位置**（开篇导语后 1 张 + 核心章节 2~3 张）：
- `analogy`（类比图）/ `structure`（结构图）/ `flow`（流程图）/ `compare`（对比图）/ `timeline`（时间线图）
- `screenshot`（**真实界面截图位**）：正文涉及“点某软件后台具体菜单/按钮”时必须标为 `screenshot`，提醒用户提供真实截图，**严禁 AI 伪造软件 UI 截图**。

把分镜表写入 `<articleDir>/shots.json` 并展示给用户，弹 1 次窗确认后再开始生图。

---

## 三、 第三步：执行多宿主生图、完图质检与自动插图

用户确认分镜表后，逐张生成 16:9 横图（单张独立生成，不用多宫格代替多张正文图）：

1. **生成标准工作台提示词与参考图路径**：
   - **基于 IP 配图**：
     ```bash
     node "<SKILL_DIR>/scripts/paperroom.mjs" prompt article-shot --data @<临时shot.json>
     ```
   - **普通无 IP 配图**：
     ```bash
     node "<SKILL_DIR>/scripts/paperroom.mjs" prompt article-shot --plain --data @<临时shot.json>
     ```
2. **按三层生图自适应路由出图**：
   - **反重力（Antigravity）**：委派内置 `image-generator`（Nano Banana）子智能体生图（传入 `references` 中的本地参考图路径与 `prompt`），再跑 `image prepare` 收敛到 `<articleDir>/images/shot-01.jpg`；
   - **豆包工作台 / 带生图 MCP 的宿主**：调用宿主原生生图工具，再跑 `image prepare`；
   - **本地自配生图 Key**：执行 `paperroom.mjs image generate --data @<临时gen.json>`。
3. **微信尺寸合规收敛与视觉质检**：
   ```bash
   node "<SKILL_DIR>/scripts/paperroom.mjs" image prepare "<原图路径>" --out "<articleDir>/images/shot-01.jpg" --kind article
   ```
   检查最终文件不是加载占位图、无乱码长文、用 IP 时角色特征未漂移（最多针对性重绘 2 次）。
4. **自动落位写入 `article.md`**：
   用相对路径 `![<简短图注>](./images/shot-01.jpg)` 插入对应段落下方，完成后立即进入 [04-layout-and-publish.md](04-layout-and-publish.md)。
