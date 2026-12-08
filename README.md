# Skills Warehouse

个人 AI 协作规则与可独立调用的产品工作 Skills。

## 选择 Skill

| 想完成的任务 | Skill | 主要交付物 |
|---|---|---|
| 从访谈和模糊诉求确认问题、证据及范围 | [需求调研与澄清](skills/requirement-clarification/SKILL.md) | 需求池、调研清单、资源与样本盘点 |
| 还原整体或节点流程，核对上下游交接 | [业务流程建模](skills/business-process-modeling/SKILL.md) | AS-IS / TO-BE、单节点拆解、交接契约 |
| 判断什么值得做、先做什么、选哪种手段 | [产品机会评估](skills/product-opportunity-assessment/SKILL.md) | 机会排序、平台或专项取舍、验证计划 |
| 定义目标业务规则，或排查局部状态、权限和门禁 | [业务规格与 B 端业务逻辑](skills/business-specification/SKILL.md) | 完整业务规格，或局部规则及复验用例 |
| 将已选业务方案转成系统能力与研发交付 | [产品方案与 PRD](skills/product-design-prd/SKILL.md) | PRD、功能与信息架构、追溯矩阵、验收用例 |
| 设计或优化 B 端、C 端界面、组件、交互或主题 | [设计规范](skills/design-specification/SKILL.md) | 页面结构、视觉规则、组件状态与 UI 验收条件 |
| 审查业务规格、PRD、原型设计或 AI 工作流 | [产品方案评审](skills/product-review/SKILL.md) | 分级问题、证据、修正建议 |
| 核验已实现的原型或多轮修改 | [原型质量审计](skills/prototype-quality-audit/SKILL.md) | 需求追踪、运行证据、缺陷复现与回归 |

原 `b2b-business-logic` 已并入 `business-specification`。原有的状态、门禁、版本或 Mock 任务可直接使用其中的「局部逻辑设计」。显式引用旧 Skill 名称或路径的配置可切换到同表的新入口。

原 `b2b-interaction-design` 已并入 `design-specification`。工作台、表单、审批抽屉及跨角色交互可在新入口按 B 端任务处理。显式引用旧名称或路径的配置可切换到 `skills/design-specification/`。

[RULES.md](RULES.md) 是独立的个人协作规则，由使用者在相应平台配置。

## 从需求到验证

| 阶段 | 关键决策或交付 |
|---|---|
| S01 业务认知 / S02 需求分析 | 确认范围、业务问题、系统资源和证据 |
| S03 现状建模 / S04 机会评估 | 还原实际流程，比较选项并决定建设范围 |
| S05 目标业务与方案 / S06 产品建模 | 确定目标规则、方案与契约，形成 PRD、原型和验收用例 |
| S07 实现交付 / S08 验证沉淀 | 按实际范围核验可运行版本、业务效果与迭代项 |

按任务进入对应阶段，证据变化时回看上游判断。整体产品与独立专项可以并行。整体维护共享对象和连接契约，专项维护自身闭环和验收。每阶段可以登记范围、交付物、负责人、依赖、准出和证据。

## Skill 目录与验证

- `SKILL.md` 是入口。用 `name` 和 `description` 声明名称、任务及触发场景，正文沿用定位、输入、步骤、规则、输出、质量检查和异常处理七部分。
- `assets/` 保存可直接复制填写的交付模板。`references/` 保存按需查看的方法或示例。资源由本 Skill 的入口文档链接。
- 每个 Skill 文件夹可独立调用。只提供当前 Skill 与原始业务材料，检查它能识别任务、形成交付，并对资料缺口标记影响与待确认项。

## 跨平台使用

本仓库是 Skill 源文件。将完整 Skill 文件夹复制到工具支持的目录，保留其中的模板和参考资料。Codex 常用项目目录为 `.agents/skills/`，Claude Code 为 `.claude/skills/`。ChatGPT 可按账号可用入口导入，或手动使用其中的指令。
