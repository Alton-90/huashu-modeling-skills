# 数学建模 Skill · 华数杯初版

这是 2026 年华数杯赛前整理的项目级 Skill，覆盖从拆题到交卷的 28 项工作。华数杯 C 题涉及 GPU 需求预测、任务调度、储能和算电联合优化。各问会复用前一问的数据与结果，因此初版工作流把每问的输入、方案、代码和结果放在固定位置。写论文时可以从图表和数字追溯到对应的代码输出。 [华数杯 C 题参赛项目](https://github.com/Alton-90/math-modeling-2026-huashu-c)

## 在比赛项目里使用

1. 把本仓库的 `.codex/skills/` 和 [`AGENTS.md`](AGENTS.md) 放到自己的项目根目录。已有项目规则时，先合并与目录和分工有关的条款。
2. 把赛题、附件和提交要求放进 `00_题目与要求/`。在拆题阶段请 [`workflow-orchestrator`](.codex/skills/workflow-orchestrator/SKILL.md) 先读赛题与现有文件，列出各问要交付的内容、上游依赖和资料缺口。
3. 各问先确认方法与可用的基线，再进入实现和验证。方案选择与关键修改记入规划区，论文数字引用已核对的结果。

可用下面这段话开启一个新项目。

> 请先阅读 AGENTS.md 和赛题。逐问列出输入、输出、约束和依赖，标出哪些问题需要前一问的结果。先提交拆题结果和需要确认的问题。

## 项目目录

| 目录 | 放什么 |
| --- | --- |
| `00_题目与要求/` | 赛题、附件和提交规范 |
| `01_任务规划/` | 拆题、符号表、状态清单和方案决策 |
| `02_数据处理/` | 原始数据工作副本、处理结果和数据说明 |
| `03_模型与推导/` | 各问的假设、模型与推导 |
| `04_代码实现/` | 各问的源码和代码审查记录 |
| `05_结果与图表/` | 实验、稳健性检查、定稿数字和图表 |
| `06_论文写作/` | 论文各节及引用 |
| `07_检查与提交/` | 一致性检查、质量审阅和提交副本 |

英文逻辑路径与中文目录的对应关系见 [路径适配说明](.codex/skills/AGENTS.md)。[完整 Skill 列表](.codex/skills)中，每个目录都有一份 `SKILL.md`，说明所需材料、做法和输出。

## 常用入口

- 拆题和选方法时使用 [`problem-parser`](.codex/skills/problem-parser/SKILL.md) 与 [`method-selector`](.codex/skills/method-selector/SKILL.md)。
- 实现前用 [`model-code-analyzer`](.codex/skills/model-code-analyzer/SKILL.md) 明确数据和运行接口，再选用 [Python](.codex/skills/python-model-code-generator/SKILL.md) 或 [MATLAB](.codex/skills/matlab-model-code-generator/SKILL.md) 的实现 Skill。
- 定稿前用 [`robustness-checker`](.codex/skills/robustness-checker/SKILL.md) 和 [`consistency-auditor`](.codex/skills/consistency-auditor/SKILL.md) 核对结论在何种条件下成立、论文数字是否与输出一致。

这份初版采用华数杯项目的中文目录。后续围绕国赛 B 题做的盲测、规则修订和自动校验收录在另一个项目。 [B 题 Skill 与强化训练](https://github.com/Alton-90/cumcm-b-skill)

## 许可

Skill 和项目协作规则采用 [MIT 许可证](LICENSE)。本项目基于 Zhijun Zhang 的 [MathModeling-skills](https://github.com/zhnnky329/MathModeling-skills)，使用上游文件时请保留原有署名和许可。 [上游许可原文](.codex/skills/LICENSE)

---

## Star 历史

<a href="https://www.star-history.com/#Alton-90/huashu-modeling-skills&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Alton-90/huashu-modeling-skills&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=Alton-90/huashu-modeling-skills&type=Date" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=Alton-90/huashu-modeling-skills&type=Date" />
  </picture>
</a>

---

## 致谢

本项目在开发与文档整理过程中得到了 **Codex** 与 **Claude** 的协作支持。
