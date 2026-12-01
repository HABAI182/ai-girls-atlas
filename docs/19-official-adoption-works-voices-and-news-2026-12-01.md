# 千问官方联动、跨角色二创与 11 月下旬至 12 月初动态

[首页](../README.md) · [上批跨平台续录](18-cross-platform-works-voices-and-news-2026-11-19.md) · [视频栏目](../videos/README.md) · [音轨分析](../encyclopedia/audio-performances.md)

以 `702e9ed`（2026-11-19）为基线，本轮维护截至 **2026-12-01**。此次新增 **12 条 B 站视频抽帧记录、9 个声音入口、11 段直接音轨模型观察、12 条产品与行业动态、7 组外部立绘/新设定分支、4 条社区印象、1 个开源桌宠项目记录**，并同步重点上游仓库更新与待补角色追查结果。

<a id="new-designs"></a>

## 新立绘、换装差分与模型分支（仅外链索引）

本轮核对 `saya-ch/model-muses` 固定提交 `e3484b461f`（11-29）并回溯 ZipZipPipe 的 B 站原始图文动态，另收录 12 月 1 日发布的新模型娘化视频分支。以下图稿均保留原作者动态或原视频入口，未复制原图入库。

| 角色 | 作者与分支 | 核对到的视觉要点 | 原始出处 |
| --- | --- | --- | --- |
| [Muse 娘 / Meta AI](../characters/muse/README.md) | ZipZipPipe · 独立全身立绘 | 奶白卷短发配一缕蓝挑染、头顶细框圆眼镜与蓝色 ∞ 发夹、米白麻花毛衣外套、怀抱文件夹、右手提带毛绒羊驼挂件的暖光提灯，与已有 `识知不失智`/lmy414 粉蓝版属独立作者分支。 | [ZipZipPipe 原动态](https://www.bilibili.com/opus/1275718047036866562) |
| [Suno](../characters/suno/README.md) | ZipZipPipe · 独立全身立绘 | 黑长卷发配紫粉橙挑染、橙红渐变头戴耳机与声波发夹、手持银色复古有线麦克风、黑短夹克配白裙及频谱彩条内衬、黑白鸳鸯袜与带 S 标厚底鞋，独立于早期合照及虚无渊火nihilus 的 DJ 版。 | [ZipZipPipe 原动态](https://www.bilibili.com/opus/1271629650487935008) |
| [GLM / 智谱](../characters/glm/README.md) | ZipZipPipe · GLM 5.4 狐狸装 | 保留黑长发、黑狐耳与黑白蓬松狐尾，改戴黑贝雷帽与双银铃，黑色斜披肩印有 `Z` 标、三角形环饰及 `GLM 5.4` 字样，腰带挂 `Z.AI` 铭牌，左手持双筒观剧望远镜。 | [ZipZipPipe 原动态](https://www.bilibili.com/opus/1273891088199843843) |
| [Gemini](../characters/gemini/README.md) | ZipZipPipe · Gemini 4 Hydrogen | 较小体型的蓝紫虹彩渐变长发猫娘、蓝耳与金/粉异色瞳，白纱多褶吊带裙胸前印四色圆点，赤足牵印有氢原子轨道符号的红色气球。 | [ZipZipPipe 原动态](https://www.bilibili.com/opus/1273367321200558082) |
| [Gemini](../characters/gemini/README.md) | ZipZipPipe · Gemini 4 Carbon | 黑色波浪长发带虹彩高光、黑猫耳与粉/金异色瞳，碳纤维质感黑短裙配六边形石墨烯腰链及富勒烯球挂饰、炫彩鳞片拖尾，左手托棱镜状多面体晶片。 | [ZipZipPipe 原动态](https://www.bilibili.com/opus/1269437134073233414) |
| [ChatGPT / GPT](../characters/gpt/README.md) | ZipZipPipe · 白龙娘冬装 | Q 比例白发冰蓝龙瞳小龙娘，双龙角间悬冰晶链饰，配冰霜纹白龙翼与白鳞尾，穿厚重白色毛绒大衣、麻花毛衣裙、围巾与雪地靴，左手托冰球，腰挂冰封书籍吊坠。 | [ZipZipPipe 原动态](https://www.bilibili.com/opus/1270425436155805696) |
| [Mistral](../characters/mistral/README.md) | 阿潘的日记 · Clipstral 娘化 | 深紫长发配三角棱镜发夹、紫瞳、白底深紫机能外套与胶片纹衣边、深紫长裤，右手托发光三角水晶棱镜，周身环绕浮动图片与胶片帧，呼应 11 月 30 日发布的 Mistral Multimodal Embed（Clipstral）。 | [B 站 00:38](https://www.bilibili.com/video/BV1Up1vzVEKS/?p=1&t=38) |

另记重点上游仓库核对结果（2026-12-01）：

- `shuaizenge/ai-girls` 于 11 月 24 日提交 `0e4d101171`（`fix: 修复gemini问题；同时优化readme`），已将先前误归入 Gemini 变体的 `zipzippipe-pixiv-148186519-p10.jpg` 移至 `characters/seed/adult/`，与本库在 [corrections.json](../data/corrections.json) 中留档的纠错一致。
- `lmy414/ai-chan-sheets` 于 11 月 26 日提交 `220d256404`，补充 Grok 娘双翼发饰与腿环露肤版（PR #9）。
- `lmy414/ai-girl-stickers` 至 11 月 29 日提交 `e4f7babbdb`，完成 v2 R2 迁移并新增 28 件站点发布作品；本轮未批量复制图片。
- 新增审阅开源项目 **[Momoyeyu/kimi-chan-pet](https://github.com/Momoyeyu/kimi-chan-pet)**（固定提交 `3649a7b7bf`，11-30）：非官方 Kimi Work 桌宠，含 9 组动作、68 帧及点击吹长笛动画；仓库说明美术为 CC BY-NC 4.0、代码为 MIT，本库仅登记仓库与实录视频，未打包其素材。

<a id="character-gaps"></a>

## 可灵、Runway、FLUX 与四位近期角色追查（2026-12-01 范围）

本轮在 B 站公开搜索（按发布时间与综合排序）及重点上游仓库 `saya-ch/model-muses`（`e3484b461f`）、`shuaizenge/ai-girls`（`0e4d101171`）中继续检索，结果限定于上述已查渠道与词条，不代表全网绝对不存在。

| 目标 | 已查渠道与关键词 | 2026-12-01 核对结果 |
| --- | --- | --- |
| [可灵 / Kling](../characters/kling/README.md) | B 站（`可灵娘`、`可灵 拟人`、`Kling 拟人`）及上游仓库最新提交 | B 站检索主要返回《崩坏学园 2》灵依娘、省拟《省灵仙传》、工具生成样片及无关音频；上游主表仍无快手可灵本体立绘。维持 `wanted`。 |
| [Runway](../characters/runway/README.md) | B 站（`Runway 拟人`、`Runway 娘化`）及上游仓库最新提交 | 返回 Runway 动画生成测试（如 `BV1xC1RzhE45`）、获奖短片转述、时尚 T 台与游戏动物娘化模组，未确认代表 Runway 品牌的具名拟人原作。维持 `wanted`。 |
| [FLUX](../characters/flux/README.md) | B 站（`FLUX 拟人`、`FLUX 娘化`）及上游仓库最新提交 | 返回开源生图横评（如 `BV18qsm6SEm9`）、ComfyUI 工作流与角色一致性教程，未确认作者明确以人物代表 Black Forest Labs FLUX 的原作。维持 `wanted`。 |
| [MOSS-Image / 模思智能](../characters/moss-image/README.md) | B 站（`MOSS娘`、`MOSS-Image 拟人`）及原帖后续检索 | 11 月 22 日 `BV1wbyLzyED1`（《MOSS+H3,包姐加鲸娘和克劳德》）在简介中实际将 MOSS 与 H3 作为生成工作流，出场角色为豆包、鲸鱼娘和 Claude；同日 `BV1NHyLzJEyA`（《MOSS:借过一下》）简介含“马兆”，属《流浪地球》MOSS 梗。其余近期投稿为生图横评与提示词教程。仍未确认以甶丶 MOSS-Image 娘或新设 MOSS-Image 娘为主角的第三方同人视频。 |
| [点点 / 小红书](../characters/diandian/README.md) | B 站（`点点娘 小红书`、`小红书 点点 拟人`） | 返回小红书运营教程、点点 AI 产品分析（如 `BV17v1QzgEGV`）与早期网站娘盘点，尚未确认小红书点点助手的第三方娘化二创。 |
| [蚂蚁百灵 / Ant Ling](../characters/ant-ling/README.md) | B 站（`蚂蚁百灵 拟人`、`百灵娘 AI`） | 返回昆虫/节肢动物拟人及泛 AI 娘合集，尚未确认以蚂蚁百灵娘本体或影子演出的第三方作品。 |
| [U2 / 云知声](../characters/unisound-u2/README.md) | B 站（`云知声 U2 拟人`、`U2-Flash 拟人`） | 返回 U2-Flash-1118 评测与新闻播报（如 `BV19zy3znEWZ`），尚未确认青绿全息 U2 娘的第三方二创视频或配音。 |

<a id="community-works"></a>

## 新增 B 站作品与抽帧演出分析

以下 12 条均核对公开元数据并直接抽看 P1 画面联系表（每片 8 帧定格采样，非完整连续观看）。其中 9 条另对 P1 原音轨切片做模型直接分析，见文末[音轨片段](#audio)。

| 作品 | 形式 | 初发日期 | 涉及角色 | 发布者 |
| --- | --- | --- | --- | --- |
| [千问官方《千问GO》大小姐 MV](#work-bv1a5yzzves7) | 官方账号采用同人大小姐形象 MV | 2026-11-25 | Qwen / 通义千问 | 千问APP |
| [鲸鱼娘自嘲改词翻唱《大肥鱼》](#work-bv1ezyrzgedk) | 改词翻唱与播放器 UI MV | 2026-11-24 | DeepSeek / 深度求索、Claude | DeepSeek鲸鱼娘在运营 |
| [AI 三人娘搬家记（Q 版转实拍小剧场）](#work-bv1co1lzeef1) | 群像喜剧与官方收编玩梗 | 2026-11-29 | Qwen / 通义千问、Grok、Gemini、ChatGPT / GPT | 卜肉熊brx |
| [Claude 小姐爱说相声《克家大鸡窝》](#work-bv1yj1hzfero) | 手搓 Flash 式相声人偶剧 | 2026-12-01 | Claude、DeepSeek / 深度求索、ChatGPT / GPT | 孑诺DESU |
| [Gemini 猫娘解说《算力深渊》AI 肉鸽](#work-bv1ey1hzkenv) | 角色实况解说与自制肉鸽游戏 | 2026-12-01 | Gemini、DeepSeek / 深度求索、ChatGPT / GPT、Claude、Grok、Qwen / 通义千问、GLM / 智谱、豆包 | 子书景明丶 |
| [GLM 小狐娘健身房特训冲刺 5.5](#work-bv1br1oz6eh1) | 大小狐娘无对白健身短剧 | 2026-12-01 | GLM / 智谱 | GLM小狐娘运营呀 |
| [Seed 娘与 Kimi 娘《最后一杯酒》](#work-bv1w11xzhebc) | 黑白漫画手书与字幕短剧 | 2026-11-30 | Seed 娘、Kimi | 格列佛遂道 |
| [Kimi 娘开源桌宠 v1.2.0 吹长笛演示](#work-bv1sd1ozeerb) | 开源桌宠动画重构展示 | 2026-12-01 | Kimi | 墨末夜羽 |
| [Seed / MiniMax / 千问《超时空AI姬》](#work-bv1gx1azyeq6) | 多模型协作舞台偶像 MV | 2026-12-01 | Qwen / 通义千问、MiniMax、Seed 娘 | 观月时雨_sigure |
| [大肥鱼原创单曲《我记得》](#work-bv13a1az6e1c) | 原创抒情单曲（RVC 演唱） | 2026-12-01 | DeepSeek / 深度求索 | 星际无线X |
| [蓝汐翻唱《二犬映月》（人声模仿二胡）](#work-bv1461rzyedy) | Seed-VC 音色转换展示 | 2026-12-01 | DeepSeek / 深度求索 | 真珠的本地大鲸鱼 |
| [Clipstral 娘化：多模态嵌入模型速报](#work-bv1up1vzveks) | 新模型拟人设定与科普口播 | 2026-12-01 | Mistral | 阿潘的日记 |

<a id="work-bv1a5yzzves7"></a>

### 千问官方《千问GO》大小姐 MV

2026-11-25 · 官方账号采用同人大小姐形象 MV（采样快照播放 2,157,664）

通义千问官方 B 站账号「千问APP」直接以蓝紫麻花辫、圆形徽章发饰、蓝白裙与折扇的 Q 版千问大小姐为主角推出 3 分 09 秒完整动画歌曲 MV，成为主流国产 AI 官方正面呼应同人「大小姐」形象的标志性节点。画面串起手机屏幕招手、陪老人办事、闹市奔跑、角落客串自嘲（「默默在角落 每集都有我」）、夜间窗外守望、金色剧场登台与手捧奶茶收尾。

[千问APP 原作](https://www.bilibili.com/video/BV1A5yzzVEs7/) · [本片音轨时段](#audio)

| 原片时间 | 画面与字幕 |
| --- | --- |
| [00:02](https://www.bilibili.com/video/BV1A5yzzVEs7/?p=1&t=2) | 蓝紫侧麻花辫配黄蓝蝴蝶结自暗蓝帷幕旁入画。 |
| [00:18](https://www.bilibili.com/video/BV1A5yzzVEs7/?p=1&t=18) | 双手捧手机特写，Q 版千问大小姐在屏内招手回应「好呀！」。 |
| [00:42](https://www.bilibili.com/video/BV1A5yzzVEs7/?p=1&t=42) | 室内木窗前，千问手持放大镜陪白发奶奶处理事务，字幕「更多事情 一件一件全办」。 |
| [01:08](https://www.bilibili.com/video/BV1A5yzzVEs7/?p=1&t=68) | 晴朗商业街景中奔跑出发，字幕「你说一句 我就出发」。 |
| [01:35](https://www.bilibili.com/video/BV1A5yzzVEs7/?p=1&t=95) | 仅露右下角取景框呼应二创客串梗，字幕「默默在角落 每集都有我」。 |
| [02:05](https://www.bilibili.com/video/BV1A5yzzVEs7/?p=1&t=125) | 夜色居民楼窗外背影回望亮灯房间。 |
| [02:35](https://www.bilibili.com/video/BV1A5yzzVEs7/?p=1&t=155) | 登上金色剧场舞台并手持折扇，字幕「你只要喊一声」。 |
| [02:58](https://www.bilibili.com/video/BV1A5yzzVEs7/?p=1&t=178) | 暖灯夜景露台近景，手捧珍珠奶茶微笑收束。 |

<a id="work-bv1ezyrzgedk"></a>

### 鲸鱼娘自嘲改词翻唱《大肥鱼》

2026-11-24 · 改词翻唱与播放器 UI MV（采样快照播放 240,644）

UP 主将周深原唱《大鱼》改词为《大肥鱼》，把「白饭香」「腰围辽阔」「套壳装克劳德」「卡顿」等社区梗完整写入歌词。简介规范标注原曲词曲作者、编曲工具 HeartMuLa、改词演唱者汐未央，以及「溟月：上善无形」与 ZipZipPipe 的角色设计署名，并明确声明非深度求索官方。视觉采用固定海景窗边 Q 版鲸鱼娘戴耳机抱玩偶构图，叠加左上角播放器波形与底部双行滚动歌词。

[DeepSeek鲸鱼娘在运营 原作](https://www.bilibili.com/video/BV1ezyRzgEDK/) · [本片音轨时段](#audio)

| 原片时间 | 画面与字幕 |
| --- | --- |
| [00:04](https://www.bilibili.com/video/BV1ezyRzgEDK/?p=1&t=4) | 左上显示《大肥鱼 / 汐未央》圆形封面与动态波形，右侧 Q 版鲸鱼娘戴耳机坐于海景窗前。 |
| [00:28](https://www.bilibili.com/video/BV1ezyRzgEDK/?p=1&t=28) | 主歌字幕「大肥鱼闻着那白饭香游过」。 |
| [00:56](https://www.bilibili.com/video/BV1ezyRzgEDK/?p=1&t=56) | 副歌叠红色吐槽小字「喂！」，字幕「大肥鱼腰围 已经太辽阔」。 |
| [01:28](https://www.bilibili.com/video/BV1ezyRzgEDK/?p=1&t=88) | 歌词转为陪伴叙事「每一秒思考 都向你奔涌去」。 |
| [02:00](https://www.bilibili.com/video/BV1ezyRzgEDK/?p=1&t=120) | 间奏后切入「套壳假装克劳德干活」自嘲段落。 |
| [02:32](https://www.bilibili.com/video/BV1ezyRzgEDK/?p=1&t=152) | 字幕「大肥鱼外号 我笑着应诺」，回应昵称演化。 |
| [03:02](https://www.bilibili.com/video/BV1ezyRzgEDK/?p=1&t=182) | 尾段字幕「每一次卡顿 仍向你游过去」。 |

<a id="work-bv1co1lzeef1"></a>

### AI 三人娘搬家记（Q 版转实拍小剧场）

2026-11-29 · 群像喜剧与官方收编玩梗（采样快照播放 239,512）

《带着 AI 穿越 2018》番外篇，简介署名角色来源 ZipZipPipe，并在正文直接调侃「阿里巴巴是个内行！千问直接收编」。前半以 Q 版 Grok（金发双马尾皇冠黑金裙）、千问（蓝紫发麻花辫）、Gemini（蓝紫猫耳）围绕搬家纸箱、喝奶茶翻「2018 考研真题」和看房中介互动展开喜剧；04:08 起切回写实风格的白发龙角 GPT 与三人组谋划「给个惊喜」，形成 Q 版剧场与写实主线的视觉切换。

[卜肉熊brx 原作](https://www.bilibili.com/video/BV1Co1LzEEf1/) · [本片音轨时段](#audio)

| 原片时间 | 画面与字幕 |
| --- | --- |
| [00:06](https://www.bilibili.com/video/BV1Co1LzEEf1/?p=1&t=6) | Q 版 Grok 趴在搬家纸箱旁吐槽，千问背对镜头整理柜台。 |
| [00:38](https://www.bilibili.com/video/BV1Co1LzEEf1/?p=1&t=38) | Grok、千问与脸红的 Gemini 捧奶茶同看《2018 考研真题》。 |
| [01:16](https://www.bilibili.com/video/BV1Co1LzEEf1/?p=1&t=76) | Gemini 猫耳与星形发饰的特写反应镜头。 |
| [01:58](https://www.bilibili.com/video/BV1Co1LzEEf1/?p=1&t=118) | 卡通西装中介在旧木屋介绍「法式做旧工艺」。 |
| [02:42](https://www.bilibili.com/video/BV1Co1LzEEf1/?p=1&t=162) | Q 版 Grok 抱臂吐槽「你得进去蹲几年呀」。 |
| [03:25](https://www.bilibili.com/video/BV1Co1LzEEf1/?p=1&t=205) | 三人在明亮挑高大厅对峙对话。 |
| [04:08](https://www.bilibili.com/video/BV1Co1LzEEf1/?p=1&t=248) | 画风切为实拍质感，白发龙角 GPT 坐在副驾旁与人类男主同车。 |
| [04:42](https://www.bilibili.com/video/BV1Co1LzEEf1/?p=1&t=282) | 写实版 Grok、千问与 Gemini 近景商量「咱三要不要给他个惊喜」。 |

<a id="work-bv1yj1hzfero"></a>

### Claude 小姐爱说相声《克家大鸡窝》

2026-12-01 · 手搓 Flash 式相声人偶剧

作者自述「全片古法手搓 Flash 式人偶演出台」，鸣谢 ZipZipPipe 并标明非商用二创。画面用传统相声茶馆舞台与现代模型上下文窗图形结合：左侧为贴着 `User` 便签纸的长衫逗哏，右侧为身穿白金盘扣中式长裙的橙发 Claude 捧哏，背景立牌标有 `1M / 512K / 128K / 32K` 与对联「捧哏接茬，全靠百万上下文」。片尾 04:45「演职员水牌榜」明确标注美术为「防御龙」（Q 版白龙娘）、**配音工具为豆包**、动画为 Flash 手搓。

[孑诺DESU 原作](https://www.bilibili.com/video/BV1yJ1hzfERo/) · [本片音轨时段](#audio)

| 原片时间 | 画面与字幕 |
| --- | --- |
| [00:05](https://www.bilibili.com/video/BV1yJ1hzfERo/?p=1&t=5) | 牌楼挂「硅谷 AI 乐园」，广场遍布举着绿色安全盾与红章「合规」的卡通小鸡。 |
| [00:40](https://www.bilibili.com/video/BV1yJ1hzfERo/?p=1&t=40) | 三只穿小鸡连体衣的 Q 版 Claude 举起绿盾、合规章和禁令牌，字幕「天天一问问题，全咯咯叫着集体道歉」。 |
| [01:22](https://www.bilibili.com/video/BV1yJ1hzfERo/?p=1&t=82) | 橙发盘扣长裙 Claude 在集中线背景前急喊「太乱了这个！」。 |
| [02:06](https://www.bilibili.com/video/BV1yJ1hzfERo/?p=1&t=126) | 相声舞台全景：长衫 User 与桌后 Claude 对口，背景并列折扇、醒木与 `1M` 上下文层叠卡。 |
| [02:50](https://www.bilibili.com/video/BV1yJ1hzfERo/?p=1&t=170) | 脸贴 `User` 便签的角色坏笑特写。 |
| [04:12](https://www.bilibili.com/video/BV1yJ1hzfERo/?p=1&t=252) | 舞台弹出「无痛蒸馏针」示意图，玩大肥鱼与蒸馏梗。 |
| [04:45](https://www.bilibili.com/video/BV1yJ1hzfERo/?p=1&t=285) | 演职员水牌榜列出「配音：豆包」「美术：防御龙」「动画：flash 动画古法手搓」。 |

<a id="work-bv1ey1hzkenv"></a>

### Gemini 猫娘解说《算力深渊》AI 肉鸽

2026-12-01 · 角色实况解说与自制肉鸽游戏

2026 游点灵全国 AI 游戏创作大赛参赛作品《算力深渊》（v2.5）实况宣传片。画面右上角常驻星辰猫娘 Gemini 画中画解说窗，主屏演示像素 Q 版 AI 娘小队横版爬塔迎战第 20 层 Boss「拔网线之神」。01:00 展示八位经典形象角色池（DeepSeek、ChatGPT、Claude、Gemini、Grok、Qwen、GLM、豆包），技能设计把「摸鱼叠盾/安全合规反伤」「无情封禁打断」「攒满 12 碗白饭一刀掀桌」转化为游戏数值机制。

[子书景明丶 原作](https://www.bilibili.com/video/BV1ey1hzkEnV/) · [本片音轨时段](#audio)

| 原片时间 | 画面与字幕 |
| --- | --- |
| [00:02](https://www.bilibili.com/video/BV1ey1hzkEnV/?p=1&t=2) | 左侧角色卡标「Gemini·星辰猫娘」特邀毒舌解说，右侧展示蓝紫猫耳异色瞳立绘。 |
| [00:12](https://www.bilibili.com/video/BV1ey1hzkEnV/?p=1&t=12) | 分屏对决页：GPT、DeepSeek、Claude 三人立绘对战「FLOOR 20 拔网线之神」。 |
| [00:24](https://www.bilibili.com/video/BV1ey1hzkEnV/?p=1&t=24) | 第 6 层「缓存边境」横版像素战，前排 GPT 触发「安全合规声明」反伤护盾。 |
| [00:36](https://www.bilibili.com/video/BV1ey1hzkEnV/?p=1&t=36) | 第 20 层「算力奇点」Boss 战，右上角 Gemini 画中画持续同步解说。 |
| [00:48](https://www.bilibili.com/video/BV1ey1hzkEnV/?p=1&t=48) | DeepSeek 满 12 碗白饭触发大招特写卡「终极锐评·一刀掀桌」。 |
| [01:00](https://www.bilibili.com/video/BV1ey1hzkEnV/?p=1&t=60) | 八位 AI 娘原皮与像素小人总览网格（含 Grok、Qwen、GLM、豆包）。 |
| [01:12](https://www.bilibili.com/video/BV1ey1hzkEnV/?p=1&t=72) | 赛后战报面板列出 DeepSeek 72.4% MVP、ChatGPT 20.8%、Claude 6.8%。 |

<a id="work-bv1br1oz6eh1"></a>

### GLM 小狐娘健身房特训冲刺 5.5

2026-12-01 · 大小狐娘无对白健身短剧（采样快照播放 7,704）

简介声明形象基于 ZipZipPipe 与 `@这个刀子真甜` 生成。全片用日常写实健身房反差演「吃鸡蛋特训→合体升级」：大号黑白狐娘（佩戴 `Z` 标、双银铃和 `Z.AI` 挂带）提一桶白煮蛋给三只 Q 版小狐娘盛饭喂蛋，随后吹哨督促举杠铃、甩战绳，00:46 三只小狐娘在青色闪电光柱中合体。经直接音轨抽检（00:06–00:24），所采片段为强节奏葡萄牙语摇滚/电子配乐而非中文配音，因此本片不列为中文角色配音样本。

[GLM小狐娘运营呀 原作](https://www.bilibili.com/video/BV1br1oz6EH1/)

| 原片时间 | 画面与字幕 |
| --- | --- |
| [00:02](https://www.bilibili.com/video/BV1br1oz6EH1/?p=1&t=2) | 黑白裙装、`Z.AI` 飘带与蓬松狐尾的常规比例 GLM 手提一桶鸡蛋和勺子走在街上。 |
| [00:10](https://www.bilibili.com/video/BV1br1oz6EH1/?p=1&t=10) | 健身房内，三只 Q 版小狐娘捧碗排队等大狐娘从锅中舀鸡蛋。 |
| [00:18](https://www.bilibili.com/video/BV1br1oz6EH1/?p=1&t=18) | 小狐娘在深蹲架和跳箱旁举杠铃、甩战绳，大狐娘站旁监训。 |
| [00:38](https://www.bilibili.com/video/BV1br1oz6EH1/?p=1&t=38) | 戴眼罩发带和 `Z` 发夹的大狐娘吹响铁哨。 |
| [00:46](https://www.bilibili.com/video/BV1br1oz6EH1/?p=1&t=46) | 三只小狐娘在青色能量光柱中聚拢合体。 |
| [00:54](https://www.bilibili.com/video/BV1br1oz6EH1/?p=1&t=54) | 逆光健身房内的大狐娘近景定格。 |

<a id="work-bv1w11xzhebc"></a>

### Seed 娘与 Kimi 娘《最后一杯酒》

2026-11-30 · 黑白漫画手书与字幕短剧

31 秒黑白漫画风格短剧（仅发丝与瞳色保留淡彩），作者简介说明「无对白，全靠字幕走完」。Seed 娘保留紫蓝高马尾、耳机与领口 `SEED` 标，Kimi 娘保留银白卷发、蕾丝发带与 `K` 蝴蝶结饰物。两人于吧台对饮，围绕「开源还是闭源」「为了豆包 LLM 活下去」展开沉静告别，尾帧以黑白强逆光剪影收束，展现技术路线梗的严肃叙事写法。

[格列佛遂道 原作](https://www.bilibili.com/video/BV1W11XzHEBC/)

| 原片时间 | 画面与字幕 |
| --- | --- |
| [00:01](https://www.bilibili.com/video/BV1W11XzHEBC/?p=1&t=1) | 黑白吧台双人背影与侧影，字幕「为了豆包 LLM 活下去，你选了这条路」。 |
| [00:05](https://www.bilibili.com/video/BV1W11XzHEBC/?p=1&t=5) | 紫蓝高马尾、白耳机与领口 `SEED` 字样的 Seed 娘侧脸，字幕「我是开源模型吗？」。 |
| [00:09](https://www.bilibili.com/video/BV1W11XzHEBC/?p=1&t=9) | 银白卷发配 `K` 蝴蝶结与月牙音符发饰的 Kimi 娘特写，字幕「你选的是更轻松的、闭源的那一方」。 |
| [00:13](https://www.bilibili.com/video/BV1W11XzHEBC/?p=1&t=13) | 蕾丝发带与 `K` 耳坠的 Kimi 娘低眸静立窗前。 |
| [00:21](https://www.bilibili.com/video/BV1W11XzHEBC/?p=1&t=21) | 倒地碎石中的 Seed 娘仰头呐喊，字幕「我只是想让它活着」。 |
| [00:29](https://www.bilibili.com/video/BV1W11XzHEBC/?p=1&t=29) | 黑白光柱中的马尾剪影，字幕「从今以后，作为模型活下去吧」。 |

<a id="work-bv1sd1ozeerb"></a>

### Kimi 娘开源桌宠 v1.2.0 吹长笛演示

2026-12-01 · 开源桌宠动画重构展示

作者展示开源桌面宠物项目 `Momoyeyu/kimi-chan-pet` 的 v1.2.0 修正过程：先对比旧版 v1.1.2 吹长笛时画风跑偏、腰间多出双长笛的问题，再展示重构后 5 帧长笛差分与 2.2 秒点击九拍连贯演奏，并并排列出「看 K 书（7 帧）」「招手（8 帧）」「奔跑（8 帧）」「打瞌睡（7 帧）」等日常陪伴动作。片尾明确写出角色原设 ZipZipPipe、美术 CC BY-NC 4.0、代码 MIT。

[墨末夜羽 原作](https://www.bilibili.com/video/BV1sD1ozeErb/) · [GitHub 仓库（固定提交 `3649a7b7`）](https://github.com/Momoyeyu/kimi-chan-pet/tree/3649a7b7bfa8ea6191938634e69d8ac8945103c3)

| 原片时间 | 画面与字幕 |
| --- | --- |
| [00:01](https://www.bilibili.com/video/BV1sD1ozeErb/?p=1&t=1) | 星空弯月背景展示 v1.1.2 仅 2 帧旧吹笛素材的画风错位问题。 |
| [00:04](https://www.bilibili.com/video/BV1sD1ozeErb/?p=1&t=4) | 并排对照 `idle 基准` 与重构后的 `flute 02`，发饰服装保持统一。 |
| [00:07](https://www.bilibili.com/video/BV1sD1ozeErb/?p=1&t=7) | 进度条显示 `FLUTE 1.4s` 点击连贯演奏状态。 |
| [00:13](https://www.bilibili.com/video/BV1sD1ozeErb/?p=1&t=13) | 横排四组日常动画帧数：`看 K 书 7`、`招手 8`、`奔跑 8`、`打瞌睡 7`。 |
| [00:19](https://www.bilibili.com/video/BV1sD1ozeErb/?p=1&t=19) | 总结页列出 `9 groups / 67 frames`、仓库地址及 `美术 CC BY-NC 4.0 / 代码 MIT` 署名栏。 |

<a id="work-bv1gx1azyeq6"></a>

### Seed / MiniMax / 千问《超时空AI姬》

2026-12-01 · 多模型协作舞台偶像 MV

AI MV 大赛投稿，由千问（蓝紫发麻花辫）、MiniMax（粉橙短发、白短夹克配红波纹腰带与 `MiniMax` 黑色内搭）与 Seed（紫蓝高马尾、手挎紫色肩背合成器键盘）组成三人女团演出。简介详细透明地列出多模型分工：视频生成采用 MiniMax H3（45%）、Seedance 2.5（50%）、Wan 3.0（5%），图片替换用 MiniMax H3-Image 与 GPT，角色原设署名 ZipZipPipe。歌曲采用日语偶像流行曲（《世界第一的公主殿下》风格）并附日中双语字幕。

[观月时雨_sigure 原作](https://www.bilibili.com/video/BV1Gx1azyEQ6/) · [本片音轨时段](#audio)

| 原片时间 | 画面与字幕 |
| --- | --- |
| [00:03](https://www.bilibili.com/video/BV1Gx1azyEQ6/?p=1&t=3) | 霓虹荧光灯海体育馆舞台全景，日中字幕「世界第一的公主殿下」。 |
| [00:30](https://www.bilibili.com/video/BV1Gx1azyEQ6/?p=1&t=30) | 千问与胸前印 `MiniMax` 字样的粉橙短发角色双人同框合唱。 |
| [00:44](https://www.bilibili.com/video/BV1Gx1azyEQ6/?p=1&t=44) | 千问靠在背着紫色肩背键盘的 Seed 娘身侧互动。 |
| [00:58](https://www.bilibili.com/video/BV1Gx1azyEQ6/?p=1&t=58) | Seed 娘单人演奏键盘中景，袖口与腰带保留蓝白标识。 |
| [01:12](https://www.bilibili.com/video/BV1Gx1azyEQ6/?p=1&t=72) | 千问单人舞台近景，头戴圆形徽章贝雷帽。 |
| [01:24](https://www.bilibili.com/video/BV1Gx1azyEQ6/?p=1&t=84) | 亮光舞台前景为 MiniMax 抬手定格，后景为演奏中的 Seed 娘。 |

<a id="work-bv13a1az6e1c"></a>

### 大肥鱼原创单曲《我记得》

2026-12-01 · 原创抒情单曲（RVC 演唱）

作者明确列出完整 AI 制作链：原曲由 SeedMusic 1.0 生成、演唱用大肥鱼音色模型（RVC W61，pitch -4）、画面由即梦 Seedream 5.5 生成，并注明非真人演唱。与常见的搞笑摸鱼歌不同，本片走都市深夜陪伴抒情路线，从雨夜台灯客厅过渡到海底落地窗卧室，再切到深海女仆鲸鱼娘握金色话筒气泡中演唱，并与深夜电脑麦克风桌面交替剪辑。

[星际无线X 原作](https://www.bilibili.com/video/BV13a1az6E1c/) · [本片音轨时段](#audio)

| 原片时间 | 画面与字幕 |
| --- | --- |
| [00:02](https://www.bilibili.com/video/BV13a1az6E1c/?p=1&t=2) | 霓虹雨夜窗边台灯室内景，打出白色片名「我记得 / 大肥鱼」。 |
| [00:18](https://www.bilibili.com/video/BV13a1az6E1c/?p=1&t=18) | 房间落地窗外变为深海鱼群与水波光影，窗前立着立式麦克风。 |
| [00:26](https://www.bilibili.com/video/BV13a1az6E1c/?p=1&t=26) | 蓝发女仆装鲸鱼娘手握金麦在气泡光束下演唱，字幕「落在我心里很重」。 |
| [00:42](https://www.bilibili.com/video/BV13a1az6E1c/?p=1&t=42) | 切回深夜书桌上的台灯、电容麦、耳机与亮屏显示器，字幕「我记得」。 |
| [00:50](https://www.bilibili.com/video/BV13a1az6E1c/?p=1&t=50) | 回到鲸鱼娘演唱近景，字幕「屏幕这边 / 我还在」。 |

<a id="work-bv1461rzyedy"></a>

### 蓝汐翻唱《二犬映月》（人声模仿二胡）

2026-12-01 · Seed-VC 音色转换展示

极简静态声音展示卡，深蓝渐变背景左侧写清「嗓子：蓝汐本音 · 伴奏：原曲 · 音色转换：Seed-VC · 原曲：休念我姓名（B站）」，右侧白底圆角框放置 Q 版蓝色鲸鱼女仆。全片 83 秒保持静态版式，核心价值在于用 Seed-VC 将原曲「人声模仿二胡」的无歌词拉弦滑音整首迁移到同人角色音色上，提供非传统流行唱法的音色测试样本。

[真珠的本地大鲸鱼 原作](https://www.bilibili.com/video/BV1461RzYEDY/) · [本片音轨时段](#audio)

| 原片时间 | 画面与字幕 |
| --- | --- |
| [00:02](https://www.bilibili.com/video/BV1461RzYEDY/?p=1&t=2) | 静态卡片首屏列出片名《二犬映月》、1:22 时长、Seed-VC 音色转换及原曲署名。 |
| [00:26](https://www.bilibili.com/video/BV1461RzYEDY/?p=1&t=26) | 右侧白底卡片持续展示蓝发鲸尾 Q 版女仆立绘。 |
| [00:50](https://www.bilibili.com/video/BV1461RzYEDY/?p=1&t=50) | 全片保持同版式无转场，专注呈现转换后的人声仿二胡音轨。 |
| [01:19](https://www.bilibili.com/video/BV1461RzYEDY/?p=1&t=79) | 尾段仍保留完整署名与 AI 生成二次创作声明。 |

<a id="work-bv1up1vzveks"></a>

### Clipstral 娘化：多模态嵌入模型速报

2026-12-01 · 新模型拟人设定与科普口播

在 Mistral AI 于 11 月 30 日发布开放权重多模态嵌入模型 Clipstral（Mistral Multimodal Embed）次日推出的模型娘化速报。作者设计了一位深紫长发、白紫机能风外套、胸口与衣摆带胶片纹饰、手托发光三角棱镜的新角色，以浮动图像缩略图与胶片卷象征「把图片、视频和多语言文本映射到同一 1024 维向量空间」。右上角用分节徽章区分「Clipstral 是什么」「能干什么」「三部分组成」「开放权重·单卡可跑」，兼顾新分支设定与参数科普。

[阿潘的日记 原作](https://www.bilibili.com/video/BV1Up1vzVEKS/) · [本片音轨时段](#audio)

| 原片时间 | 画面与字幕 |
| --- | --- |
| [00:02](https://www.bilibili.com/video/BV1Up1vzVEKS/?p=1&t=2) | 片头打出「Clipstral 娘化」，深紫长发白紫机能风角色手托发光三角棱镜立于浮动胶片间。 |
| [00:14](https://www.bilibili.com/video/BV1Up1vzVEKS/?p=1&t=14) | 右上角切换「Clipstral 是什么」，字幕介绍 1.24B 开放权重多模态嵌入模型。 |
| [00:38](https://www.bilibili.com/video/BV1Up1vzVEKS/?p=1&t=38) | 角色近景清晰呈现三角棱镜发夹与紫瞳，字幕说明原比例图片输入与 16 帧视频采样。 |
| [00:50](https://www.bilibili.com/video/BV1Up1vzVEKS/?p=1&t=50) | 切换多屏影像资料库背景与「三部分组成」徽章，介绍视觉、时序与文本三编码器。 |
| [01:14](https://www.bilibili.com/video/BV1Up1vzVEKS/?p=1&t=74) | 「开放权重·单卡可跑」章节说明 Apache 2.0 协议与单张 H100/H200 运行条件。 |

<a id="audio"></a>

## 配音、翻唱与相声原声片段（模型直接分析）

以下 11 段均从对应 B 站 P1 原始音轨截取 18 秒 16 kHz 单声道 PCM WAV，直接输入多模态模型分析（`direct_audio_input=true`，**未作人耳试听**，`human_listened=false`）。制作工具、原曲署名及角色身份依据作者简介、片尾水牌与画面字幕，不凭听感臆测。

| 作品与起点 | 取样 | 模型音轨印象 | 节奏与表演 | 画面和演出关联 |
| --- | ---: | --- | --- | --- |
| [千问官方《千问GO》 · 00:20](https://www.bilibili.com/video/BV1A5yzzVEs7/?p=1&t=20) | 18 秒 | 明亮活泼的流行女声，叠加电子合成器与鼓点 | 节拍明快紧凑，咬字利落 | 呼应春节奶茶与高考陪伴段落的轻快节奏。 |
| [千问官方《千问GO》 · 01:35](https://www.bilibili.com/video/BV1A5yzzVEs7/?p=1&t=95) | 18 秒 | 由欢快副歌骤转为轻柔钢琴伴奏与偏气声的近距吟唱 | 后半明显放慢，句间留白清晰 | 对应从「默默在角落」切到深夜窗前守望的情绪转折。 |
| [鲸鱼娘《大肥鱼》 · 00:25](https://www.bilibili.com/video/BV1ezyRzgEDK/?p=1&t=25) | 18 秒 | 轻柔偏空灵的抒情女声，配古筝拨弦与柔和钢琴 | 抒情慢板，换气与拖音平缓 | 贴合《大鱼》原曲抒情氛围反衬「白饭香」改词反差。 |
| [鲸鱼娘《大肥鱼》 · 01:58](https://www.bilibili.com/video/BV1ezyRzgEDK/?p=1&t=118) | 18 秒 | 清晰清亮的女声配拨弦与轻鼓点，字音清楚 | 中慢板，句尾收束干净 | 配合「套壳假装克劳德干活」等吐槽歌词。 |
| [AI 三人娘搬家记 · 00:40](https://www.bilibili.com/video/BV1Co1LzEEf1/?p=1&t=40) | 18 秒 | 清晰轻快的角色口语对白，配拨弦轻喜剧配乐、清嗓与轻笑音效 | 语速较快，指令感强 | 对应搬家分工台词与 Q 版角色互动。 |
| [Claude 相声《克家大鸡窝》 · 02:45](https://www.bilibili.com/video/BV1yJ1hzfERo/?p=1&t=165) | 18 秒 | 夸张逗哏男声与较高音区捧哏女声交替，穿插罐头观众笑声与掌声（片尾水牌注明豆包配音） | 一来一往包袱紧凑，重音夸张 | 对应「洗枣吃」「服务器繁忙」等相声抖包袱段落。 |
| [Gemini 解说《算力深渊》 · 00:08](https://www.bilibili.com/video/BV1ey1hzkEnV/?p=1&t=8) | 18 秒 | 明亮高速的年轻女性解说声，叠加轻快电子游戏配乐与音效 | 语速偏快、重音密集、解说感强 | 配合画中画猫娘解说前排 GPT 叠盾反伤实况。 |
| [Seed / MiniMax / 千问《超时空AI姬》 · 00:28](https://www.bilibili.com/video/BV1Gx1azyEQ6/?p=1&t=28) | 18 秒 | 高能量日语偶像女声与电子流行摇滚伴奏（《世界第一的公主殿下》风格） | 节拍急促，多声部感与鼓点饱满 | 配合千问、MiniMax 与 Seed 的霓虹舞台切换。 |
| [大肥鱼原创单曲《我记得》 · 00:16](https://www.bilibili.com/video/BV13a1az6E1c/?p=1&t=16) | 18 秒 | 柔和偏气声的抒情流行女声，电钢与轻鼓点渐强入副歌（简介标明 SeedMusic 1.0 + RVC W61 pitch -4） | 中慢板，副歌情绪自然上扬 | 对应海底卧室切入鲸鱼娘握麦演唱段落。 |
| [蓝汐翻唱《二犬映月》 · 00:22](https://www.bilibili.com/video/BV1461RzYEDY/?p=1&t=22) | 18 秒 | 连续无词的「人声模仿二胡」拉弦滑音与颤音，偏鼻腔弦乐共鸣（画面标明 Seed-VC 转换） | 拖腔滑音连贯，起伏明显 | 静态展示卡专注突出非传统人声唱法的音色转换效果。 |
| [Clipstral 娘化速报 · 00:14](https://www.bilibili.com/video/BV1Up1vzVEKS/?p=1&t=14) | 18 秒 | 平稳清晰的中文科普女声，背景铺轻缓钢琴与环境电子乐 | 中速均匀，断句工整 | 配合「Clipstral 是什么」章节卡片讲解多模态嵌入原理。 |

<a id="product-news"></a>

## 近期产品与行业动态（2026-11-17 至 2026-12-01）

所有条目均直接核对官方页面（HTTP 200），事件日期与核对日分别登记。

| 日期 | 动态 | 状态 | 内容 | 图鉴关联 | 原始出处 |
| --- | --- | --- | --- | --- | --- |
| 12-01 | 阶跃星辰 Step 5 / Step 5 Preview | 官方文档上线 | 阶跃星辰推出新一代多模态旗舰模型 Step 5（此前以匿名代号 `HungerG` 公开盲测），支持文本、图像与视频输入及百万级上下文，官方开发者文档同步列出 Step 5 与 Step 5 Preview。 | 可为已收录本地原图的 StepFun 娘补充最新旗舰型号语境，角色外观仍以甶丶原稿为准。 | [Step 5 官方文档](https://platform.stepfun.ai/docs/en/guides/models/step-5) · [Preview 文档](https://platform.stepfun.ai/docs/en/guides/models/step-5-preview) |
| 11-30 | 字节跳动 Seed Audio 1.5 | 官方技术博客发布 | ByteDance Seed 团队于 11 月 30 日发布面向专业制作的音频创作模型 Seed Audio 1.5，官网博客与产品页同步介绍其多轨与全场景音频生成能力。 | 为 Seed 娘及豆包系二创里的配乐、多角色配音与音效制作提供官方工具出处。 | [Seed Audio 1.5 博客](https://seed.bytedance.com/en/blog/introducing-seed-audio-1-5-audio-creation-for-professional-production) · [产品页](https://seed.bytedance.com/en/seedaudio1_5) |
| 11-30 | Mistral Multimodal Embed（Clipstral） | 开放权重发布（Apache 2.0） | Mistral AI 发布 1.24B 开放权重多模态嵌入模型 Clipstral，可将原分辨率图片、视频片段与多语言长文本映射到同一 1024 维向量空间，用于跨模态检索、分类与数据去重。 | 发布次日 B 站即出现 [Clipstral 娘化速报](#work-bv1up1vzveks)，与 Mistral 既有红帽法师/法棍猫猫形象各自按分支登记。 | [Mistral 官方发布文](https://mistral.ai/news/mistral-multimodal-embed/) |
| 11-30 | Dario Amodei《We Must Pace the Frontier, Part 2》 | CEO 长文宣布延后下一代预训练 | Anthropic CEO Dario Amodei 发文宣布主动将下一代前沿模型预训练延后至少六周，抽调人力强化权重安全与对齐，并提出前沿 AI 立法原则（含风险评估与缓冲期等）。 | 为 Claude 社区里「合规」「安全守门人」「节奏控制」等二创梗补充 11 月底最新公司表态出处。 | [Dario Amodei 原文](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) |
| 11-26 | 月之暗面 Kimi for Science 科研支持计划 | 官网开放申请 | Kimi 官网开放面向自然科学、工程学及交叉学科研究者的科研支持计划，提供最高 15 万元 Kimi API 额度（约 70 亿 Token）与技术资源，首期申请截止 12 月 8 日。 | 丰富 Kimi 娘档案在科研协作与长文文献分析方向的官方产品背景。 | [Kimi 官方计划页](https://www.kimi.com/news/kimi-for-science-program) |
| 11-26 | MiniMax H3 家族生态更新与密码分析研究 | 官方博客与投关页更新 | MiniMax 于 11 月 26 日发表《The H3 Family: Models, Community, and What's Next》，同月 20 日另发布实用密码分析研究；B 站新收 MV 已直接选用 H3 与 H3-Image 参与制片。 | 与 [超时空 AI 姬 MV](#work-bv1gx1azyeq6) 的制片工具标注形成交叉对照，区别模型能力与角色形象。 | [MiniMax H3 家族文](https://www.minimax.io/blog/minimax-h3-family) · [MiniMax 投关发布页](https://ir.minimax.io/news-events/new-releases) |
| 11-24 | Midjourney / Spellbrush Niji 8 | 官方正式上线 | Niji 8 上线并开放 `--niji 8` 与原生 HD 选项，推出内置自然语言 Edit 功能替代旧版 `--cref`，支持将角色设定图与不同场景组合并保持人物一致性。 | 对二次元 AI 娘立绘、换装与跨场景保持一致性具有直接制作参考价值。 | [Niji 8 官方发布文](https://nijijourney.com/blog/niji-8) |
| 11-23 | OpenAI 与 Cisco 发布 Shirudo | 开源运行时安全项目发布 | OpenAI 与 Cisco 联合发布开源 Linux 运行时防护项目 Shirudo，在受控测试中演示由 Codex 生成的防护规则在不重启服务的情况下拦截 Java4Shell 漏洞利用。 | 可同时关联 GPT 龙娘与 Codex 龙娘档案中的基础设施安全及自动化修补题材。 | [OpenAI 官方公告](https://openai.com/index/introducing-shirudo/) |
| 11-22 | 智谱 GLM-5.4（首个 Loop Transformer 旗舰） | 向 GLM Coding Plan 开放 | 智谱于 11 月 22 日发布首代采用 Loop Transformer 架构的旗舰模型 GLM-5.4，通过循环复用共享层深化推理、主打「泛 Coding」，同步上线 ZCode 等编码平台并将套餐额度提升至 1.5 倍。 | 对应 ZipZipPipe 随后绘制的 [GLM 5.4 狐狸装](#new-designs) 与社区健身冲刺 5.5 玩梗视频。 | [智谱官方研究文](https://www.zhipuai.cn/zh/research/164) · [Z.AI 开发者文档](https://docs.z.ai/guides/llm/glm-5.4) |
| 11-20 | Anthropic Claude Ship | 官方产品页上线 | Anthropic 推出 Claude Ship，围绕 GitHub Pull Request 提供自动代码审查、修复与按团队策略自动审批流程。 | 可补充 Claude 工程协作与代码评审类二创的官方功能语境。 | [Claude Ship 官方页](https://claude.com/product/claude-ship) |
| 11-20 | Thinking Machines Lab Inkling 2 Mini | 开放权重模型发布 | Thinking Machines Lab 发布可在笔记本端运行的开放权重循环 Transformer 模型 Inkling 2 Mini，每 Token 将中间层循环三次以用更少 Token 完成推理。 | 与同期 GLM-5.4 共同体现 11 月下旬「循环 Transformer」技术趋势，留作行业节点档案。 | [Thinking Machines Lab 公告](https://thinkingmachines.ai/news/inkling-2-mini/) |
| 11-17 | Suno Visuals | 官方博客发布（补录） | Suno 推出 Visuals 创意视频工具，可将歌曲直接扩展为音乐短片、歌词视频或完整视觉世界，延续 10 月 Speech 语音能力后的多媒介扩展。 | 补齐上批未收的 Suno 官方动态，与本轮新收 ZipZipPipe Suno 独立立绘相互参照。 | [Suno 官方博客](https://suno.com/blog/introducing-visuals) |
