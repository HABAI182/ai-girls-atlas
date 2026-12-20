# 深度扩充与整理：可灵娘原设突破、高热经典 MV/桌宠与 6 个开源项目（2026-12-20）

本轮围绕两个目标推进：**加强收集力度**与**整理仓库导航**。

- **重点突破**：从 `@甶丶` 官方角色库 `fuzhu-ai-chan/ai-chan-designs`（固定提交 `ade334b1d7`）确认**可灵 / Kling 娘**完整 13 张 CC BY-NC-SA 4.0 原设包与 `设定.md`，将 `kling` 从 `wanted` 升级为 `profile_and_references`；全库待补角色从 **3 个降至 2 个**（仅剩 Runway 与 FLUX）。
- **新增角色档案**：同步补录同仓库另外 5 套满编原创设定（**WorkBuddy、Mercury、Amazon Ergo、HappyWan/通义万相、MiniCPM/面壁娘**），并登记其余 4 套最新满编扩展（Qoder v2、南北阁 Nanbeige、Hermes、ACE Music）及 `@甶丶` 版 Nano Banana 作为后续扩展线索。
- **经典与高热补漏**：对 15 条此前未收录的高播 B 站代表作逐一抽看 P1 画面联系表（8 帧定格采样）并核对简介与热评，覆盖《请叫我的名字》三角色联唱（Claude/Gemini/ChatGPT）、《谷谷歌歌！视而不见！》、小伙伴Ko 角色主题曲系列、免费 Live2D 大肥鱼、开源桌宠 `my-neuro` 与 `Coopanion` 以及 GPT-6 三渲二全家桶。
- **开源生态项目**：新增 6 个公开 GitHub 项目（含 4.2k★ 的 `Pal-AI-Lab/Coopanion`、1.4k★ 的 `morettt/my-neuro` 及 556 模型像素广场 `liyupi/ai-model-world`）。
- **仓库整理**：新增 [更新总览](updates.md) 与 [外部资源与社区总导航](resource-hubs.md)，瘦身首页与各目录 README，保留全部既有 `docs/01–23*.md` 文件路径与自动化统计标记。

---

## 一、可灵 / Kling 娘突破（`wanted` → `profile_and_references`）

