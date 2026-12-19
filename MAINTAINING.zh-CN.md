# Nanobot Workflows：维护者说明

[English](MAINTAINING.md) | 简体中文

本文面向维护者；普通用户的安装与首次使用见 [README](README.zh-CN.md)。

## 升级到 2.x

- [工作流索引](skills/workflow/SKILL.md)是唯一入口。原先指定通用编程、调查、写作或任务编排方法的提示词，改为直接描述任务。检查定时任务是否引用了具体文件路径。[nanobot 验证流程](skills/workflow/projects/nanobot/workflow.md)仅用于该仓库及确认过的 fork。
- 用 `SkillsLoader(workspace).list_skills()` 核对加载路径。同名 workspace skill 优先于插件。迁移前核对本地改动，将旧插件和独立副本备份到发现目录之外，不要移动链接指向的源码。
- 整包替换，不要叠加复制。审阅并重新启用后，核实加载来源和 `$workflow` 调用。保留已有的外部状态。

共享 helper 使用实际安装路径调用，且用 `-B` 避免写入 bytecode：

```text
python -B "<plugin-root>/skills/workflow/scripts/workflow.py" paths
```

`paths` 只读打印外部设置和任务目录；`log` 向包外日志追加清理过的 TSV 行；`worktrees --repo <repo>` 只读盘点已登记 worktree，不 fetch 或删除。

## 验证

在独立源码工作区使用 Python 3.11+ 和 Git 运行：

```text
python -B -m unittest discover -s tests -v
python -B -m unittest discover -s skills/workflow/workflows/pr/worktree/tests -v
```

若环境中有兼容的 nanobot 安装，包测试会执行原生 loader 测试；否则会明确跳过。原生集成检查应使用目标 nanobot 的同一环境。

### Statechart helpers

在插件之外的独立副本安装 npm 测试依赖并写入测试产物。使用 Node 24、Python 3.11+、Java 11+ 和固定 TLC JAR；[英文维护指南](MAINTAINING.md#statechart-helpers)给出了 Windows/Linux 的完整命令。工具缓存也必须放在该 workflow 副本之外。

Node 测试包括真实 TLC 对照、语料图表与报告、解析器 fuzz 和渲染。POSIX shell/signal 测试只在相应系统执行；Python 测试用真实进程验证跨平台超时、取消、主进程意外退出和仍持有管道的后代清理。缺少 TLC/Node 或跳过集成测试不能记为通过。保留失败日志，分别报告本地检查和 CI 结果，不把依赖或运行产物写入已安装插件。

## 许可证与来源

- 原创 skills 与整合部分：Copyright (c) 2026 chengyongru，MIT。
- pstack 衍生内容：Copyright (c) 2026 Lauren Tan，MIT；基线为 `cursor/plugins/pstack` v0.15.25，固定 commit `99743e9c151c8537cbbf1f98bb38f34ef3368453`。后续按需吸收的改进单独记录在 provenance 文件的 `sources.pstack.selective_updates` 中。
- 完整说明见 [LICENSE](LICENSE)、[上游 MIT 声明](LICENSES/pstack-MIT.txt)、[第三方版权说明](THIRD_PARTY_NOTICES.md) 和 [provenance](provenance.json)。
