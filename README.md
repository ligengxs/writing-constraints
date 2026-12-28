# 书写约束插件

`writing-constraints` 包含以下 Codex 技能。你可通过 skills 目录加载，也可使用插件命令安装。

| Skill | 用途 | 调用方式 |
| --- | --- | --- |
| `asd-ste100` | 提高技术文档的清晰度，保留技术含义和要求强度 | 自动选择或显式调用 |
| `stop-slop` | 去除散文和文档中的 AI 写作套路 | 自动选择或显式调用 |
| `code-doc-separation` | 划分代码、测试、注释和文档的职责 | 自动选择或显式调用 |
| [`audit-loop`](skills/audit-loop/SKILL.md) | 每轮由新的独立子代理审计，主代理修复并验证，直至没有未解决的问题 | 仅显式调用 |
| [`parallel-dev-lead`](skills/parallel-dev-lead/SKILL.md) | 维护项目看板，按依赖和冲突风险分派任务，在独立 Git 工作树中并行开发，复核并集成结果 | 仅显式调用 |
| [`delegation-lead`](skills/delegation-lead/SKILL.md) | 担任人与主力子代理之间的理解转换枢纽：澄清意图、转译自包含任务书、按配置路由与思考深度分档派工，复核后压缩汇报 | 项目指令启用或显式调用 |

## 安装

### 通过 skills 目录加载

将仓库放到 `~/.agents/skills/writing-constraints/`，在 `~/.agents/skills/` 下为所需技能建立相对软链接。以下命令以 `audit-loop` 为例。

```bash
cd ~/.agents/skills && ln -s writing-constraints/skills/audit-loop .
```

建立链接后开启新会话。也可以将整个仓库放到 `~/.codex/skills/writing-constraints/` 下。选择一种安装方式即可。

### 使用插件命令安装

解压 ZIP，进入 `writing-constraints` 目录，执行：

```bash
codex plugin marketplace add .
codex plugin add writing-constraints@writing-tools
```

安装后开启新会话。此包包含本地 marketplace 清单，无需发布到远程市场。

## 使用

- 用 `$writing-constraints:asd-ste100` 审查这份操作指南，保留命令、数值和要求强度。
- 用 `$writing-constraints:stop-slop` 编辑这篇文章，去掉空话和套路句式。
- 用 `$writing-constraints:code-doc-separation` 检查这次改动中代码和文档的职责划分。
- 改完代码后发送 `$writing-constraints:audit-loop`。也可以在开发请求中加上它，让审计从首轮实现完成后开始。若独立审计或必要验证受阻，主代理会说明未完成的检查。
- 发送 `$writing-constraints:parallel-dev-lead` 并列出要处理的问题。主控默认最多同时安排 4 项开发任务。只想查看排期时，可明确要求“仅分析依赖和冲突，暂不开发”。
- 在项目 `AGENTS.local.md` 或 `AGENTS.md` 中声明启用 `delegation-lead` 与 Worker 模型路由，或在会话中显式调用 `$writing-constraints:delegation-lead`（DSH 中也可使用 `/delegation-lead`）。

你可结合 `asd-ste100` 和 `stop-slop` 编辑技术文档。修改文风时，需保留原意、术语和要求强度。编辑中文文档时，可参考清晰度原则，但不能据此声称文档符合 ASD-STE100 英文标准。

## 内容

- `LICENSE`：项目的 MIT 许可证。
- `.codex-plugin/plugin.json`：插件名称、版本和描述。
- `.agents/plugins/marketplace.json`：本地安装入口。
- `skills/` 包含各技能的指令、引用资料和许可证。

## 许可证

本项目采用 MIT License，详见 [LICENSE](LICENSE)。项目原创内容的版权声明为 `Copyright (c) 2026 ligeng`。

- `asd-ste100`、`audit-loop` 和 `parallel-dev-lead` 使用 `skill-creator` 创建，适用根目录的 MIT 许可证。
- `stop-slop` 集成自 Hardik Pandya 的作品，同样采用 MIT License。其原有版权声明 `Copyright (c) 2025 Hardik Pandya` 和许可证保留在 [skills/stop-slop/LICENSE](skills/stop-slop/LICENSE)。

复制或分发本项目时，须保留适用的版权声明和许可证文本，包括 `stop-slop` 的原有声明。
