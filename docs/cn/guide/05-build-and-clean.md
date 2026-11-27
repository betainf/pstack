# 构建变更并清理差异

构建类行动手册共享同一条纪律：说出你观察到的现象，让行动手册要求证据。本页会展示每类常见构建任务应在提示词中写什么，以及保持差异易于审查的清理习惯。

## 根据已知信息提示构建行动手册

缺陷提示词要说明症状，并要求先复现：

```text
/poteto-mode 这个命令在重试后会输出两条记录。先复现，再修复并验证。
```

功能提示词要说明目标行为，以及哪些内容不能改变：

```text
/poteto-mode 添加一个 --json 参数。文本输出保持字节级完全一致。两种形式都验证。
```

重构提示词要在移动结构之前固定行为：

```text
/poteto-mode 把解析逻辑移到一个模块中，行为零变化。先记录当前输出，再证明修改后输出未变。
```

性能提示词要给出测量结果，而不是印象：

```text
/poteto-mode 在这个测试样本上，启动需要 1.8 秒。追踪它，修复测量出的原因，给我看前后对比。
```

每个提示词都会路由到对应的行动手册（[缺陷修复](../../../skills/poteto-mode/playbooks/bug-fix.md)、[功能开发](../../../skills/poteto-mode/playbooks/feature.md)、[重构](../../../skills/poteto-mode/playbooks/refactoring.md)、[性能问题](../../../skills/poteto-mode/playbooks/perf-issue.md)），行动手册会补上你没输入的步骤：先复现再修复，实现前先说明数据结构，重构前先固定行为，优化前先做性能分析。

如果要持续改进一个数字，可以使用[爬坡行动手册](../../../skills/poteto-mode/playbooks/hillclimb.md)。给它指标、目标和最低尝试次数，它会在固定的测量工具下，每次检验一个假设并循环。它保留有效的改进，回退其余所有修改。

两个性能行动手册都会对数字运行 [`/benchmark-checklist`](../../../skills/benchmark-checklist/SKILL.md)。性能问题行动手册会核验基线及其后的每个数字；爬坡行动手册会在固定测量工具之前核验工具本身。[验证并交付](./06-verify-and-ship.md#用-benchmark-checklist-核验测量数字)介绍了何时需要你自己输入它。

有时，你想在任何修复之前先找到原因。对于仍在发生的症状，例如内存泄漏、空闲 CPU 空转或视觉异常，[运行时取证行动手册](../../../skills/poteto-mode/playbooks/runtime-forensics.md) 会为运行中的进程添加插桩。对于你已经采集的性能分析文件，[跟踪取证行动手册](../../../skills/poteto-mode/playbooks/trace-forensics.md) 会读取产物，并把热点栈帧映射到源码。两者都返回诊断，而不是修复：

```text
/poteto-mode 这是启动缓慢的 cpuprofile。告诉我时间花在哪里，以及哪些源码行占用了这些时间。暂时不要修复。
```

## 用 `/tdd` 先写失败测试

当缺陷有一条成本低廉的本地测试路径时，整个提示词可以只有两个词：

```text
/tdd 实现
```

在已有上下文中，这就足够了。[`/tdd`](../../../skills/tdd/SKILL.md) 会写出因预期原因而失败的最小测试，然后进行修复，再重新运行测试。如果测试需要大范围搭建测试工具或使用脆弱的 mock，技能会明确说明，并改用最接近的可执行检查。不要强迫一个真实命令能提供更强证据的场景去写测试。

## 按名称加载 TypeScript 规则

[`typescript-best-practices`](../../../skills/typescript-best-practices/SKILL.md) 把类型系统原则转化为具体规则：可辨识联合、边界处的 `unknown`、穷尽所有变体、由 schema 推导的类型。它不会自动加载，因此当任务涉及 `.ts` 或 `.tsx` 文件时，输入 `/typescript-best-practices`。

## 提交之前先清理

[创建 PR 行动手册](../../../skills/poteto-mode/playbooks/opening-a-pr.md) 会在每次提交之前对差异运行 `/deslop`；poteto-mode 会把 [`/unslop`](../../../skills/unslop/SKILL.md) 应用于 PR 描述和提交正文。`/deslop` 随 `cursor-team-kit` 插件提供，不包含在 pstack 中。如果你没有它，可以用朴素的语言要求同样的结果：删除复述代码的注释、没有依据的防御性判断、已失效的兼容分支和无关修改。

对于文字，`/unslop` 接受一个目标和你拥有的额外规则：

```text
/unslop readme 的修改，不要使用破折号
```

你会形成自己的简写。对于 `unslop that, tighten it` 这样简洁的提示词，技能也能正确理解意图。

## 用 `/no-comments` 删除注释

注释需要单独审查，而且不应由写下注释的代理来审查。作者会像你维护自己的注释一样维护它。因此，在审查之前，把它交给新视角：

```text
/no-comments 这个差异
```

[`/no-comments`](../../../skills/no-comments/SKILL.md) 会启动 [Comment Sicko](../../../agents/comment-sicko.md)，这是一个只读审查代理，只有一份简短的保留清单：许可证头、公共 API 的文档注释、解释代码无法表达之内容的链接，以及你无法重塑的外部依赖所强制的行为说明。其余全部删除。你自己代码中令人意外的部分不会获得这种豁免。注释会作为重构标记返回，`/no-comments` 会在根因处修复它接受的标记。当一条注释声称存在约束、并写有“不要删除”时，技能会提议把该主张编码为类型、测试或 lint。无论哪种方式，注释都会被删除。

分工值得记清：`/deslop` 清理代码中的冗余，`/unslop` 清理文字中的冗余，`/no-comments` 则把注释交给没有写下它们的审查代理。

**陷阱：** 清理不是可选的点缀。带有复述代码的注释和防御性死代码的差异，会让审查者觉得工作尚未完成；额外代码也正是下一个缺陷藏身的地方。如果差异显得臃肿，在提交前说 `deslop it`，不要等审查指出后再处理。

下一页：[验证并交付](./06-verify-and-ship.md)。
