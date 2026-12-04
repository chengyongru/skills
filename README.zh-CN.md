# Nanobot Workflows

[English](README.md) | 简体中文

Nanobot Agent Plugin，通过 [`$workflow`](skills/workflow/SKILL.md) 提供面向软件项目的常见工程工作流。

## 安装与启用

需要支持 **Agent Plugins v1** 和 `$skill-name` 调用的 nanobot。打开你要安装插件的 nanobot 对话，把下面整段内容发给它：

```text
请从 https://github.com/chengyongru/skills 安装 nanobot-workflows Agent Plugin 到当前 nanobot 实例。

1. 先确认目标实例、配置路径、agent workspace，以及是否支持 Agent Plugins v1 和 $skill-name 调用。目标不明确或有多个实例时，先让我选择；不支持时停止，不要修改文件。
2. 在插件目录之外的临时目录克隆仓库并记录准确 commit SHA。审阅 README.md、plugin.json、LICENSE、THIRD_PARTY_NOTICES.md、provenance.json 和会被调用的 helper；不要运行仓库里的安装脚本。
3. 检查是否已有 nanobot-workflows、旧 pstack 插件或本仓库的 standalone skills。不要覆盖已有安装、源码工作区或本机改动。若需要移动、禁用或备份冲突项，先列出路径和影响并征求我的同意。若当前账号无权写入目标目录，停止并告诉我需要管理员做什么。
4. 审阅通过后，只把 plugin.json、skills/、LICENSE、LICENSES/、THIRD_PARTY_NOTICES.md、provenance.json、third_party/、README.md、README.zh-CN.md、MAINTAINING.md 和 MAINTAINING.zh-CN.md 复制到 <agent-workspace>/plugins/nanobot-workflows/。保留实例配置、凭据、模型、个人资料和记忆。
5. 验证插件提供 workflow，并报告安装路径、commit SHA、发现的冲突和启用状态。不要代替我启用插件；保持当前 gateway 运行。
```

安装完成后，在 WebUI 打开 **Apps**，把筛选从 **Ready** 切换到 **Apps**，找到 **Nanobot Workflows**，审阅后启用。若列表未更新，先刷新 Apps 页面；仍找不到时，不要重复安装，向管理员确认当前实例是否支持 Agent Plugins。启用后新开一个对话，试发：

```text
$workflow 用几句话介绍你能帮我做什么；只做说明，不要修改文件。
```

## 使用

直接在 nanobot 对话中描述任务；任务范围重叠时，用 `$workflow` 明确选择入口。要操作 Herdr 窗格，请用 `herdr --skill` 的输出单独安装官方 `$herdr` 技能，并在 Herdr 内调用。

- 默认由主 agent 完成；仅在任务适合拆分为独立并行工作，且收益值得额外 token 和协调成本时使用 subagent。主 agent 不重复执行子任务，每个 worker 都先读取统一的有界任务约定。
- `how` 一次完成代码理解和解释，`why` 追溯有记录的设计原因，`reflect` 直接提出持久的 skill 改进，不再启动多个复盘 agent。`architect` 直接比较两种设计，大型或有争议的设计才进入 `arena`。大型、跨领域或无人值守任务通过 `figure-it-out` 先设计有明确范围的流程。
- 正式开发或修复任务在有可用 Linear 工具时，先关联已有 Issue，没有对应事项才创建。更新聚焦已确认的范围、关键决策、阻塞和交付；没有 Linear 集成就跳过，无需额外配置。讨论和只读请求不自动建单。
- 为已知 Linear 任务交付 PR 时，完整完成 Issue 的 PR 使用 `Resolves`，即使 review 或 CI 尚未结束；部分交付用 `Contributes to`，仅作背景关联用 `Related to`。在 PR 正文中提供可点击的 Issue 链接并核对实际关联；合并后的自动流转取决于仓库集成和团队工作流。
- 技术解释关注行为和完整链路的正确性，关系适合图示时优先使用 Mermaid。介绍 PR 时先说明不修改会在什么场景下出现什么问题、造成什么影响；实现审查是单独的请求。
- `$workflow sharpen <任务>` 只返回改写后的任务提示，要求用实验解决可验证的技术选择，不执行任务或扩大授权；产品和偏好选择仍由你决定。`$workflow ketchup` 简短汇报进展，但会逐项列全等待你决定的事项，并给出足够的决策背景。
- `$workflow reframe <描述>` 从你的原话和代码出发，解释业内怎么称呼你描述的行为，核对真实项目中的用法，再用合适的术语改写描述。不会修改文件。

示例：

```text
$workflow 介绍这个 PR 解决的用户问题，以及不修改会发生什么；只读，不做实现审查或发布评论。
$workflow 解释这个缺陷的原因，并提出修复方案；先不要改文件。
$workflow sharpen 比较这两种实现的启动耗时；不要修改产品代码。
```

## 形式化验证

- `$workflow statechart <问题>` 用 TLC 检查有明确边界的 TLA+ 模型，以动作路径和 Mermaid 图解释失败。
- `$workflow create-formal-verification-skill <领域>` 创建经授权的项目专用检查，记录性质、源码对应关系、假设、范围，并演示它能发现错误。
- `$workflow maintain-formal-verification-skill <检查>` 对照代码变化维护验证，区分模型过时与产品缺陷。

这些流程按需加载，不要求普通改动都做模型检查。模型结论只覆盖声明的假设和边界；反例须回到真实代码核对，项目原有测试和验收仍需执行。

Statechart 使用 Node、Python、Java 和固定版本的 TLC JAR。可移植启动器支持 Windows/POSIX 的进程所有权、超时和取消。依赖与运行产物保存在插件之外，不自动安装。详见 [Statechart](skills/workflow/workflows/verify/statechart/workflow.md) 和[工具配置](skills/workflow/workflows/verify/statechart/references/tools.md)；图片渲染按需启用。
