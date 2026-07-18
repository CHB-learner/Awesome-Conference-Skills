# Awesome-Conference-Skills

![Awesome Conference Skills：AI 原生学术会议技能库](assets/awesome-conference-skills-readme-hero.png)

面向 CS/AI 学术会议的语料驱动 Agent Skills，帮助研究者进行选会判断、论文结构规划、实验与证据审计、复现准备和投稿前风险识别。


## 项目概览

- **23 个会议 corpus skill**：每个会议包含 `SKILL.md`、语料统计、论文索引、证据模式和生成元数据。
- **1 个 conference router**：在目标会议不确定时，先帮助 Agent 选择候选会议和下一步 Skill。
- **158,454 篇解析论文记录**：来自本地已解析会议论文语料；当前 Skill 主要使用各会议最新可用年度的数据。
- **40,070 篇最新年度论文范围**：用于生成当前版本的会议级统计。
- **258 篇证据卡片样本**：按会议、年份和展示类型进行确定性抽样，用于生成 evidence patterns。

## 快速开始

克隆仓库：

```bash
git clone https://github.com/CHB-learner/Awesome-Conference-Skills.git
cd Awesome-Conference-Skills
```

目标会议不确定时，让 Agent 先读取：

```text
skills/conference-router/SKILL.md
```

已经确定目标会议时，直接读取相应 Skill：

```text
skills/cvpr-skill/SKILL.md
skills/acl-skill/SKILL.md
skills/icml-skill/SKILL.md
```

示例提示词：

```text
请使用 skills/conference-router/SKILL.md，根据我的摘要、贡献点和实验进度，
给出 2–4 个候选会议，并说明风险和下一步需要读取的会议 Skill。
```

```text
请使用 skills/cvpr-skill/SKILL.md 审计这篇论文的实验设计。
所有结论必须区分 [pattern]、[policy] 和 [user-provided]，
并为 corpus pattern 给出 sample_n、年份和 supporting paper IDs。
```

## 已覆盖会议

| 会议 | Skill | 当前语料年度 | 最新年度论文 |
|---|---|---:|---:|
| AAAI | `aaai-skill` | 2026 | 4,816 |
| ACL | `acl-skill` | 2025 | 3,334 |
| COLM | `colm-skill` | 2025 | 377 |
| COLT | `colt-skill` | 2025 | 178 |
| CoRL | `corl-skill` | 2025 | 208 |
| CVPR | `cvpr-skill` | 2026 | 4,068 |
| ECCV | `eccv-skill` | 2024 | 2,372 |
| EMNLP | `emnlp-skill` | 2025 | 3,489 |
| ICCV | `iccv-skill` | 2025 | 2,698 |
| ICLR | `iclr-skill` | 2026 | 4,706 |
| ICML | `icml-skill` | 2026 | 3,450 |
| IJCAI | `ijcai-skill` | 2024 | 1,047 |
| INTERSPEECH | `interspeech-skill` | 2025 | 1,176 |
| IWSLT | `iwslt-skill` | 2025 | 44 |
| MICCAI | `miccai-skill` | 2025 | 1,008 |
| MLSYS | `mlsys-skill` | 2025 | 59 |
| NAACL | `naacl-skill` | 2025 | 1,377 |
| NDSS | `ndss-skill` | 2025 | 211 |
| NeurIPS | `neurips-skill` | 2025 | 4,715 |
| OSDI | `osdi-skill` | 2025 | 53 |
| UAI | `uai-skill` | 2025 | 211 |
| USENIX FAST | `usenix-fast-skill` | 2025 | 36 |
| USENIX Security | `usenix-sec-skill` | 2025 | 437 |



## Skill 结构

```text
skills/
├── conference-router/
│   └── SKILL.md
├── cvpr-skill/
│   ├── SKILL.md
│   └── references/
│       ├── corpus-summary.md
│       ├── evidence-patterns.md
│       ├── paper-index.md
│       └── generation-metadata.json
└── <venue>-skill/
    ├── SKILL.md
    └── references/
```

每个会议 Skill 的 references 分工如下：

- `corpus-summary.md`：语料年份、track 和数量统计。
- `paper-index.md`：被抽样论文的 ID、标题、年份、track 和检测信号。
- `evidence-patterns.md`：带 supporting paper IDs 的写作与证据模式。
- `generation-metadata.json`：生成时间、范围、样本量和生成方式。

## 证据纪律

本项目要求 Agent 明确区分三类信息：

### `[pattern]` 论文语料模式

来自已接收论文样本，例如常见章节组织、baseline、ablation、robustness、limitations、代码和复现信号。

输出时应同时提供：

- `sample_n`；
- 覆盖年份；
- supporting paper IDs；
- confidence 与 caveat。

### `[policy]` 当前会议政策

deadline、页数、模板、匿名、预印本、AI 使用、rebuttal、artifact、注册和费用等信息必须从目标年份的会议官网重新核验。

本仓库当前不提供经过核验的年度政策数据。缺少官方来源时，Agent 应输出 `unverified` 或 `blocked`，而不是根据论文语料猜测规则。

### `[user-provided]` 用户提供的信息

摘要、实验结果、review、代码状态等由用户提供但未被独立核验的信息，必须明确标注，不能由 Agent 补造数字。

## 生成思路

```text
已解析论文 Markdown
        ↓
按会议 / 年份 / track 盘点
        ↓
确定性分层抽样
        ↓
提取标题、章节顺序、关键词信号和代码链接信号
        ↓
生成带 paper IDs 的 evidence patterns
        ↓
输出 <venue>-skill 与 references
```

原始 PDF 和完整解析语料不进入本仓库；公开内容只包含 Skill、聚合统计、论文索引和证据模式。

## 当前边界

- 当前版本主要分析各会议最新可用年度，而不是跨年度趋势。
- 单会议证据样本为 8–24 篇，不能代表整个会议的所有方向和投稿类型。
- accepted/camera-ready 论文中的致谢、公开代码链接等内容，不应直接推断为匿名投稿阶段要求。
- 自动生成的 evidence patterns 仍需逐会议人工复核。
- 本项目不输出录用概率，也不把语料频率描述成官方硬性规则。
- 本项目与各会议组织方、出版社及学术协会无隶属关系。


## 路线图

- 人工复核首批会议的 evidence patterns；
- 增加跨年度趋势和子领域覆盖审计；
- 补充当前 cycle 的官方 source map；
- 增加真实安装测试与端到端使用样例；
- 在证据和政策链完整后，再发布会议生命周期 depth packs。

## 感谢与参考

本项目在目录组织、conference router 和 venue-specific Skill 设计方面参考了
[Awesome-Journal-Skills](https://github.com/brycewang-stanford/Awesome-Journal-Skills)，感谢原作者及贡献者的公开工作。
