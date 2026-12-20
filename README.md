# AI Girls Atlas · AI 娘形象与二创资料库

按**角色、作者版本与作品形式**整理的公开 AI 拟人资料库。先看图，再找人设、原作、视频与开源生态。

以下缩略图来自 `shuaizenge/ai-girls` 的公开预览；原设计为 ZipZipPipe，DeepSeek 另保留上善无形原角色署名。完整署名与逐文件许可见各角色页及 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

| DeepSeek | GPT | Claude | Gemini |
| --- | --- | --- | --- |
| [<img src="assets/previews/deepseek.jpg" width="150" alt="DeepSeek鲸鱼娘">](characters/deepseek/README.md) | [<img src="assets/previews/gpt.jpg" width="150" alt="GPT龙娘">](characters/gpt/README.md) | [<img src="assets/previews/claude.jpg" width="150" alt="Claude橙发花饰版本">](characters/claude/README.md) | [<img src="assets/previews/gemini.jpg" width="150" alt="Gemini猫娘">](characters/gemini/README.md) |
| [Grok](characters/grok/README.md) | [Kimi](characters/kimi/README.md) | [GLM](characters/glm/README.md) | [Qwen](characters/qwen/README.md) |
| [<img src="assets/previews/grok.jpg" width="150" alt="Grok早期版本">](characters/grok/README.md) | [<img src="assets/previews/kimi.jpg" width="150" alt="Kimi早期版本">](characters/kimi/README.md) | [<img src="assets/previews/glm.jpg" width="150" alt="GLM狐娘">](characters/glm/README.md) | [<img src="assets/previews/qwen.jpg" width="150" alt="Qwen中式衣裙版本">](characters/qwen/README.md) |

> 另含 [Seed 娘立绘](characters/seed/README.md)（已纠正上游误分类，见 [data/corrections.json](data/corrections.json)）、JAdpp 独立立绘、**ReiYuki 独立原创 Gemini 版**（[Issue #1](https://github.com/HABAI182/ai-girls-atlas/issues/1)），以及 [模型与工具分支](encyclopedia/model-branches.md)（[GPT Image 2](characters/image2/README.md) · [Codex](characters/codex/README.md) · [可灵 / Kling](characters/kling/README.md) 等）。

## 最新动态

- **2026-12-20（Issue #1 合并与结构升级）**：正式收录原作者 ReiYuki（`@YukiTojo`）直接投稿并按 CC BY-NC-SA 4.0 授权的 **Gemini-chan（ReiYuki ver.）** 独立原创版与 3 张原图（[查看角色页](characters/gemini/README.md)）；同步升级自动化索引——[角色索引](characters/README.md) 现按领域分组，新增自动生成的 [44 个外部开源项目总目录](docs/projects.md) 与 [原创作者投稿模板](.github/ISSUE_TEMPLATE/author-submission.yml)。
- **2026-12-20（第 24 期）**：**可灵 / Kling 娘突破**（确认 `@甶丶` 13 张 CC BY-NC-SA 4.0 原设包，待补降至仅剩 Runway、FLUX）；新增 5 个角色、15 条高播经典 MV/Live2D/桌宠抽帧与 6 个高星开源项目（[本期报告](docs/24-deep-collection-kling-and-classics-2026-12-20.md)）。
- **往期归档**：[全部更新日志（13–24 期）](docs/updates.md) · **外部生态**：[外部资源总导航](docs/resource-hubs.md) · [GitHub 开源项目全表](docs/projects.md)

## 按身份快速进入

| 你想做什么 | 推荐入口 |
| --- | --- |
| **看全部角色、对比不同作者版本** | [分组角色索引](characters/README.md) · [版本比较](docs/10-variant-guide.md) · [豆包形象纠正](encyclopedia/personas/doubao-correction.md) |
| **查社区人设、刻板印象与名梗** | [有出处的社区印象](encyclopedia/personas/community-impressions.md) · [梗百科](encyclopedia/memes/README.md) · [创作百科总入口](encyclopedia/README.md) |
| **找视频品类、翻唱 MV 与演出参考** | [视频品类与案例库](videos/README.md) · [13 部作品的人设演出](videos/persona-performance.md) · [角色演出](encyclopedia/performances/README.md) · [音轨分析](encyclopedia/audio-performances.md) |
| **找设定板仓库、Live2D/桌宠与下载包** | [外部资源总导航](docs/resource-hubs.md) · [GitHub 开源项目全表](docs/projects.md) · [实际下载素材包](encyclopedia/ready-packages.md) · [逐包许可审计](docs/package-rights-audit.md) |
| **使用结构化数据 / 自动化检索** | [数据架构与 JSON/CSV 入口](data/README.md) · [JSON Schema](schemas/catalog.schema.json) · [维护与校验说明](docs/maintenance.md) |
| **原创作者投稿 / 补资料 / 纠错** | [贡献指南](CONTRIBUTING.md) · [原创作者投稿表单](https://github.com/HABAI182/ai-girls-atlas/issues/new?template=author-submission.yml) · [仍待补的内容](docs/07-gaps-and-roadmap.md) |

## 仓库目录地图

| 目录 | 定位 | 维护方式 |
| --- | --- | --- |
| [`characters/`](characters/README.md) | 59 个角色与产品档案（按领域分组） | 索引页由 `generate_catalog.py` 自动生成 |
| [`encyclopedia/`](encyclopedia/README.md) | 社区印象、原创工作人设、梗、演出、关系与素材包 | 专题手写 + 统计块自动同步 |
| [`videos/`](videos/README.md) | 20 类视频风格、36 篇抽帧案例与 `all-videos.csv` | CSV 与统计块自动同步 |
| [`docs/`](docs/README.md) | 方法论（01–12）、历次续更（13–24）、资源总导航与开源项目全表 | `projects.md` / `collection-status.md` 自动生成 |
| [`data/`](data/README.md) | **唯一事实来源（Single Source of Truth）**：规范 JSON 与导出 CSV | 手动更新 JSON → 运行脚本导出与校验 |
| [`assets/`](THIRD_PARTY_NOTICES.md) & [`licenses/`](licenses/upstream/) | 已确认可再分发的本地原图、预览图与上游许可原件 | 逐文件 SHA-256 强制校验 |
| [`scripts/`](docs/maintenance.md) & [`schemas/`](schemas/catalog.schema.json) | 生成器、JSON Schema 校验与全库完整性检查 | GitHub Actions 每次推送自动执行 |

## 当前收录

<!-- generated:stats:start -->
**59 个角色及关联条目 · 88 份本地参考文件 · 257 条视频 · 882 个来源入口 · 14 组下载素材**

社区印象：18 个角色、110 条记录；另有 117 句本库原创对白。数量口径见[收录统计](docs/collection-status.md)。
<!-- generated:stats:end -->

社区印象、单作者设定和本库原创创作建议分别标注。视频逐条注明完整观看、抽帧、元数据或评论采样范围；已有研究不等于所有视频均已完整观看或试听。

## 来源与使用

原作、具体作者、供应方及文件摘要见 [数据入口](data/README.md) 和 [逐文件署名](THIRD_PARTY_NOTICES.md)。素材沿用各自许可；官方品牌资料以原站入口提供。用途和条件见 [使用说明](docs/06-rights-and-provenance.md)，声音与图像分别记录。

资料采集日期保存在各条记录；本次目录维护于 **2026-12-20**。维护者修改 JSON 后运行 `python scripts/generate_catalog.py` 并按 [维护说明](docs/maintenance.md) 完成全部检查。
