# 项目级 Skill 路径适配规则

本目录中的 Skill 文档沿用通用英文逻辑路径。执行任何 Skill 时，必须遵守项目根目录 `AGENTS.md`，并将成果写入八个中文工作区；不得在项目根目录新增 `planning/`、`data/`、`methods/`、`code/`、`results/`、`paper/` 或 `audits/`。

| Skill 逻辑路径 | 本项目实际路径 |
| --- | --- |
| `planning/session_config.json` | `01_任务规划/session_config.json` |
| `planning/parse/` | `01_任务规划/parse/` |
| `planning/manifests/` | `01_任务规划/manifests/` |
| `planning/symbol_table.md` | `01_任务规划/符号说明.md` |
| `planning/model_assumptions.md` | `03_模型与推导/全局模型假设.md` |
| `data/` | `02_数据处理/` |
| `methods/Qx/` | `03_模型与推导/问题x/` |
| `code/Qx/` | `04_代码实现/questionx/` |
| `results/Qx/experiments/` | `05_结果与图表/intermediate/Qx/experiments/` |
| 已批准的 `results/Qx/` 图表与数字 | `05_结果与图表/final/Qx/` |
| `paper/sections/` | `06_论文写作/` |
| 审计产物与 `submission/` | `07_检查与提交/` |

当 Skill 的通用路径与本表冲突时，以本表为准。文件名可保留 Skill 的机器可读契约名称，以便后续 Skill 继续读取。
