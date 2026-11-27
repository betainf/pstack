# 在 Claude Code 中使用 pstack

pstack 技能使用的是 Cursor 名称。在 Claude Code 中，每个会话先阅读本文件一次，再用下面的表格映射技能中的每个 Cursor 名称。`<pstack>` 表示包含 `skills/` 和 `docs/` 的目录。如果某个 Cursor 字段没有对应行，就省略它并说明原因。绝不传入工具 schema 会拒绝的字段或值。

## 工具

| Cursor | Claude Code |
| --- | --- |
| `Task` | `Agent` |
| `AskQuestion` | `AskUserQuestion`。在 `-p` 模式下它不存在，因此用纯文本提问。 |
| 打开待办列表，或把步骤复制到待办列表工具中 | 如果会话提供 `TodoWrite`，就使用它。否则在回复中保留列表，并在每个阶段更新。 |
| 运行另一个 pstack 技能（`/name` 或“**name** 技能”） | `Read` `<pstack>/skills/<name>/SKILL.md` 并遵循它。`Skill` 工具会拒绝大多数 pstack 技能。告诉用户输入时，写成 `/pstack:<name>`。 |
| `Grep`、`Glob` | 会话没有 `Grep` 或 `Glob` 时，使用 `Bash` 执行 `rg`。 |

## 子代理字段

| Cursor | Claude Code |
| --- | --- |
| `subagent_type: generalPurpose` | `subagent_type: "general-purpose"` |
| `poteto-agent`、`comment-sicko` | `pstack:poteto-agent`、`pstack:comment-sicko` |
| `poteto-agent` 文件中的 `model:` 行 | 它保存的是 Cursor 标识符。在每次启动 `pstack:poteto-agent` 的 `Agent` 调用中，都传入按照模型表映射的 `model` 和 `effort`，确保该标识符不会到达 API。 |
| `readonly: true` | `subagent_type: "Explore"`。它仍保留 `Bash`，因此任务说明中还要写“不要修改文件”，并在之后检查 `git status`。 |
| `readonly: false` | `general-purpose`。它保留会话的 MCP 服务器。 |
| `environment: "cloud"` | `isolation: "worktree"`。指定工作代理检出的分支或提交。 |
| `environment: "local"` | 省略。 |
| `cloud_base_branch: <b>` | 告诉工作代理先检出 `<b>`。 |
| `run_in_background: true` | 省略。子代理默认在后台运行，完成后会通知你。 |
| `resume` | 启动一个新代理，并把先前结果粘贴到它的任务说明中。 |
| `file_attachments` | 在任务说明中列出路径。 |

## 模型

| Cursor | Claude Code |
| --- | --- |
| `claude-<family>-<version>-<effort>[-fast]`，例如 `claude-opus-5-5-xhigh` | `model: "opus"` 和 `effort: "xhigh"`。`model` 只接受 `opus`、`sonnet`、`haiku`、`fable`。省略 `-fast`。 |
| `gemini-*` 或其他非 Claude 标识符 | 省略 `model`，让代理使用会话模型，并明确说明这一点。 |
| `auto` 或 `inherit-parent` | 省略 `model`。 |
| `pstack-models.mdc` 规则，即 `~/.cursor/rules/pstack-models.mdc` | `~/.claude/rules/pstack-models.md`。Claude Code 会把它加载到每个新会话，因此角色行已经在上下文中。如果没有，就读取该文件。如果文件或角色行缺失，使用技能的默认标识符。 |
| 角色值 `<model> <effort>`，例如 `opus high` | `model: "opus"` 和 `effort: "high"`。 |

## setup-pstack

Claude Code 会把 `~/.claude/rules/` 中的每个 `.md` 文件加载到每个新会话，因此 `setup-pstack` 会把规则写在那里。执行其步骤时做以下调整：

- 检测。检测到的模型是 `Agent` 工具 schema 列出的 `model` 值，每个模型搭配其 `effort` 值中的一个级别。把真实模型写成 `<model> <effort>`，例如 `opus xhigh`。推理级别是最后一个 token，因此预算步骤可以按原样工作。
- 默认值。用上面的行映射每个默认标识符：`claude-opus-5-5-xhigh-fast` 对应 `opus xhigh`，`claude-opus-5-5-high-fast` 对应 `opus high`，`claude-fable-5-2-high` 对应 `fable high`，`gemini-4-neon-xhigh` 对应 `inherit-parent`。
- 写入。写入 `~/.claude/rules/pstack-models.md`，不要 frontmatter；随后写入注释行、`# budget` 行，以及第 5 步中每个角色的一行。覆盖整个文件。绝不把角色行放进 `CLAUDE.md` 或 `AGENTS.md`。

## 路径

| Cursor | Claude Code |
| --- | --- |
| `.cursor/skills/`、`~/.cursor/skills/` | `.claude/skills/`、`~/.claude/skills/` |
| `~/.cursor/plugins/`、`.cursor-plugin/plugin.json` | `~/.claude/plugins/`、`.claude-plugin/plugin.json` |
| `.cursor/rules/*.mdc`、始终应用的规则 | `CLAUDE.md`；没有 `CLAUDE.md` 时使用 `AGENTS.md`。Claude Code 从不读取 `.mdc` 文件。模型规则是例外，见“模型”部分。 |
| `https://github.com/cursor/plugins/blob/main/pstack/<path>` | 文件存在时使用 `<pstack>/<path>`。插件包含技能、`docs/guide/` 和 `README.md`。始终读取本地副本，不要联网获取。用户需要链接时，把 URL 给对方。 |
| `~/.cursor/projects/<slug>/agent-transcripts/` 中的运行记录 | `~/.claude/projects/<slug>/<session>.jsonl`。slug 是工作区路径，其中每个 `/` 和 `.` 都替换为 `-`，因此 `/Users/you/proj` 会变成 `-Users-you-proj`。该目录中直接的 `.jsonl` 文件就是当前会话。其 `<session>/subagents/` 目录保存子代理运行记录。只读取当前工作区对应的目录。 |

## Cursor 专属功能

Claude Code 没有 Cursor Automations、Bugbot、Cursor 云代理或内置 PR 工具。当某一步需要这些功能时，在回复中写一行 `Skipped in Claude Code: <step>. <reason>.`，然后继续下一步。不要停止、询问或重试。如果后续步骤需要被跳过步骤产生的 URL 或密钥等内容，就留下占位符，并在那一行中指出它。

| Cursor | Claude Code |
| --- | --- |
| Cursor Automations：例程、`update_state` 例程调用、`api2.cursor.sh/automations` webhook、例程唤醒，以及 `SendToUser` 密钥请求 | 按上述格式跳过。 |
| Bugbot | Bugbot 在 GitHub PR 上的评论是普通审查线程，因此用步骤给出的代码托管平台命令进行分诊。如果 PR 没有 Bugbot 检查或评论，跳过启动、等待或配置 Bugbot 的步骤。 |
| Cursor 云代理 | `environment: "cloud"` 映射到工作树，与子代理字段部分相同。如果需要云代理本身，例如它的仪表盘状态或它自己的机器，跳过该步骤。 |
| 内置 PR 工具 | 使用步骤给出的代码托管平台命令，例如 `gh pr create`。这不算跳过，因此不要写那一行。 |
