# 项目说明

本仓库用于开发与评测 **Skills**，所有技能均维护在 `./skills/` 目录下，并遵循统一的目录结构与规范。

## 通用规范

- **Python 工具链**：所有 Python 相关操作（依赖管理、环境处理、脚本执行）统一使用 `uv`（例如 `uv run`），禁止直接调用裸 `python` / `python3`。
- **测试与评测输出**：测试技能产生的输出文件统一保存到 `./output/`（已被 `.gitignore` 忽略），评测工作区按 `output/<skill-id>-workspace/iteration-N/` 组织。测试带样本文件的技能时，先将样本复制到 `./output/` 下再运行，避免修改或污染 `evals/files/` 中的原文件。
- **变更同步**：修改技能行为后，同步检查对应的 `evals/evals.json` 是否需要更新；待办、评测记录与后续任务维护在 `PLAN.md` 中。
- **跨工作区同步提醒**：本仓库是技能源码仓库；提交并推送技能更新后，主动提醒用户在已安装该技能的目标工作区同步更新其 `.agents/skills/<skill-id>/` 副本（避免其他工作区继续加载旧版 `SKILL.md`）。

## Skill 标准目录结构

每个技能位于 `skills/<skill-id>/` 目录下，遵循以下结构：

```text
skills/<skill-id>/
├── SKILL.md           # [必需] 核心指令、触发条件及工作流定义（含 YAML frontmatter）
├── scripts/           # [可选] 技能专用辅助脚本（通过 uv run 运行）
├── evals/             # [可选] 评测集
│   ├── evals.json     # 评测用例与期望断言
│   └── files/         # [可选] 评测用输入样本文件
├── references/        # [可选] 大型参考文档或指南
└── assets/            # [可选] 静态资源、模板、图标等
```

### 规范说明

1. **SKILL.md**：必须包含 `name` 和 `description` 的 YAML frontmatter，其中 `name` 应与目录名 `<skill-id>` 一致。指令应简洁明了，优先解释“为什么”；引用脚本时使用相对于技能目录的路径，避免硬编码个人本机绝对路径。
2. **scripts/**：存放用于实现确定性或重复性任务的脚本。推荐在脚本中使用内联依赖声明（PEP 723），以便通过 `uv run` 直接运行。
3. **evals/**：包含 `evals.json` 及可选的 `files/` 样本目录。测试样本应保持轻量化，避免向 Git 仓库提交大型二进制文件。
