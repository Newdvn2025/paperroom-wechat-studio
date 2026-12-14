> **交互要求**：本阶段所有需要用户回答的节点，一律按 [00-interaction-protocol.md](00-interaction-protocol.md) 的标准提问卡用**弹窗**一次只问一题（带推荐项与「其他」）。

# 阶段一 · 极速定文风 &（按需）单独创建个人 IP / 绑定静态 IP

**设计原则：绝不在开写前强迫用户填一堆资料。** 平时只需「选模板 + 1 步定文风」即可立刻开写；个人 IP 留到配图环节（或用户主动要求时）再单独创建；静态 IP 授权码留到发布环节（或用户主动要求时）再绑定。

---

## 一、 极速定文风（仅 1 步，写稿前按需触发）

当用户准备从话题写稿或洗稿、且本地还没有专属文风档案时，只弹 1 个问题：

1. **方式 1（最推荐）· 粘贴 3 篇最有代表性的公众号文章链接**：
   - 用户贴出 1~3 个微信公众号文章链接（如 `https://mp.weixin.qq.com/s/...`）后，逐条运行内置抓取器提取正文：
     ```bash
     node "<SKILL_DIR>/scripts/paperroom.mjs" fetch-url "<链接1>"
     ```
   - *(同时可自动从抓取结果的 `author` 字段识别默认公众号名/作者名，省去再单独问名字！若某条链接遇到防爬失败，礼貌请用户直接粘贴该篇文字即可。)*
2. **方式 2 · 粘贴自己写过的历史文章（1~3 篇）**：
   - 用户直接把历史文章文本或本地 `.md`/`.txt` 路径发过来，直接读取分析。
3. **方式 3 · 先用默认「去 AI 味公众号实战风」直接开写**：
   - 不等样文，直接写入精炼默认反 AI 腔规则，立刻进入写稿！

**文风萃取执行**：
由你（当前宿主大模型）跨样文剥离具体题材，萃取出通用的 `writingStyle` 对象（`name`、`tagline`、`voiceSummary`、`pacing`、`openingPattern`、`reasoningPattern`、`taboos`、`stylePrompt`），通过临时 JSON 调用 `account create`（会自动继承用户刚锁定的固定排版模板！）：
```bash
node "<SKILL_DIR>/scripts/paperroom.mjs" account create --data @<临时account.json>
```
保存完成后用一句话复述提炼出的文风特点，**立刻进入写稿**，不要再追问头像、IP、文末或 AppID！

---

## 二、 单独创建 / 切换个人 IP（默认在「配图环节」按需触发）

只有当用户在**配图环节**选择了「现在单独创建我的专属个人 IP」，或用户明确主动说“帮我做一个个人 IP”时，才执行本节：

1. **形象来源**（弹窗单题）：真人清晰照片 / 虚拟角色描述 / 导入已有现成 IP 图（或 1 秒启用内置「邮差小岚」：`account enable-preset xiaolan`）。
2. **选画风**（弹窗单题，12 种内置画风可查 `catalog avatar-styles`）：`FA-001 松弛线稿`、`FC-029 清爽扁平`、`FB-023 水彩贴纸`、`FF-012 柔软黏土`、`FD-006 透明水彩`、`FG-025 拼豆像素` 等。
3. **生成并锁定角色母版**：
   - 先更新账号 `ip.appearance`、`ip.anchors`、`ip.avatarStyleId`，再调用：
     ```bash
     node "<SKILL_DIR>/scripts/paperroom.mjs" prompt avatar --has-photo
     ```
   - 按三层生图自适应路由生成 `<accountDir>/avatar.jpg`（经 `image prepare --kind avatar` 校验），再生成纯白底全身干净参考图 `<accountDir>/clean-reference.jpg`（`prompt clean-reference`）。
   - 展示给用户弹窗确认定稿后锁定：
     ```bash
     node "<SKILL_DIR>/scripts/paperroom.mjs" account update --avatar "<accountDir>/avatar.jpg" --clean-ref "<accountDir>/clean-reference.jpg" --confirm-ip
     ```
4. **（可选，不强求）配图画板与文末星标卡**：
   - 若用户希望进一步固定正文信息图画法（`teaching` 米白教学 / `sketch` 白底手绘 / `character` 跟随头像画风）或生成文末大角色星标海报（`prompt star-poster`），按需生成即可；否则直接带着 `clean-reference.jpg` 立刻回到本篇文章的配图！

---

## 三、 多公众号切换与按需绑定社群静态 IP

- **查看 / 切换账号**：`account list` / `account use <slug>`。
- **按需绑定社群静态 IP 授权码**（通常在发布环节或用户主动提出时执行）：
  1. 收取用户的 `JHIP-...` 授权码、`AppID`、`AppSecret`（通过用完即删的私有临时 JSON 或 `--secret-stdin` 传入，绝不落盘明文 `AppSecret`）：
     ```bash
     node "<SKILL_DIR>/scripts/paperroom.mjs" wechat bind --code "<JHIP-...>" --app-id "<wx...>" --data @<私有临时bind.json>
     ```
  2. 将服务端返回的固定出口静态 IP（`staticIp` 字段）告诉用户，引导其在微信公众平台（https://mp.weixin.qq.com）→「设置与开发 → 开发接口管理（基本配置）→ IP 白名单」中加入保存；
  3. 执行连通测试验证通过：
     ```bash
     node "<SKILL_DIR>/scripts/paperroom.mjs" wechat test
     ```
