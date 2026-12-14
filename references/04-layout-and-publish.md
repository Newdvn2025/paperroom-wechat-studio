# 阶段四 · 20 套主题排版预览、四要素确认与推送公众号草稿箱

本阶段完成文章封面与发布文案准备，套用工作台内置的 **20 套公众号主题 + 22 套配色 + 6 种纸张底纹 + 刊头/文末名片** 生成本地排版预览页 `wechat-preview.html`，并在用户确认「标题 / 作者 / 摘要 / 封面」四要素后一键直推微信公众号草稿箱。

---

## 一、 拟定发布四要素与生成双安全区公众号封面

1. **由你（当前宿主大模型）根据定稿正文拟定发布文案**：
   - **发布标题（`title`）**：**严格 ≤ 32 个字符**（建议 16~26 字，信息准确、有打开欲，不夸张造假，单行无换行符）；
   - **作者（`author`）**：默认带出当前公众号档案的 `author`（**严格 ≤ 8 个字符**）；
   - **发布摘要（`digest`）**：**严格 ≤ 120 个字符**（建议 45~90 字，凝练交代本文解决的具体问题与核心收获，单行无换行符）；
   - **封面画面构思（`coverScene`）**：提炼全文最具象的一个核心场景，**严禁在封面图内要求绘制文章标题文字、公众号 Logo 或水印**。

2. **生成或准备公众号首发封面（`<articleDir>/images/cover.jpg`）**：
   - 若用户尚未指定现成封面图，调用标准封面提示词构建器（内置“16:9 宽幅 + 正中央 1:1 方形转发裁切双安全区”构图规则，并自动关联当前账号 IP 角色母版）：
     ```bash
     node "<SKILL_DIR>/scripts/paperroom.mjs" prompt cover --data @<含title与scene的临时json>
     ```
   - 按三层生图自适应路由生成封面，并确保经 `image prepare --kind cover` 校验为 `< 1.9MB` 的 PNG 或 JPG：
     ```bash
     node "<SKILL_DIR>/scripts/paperroom.mjs" image prepare "<封面原图>" --out "<articleDir>/images/cover.jpg" --kind cover
     ```

---

## 二、 渲染工作台 20 套主题本地预览页（`wechat-preview.html`）

将 `{ "title": "...", "author": "...", "digest": "...", "coverPath": "./images/cover.jpg", "theme": "<可选覆盖主题ID>" }` 写入 `<articleDir>/render-input.json`（或直接用账号默认主题），执行离线排版渲染：

```bash
node "<SKILL_DIR>/scripts/paperroom.mjs" render "<articleDir>" --data @"<articleDir>/render-input.json"
```

- 如用户想换风格，可运行 `catalog themes` 查看全部 **20 套主题**（`field` 山野手记、`press` 黑白周刊、`guide` 清晰指南、`letter` 复古信笺、`grid` 方格笔记、`story` 人物侧写、`lagoon` 海港插页、`cobalt` 橙蓝公告、`berry` 莓色来信、`forest` 植物观察簿、`night` 夜行技术报、`brick` 铅印专栏、`morning-edition` 晨报副刊、`red-seal` 丹笺小集、`field-atlas` 碧玉数据册、`light-gallery` 留白摄影册、`midnight-screen` 午夜放映厅、`color-bulletin` 柚黄快讯、`saffron-notes` 鸢尾方法簿、`night-editorial` 乌梅人物志）与 **6 种纸张底纹**（`plain` 素纸、`cotton` 棉纸、`speckled` 细砂纸、`dotted` 点阵纸、`grid` 方格纸、`letter` 横纹信笺），随时加 `--theme <id> --paper <id>` 秒级重渲！
- 检查 `render` 输出中的 `imageWarnings` 必须为空，且 `publication.readyForPush` 为 `true`。

---

## 三、 发布前「四要素确认卡」门禁（必审！）

在推送草稿前，**必须**向用户展示如下确认卡，并等待用户明确回复确认（或修改其中某项）：

| 确认项 | 当前拟定内容 | 微信限制核对 |
| :--- | :--- | :--- |
| **1. 发布标题** | `<标题内容>` | ≤ 32 字 |
| **2. 作者署名** | `<作者名>` | ≤ 8 字 |
| **3. 文章摘要** | `<摘要内容>` | ≤ 120 字 |
| **4. 公众号封面** | `<articleDir>/images/cover.jpg`（在支持展示图片的宿主中一并展示封面图） | JPG/PNG < 2MB，无文字双安全区 |
| **5. 排版主题与预览** | `<主题中文名>` · 本地预览页：`<articleDir>/wechat-preview.html` | 正文共 `<N>` 张配图已内联校验 |

同时根据 `wechat status` 告知交付方式：
- **已绑定社群静态 IP 授权码**：询问“确认以上四项无误后，我立即通过静态 IP 帮你推入公众号草稿箱？”
- **尚未绑定社群静态 IP 授权码**：直接告知用户可在浏览器打开 `<articleDir>/wechat-preview.html`，点击页面右上角**「一键复制公众号富文本」**即可完整带样式与图片粘贴进公众号后台；若已有社群专属静态 IP 授权码（`JHIP-...`），现在发出来即可绑定并一键直推草稿箱。

---

## 四、 一键推送公众号草稿箱与异常排障

收到用户明确确认指令后，执行正式推送（必须带 `--confirmed`）：

```bash
node "<SKILL_DIR>/scripts/paperroom.mjs" wechat push-draft --dir "<articleDir>" --confirmed
```

### 结果解读与安全幂等规则
1. **推送成功（返回 `mediaId`）**：
   - 向用户报告草稿已进入微信公众号后台「草稿箱」（附 `mediaId` 与今日剩余静态 IP 推送次数）；
   - 若 `formatVerified: false`，温和提示微信后台微调了部分内联 HTML 属性，建议在公众号后台点「预览」发到手机微信最后扫一眼。
2. **微信白名单报错（`40164` / IP 不在白名单）**：
   - 提醒用户确认已在微信公众平台「设置与开发 → 开发接口管理 → IP 白名单」中添加了绑定时服务端返回的固定静态 IP（`staticIp`），保存后等待约 1 分钟再运行 `wechat test` 与 `wechat push-draft --dir "<articleDir>" --confirmed`。
3. **网络超时状态不确定（`uncertain: true`）**：
   - CLI 会自动写入防重发锁，**严禁自动盲目重试推送**（否则可能在用户草稿箱里连塞多篇重复草稿）！
   - 请用户先打开公众号后台草稿箱看一眼：若其实已经收到草稿则任务完成；若确认草稿箱里没有，再显式加 `--force-retry` 重新推送。
