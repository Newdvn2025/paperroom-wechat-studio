> **交互要求**：本阶段所有需要用户回答的节点，一律按 [00-interaction-protocol.md](00-interaction-protocol.md) 的标准提问卡用**弹窗**提问（带推荐项与「其他」），不要在聊天里让用户自己猜怎么回答。

# 阶段一 · 创建与管理公众号四合一档案（定位文风 + 个人 IP + 配图方案 + 静态 IP 绑定）

本阶段用于在本地全局库（`~/.paperroom/accounts/<slug>/`，多 Agent 互通共享）为用户建立或切换一套可长期复用的公众号完整资产包。支持创建**多个公众号档案**并随时切换。

---

## 一、 已有账号查看、切换与「邮差小岚」零门槛试用

1. **查看已有账号列表**：
   ```bash
   node "<SKILL_DIR>/scripts/paperroom.mjs" account list
   ```
2. **切换当前公众号**：
   ```bash
   node "<SKILL_DIR>/scripts/paperroom.mjs" account use <slug>
   ```
3. **一键启用内置「邮差小岚」快速体验**（适合手头暂无照片、想立刻体验写稿配图排版的创作者）：
   ```bash
   node "<SKILL_DIR>/scripts/paperroom.mjs" account enable-preset xiaolan
   ```
   启用后直接具备完整的「河湾短笺体」文风、已定稿小岚头像参考图、白底手绘配图方案与山野手记排版主题，可直接跳至阶段二开写。

---

## 二、 正式新建专属公众号（先选固定模板 + 四小步渐进定稿）

> **前置检查**：开始建号前先看 `env check` 是否已完成「第 0 步：选择固定排版风格模板」（`defaultTheme` 或 `themeConfirmed`）。若还未选模板，必须先运行 `node "<SKILL_DIR>/scripts/paperroom.mjs" theme-gallery --out "./theme-gallery.html"` 弹出 20 套模板预览画廊，请用户输入**编号（`01`~`20`）或名称**并用 `select-theme` 锁定（`account create` 会自动继承已锁定的固定模板！）。

不要一次性甩出十几道填空题。按以下 4 小步流畅引导，每步定稿后调用 `account create` 或 `account update` 持久化。

### 第 1 小步：账号定位与「去 AI 味专属文风档案」

1. 向用户了解 3 个基础信息（若用户已一并说出则直接提取）：
   - **公众号名称**（以及选填的默认署名作者，≤8 字）；
   - **主做内容方向与目标读者**（一句话即可）；
   - **文风参考**：请用户任选其一——① 粘贴 1~3 段自己满意的往期文章/朋友圈样文（最准）；② 口述喜欢的行文感觉（如“开门见山不寒暄、短句多留白、像跟同行朋友复盘实战、严禁首先其次赋能”）。
2. **由你（当前宿主大模型）直接萃取出跨题材通用的 `writingStyle` 对象**（严禁把某篇样文里的具体业务名词写进规则，只取句法骨相与呼吸感）：
   - `name`：4~10 字风格名
   - `tagline`：28 字内灵魂辨识度
   - `voiceSummary`：叙事姿态与阅读体感（120 字内）
   - `pacing`：句式长短、分段留白与加粗克制度（90 字内）
   - `openingPattern`：开篇前三句破题铁律（80 字内）
   - `reasoningPattern`：中段引入案例、对比与推进方式（100 字内）
   - `taboos`：明确禁用的 AI 机械连接词与爹味黑话红线（90 字内）
   - `stylePrompt`：240~380 字高密度第二人称祈使句执行指令（供阶段二写稿/洗稿直接注入）。
3. 将基础信息与 `writingStyle` 写入临时 UTF-8 JSON 文件后执行创建：
   ```bash
   node "<SKILL_DIR>/scripts/paperroom.mjs" account create --data @<临时account.json>
   ```

---

### 第 2 小步：设计个人 IP 角色形象（12 种画风 + 干净角色母版）

1. **展示画风清单供选择**（可运行 `node "<SKILL_DIR>/scripts/paperroom.mjs" catalog avatar-styles` 查看全部 12 种内置画风）：
   - 热门精选推荐给用户（支持回复编号或名称）：
     - `FA-001` 松弛线稿（松散黑线、怪萌幽默、白底点色）
     - `FB-023` 水彩贴纸（温润水彩模切白边、灵动治愈）
     - `FC-029` 清爽扁平（现代商业编辑插画、清透色块）
     - `FD-006` 透明水彩（轻盈湿边晕染、大量留白）
     - `FF-012` 柔软黏土（手作软萌 3D 黏土定格玩偶质感）
     - `FG-025` 拼豆像素（像素珠孔网格、鲜明复古）
     - （其余还有：`FB-029` 蜡笔绘本、`FB-050` 几何剪纸、`FC-028` 复古丝印、`FF-004` 毛毡定格、`FF-019` 写实 3D 卡通、`FI-017` 黑白影棚）
2. **获取身份来源**：
   - **真人 IP**：请用户提供一张清晰人物照片路径（提取可见发型、脸型、眼镜与固定穿搭写入 `ip.appearance` 与 `ip.anchors`），或直接上传已有的现成 IP 形象图；
   - **虚拟 IP**：请用户简述想要的动物/器物/虚拟人物形象与 2~3 个固定辨识锚点（如“戴圆框眼镜的黑猫、左耳一枚黄色回形针”），并定一组品牌主色与点缀色。