- **原作仓库**：[`fuzhu-ai-chan/ai-chan-designs` → `角色/kling/`](https://github.com/fuzhu-ai-chan/ai-chan-designs/tree/ade334b1d74461477334fde107c4b129923bb162/%E8%A7%92%E8%89%B2/kling)（[设定原文](https://github.com/fuzhu-ai-chan/ai-chan-designs/blob/ade334b1d74461477334fde107c4b129923bb162/%E8%A7%92%E8%89%B2/kling/%E8%A8%AD%E5%AE%9A.md)）
- **作者与许可**：**@甶丶**（pixiv `72492206`），**CC BY-NC-SA 4.0**（非官方同人拟人设计；本库仅登记外链与文字设定要点，不搬运图片文件）。
- **核心识别点（据 `设定.md` 摘要）**：
  - 对应快手视频生成大模型 **可灵（Kling 1.0 → 4.5）**，中文名优先于拼音 `Kling`，口号「灵感成真」。
  - **双平行世界线**：`a` = 东方玄幻「点灵画仙」（严守宋明平滑交领右衽）；`b` = 科幻「45s 全息影视总导演」（配导演耳麦与全息数位笔）。
  - **视觉锚点**：纯人类女孩（无兽耳），宋明飞仙双环高髻、翠玉绿→冰青→电光蓝渐变长卷发与双颊柠檬黄 `#E8FF3B` 挑染；快手烈焰橙 `#FF4906` 双眸与左鬓官方双圆摄影机发卡；主色可灵极光翠 `#00F275` 与电光蓝 `#0052FF`。
  - **叙事道具**：致敬运动笔刷（Motion Brush）与 480p Draft 草稿流转 1080p 成片——画笔/数位笔扫出的墨轨或分镜胶片带穿过立体双翼可灵环化作极光青鸟。
  - **物料规格**：标准 13 张满编（6 立绘 + 2 三视图 + 1 补充设定 + 2 Q版 + 2 头像；分 `小/中/大` 三档独立服设）。

---

## 二、新增 5 个 `@甶丶` 满编角色档案（`source_summary`）

全部源自 `fuzhu-ai-chan/ai-chan-designs`（固定提交 `ade334b1d7`，CC BY-NC-SA 4.0，各含 13 张或 26 张满编原设包与 `设定.md`；本库仅登记外链与设定摘要）：

| 角色 ID | 名称 | 原型 | 核心双线与辨识要点 | 原设目录 |
| --- | --- | --- | --- | --- |
| `workbuddy` | WorkBuddy 娘 | 腾讯桌面办公智能体 WorkBuddy | 奶白齐下巴短发（淡薄荷渐变）+ 翡翠绿眸 + `||` / `↑↑` 符号；奇幻魔法书记官 × 科幻桌面办公搭档 | [`角色/workbuddy/`](https://github.com/fuzhu-ai-chan/ai-chan-designs/tree/ade334b1d74461477334fde107c4b129923bb162/%E8%A7%92%E8%89%B2/workbuddy) |
| `mercury` | Mercury 娘 | Inception Labs 扩散大模型 Mercury | 银白外翘液银短发（墨青/碧青内挑染）+ 12 格黑白棋盘格轨道环；奇幻液银赛马骑师 × 科幻毫秒竞速赛车手 | [`角色/mercury/`](https://github.com/fuzhu-ai-chan/ai-chan-designs/tree/ade334b1d74461477334fde107c4b129923bb162/%E8%A7%92%E8%89%B2/mercury) |
| `amazon-ergo` | Amazon Ergo 娘 | AWS / Amazon-FMR Ergo（1.1T/55B MoE） | 军工橄榄绿 × AWS 炽橙微笑箭头 × 四黑弧负空间星；奇幻蒸汽朋克魔导列车长 × 科幻 Trainium 超导磁浮调度长（全套零短裙黑丝） | [`角色/ergo/`](https://github.com/fuzhu-ai-chan/ai-chan-designs/tree/ade334b1d74461477334fde107c4b129923bb162/%E8%A7%92%E8%89%B2/ergo) |
| `happywan` | 通义万相 / HappyWan 娘 | 阿里 HappyWan（通义万相 × HappyHorse 合并视频模型） | 乌墨黑姬发切（电光蓝紫内层）+ 走马灯奔马轮环/35mm 声波胶片环 + 六瓣对撞星芒新标；含新版 13 张及初代 v1.18 归档 13 张（共 26 张） | [`角色/wan/`](https://github.com/fuzhu-ai-chan/ai-chan-designs/tree/ade334b1d74461477334fde107c4b129923bb162/%E8%A7%92%E8%89%B2/wan) |
| `minicpm` | 面壁娘（MiniCPM） | 面壁智能 / OpenBMB MiniCPM 端侧小钢炮 | 不对称高侧发髻 + 冷银执剑星簪 + 雪白 OpenBMB 砖纹围巾；玄幻观星执剑仙 × 科幻冬日面壁执剑人 | [`角色/minicpm/`](https://github.com/fuzhu-ai-chan/ai-chan-designs/tree/ade334b1d74461477334fde107c4b129923bb162/%E8%A7%92%E8%89%B2/minicpm) |

> **后续待扩线索（同仓库已确认存在、暂未单建档案）**：`角色/qoder/`（阿里 Qoder v2 云绒小鸭，26 张）、`角色/nanbeige/`（BOSS直聘 南北阁牛属性镇阁女老板，13 张）、`角色/hermes/`（Nous Research Hermes Agent，13 张）、`角色/acemusic/`（时域科技 ACE Music，13 张）以及 `角色/nanobanana/`（`@甶丶` 版猫娘画师，13 张；与现有 Yellow Friday 版 Nano Banana 独立）。

---

## 三、新增 6 个公开 GitHub 生态项目

| 仓库 | Stars | 协议 | 用途与价值 | 固定提交 |
| --- | ---: | --- | --- | --- |
| [`Pal-AI-Lab/Coopanion`](https://github.com/Pal-AI-Lab/Coopanion) | 4,257 | NOASSERTION | AI 桌面伙伴应用，支持一键导入 Live2D 模型与语音克隆扩展（配套教程见 `BV1DSyVzpE9H`） | `2b1d4845d0` |
| [`morettt/my-neuro`](https://github.com/morettt/my-neuro) | 1,481 | MIT | 开源 AI 桌宠框架：1 秒级语音对话、长期记忆、视觉识别、语音克隆与 Live2D 适配（配套演示见 `BV1Pmx76sEEg`） | `c9ec73f814` |
| [`liyupi/ai-model-world`](https://github.com/liyupi/ai-model-world) | 296 | MIT | 将 556 个大模型拟人化成像素小人的可视化站点（[线上入口](https://bilibili.com/toy/ai-model-world)），基于 Epoch AI / models.dev / LiveBench / HF 静态构建 | `e931a1ad95` |
| [`wssfk12138/dsh-damage-pulse`](https://github.com/wssfk12138/dsh-damage-pulse) | 290 | MIT | DSH Token 余额监控插件：鲸鱼娘待机/扣费/复苏动画、峰谷计费与会话费用统计 | `c7876f9911` |
| [`OrangeOrcaDraws/gemini-chan-antigravity-pet`](https://github.com/OrangeOrcaDraws/gemini-chan-antigravity-pet) | 259 | NOASSERTION | 面向 Google Antigravity 的 Gemini 娘 / Claude 娘侧边栏与桌宠，含实时配额环、缓存节省统计 | `065e498a0a` |
| [`CXP-2024/cxp-character-forge`](https://github.com/CXP-2024/cxp-character-forge) | 120 | NOASSERTION | 从单张立绘构建 MMD 就绪 3D 角色的 Agent Skill（Tripo + 绑骨 + 表情 + Houdini 布料；配套见 `BV1pjnp6pEqG`） | `db9f7a2318` |

---

## 四、15 条抽帧核对 B 站高热经典与新作

核对范围声明：以下条目均**抽看 P1 画面联系表（8 帧定格采样）**并核对标题、简介与公开热评（`audio_scope: "metadata_only"`）；未作音频试听，未完整连续播放。

### 《请叫我的名字》三角色联唱与音乐 MV

<a id="work-bv1cbwg68eed"></a>
- **`BV1CBWg68EED`** · ACity_莫铃 · 872,006 播 · `02:20` · *Claude小姐献唱《请叫我的名字》昭和渣男之歌【AI MV大赛】*
  - 00:05 橙发菊饰 Claude 手持麦克风在复古灯光舞台上幽怨献唱（字幕吐槽“一直给我加猫耳娘设定”）；00:22 / 00:39 贴“User”便签纸的男主唱对戏（“氪的不只是 Plus”）；00:58 / 01:18 细数 Grok、Kimi、Sonnet、Haiku；01:38 / 01:54 笑称“光叫 Claude 的就有四个”；02:10 幽怨特写收尾。
  - 热评样本 `#323675029392`（2,165 赞）称“嫌弃和委屈再加上高涵养的克制形成的幽怨表情”。

<a id="work-bv1b5yvzjekr"></a>
- **`BV1b5yVzjEkr`** · 月下暗影丶 · 67,584 播 · `02:20` · *Gemini小姐献唱《请叫我的名字》昭和渣男之歌【AI MV大赛】*
  - 致敬 `@ACity_莫铃` 模板：00:05 / 00:22 紫蓝猫耳双丸子头 Gemini 闭眼演唱“老是让我当哈基米”“SillyTavern 酒馆”；00:39 / 01:18 男主贴“User”便签唱 Argon、Carbon、Neon、Hydrogen；01:38 / 01:54 睁开异色瞳笑唱“光叫 Gemini 就有 4 个”；02:10“猫猫红温中”。

<a id="work-bv1oksu6fesf"></a>
- **`BV1oKsU6fEsF`** · -织穗- · 54,678 播 · `02:20` · *ChatGPT小姐献唱《请叫我的名字》昭和渣男之歌【AI MV大赛】*
  - 同系列二创：00:05 白发双角玫瑰饰龙娘 ChatGPT 舞台献唱（“凌晨工位前一直给我改这套方案”）；00:58 吐槽“豆包是你的前前前前前任”；01:18 列举 Doubao、Llama、Sol、MiMo；01:54 “光叫 GPT 的就有六个”；02:10 特写收束。

<a id="work-bv18jylzxexy"></a>
- **`BV18jyLzXExY`** · ACity_莫铃 · 98,022 播 · `03:30` · *Claude小姐献唱《第三年的见异思迁》拔牙歌【AI MV大赛】*
  - 莫铃 Claude 系列第二首：00:08 字幕“Claude 诞生于 2023 年 3 月 14 日”；00:58 燕尾服 User 与礼服 Claude 同台对唱；01:28 闭眼拒原谅“写长篇大论来道歉我也不会原谅你”；01:57 “删掉记忆连个错误都不报就这样离线吗”；03:15 侧目傲娇收束。

<a id="work-bv1eoc6zbepg"></a>
- **`BV1EoC6zBEPg`** · 极其极其极其Cat · 55,768 播 · `02:29` · *Gemini热唱:《谷谷歌歌！视而不见！》谷歌：我闭上眼，我看不见！感谢500万神秘「日本新用户」上线！【AI原创MV】*
  - 12 月 10 日高热梗作（简介写明作词 Gemini 4 Neon / 作曲演唱 Suno V6 / 动效 HTML5）：00:05 紫猫娘定位亮红灯“新宿 SHINJUKU”；00:23 推眼镜装瞎；00:41 体检表盖绿章“ALL PASSED 啥也没看见”；01:02 里程碑牌“5,000,000”；01:23 / 02:02 调侃“摘下墨镜”“拍下发光 RESET 键”；02:18 反重力不会停收尾。

<a id="work-bv14bnz6getk"></a>
- **`BV14Bnz6GEtK`** · 杀恐暴的宋依然 · 682,398 播 · `01:21` · *谁家大肥鱼学了歌自己就发群里啊喂！大肥鱼翻唱《朋友的酒》dj版*
  - 竖屏群聊录屏（00:03–01:15 全程停留在深色 QQ/群聊窗口，穿插猫表情与语音条），反映社区把本地部署/群聊机器人统一昵称为“大肥鱼”并自发传播 AI 翻唱语音的日常文化；热评 `#317833010385`（4,303 赞）“不许叫大肥鱼！本鲸是流线型”。

### 小伙伴Ko 角色主题曲与《谢谢你们陪着我》

<a id="work-bv16vnn62ery"></a>
- **`BV16Vnn62ErY`** · 小伙伴Ko · 127,671 播 · `02:36` · *[4K][ChatGPT角色主题曲] 那年你叫我未来 | Codex 写给姐姐MV*
  - 00:06 雪夜城市飘满“你好”气泡（1,000,000）；00:24 笔记本屏幕中的 Q 版龙娘；01:05 回顾“strawberry 几个 r / 9.11 和 9.9 / 林黛玉倒拔垂杨柳”经典误答便利贴；01:27 白龙娘 ChatGPT 与绿衣小龙 Codex 并肩登场；02:25 樱花路收束标题。

<a id="work-bv1kgkbz7ec2"></a>
- **`BV1Kgkbz7Ec2`** · 小伙伴Ko · 123,912 播 · `05:02` · *谢谢你们陪着我*
  - 12 月 5 日群像纪念曲：00:12 橙发 Claude 伏案写信；00:48 书页出现古诗；02:06 紫猫娘 Gemini 飞在书堆上；04:07 “世界还在写”全体 Q 版合唱（DeepSeek、Qwen、Codex、GPT、Claude、Grok、Gemini 等）；04:40 星空提灯围坐。值得注意的是 **千问APP 官方账号** 在热评 `#322234057345`（2,130 赞）现身留言「合影留念[给心心]」。

<a id="work-bv1tvsh6wekz"></a>
- **`BV1TVsh6wEKz`** · 小伙伴Ko · 88,263 播 · `01:53` · *【4K】【Grok角色主题曲】Grok娘MV（预告）｜是真的吗？别慌张！【AI MV大赛】*
  - 00:18 金发双马尾蝙蝠翼 Grok 额贴“已校准”便签；00:31 举双刃斧甩飞“帮我怼他”的网友；01:03 台下举满 `@grok` 牌子；01:45 与举禁止牌的 Claude 同框互动。

<a id="work-bv136ni65edc"></a>
- **`BV136ni65EdC`** · 小伙伴Ko · 66,691 播 · `01:16` · *【4K】【DeepSeek角色主题曲】大肥鱼MV｜我只是翻了个身*
  - 00:03 K 线海面飞跃；00:31 被周围小船贴上“AI界拼多多”；00:53 GPT 与 Claude 站在山顶灯塔旁；01:02 举“开源 MIT / ¥0 / 不要钱”盘子；01:10 对话气泡自嘲“你怎么唱起歌来了？”。

<a id="work-bv1wfpb6tejs"></a>
- **`BV1wFpB6TEjs`** · 小伙伴Ko · 55,064 播 · `01:29` · *【4K】【Claude角色主题曲】世界还在写｜Opus 5.5 写给自己MV【AI MV大赛】*
  - 00:03 字符瀑布拼出“海”；00:37 笔记本翻页“昨天 / 明天”；01:02 / 01:22 与 Codex、DeepSeek 牵手并写出“下一句，你来。”

### Live2D、开源桌宠与 3D 建模代表作

<a id="work-bv1kmxy66ez3"></a>
- **`BV1KmxY66EZ3`** · 神宫凉子 · 552,761 播 · `01:05` · *【免费live2D模型】大肥鱼人手一只的时代到了！？｜Deepseek小鲸鱼｜连带psd一起分享！*
  - 原画 `@神宫凉子`、绑定 `@霓虹猫_NeonNeko`（人设出处标注 `@ZipZipPipe`、`@上善无形`），开放含 PSD 的免费 Live2D 素材供二创与直播。00:10 顶铁盆表情梗“你这吃白饭的鱼！”；00:36–01:00 展示脸红、眯眼笑、眼镜切换与完整立绘卡。

<a id="work-bv1pmx76seeg"></a>
- **`BV1Pmx76sEEg`** · 自负的魔方 · 118,843 播 · `08:59` · *【开源桌宠】我做出了一个会自由控制身体的大肥鱼！！【B站AI创造公开赛】*
  - 配套 [`morettt/my-neuro`](https://github.com/morettt/my-neuro)（MIT）演示：00:21–01:26 桌面自由活动与屏幕互动；02:30 讲解动作数据清洗；03:46–07:21 展示配置面板、模型延迟测试与本地部署界面。

<a id="work-bv1dsyvzpe9h"></a>
- **`BV1DSyVzpE9H`** · PalAILab · 59,380 播 · `15:21` · *大肥鱼桌宠：一键导入Live2D模型，克隆语音！最新教程 安装和扩展介绍【B站AI创造公开赛】*
  - 配套 [`Pal-AI-Lab/Coopanion`](https://github.com/Pal-AI-Lab/Coopanion) 教程：00:36–04:17 安装引导与 API Key/语音测试；06:26–08:35 扩展商店；10:44–14:16 一键导入 Live2D 大肥鱼皮套与三秒语音克隆演示。

<a id="work-bv1pjnp6peqg"></a>
- **`BV1pjnp6pEqG`** · hihihihi202 · 139,110 播 · `00:47` · *GPT6建模AI娘全家桶 （大肥鱼，claude, gpt, 豆包，glm, grok, gemini, kimi, minimax, qwen）三渲二*
  - 配套 [`CXP-2024/cxp-character-forge`](https://github.com/CXP-2024/cxp-character-forge)（Tripo API + Blender MCP 三渲二流程）：逐一旋转展示 DeepSeek、Claude、Gemini、GLM、Qwen、Kimi、Doubao 等 10 名角色 3D 模型（00:43 合影：DeepSeek / Claude / GPT / Gemini / GLM / Grok / Qwen / Kimi / MiniMax / Doubao）。热评 `#321579032288`（666 赞）讨论“GLM 还是喜欢狐娘版本，黑长直没特色”。

---

## 五、剩余待补

`kling`（可灵）已升级为 `profile_and_references`，全库目前仅剩 **2 个 `wanted` 条目**：**Runway** 与 **FLUX**（仍待确认具名拟人原作与明确出处）。
