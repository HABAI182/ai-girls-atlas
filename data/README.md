# 数据架构与入口（Single Source of Truth）

[返回首页](../README.md) · [当前收录统计](../docs/collection-status.md) · [JSON Schema](../schemas/catalog.schema.json) · [维护说明](../docs/maintenance.md)

本目录中的 **JSON 文件是全库唯一事实来源**；CSV 导出、`characters/README.md`、`docs/projects.md`、`docs/collection-status.md` 以及各页面中的 `<!-- generated:... -->` 统计块均由 `scripts/generate_catalog.py` 自动生成。所有引用的 `source_id` 必须在 `sources.json` 中存在，并由 `check_catalog.py` 与 `verify.py` 强制校验。

目录维护于 **2026-12-25**；历史采集快照与具体来源日期保留在各条记录中。

---

## 一、核心主数据（Core Catalog）

| 文件 | 导出 CSV | 用途与说明 |
| --- | --- | --- |
| `characters.json` | `characters.csv` | 全部角色、模型与工具条目；用 `entity_kind` 区分产品/模型/工具，用 `status` 区分 `local_assets` / `profile_and_references` / `visual_lead` / `external_work_lead` / `wanted` |
| `sources.json` | — | 全部稳定来源 ID（`src-<sha256前10位>`）、URL、采集日期与证据层级（全库去重基准） |
| `assets.json` | `assets.csv` | 本地保存的第三方图片清单（作者、字节数、SHA-256、许可声明与上游路径） |
| `variants.json` | `variants.csv` | 同角色的不同作者版本比较、识别点差异、关联图片与提示词外链 |
| `references.json` | — | 外部图库与作品参考链接（不等于本地文件） |
| `coverage.json` | — | 全库统一统计口径；`verify.py` 逐项与主记录交叉核对 |

## 二、人设、社区印象与产品动态

| 文件 | 用途 |
| --- | --- |
| `personas.json` | 人设档案（与 `characters.json` 严格 1:1）：区分 `editorial_draft`（含 3 句本库原创示范对白）与 `source_summary`（仅摘要作者原设，`original=null`） |
| `community-impressions.json` | 有明确出处的社区刻板印象、热评楼层样本（`#reply<rpid>`）与待核线索 |
| `product-news.json` | 具发布日期与官方出处的 AI 产品/模型更新动态及关联社区作品 |
| `model-branches.json` | 具名子型号与工具分支专题记录（如 GPT-OSS、Gemma、Nemotron、Seedance 等） |

## 三、视频与声音索引

| 文件 | 导出 CSV | 用途 |
| --- | --- | --- |
| `videos.json` | `videos.csv`、`../videos/all-videos.csv` | 视频元数据、发布时间、播放快照与观察范围 |
| `video-studies.json` | — | 36 篇深度抽帧案例（含时间戳、视觉风格与主品类归属） |
| `video-categories.json` | — | 20 个视频内容品类定义与索引列表 |
| `video-observations.json` | — | 补充视频抽帧观察记录（明确 `audio_scope` 与抽样秒数） |
| `video-material-sources.json` / `video-source-notes.json` | — | 视频关联素材入口与补充说明 |
| `audio.json` | `audio.csv` | 翻唱、主题曲、配音与原曲来源索引（不含音频文件） |
| `audio-observations.json` / `audio-performances.json` | — | 机器解码/直接音轨分析样本（严格区分于人耳试听） |

## 四、创作百科与开源生态

| 文件 | 导出 CSV | 用途 |
| --- | --- | --- |
| `projects.json` | —（自动生成 `../docs/projects.md`） | 外部 GitHub 开源项目目录（含固定提交 SHA、许可边界与关联角色） |
| `memes.json` / `meme-encyclopedia.json` | `memes.csv` | 作品导航与 10 个核心梗的语境、变体与原始出处 |
| `expressions.json` | `expressions.csv` | 本地透明表情的情绪标签与对话使用语境 |
| `performances.json` / `actions-props.json` / `relationships.json` | — | 角色演出档案、动作道具与跨角色关系图谱 |
| `wardrobe-scenes.json` / `creators.json` / `design-history.json` | — | 服装场景分类、创作者谱系与公开版本时间线 |
| `cross-media.json` / `reference-guides.json` / `encyclopedia-coverage.json` | — | 跨语种来源、图像观察与专题覆盖计数 |

## 五、素材包、许可审计与纠错

| 文件 | 用途 |
| --- | --- |
| `ready-packages.json` / `production-kits.json` / `material-checks.json` | 14 组实际可下载素材包目录、16 组素材关联包与 7 项实测运行记录 |
| `package-rights.json` | 逐包许可范围、声明层级与未确定项审计（与 `ready-packages.json` 严格 1:1） |
| `corrections.json` | 经原图目视核对后纠正的上游分类错误（如 Seed 娘与 Gemini 变体纠正） |
| `collection-gaps.json` / `gap-followup.json` | 薄弱角色补查方向与阶段性补齐记录 |

## 六、上游同步与历史快照

| 文件 | 用途 |
| --- | --- |
| `upstream-snapshots.json` | 固定上游树与外部站点元数据快照 |
| `source-updates.json` | 重点来源的逐次比对、去重处理与 `refresh_history` |
| `refresh-2026-11-16.json` | 2026-11-16 专项上游同步与增量留档 |

---

## 数据管线与修改流程

```text
编辑 data/*.json（同步更新 data/coverage.json）
  └─▶ python scripts/generate_catalog.py   # 导出 CSV、角色索引、开源项目表、统计页与内嵌统计块
  └─▶ python scripts/generate_catalog.py --check
  └─▶ python scripts/check_catalog.py      # JSON Schema + URL 去重 + 路径规范 + 逐包许可
  └─▶ python scripts/verify.py             # 文件字节/SHA-256 + 全库外键关联 + Markdown 相对链接
```