3. **生成正方形定稿头像（`avatar.jpg`）与全身干净参考母版（`clean-reference.jpg`）**：
   - 先更新账号的 `ip.appearance`、`ip.anchors`、`ip.avatarStyleId`，再生成标准提示词：
     ```bash
     node "<SKILL_DIR>/scripts/paperroom.mjs" prompt avatar --has-photo
     ```
   - 按 `SKILL.md` 的「三层生图自适应规范」生成头像保存到账号目录 `<accountDir>/avatar.jpg`（若用宿主内置工具如反重力 `image-generator` 子智能体或豆包生图，生完后执行 `image prepare "<生图输出>" --out "<accountDir>/avatar.jpg" --kind avatar`；若走本地 API Key，执行 `image generate --kind avatar --out "<accountDir>/avatar.jpg" ...`）。
   - 头像生成后更新路径，接着获取并生成**纯白底单人全身干净参考图**：
     ```bash
     node "<SKILL_DIR>/scripts/paperroom.mjs" account update --avatar "<accountDir>/avatar.jpg"
     node "<SKILL_DIR>/scripts/paperroom.mjs" prompt clean-reference
     ```
     将定稿头像作为唯一身份参考图生成 `<accountDir>/clean-reference.jpg`（禁止多视图边框、标题和底座）。
4. **IP 定稿门禁**：向用户展示生成的 `avatar.jpg` 与 `clean-reference.jpg`，询问确认或微调。用户明确确认后，执行锁定：
   ```bash
   node "<SKILL_DIR>/scripts/paperroom.mjs" account update --clean-ref "<accountDir>/clean-reference.jpg" --confirm-ip
   ```

---

### 第 3 小步：确定正文配图方案、默认排版主题与首尾名片

1. **选择正文配图画法**（3 选 1）：
   - `teaching`：**米白教学信息图**（`#FAF7F2` 米白底、圆角卡片与清晰中文标签，适合干货拆解/教程号）
   - `sketch`：**白底手绘**（纯白底黑细线 + 橙红蓝克制批注点色，适合观点随笔/方法论号）
   - `character`：**跟随头像画风**（延续角色头像的材质与笔触，浅色干净背景 + 品牌色点缀，适合故事/实操小剧场）
2. **生成五格配图样板画板（`illustration-board.jpg`）供视觉定调**：
   ```bash
   node "<SKILL_DIR>/scripts/paperroom.mjs" prompt illustration-board --scheme-style <teaching|sketch|character>
   ```
   以 `clean-reference.jpg` 为参考图生成 `<accountDir>/illustration-board.jpg`，确认后更新账号：`account update --board "<accountDir>/illustration-board.jpg"`。
3. **确认首尾名片（固定排版模板已在开工第 0 步自动继承）**：
   - 排版主题默认直接使用用户在开工第 0 步通过 `theme-gallery` 选定的固定风格模板（无需重复让用户盲选；若用户此时想换模板，重新打开 `theme-gallery` 让其输入编号 `01`~`20` 或名称并执行 `select-theme` 即可）。
   - 可运行 `catalog cards` 为账号配置开篇品牌名片与文末收尾样式（`ipcard` IP 关注卡 / `starhero` 横幅星标卡 / `starposter` AI 大角色星标海报）。
   - 若用户选 `starposter`，可调 `prompt star-poster` 生成一张专属文末星标海报并用 `--star-poster` 绑定到账号。

---

### 第 4 小步：（可选）绑定社群静态 IP 授权码与公众号密钥

> **渐进式原则**：此步完全可选！若用户暂未领取社群静态 IP 授权码或想先写文章，直接说明“不绑密钥也能完整写稿配图并导出带一键复制按钮的公众号排版预览页”，直接进入阶段二。

当用户拥有社群专属静态 IP 授权码（`JHIP-XXXX-XXXX-XXXX`）并希望开启**一键直推公众号草稿箱**时：

1. 请用户提供三项信息：**社群静态 IP 授权码**、**公众号 AppID**（`wx` 开头 18 位）、**公众号 AppSecret**。
2. **安全执行绑定**（通过标准输入或用完即删的私有临时 JSON 传入 `AppSecret`，绝不在命令行参数明文拼写 `AppSecret`，绑定后本地不保留明文 `AppSecret`）：
   ```bash
   node "<SKILL_DIR>/scripts/paperroom.mjs" wechat bind --code "<JHIP-...>" --app-id "<wx...>" --data @<私有临时bind.json>
   ```
   *(注：绑定成功后立即删除 `<私有临时bind.json>`！)*
3. 向用户清楚展示绑定成功后服务端返回的固定出口静态 IP（`staticIp` 字段），引导完成最后一步白名单配置：
   - 登录微信公众平台（https://mp.weixin.qq.com）→ 左侧「设置与开发」→「开发接口管理（基本配置）」→ 修改 **IP 白名单**，加入刚刚返回的专属静态 IP 并保存。
4. 用户加完白名单后，执行连通测试验证：
   ```bash
   node "<SKILL_DIR>/scripts/paperroom.mjs" wechat test
   ```
   测试通过即宣告该公众号档案彻底打通一键直推草稿箱能力！
