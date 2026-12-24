# Nanobot Workflows

[English](README.md) | 简体中文

通过 [`$workflow`](skills/workflow/SKILL.md) 处理 GitHub PR、工作树、Linear 任务、nanobot 验证、Statechart 和 Reframe。普通编程、分析与写作不需要调用它。

## 安装与启用

需要支持 **Agent Plugins v1** 和 `$skill-name` 的 nanobot。把下面这段话发给目标实例。

```text
请从 https://github.com/chengyongru/skills 安装 nanobot-workflows Agent Plugin 到当前 nanobot 实例。

1. 确认实例、配置路径、agent workspace 和 Agent Plugins v1 支持情况。目标不明确或不支持时停止。
2. 在插件目录之外临时克隆仓库，记录 commit SHA。审阅 README、plugin.json、许可证、来源记录和会运行的 helper，不执行安装脚本。
3. 检查已有插件和同名 workspace skill。不要覆盖本地修改或源码，需要迁移时先告诉我路径和影响并征得同意。
4. 只把 plugin.json、skills/、LICENSE、LICENSES/、THIRD_PARTY_NOTICES.md、provenance.json、third_party/、README.md、README.zh-CN.md、MAINTAINING.md 和 MAINTAINING.zh-CN.md 复制到 <agent-workspace>/plugins/nanobot-workflows/。不要改实例配置、凭据、模型、个人资料和记忆。
5. 核对插件提供 workflow，报告安装路径、commit、冲突和启用状态。不要代我启用插件，不重启 Gateway。
```

在 WebUI 的 **Apps** 页面将筛选从 **Ready** 切换到 **Apps**，找到 **Nanobot Workflows**，审阅并启用。升级后需重新启用。同名 workspace skill 的优先级更高，迁移前请[核对实际加载来源](MAINTAINING.zh-CN.md)。

## 使用

```text
$workflow 介绍 PR #123 解决的问题，先不审查实现。
$workflow 检查 PR #123 的 CI 和未解决的讨论，不发评论。
$workflow 修好 PR #123 失败的测试，推送后跟进 CI，不合并。
$workflow 验证 nanobot WebUI 的聊天记录刷新后能否恢复。
$workflow reframe 我们把多个请求合在一起发送，但要给每个调用方单独返回结果。
```

- 问 PR 状态时只查一次。创建 PR 或推送改动后，助手会跟进最新提交的 CI，失败先查日志。你可以指定推送后就停。这个流程不会安装后台服务。
- 操作范围取决于本次要求和已有授权。只要求本地变基就不推送。已授权通过变基更新该 PR 时，助手核对分支后直接推送，远端出现新提交就停下核查。合并需要单独授权。
- 用 Linear 跟踪的工作优先复用匹配的 Issue，查询成功、没有匹配且目标明确才新建。可以明确跳过跟踪。讨论和只读审查不建单。
- `reframe` 从原始描述和代码中找出行业术语，核对实际用例后改写描述。`sharpen` 只改写任务，`ketchup` 汇总进展和待决事项，`recall` 回溯指定话题，`pause` 和 `pickup` 用于交接。
- [`statechart`](skills/workflow/workflows/verify/statechart/workflow.md) 用 TLC 检查有界 TLA+ 模型，输出 Mermaid 路径。`create-formal-verification-skill` 和 `maintain-formal-verification-skill` 用于创建或维护可复跑的检查。需要单独准备 [Node、Python、Java 和 TLC](skills/workflow/workflows/verify/statechart/references/tools.md)。结论只适用于所检查的模型和范围，反例需要回到实际代码核对。
