# 用原则名称引导工作

pstack 提供了 24 个独立技能形式的原则。`/poteto-mode` 会在每个多步骤任务开始时读取它们的索引，应用任务触发到的原则，并在回复中列出每个已应用的原则，以及它改变了哪项决策。

你不需要调用原则。你使用它们的名称来引导工作。每个名称都指向一条代理已经读过的完整规则，因此一个短语比一段说明更精确地纠正方向。

## 实际引导方式

假设代理正准备在三个现有适配器之上再添加一个新适配器：

```text
使用“先做减法再做加法”。先删除过时的适配器，再设计剩下的部分。
```

假设它因为构建通过就宣称成功：

```text
应用“证明它有效”。运行真实的导入流程，并给我看写入的记录。
```

假设两个并行尝试准备写入同一个分支：

```text
先分离共享状态，再进行串行化。给每次尝试自己的工作树，不要加锁。
```

每个短语之所以有效，是因为背后的规则足够具体。代理仍然必须在回复中说明，这条规则改变了哪项决策。只引用原则、背后却没有决策，意味着代理只是说出了规则名称，并没有应用它。

## 24 个原则简述

核心原则决定构建多少，以及何时重新思考设计：

- [懒惰协议](../../../skills/principle-laziness-protocol/SKILL.md) 优先选择删除，以及能解决问题的最小变更。
- [基础思维](../../../skills/principle-foundational-thinking/SKILL.md) 在写逻辑之前先选择核心数据结构。
- [从第一性原理重新设计](../../../skills/principle-redesign-from-first-principles/SKILL.md) 把新需求当作从第一天起就存在一样整合进来。
- [质疑前提](../../../skills/principle-attack-the-premise/SKILL.md) 写下两次或更多失败修复共同依赖的前提，并在下一次修复前直接检验它。
- [先做减法再做加法](../../../skills/principle-subtract-before-you-add/SKILL.md) 在继续构建之前先移除无用负担。
- [最小化读者负担](../../../skills/principle-minimize-reader-load/SKILL.md) 减少读者必须在脑中保留的层次和隐藏状态。
- [面向结果执行](../../../skills/principle-outcome-oriented-execution/SKILL.md) 让重写收敛到目标设计，而不是保留临时兼容状态。
- [体验优先](../../../skills/principle-experience-first/SKILL.md) 选择用户得到的结果，而不是实现上的便利。
- [穷尽设计空间](../../../skills/principle-exhaust-the-design-space/SKILL.md) 在没有先例时，构建两三个相互竞争的原型。
- [打造杠杆](../../../skills/principle-build-the-lever/SKILL.md) 构建用于执行或证明工作的脚本，让审查者可以重新运行。当代理反复手工做同一件事时，让它写出自己希望拥有的工具或技能。如果脚本可以每次以相同方式完成一步，就使用脚本，把代理留给需要判断的工作。

架构原则决定状态、验证和兼容性放在哪里：

- [领域建模](../../../skills/principle-model-the-domain/SKILL.md) 把重复规则编码到一个结构中，而不是散落在条件判断里。
- [边界纪律](../../../skills/principle-boundary-discipline/SKILL.md) 在边界处验证，并信任内部类型。
- [类型系统纪律](../../../skills/principle-type-system-discipline/SKILL.md) 让非法状态无法表示。
- [让操作幂等](../../../skills/principle-make-operations-idempotent/SKILL.md) 让重试收敛到同一个最终状态。
- [先迁移调用方再删除旧 API](../../../skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md) 在同一波工作中完成迁移和删除。
- [先分离共享状态再串行化](../../../skills/principle-separate-before-serializing-shared-state/SKILL.md) 在增加协调之前先消除共享。

验证原则定义什么算证据：

- [证明它有效](../../../skills/principle-prove-it-works/SKILL.md) 验证真实产物，而不是代理指标。
- [修复根因](../../../skills/principle-fix-root-causes/SKILL.md) 在修改代码之前先复现并追踪到原因。
- [把工作拆成可验证单元](../../../skills/principle-sequence-verifiable-units/SKILL.md) 在开始下一个单元之前，用一个检查结束当前小单元。
- [测试行为而非实现](../../../skills/principle-test-behavior-not-implementation/SKILL.md) 断言代码用户可以观察到的行为，让行为被破坏时测试失败，而内部实现变化时测试仍然通过。
- [解释数字](../../../skills/principle-explain-the-number/SKILL.md) 在任何人信任或报告一个测量数字之前，指出限制它的因素，并排除它测量了其他东西的可能。[`/benchmark-checklist`](../../../skills/benchmark-checklist/SKILL.md) 把它变成七个需要根据真实运行回答的问题。

委派原则让并行工作保持可控：

- [守住上下文窗口](../../../skills/principle-guard-the-context-window/SKILL.md) 把大量阅读交给子代理，把发现留在主聊天中。
- [绝不让人类成为阻塞点](../../../skills/principle-never-block-on-the-human/SKILL.md) 继续推进可逆工作，并展示结果。

还有一个元原则：

- [把经验编码进结构](../../../skills/principle-encode-lessons-in-structure/SKILL.md) 把重复两次的建议转化为 lint、检查或脚本。[`/correct`](../../../skills/correct/SKILL.md) 把它应用到整个仓库，[让 pstack 适合你](./09-make-it-yours.md#用-correct-修复环境)给出了示例。

不必记住这份列表。现在浏览一遍，等发现代理正在做某件本可由其中一个名称避免的事时，再回来查。词汇就是这样留下来的。

下一页：[让 pstack 适合你](./09-make-it-yours.md)。
