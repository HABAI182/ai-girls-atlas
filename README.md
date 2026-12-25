<div align="center">

# AI Girls Atlas

**面向创作者与研究者的 AI 娘形象、人设、视频与开源生态资料库**

[![Catalog Checks](https://github.com/HABAI182/ai-girls-atlas/actions/workflows/catalog.yml/badge.svg)](https://github.com/HABAI182/ai-girls-atlas/actions/workflows/catalog.yml)
[![Characters](https://img.shields.io/badge/Characters-63-2563eb)](characters/README.md)
[![Videos](https://img.shields.io/badge/Videos-269-0891b2)](videos/README.md)
[![Projects](https://img.shields.io/badge/Open--Source_Repos-44-16a34a)](docs/projects.md)
[![License](https://img.shields.io/badge/Docs_%26_Code-See_LICENSE-64748b)](LICENSE.md)

[角色图鉴](characters/README.md) · [创作百科](encyclopedia/README.md) · [视频案例](videos/README.md) · [社区与开源生态](docs/resource-hubs.md) · [数据架构](data/README.md) · [贡献投稿](CONTRIBUTING.md)

</div>

---

## 视觉预览

以下缩略图取自 `shuaizenge/ai-girls` 公开预览（原设计 ZipZipPipe；DeepSeek 另保留上善无形原角色署名）。点击进入各角色档案，查看不同作者版本、完整署名与许可范围（[逐文件许可](THIRD_PARTY_NOTICES.md)）。

| DeepSeek | ChatGPT / GPT | Claude | Gemini |
| :---: | :---: | :---: | :---: |
| [<img src="assets/previews/deepseek.jpg" width="150" alt="DeepSeek">](characters/deepseek/README.md) | [<img src="assets/previews/gpt.jpg" width="150" alt="GPT">](characters/gpt/README.md) | [<img src="assets/previews/claude.jpg" width="150" alt="Claude">](characters/claude/README.md) | [<img src="assets/previews/gemini.jpg" width="150" alt="Gemini">](characters/gemini/README.md) |
| **Grok** | **Kimi** | **GLM** | **Qwen** |
| [<img src="assets/previews/grok.jpg" width="150" alt="Grok">](characters/grok/README.md) | [<img src="assets/previews/kimi.jpg" width="150" alt="Kimi">](characters/kimi/README.md) | [<img src="assets/previews/glm.jpg" width="150" alt="GLM">](characters/glm/README.md) | [<img src="assets/previews/qwen.jpg" width="150" alt="Qwen">](characters/qwen/README.md) |

---

## 核心导航

| 板块 | 你可以在这里找到 | 主入口 |
| --- | --- | --- |
| **角色与版本** | 63 个角色按领域分组索引、同产品多作者独立版本对比与识别点 | [角色图鉴](characters/README.md) · [版本指南](docs/10-variant-guide.md) |
| **人设与百科** | 带出处的社区印象、工作人设档案、梗百科、角色演出与关系图谱 | [创作百科](encyclopedia/README.md) · [社区印象](encyclopedia/personas/community-impressions.md) |
| **视频与声音** | 20 类视频风格案例、抽帧观察记录、音频来源与机器音轨分析 | [视频案例库](videos/README.md) · [音轨分析](encyclopedia/audio-performances.md) |
| **社区与生态** | Pixiv / X / B 站 / 韩国社区发现地图、44 个开源仓库与可下载素材包 | [外部社区地图](docs/resource-hubs.md) · [开源项目全表](docs/projects.md) |
| **数据与文档** | 规范 JSON / CSV 数据层、核验方法、许可规范与更新归档 | [数据架构](data/README.md) · [文档中心](docs/README.md) |

---

## 仓库结构

```text
ai-girls-atlas/
├── characters/         # 63 个角色档案（按领域分组，索引由脚本自动生成）
├── encyclopedia/       # 社区印象、人设档案、梗百科、演出观察、关系与素材包
├── videos/             # 20 个视频品类、抽帧案例与全部视频索引（all-videos.csv）
├── docs/               # 外部社区地图、44 个开源项目全表、方法规范与更新日志
├── data/               # 唯一事实来源（规范 JSON 与自动导出的 CSV）
├── assets/             # 已获开放许可或作者授权的本地图片与预览（逐文件 SHA-256 校验）
├── licenses/           # 上游项目与作者原件许可及第三方权利排除声明
├── schemas/            # 核心 JSON Schema（Draft 2020-12）
└── scripts/            # 自动生成、Schema 校验与全库完整性验证脚本
```

---

## 收录规模与更新

<!-- generated:stats:start -->
**63 个角色及关联条目 · 88 份本地参考文件 · 269 条视频 · 919 个来源入口 · 14 组下载素材**

社区印象：18 个角色、114 条记录；另有 117 句本库原创对白。数量口径见[收录统计](docs/collection-status.md)。
<!-- generated:stats:end -->

> 最新更新于 **2026-12-25**（**FLUX 娘突破**升级，全库仅剩 Runway 1 项待补；新增 Qoder/南北阁/Hermes/ACE Music 4 位角色、Claude 5.6/GPT-Ada/GLM-5.4 开源等 6 条官方动态、12 条 B 站抽帧作品与 4 条 Pixiv 圣诞新作）。历次完整记录见 [更新日志](docs/updates.md)，当前缺口见 [待补清单](docs/07-gaps-and-roadmap.md)。

---

## 许可边界与参与贡献

- **内容分层**：社区流传印象、作者独立原设、官方产品资料与本库原创提案严格分离标注；视频抽帧与机器音轨分析不冒充完整观看或人耳试听。
- **版权声明**：本库文字与脚本许可见 [LICENSE.md](LICENSE.md)；第三方图片沿用各自许可并逐文件登记于 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)，详见 [权利与溯源说明](docs/06-rights-and-provenance.md)。
- **参与维护**：欢迎通过 [原创作者投稿](https://github.com/HABAI182/ai-girls-atlas/issues/new?template=author-submission.yml)、[来源补充](https://github.com/HABAI182/ai-girls-atlas/issues/new?template=source.yml) 或 PR 参与共建；详见 [贡献指南](CONTRIBUTING.md) 与 [维护说明](docs/maintenance.md)。
