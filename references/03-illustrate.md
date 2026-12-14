> **交互要求**：本阶段所有需要用户回答的节点，一律按 [00-interaction-protocol.md](00-interaction-protocol.md) 的标准提问卡用**弹窗**提问（带推荐项与「其他」），不要在聊天里让用户自己猜怎么回答。

# 阶段三 · 调取个人 IP 规划分镜与自动配图

当 `article.md` 文稿经用户确认定稿后进入本阶段。核心目标是用当前公众号已定稿的个人 IP 角色（`clean-reference` + `illustrationScheme`）生成 **认知清晰、风格高度统一** 的 16:9 正文插图，并自动插入 `article.md` 对应章节。

---

## 一、 检查角色状态与规划配图分镜

1. **核实当前账号 IP 状态**：
   运行 `node "<SKILL_DIR>/scripts/paperroom.mjs" account show` 检查：
   - 若 `ip.status` 尚未 `confirmed` 且缺少 `avatarPath` / `cleanReferencePath`：先询问用户是先按阶段一花 2 分钟定稿 IP，还是启用内置「邮差小岚」，或本次使用无角色普通信息图。
2. **按工作台 6 类视觉语法挑选 3~5 个最需要画面的位置**（不要每段都塞图，通常：**开篇导语后 1 张 + 核心章节 2~3 张 + 选配收尾 1 张**）：
   - `analogy`（**类比图**）：生活熟悉器物与抽象概念左右对照映射；
   - `structure`（**结构图**）：核心模块包含与层级关系（不超过 3 层），角色亲手拆装或指点关键模块；
   - `flow`（**流程图**）：角色亲手操作一个流程起点、关键动作与产出结果；
   - `compare`（**对比图**）：同一角色演示改变前后的鲜明反差（只变一个核心变量），或 2~3 张同维度对比卡；
   - `timeline`（**时间线图**）：沿清晰主轴展示阶段演进；
   - `screenshot`（**真实界面截图位**）：**凡是正文明确写到“点击某软件界面右上角按钮 / 真实后台菜单路径 / 实测跑分截图”的位置，必须标为 `screenshot`，提醒用户提供真实截图，严禁让 AI 伪造软件 UI 截图！**

---

## 二、 配图分镜确认门禁（生图前必审）

向用户展示如下清晰的**「配图分镜确认表」**，同时将规划写入 `<articleDir>/shots.json`，**等待用户确认后再开始调用生图**：

| 序号 | 插入位置 | 配图类型 (`pattern`) | 要帮读者一眼看懂什么 (`purpose`) | 角色动作与画面构图 (`scene`) |
| :--- | :--- | :--- | :--- | :--- |
| `shot-01` | 开篇导语后、`## 第一节` 前 | `compare` 对比图 | 手工排版与流水线排版的效率差 | 左侧角色抱满怀散乱素材寸步难行，右侧角色轻推拉杆一页成稿 |
| `shot-02` | `## 第二节` 核心段落后 | `flow` 流程图 | 静态 IP 加密托管三步链路 | 角色把带锁信封投入固定邮筒，安全送达草稿箱 |
| `shot-03` | `## 第三节` 后台设置段后 | `screenshot` 真实截图 | 微信公众平台 IP 白名单入口位置 | **【需你提供真实截图】**（或回复“跳过此图/改画概念示意图”） |

---

## 三、 执行多宿主生图、完图质检与插入正文

用户确认分镜表后，逐张处理非 `screenshot` 的配图（每张单独生成 16:9 横图，严禁用一张多宫格拼图代替多张正文配图）：

1. **生成标准工作台提示词与参考图路径**：
   先把单张图的 `{ "pattern": "compare", "purpose": "...", "scene": "..." }` 写入临时 JSON，执行：
   ```bash
   node "<SKILL_DIR>/scripts/paperroom.mjs" prompt article-shot --data @<临时shot.json>
   ```
   返回的 JSON 中包含拼接好的完整 `prompt` 以及 `references` 数组（自动带上账号的 `clean-reference` 角色母版与 `illustration-board` 画风画板）。

2. **按三层生图自适应路由出图**：
   - **反重力（Antigravity）**：通过 `invoke_subagent` 调用 `image-generator`（Nano Banana），明确要求 `16:9` 横版、传入 `references` 中的本地参考图路径、完整遵循 `prompt`，输出保存后调用下一步 `image prepare` 复制到 `<articleDir>/images/shot-01.jpg`；
   - **豆包工作台 / 带生图 MCP 的宿主**：调用宿主内置生图工具（传入参考图与 `prompt`），再运行 `image prepare` 收敛到 `<articleDir>/images/shot-01.jpg`；
   - **已配本地生图 API Key（Codex / Trae / WorkBuddy / Claude Code / Cursor 等）**：直接把 `{ "kind": "article", "prompt": "...", "references": [...], "out": "<articleDir>/images/shot-01.jpg" }` 写入临时 JSON 并运行：
     ```bash
     node "<SKILL_DIR>/scripts/paperroom.mjs" image generate --data @<临时gen.json>
     ```

3. **强制完图检查与微信尺寸收敛**：
   - 若图片由宿主生图工具或用户手动提供，必须执行一次合规化处理（自动校验文件魔数并把 WebP 或超 1MB 大图转为 `< 950KB` 的微信合规 PNG/JPG）：
     ```bash
     node "<SKILL_DIR>/scripts/paperroom.mjs" image prepare "<原图路径>" --out "<articleDir>/images/shot-01.jpg" --kind article
     ```
   - **视觉质检**：打开生成的本地最终文件检查：① 确认不是“生成中 / Loading”占位图；② 角色五官/物种与标志配饰未漂移；③ 没有把角色设定板的多视图边框或长段乱码文字画进插图。如出现明显漂移，指出单一问题最多针对性重绘 2 次。

4. **自动落位写入 `article.md`**：
   - 使用相对路径 `![<简短图注说明>](./images/shot-01.jpg)` 插入 `article.md` 对应的段落下方（前后各空一行）。
   - 全部配图插入完毕后，告知用户已插图位置，随即进入阶段四（排版预览与发布确认）。
