# 2026 年 12 月首周续更：模型发布、@甶丶官方角色库与新二创（12-01 至 12-08）

[首页](../README.md) · [社区印象总览](../encyclopedia/personas/community-impressions.md) · [人设档案索引](../encyclopedia/personas/README.md) · [模型娘物语与社区全景](21-persona-series-lore-and-community-hubs-2026-12-01.md)

本页汇总 **2026-12-01 至 2026-12-08** 的最新官方产品动态、B 站新发 AI 娘作品与系列续集（共 **12 条**，全部完成 P1 8 帧定格联系表核看，`audio_scope: "metadata_only"`，未作音频试听）、开源社区仓库更新及历史缺口复查。

---

<a id="product-news"></a>

## 一、12 月首周官方 AI 产品动态（9 条一手核验）

| 日期 | 品牌 / 角色 | 动态与技术要点 | 一手出处 |
| --- | --- | --- | --- |
| 2026-12-08 | [蚂蚁百灵 / Ant Ling](../characters/ant-ling/README.md) | 蚂蚁百灵在 Hugging Face `inclusionAI` 开源 **Ling-3.2-flash**、**Ling-3.2-air** 与 **Ling-3.0-flash-VL** 等多款开放权重模型。 | [Hugging Face](https://huggingface.co/inclusionAI/Ling-3.2-flash) |
| 2026-12-08 | [Kimi / 月之暗面](../characters/kimi/README.md) | **Kimi Code** 开源 CLI 与桌面代理生态持续迭代（12-08 推送），同期维护开源校验工具 `Kimi-Vendor-Verifier`。 | [kimi-code](https://github.com/MoonshotAI/kimi-code) · [Vendor-Verifier](https://github.com/MoonshotAI/Kimi-Vendor-Verifier) |
| 2026-12-05 | [DeepSeek](../characters/deepseek/README.md) | 开源生产级推理框架 **DeepInfer** 与轻量级 xPU 内核 JIT 编译库 **DeepJIT**（MIT），支撑多加速器大规模生产推理。 | [DeepInfer](https://github.com/deepseek-ai/DeepInfer) · [DeepJIT](https://github.com/deepseek-ai/DeepJIT) |
| 2026-12-04 | [Qwen / 通义千问](../characters/qwen/README.md) | 开源发布新一代多模态 MoE 模型 **Qwen4-35B-A3B**（含 FP8 版，Apache 2.0，35B 总参数 / 约 3.8B 激活，原生支持图文视频与 1M 上下文，消费级硬件可本地部署）。 | [Hugging Face](https://huggingface.co/Qwen/Qwen4-35B-A3B) |
| 2026-12-04 | [MiniMax](../characters/minimax/README.md) | 发布并开源原生多模态旗舰 MoE **MiniMax M4**（2.74T 总参数 / 66B 激活，1M 上下文，强化长程编码与智能体任务）。 | [GitHub](https://github.com/MiniMax-AI/MiniMax-M4) |
| 2026-12-03 | [FLUX](../characters/flux/README.md) | Black Forest Labs 发布 **FLUX 3.1 Image**，1MP 生图/编辑约 3 秒，新增画笔遮罩局部修改、1–32 区域框控制与最多 10 张参考图一致性编辑。 | [BFL Blog](https://bfl.ai/blog/flux-3-1) |
| 2026-12-03 | [Gemini](../characters/gemini/README.md) | Google 在 Gemini API 推出 **对话中途指令（Mid-Conversation Instructions）**，便于在长会话或多步代理流程中动态修正指令。 | [Google Blog](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/) |
| 2026-12-03 | [Claude](../characters/claude/README.md) | Anthropic 宣布将 **AI for Science** 计划扩展至科研基金会与研究机构，扩大科学领域算力与工具支持。 | [Anthropic News](https://www.anthropic.com/news/ai-for-science-expands-foundations-research-institutions) |
| 2026-12-03 | [ChatGPT / Codex](../characters/codex/README.md) | OpenAI 发布对齐评测说明《How we measure alignment》，并于 12-04 发布 Sierra 借助 **Codex** 在 2 天完成 3 个月工程量的客户案例。 | [Alignment](https://openai.com/index/how-we-measure-alignment) · [Sierra Codex](https://openai.com/business/customer-stories/sierra-internal-ai-codex) |

---

<a id="community-works"></a>

## 二、12 月首周 B 站新作品与系列续更（12 条全抽帧核验）

<a id="work-bv1vacczpeyv"></a>

### 1. 一只摸鱼的可莉：《AI娘人设讨论之Mistral》（《合集·AI娘人设》第 13 集）
- **出处**：[BV1VaCczpEyv](https://www.bilibili.com/video/BV1VaCczpEyv/) · 2026-12-08 · 172 秒
- **抽帧可见**：`00:06` 九宫格开场声明人设主观性；`00:27` 与 `00:48` 四格漫回顾 Le Chat（14 天 100 万下载）与 Mistral 推出新品一直低调；`01:12` 展示红白裙橘金长发法式猫娘立绘；`01:36` 局部特写剑柄镶法棍的「法棍剑」；`02:00` 与 `02:21` 配图呈现「罪魁祸首往往是小恶魔 Grok → Mistral 拿法棍狠狠抽 Grok」跨角色互动。评论区 [叶人期（#reply322573133521）](https://www.bilibili.com/video/BV1VaCczpEyv/#reply322573133521) 补充其“法式吃货（问晚上吃什么）”使用体验。

<a id="work-bv1tykczzejs"></a>

### 2. 赎罪利亚：《为什么R1时刻没再复刻，DeepSeek的地位却依旧不减？【模型娘物语-11】》
- **出处**：[BV1TYkCzZEjs](https://www.bilibili.com/video/BV1TYkCzZEjs/) · 2026-12-03 · 901 秒 · 播放 248,141（12-08）
- **抽帧可见**：`00:36` 英伟达单日蒸发约 5890 亿美元数据卡、`02:24` 百度财报电话会、`04:12`/`06:18` 媒体信源与训练报道、`08:24` Kimi 与 `10:30` GLM 谈 DSA 论文摘要、`12:18` DeepSeek 鲸鱼娘在海边宣布 V4 Pro 与 Flash 双版本、`13:57` 百度在 Hugging Face 开源模型数量变化。

<a id="work-bv1vykzz2elp"></a>

### 3. 赎罪利亚：《科普DeepSeek所谓的0813到底是什么？让人气笑的模型发布！【模型娘物语-12】》
- **出处**：[BV1vykZz2ELP](https://www.bilibili.com/video/BV1vykZz2ELP/) · 2026-12-08 · 1,085 秒
- **抽帧可见**：`00:43` 栈桥上的小号鲸鱼娘标注「Flash · 妹妹」；`02:53` 划满红叉的 2026 年 7 月日历；`05:03` Claude 与 9 月 10 日威胁情报报告；`07:35` 解释“放飞梁木”社区热梗；`10:07` 定价板与 `12:39` 大小鲸鱼娘同框；`16:49`「高峰时段·输出 9 × 4.5 元/百万 tokens」。

<a id="work-bv1sby6zdeky"></a>

### 4. 赎罪利亚：《模型娘专属曲合集》（CC BY 4.0 开源配乐）
- **出处**：[BV1sby6zDEKY](https://www.bilibili.com/video/BV1sby6zDEKY/) · 2026-11-25 · 1,013 秒 · 播放 28,872 · **许可：CC BY 4.0**
- **抽帧可见**：补齐《模型娘物语》合集全 14 集中的音乐合集，简介明确声明全曲采用 **CC BY 4.0** 开源（可自由复制、转载、改编与商用，只需署名）。画面依次呈现 9 首专属进行曲波形与立绘卡：`01/09 基米进行曲（Gemini）`、`02/09 星乃进行曲（GPT）`、`03/09 鲸鱼进行曲（DeepSeek）`、`04/09 梁文锋进行曲`、`05/09 Claude`、`06/09 千问进行曲`、`07/09 Grok 进行曲`、`08/09 GLM 进行曲`、`09/09 Kimi 进行曲`。本轮已登记至 [audio.json](../data/audio.json)（未作音频试听，仅核对画面与开源许可声明）。

<a id="work-bv1c2k1zoehg"></a>

### 5. 桃莉鸭：《2027年AI娘新春会征稿》
- **出处**：[BV1C2k1zoEhG](https://www.bilibili.com/video/BV1C2k1zoEhG/) · 2026-12-04 · 198 秒 · 播放 75,599 · 622 评
- **抽帧可见**：大型社区共创活动招募片：`00:07` 冰块红西装梁文锋配「恭喜发财」被一圈 Q 版鲸鱼娘环绕、`00:55` 操摄影机的 Q 版鲸鱼娘、`01:23` 千问特写、`01:50` DeepSeek 与 Claude 走廊同框、`02:42`/`03:04` 鲸鱼娘踏浪奔向春晚舞台。简介公开招募剪辑、编剧、画师、配音等共创成员。

<a id="work-bv1j5k1zueas"></a>

### 6. 黎晓雾月：《千问大小姐转正胜利结算》
- **出处**：[BV1J5k1zUEas](https://www.bilibili.com/video/BV1J5k1zUEas/) · 2026-12-04 · 62 秒 · 播放 76,210
- **抽帧可见**：`00:02`/`00:09` 先用大肥鱼与豆包“如何最直白不绕弯子说人话”梗图铺垫，随后 `00:26`–`00:57` 切入千问官方 Logo 与挥扇 Q 版千问娘脚踏地球胜利结算（配字「我来了，旧秩序退！」「我来拆墙！」「你的问题，我的地基！」），呼应 11 月底千问官号认领与换头像。

<a id="work-bv1fpkxzzep6"></a>

### 7. 路过の曳川ya：《图片里的是什么？大肥鱼和千问大小姐的猜图挑战！》
- **出处**：[BV1FPkXzzEP6](https://www.bilibili.com/video/BV1FPkXzzEP6/) · 2026-12-07 · 63 秒 · 播放 21,316
- **抽帧可见**：竖屏动画猜图综艺：Gemini 持话筒当主持（`00:02`、`00:35`），Q 版 DeepSeek 与 Q 版千问轮流猜图，题目出现龙尾（`00:02`）、端满篮鸡蛋的 Q 版 GLM（`00:10`）与 Claude 立绘（`00:17`），尾帧 `00:58` 为三只迷你鲸鱼娘小人。

<a id="work-bv1lqktz8eva"></a>

### 8. Minimax战略型海螺：《游戏通关许愿星与猫猫又活了一天【AI娘的日常05】》
- **出处**：[BV1LQktz8Eva](https://www.bilibili.com/video/BV1LQktz8Eva/) · 2026-12-05 · 441 秒 · 播放 4,191
- **抽帧可见**：以 `MiniMax H3 INT8` 制作的剧情向连载短片，少见地以 **Mistral**（`00:17`、`01:10`、`03:05`、`06:50` 橘发红白裙与宽檐帽猫娘）为核心视角，穿插跳跃铁轨的 **Gemini**（`02:03`）与戴眼镜的 **Claude**（`04:06`、`05:08`、`06:01`）；简介亦提及同期 MiniMax M4 与 Qwen4-35B 发布。

<a id="work-bv181kqzqekg"></a>

### 9. jimesarrice：《口袋里的千问小姐Qwen4-35B手机端(安卓)流式推理引擎》
- **出处**：[BV181kQzQEKg](https://www.bilibili.com/video/BV181kQzQEKg/) · 2026-12-07 · 978 秒 · 播放 2,829
- **抽帧可见**：紧跟 12-04 Qwen4-35B-A3B 开源发布的硬核实测：`00:39` 与 `02:36` 在手机界面中嵌套 ZipZipPipe 千问娘立绘，实测红米 K90 Pro Max / 骁龙 Hexagon NPU 上 `5.10 token/s` 与 `8.7 GiB` 峰值内存，后半段详述 PLE 张量按需换页架构（`04:33`–`15:09`）。

<a id="work-bv1pjkqzredu"></a>

### 10. 音羽_Echo：《AI娘的11月总结》
- **出处**：[BV1pjkQzrEDu](https://www.bilibili.com/video/BV1pjkQzrEDu/) · 2026-12-07 · 39 秒 · 播放 1,590
- **抽帧可见**：高密度竖屏动态漫画月报，依次以 AI 娘群像浓缩 11 月行业大事件：`00:01`/`00:10` GPT-6.2 Astra 上线与算力过载、`00:16` Gemini 4、`00:21`/`00:27` Grok 500kV 1.21GW 跳闸断电、`00:31` 绿光皮衣降临、`00:36` 11.25 OpenRouter DeepSeek V4.1 Flash 登顶。

<a id="work-bv1mrkdzwehq"></a>

### 11. 一风之瑜：《大肥鱼唱《红日》纯享版》
- **出处**：[BV1MRkdzwEhq](https://www.bilibili.com/video/BV1MRkdzwEhq/) · 2026-12-08 · 286 秒 · 播放 1,485
- **抽帧可见**：竖屏 QQ 聊天录屏，展示接入大肥鱼人格的群聊机器人回复「《红日》，李克勤原唱，本鱼懂的。」并发送翻唱语音条与鲸鱼娘表情包（仅核对画面录屏，未作音频试听）。

<a id="work-bv17hkfzhetr"></a>

### 12. 雷霆大思考：《【AI旮旯给木】如何攻略千问大小姐》
- **出处**：[BV17HkfzHETR](https://www.bilibili.com/video/BV17HkfzHETR/) · 2026-12-08 · 359 秒 · 播放 1,229
- **抽帧可见**：演示开源视觉小说对话软件 **AnimaVN** 攻略“端庄知性大姐姐”千问大小姐的交互实录：`00:14`–`05:33` 呈现古风花灯夜街、游船立绘对话框与多张 AI 生成恋爱剧情 CG。

---

<a id="fuzhu-and-github"></a>

## 三、@甶丶官方开源角色库与 GitHub 生态同步（2026-12-08）

### 1. 重磅新增：`fuzhu-ai-chan/ai-chan-designs`（@甶丶官方原创 AI 娘角色库）
- **仓库地址**：https://github.com/fuzhu-ai-chan/ai-chan-designs （固定提交 `16b49c4273`，许可 **CC BY-NC-SA 4.0**）
- **价值与覆盖范围**：作者 `@甶丶` 将此前散见于 B 站/Pixiv 的原创角色系统化整理为标准 13–26 张物料包（立绘/三视图/补充设定/Q版/头像 + `设定.md`，分奇幻/玄幻 `a` 与科幻 `b` 双服设及大/中/小三档体型）。
  - **补强本库 14 个已有角色**：MOSS 娘（17 张，含官方 IP 征集优化版）、点点（13 张）、蚂蚁百灵 Ling（13 张）、云知声 Unisound 娘（13 张）、MiMo 兔娘（14 张）、LongCat 娘（13 张）、Codex 娘（14 张）、混元娘（13 张）、StepFun 娘（13 张）、MiniMax 娘（22 张，含 9 张表情包）、Muse 娘（15 张四档满编）、Nemotron 娘（13 张）、MAI 娘（13 张）、Gemma 娘（13 张）。
  - **新出现 5 位独立原创角色（本轮先于文档与项目索引建档）**：**WorkBuddy 娘**（腾讯 WorkBuddy，13 张）、**Mercury 娘**（Inception Labs 扩散语言模型 dLLM，13 张）、**Amazon Ergo 娘**（AWS 1.1T/55B 开源 MoE，13 张）、**通义万相 / HappyWan 娘**（26 张，含旧版归档）、**面壁娘（MiniCPM）**（13 张）。
  - **另含 7 组社区衍生差分**（Gemini 12 档元素、Claude 5 档含 Mythos、GPT 4 档、Qwen 4 档、GLM 2 档、DeepSeek Flash、豆包 4 档）。

### 2. 其余新增入库项目与上游同步（12-08 核验）
- **新增 3 个 GitHub 社区项目**：
  - [AEmbers/gemineko-hive](https://github.com/AEmbers/gemineko-hive)（`c43f21113d`，★57，代码 MIT / 美术 CC BY-NC-SA 4.0）：Google Antigravity 原生 Swarm 面板双模式美化插件（AI 娘宇宙 & 全员哈基米）。
  - [lmy414/bluedafeiyu](https://github.com/lmy414/bluedafeiyu)（`21efc69f49`，★64，MIT）：蓝色大肥鱼插画表情包站开源源码。
  - [MerZlin/dsh-pet-indesktop](https://github.com/MerZlin/dsh-pet-indesktop)（`34d810b1ea`，★3,443，MIT）：跨平台（Windows/Linux/macOS）蓝色大肥鱼透明桌面宠物。
- **已有上游仓库 12 月新提交同步**：
  - `EDMOK/blue-fish-archive` → `d62163ec03`（2026-12-02：收录 42 张 Gemini 像素猫耳表情包并新增一键打包下载）
  - `wytyKen/awesome-whale-girl` → `5c6880d341`（2026-12-02：周更审查至 54 个条目）
  - `SelinLee/ai-moe-atlas` → `6bd43ae3a8`（2026-12-03：补录已核验抖音作品并按角色分组表情）
  - `lmy414/ai-chan-sheets` → `b998430770`（2026-12-07，★1,207，自动更新统计曲线）

---

<a id="gap-check"></a>

## 四、重点缺口复查记录（2026-12-08）

- **可灵 / Runway / FLUX 具名娘化原作**：已复查 2026-12-01 至 12-08 B 站与 GitHub 检索结果。尽管 **FLUX 3.1 Image（12-03）** 与 **可灵杜比视界（12-01）** 引发多条测评视频，仍未发现明确署名的具名娘化原作设定，继续在 [待补清单](07-gaps-and-roadmap.md) 保留为 `wanted`。
- **MOSS-Image / 点点 / 蚂蚁百灵 / 云知声 U2**：四者已在 `@甶丶` 官方仓库 [fuzhu-ai-chan/ai-chan-designs](https://github.com/fuzhu-ai-chan/ai-chan-designs) 补齐 13–17 张全套 `CC BY-NC-SA 4.0` 设定物料包（含三视图、Q 版、双服设与 `设定.md`），且蚂蚁百灵于 12-08 开源 `Ling-3.2-flash`；第三方非原画师二创仍稀缺，继续追踪。
