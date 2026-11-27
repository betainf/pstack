# 设置 pstack

本页将带你安装插件、选择 pstack 使用的模型，并运行第一个任务。设置只需一条命令和一段简短的对话。

## 安装插件

在 Cursor 聊天中运行：

```text
/add-plugin pstack
```

Cursor 会确认插件已安装。

在 Claude Code 中，先运行 `/plugin marketplace add cursor/plugins`，再运行 `/plugin install pstack@cursor-plugins`。Claude Code 会为插件命令添加前缀，因此本指南中的每条命令在那里都要加上 `pstack:` 前缀，例如 `/pstack:setup-pstack`。它会把模型规则写入 `~/.claude/rules/pstack-models.md`。[Claude Code 适配说明](../harness/claude-code.md)介绍了其他差异。

## 选择模型

运行：

```text
/setup-pstack
```

[`/setup-pstack`](../../../skills/setup-pstack/SKILL.md) 会检测你可以使用的模型，询问推理预算，展示每个角色（编码子代理、判断、评审团），并询问你的选择。回答这些问题后，它会写入 `~/.cursor/rules/pstack-models.mdc`。这是一条精简的规则，每个 pstack 技能都会读取它。

默认配置与 `large` 预算相同。编码、写作和判断使用 Opus 5.5，推理级别为 `xhigh`；评审团和群集工作代理使用 `high`。任何角色都不会超过 `xhigh`。在评审团之外，只有当你为任务指定 Fable 5.2，或同一份任务说明的两次 Opus 5.5 运行都未通过检查时，才会使用 Fable 5.2。`medium` 会将每个角色降低一级，`small` 会降低两级，两者消耗的 token 都更少。

你只需覆盖自己关心的角色。规则中没有对应行的角色会继续使用技能默认值。要恢复默认值，删除该角色对应的行。重新运行 `/setup-pstack` 时，模型与默认值不同的角色会被保留。如果默认值发生变化，之前写入的规则会继续固定旧默认值，直到你再次运行 `/setup-pstack`。这次运行会替换它能识别的旧默认值，告诉你替换了哪些，并保留你的其他选择。要取消它无法识别的固定值，先删除该角色对应的行或整个文件。

你可能会好奇使用 Auto 会发生什么。将角色设为 `inherit-parent` 或 `auto` 后，pstack 会省略子代理的 `model` 字段，让子代理继承父聊天的模型。这两个值含义相同，都不是模型标识符。对于评审团角色，该值是一个列表，每个条目运行一个子代理，因此列表长度决定评审团规模。设置还会配置 `swarm workers`，即每个 `/swarm` 工作代理的默认模型，除非某次竞速为每条分支分别指定模型。

## 接受验证提议，或暂时跳过

设置结束时，`/setup-pstack` 会寻找一种在你的项目中证明应用行为的方法，可以是 `verify-*` 技能，也可以是现有测试工具。如果两者都没有，它会提议一次使用 [`/create-verification-skill`](../../../skills/create-verification-skill/SKILL.md) 生成验证技能。

如果接受，它会写入 `.cursor/skills/verify-<app>/`。这是一个项目本地技能，教代理像用户一样驱动你的应用。在交付之前，它会先证明该技能确实有效。如果拒绝，设置会继续。你随时可以自己运行 `/create-verification-skill`。[验证并交付](./06-verify-and-ship.md#创建项目验证技能)会深入介绍它。

如果你是 pstack 新用户，建议接受。能够检查自己工作的代理会持续运行，直到检查通过；不能检查自己的代理，则会把每个结果交给你手动核验。在本指南的所有内容中，验证技能的回报最高。

随后，除非项目已经有形式化验证技能，否则设置会提议一次使用 [`/create-formal-verification-skill`](../../../skills/create-formal-verification-skill/SKILL.md) 生成一个。测试检查的是有人想到要写的场景；形式化验证技能则会在明确范围内检查代码的一项关键属性，例如“一个任务绝不会同时运行两次”。当代码涉及并发、重试、状态机或解析器，而且缺陷代价高昂、测试又很少触发出问题的场景时，建议接受。否则可以先拒绝，等需要时再运行。[验证并交付](./06-verify-and-ship.md#用形式化验证技能证明属性)会介绍它。

设置完成后，开始一段新聊天。模型规则只适用于新会话。

## 控制成本

pstack 会在子代理和评审团上消耗额外 token。这是严谨性的代价。要减少消耗，可以：

- 重新运行 `/setup-pstack`，选择更低的推理预算或更便宜的模型。主聊天使用强模型，编码角色使用更便宜、更快的模型，是一种不错的分配方式。
- 将角色设为 `auto` 或 `inherit-parent`，让它使用聊天本身的模型。
- 缩短评审团列表。每个条目都会运行一个子代理。
- 只把 `/poteto-mode` 用于需要严谨性的工作。小而明显的修改不需要它。

## 运行第一个任务

选择一件真实但规模较小的任务，像向同事描述它一样写出来：

```text
/poteto-mode 给这个命令添加一个 --json 参数。文本输出保持字节级完全一致。两种形式都验证。
```

观察待办列表。最初几项是从匹配到的行动手册复制过来的步骤；对于这个提示词，就是 Feature 行动手册。

接下来，你可以正常追加后续消息。要让 `/poteto-mode` 在整段聊天中保持启用，请从 `/` 菜单中选择它，并按 Option+Enter（Mac）或 Alt+Enter（Windows），而不是按 Enter。这会把它设为[自定义模式](https://cursor.com/docs/skills#using-a-skill-as-a-custom-mode)，在每一轮对话中持续保留在上下文中，直到你退出。自定义模式可用于 Agents 窗口和 CLI。直接按 Enter 只会把技能附加到一条消息上，随着聊天继续，它的影响会逐渐减弱。

下一页：[通过 `/poteto-mode` 分配工作](./02-poteto-mode.md)。
