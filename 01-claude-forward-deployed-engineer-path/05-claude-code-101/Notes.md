# Claude Code 101
 
Course 5 of the Claude Forward Deployed Engineer (FDE) path. Notes written in my own words while taking the course.
 
---
 
## 1. What Claude Code is
 
- An agentic coding tool that works directly with your codebase: it reads context, edits files, and runs commands.
- It works as an **agentic loop**: gather context, take action, verify results, and repeat until the task is done.
 
```
Prompt
  |
  v
Gather context --> Take action --> Verify results
  ^                                      |
  |______________________________________|
                     |
                     v
                    Done
```
 
Claude Code is built from four pieces:
 
| Piece | Role |
|---|---|
| Agentic loop | Drives the gather, act, verify cycle |
| Tools | What Claude can actually do (read, edit, run) |
| Managed context window | What Claude currently "remembers" |
| Configurable permissions | What Claude is allowed to do without asking |
 
Other points:
 
- Claude uses semantic understanding to decide which tool to use for a step.
- In **accept edits on** mode, Claude accepts all file edits by default and only asks permission for commands.
- Be as descriptive as possible in the prompt.
 
---
 
## 2. Common workflow
 
**Explore -> Plan -> Code -> Commit**
 
- Claude can run an Explore subagent to understand the codebase without being in Plan mode.
 
For smooth coding:
 
1. Define success criteria in the plan. Tell Claude what "done" looks like.
2. Add tools that help Claude complete its goal.
3. Include a test suite.
 
If Claude keeps running into the same issue, ask it to save its solution in the `CLAUDE.md` file.
 
---
 
## 3. Managing the context window
 
The context window fills up over a session. When it does, Claude **compacts** the session: it decides what to keep and what to summarize.
 
| Command | What it does |
|---|---|
| `/compact` | Compacts the context window |
| `/clear` | Clears the context and starts fresh |
| `/context` | Displays the current context size |
 
When to use which:
 
- Still working on the same feature and need the conversation: `/compact`.
- Starting a completely new feature: `/clear`.
 
Habits that save context:
 
- Be specific with tasks.
- Delegate tasks to subagents when you only need the answer back, not the whole exploration.
- Anything Claude must remember across sessions goes into `CLAUDE.md`.
- MCP servers load their tool names and instructions into context by default, which uses space. Disable the ones that are irrelevant to the project.
 
---
 
## 4. CLAUDE.md
 
- Covers everything Claude needs as context, so it does not have to re-explore the project each session.
- You can reference documentation inside it by adding `@` followed by the file path.
- `/init` makes Claude generate a `CLAUDE.md` based on your codebase.
- Commit it and share it with the team.
 
Two types:
 
| Type | Where it lives | Purpose |
|---|---|---|
| Project level | Project root directory | Shared with the team |
| User level | Config file | Personal preferences |
 
---
 
## 5. Code review
 
- `/diff` shows the lines and files that were edited.
 
When reviewing, check for:
 
1. Changes you did not ask for, such as edited config values or a rewritten helper.
2. Tests that got weaker because they were skipped, deleted, or loosened.
3. New packages and hardcoded values, such as a dependency added for one feature.
 
If anything goes wrong, use `/rewind` to undo the changes.
 
### Two layers of review
 
- The first check is always you.
- The second is a code reviewer that reviews the code without any context, reports its findings, and edits nothing unless you ask.
 
### /code-review levels
 
- `/code-review low`: reports only the findings it is most sure of, so you see fewer false alarms.
- `/code-review high`: casts a wider net, so it may include findings it is less sure of.
- You can also set the effort level with the command to get a lighter or heavier review.
 
### Sorting findings
 
Not every finding needs a fix. Sort them in this order:
 
| Bucket | When | What to do |
|---|---|---|
| Fix now | The problem is real and it matters | Ask Claude to fix it |
| Ask why | The finding is not confirmed or seems off | Quote the exact finding and ask Claude why |
| Leave it | The problem is small | Leave it for later |
 
If a reviewer keeps flagging the same issue, write a rule for Claude that it reads at the start of every session.
 
---
 
## 6. Subagents
 
- Built-in subagents have their own system prompt and context window.
- The subagent system prompt lives in the configuration file.
- A subagent gets its prompt from its parent agent.
 
Built-in types:
 
| Subagent | Used for |
|---|---|
| General Purpose | Multi-step tasks where both exploration and action matter |
| Explore | Exploration tasks |
| Plan | Used in Plan mode to plan things |
 
- You can create custom subagents.
- Subagents are useful for managing the context window.
 
---
 
## 7. Skills
 
Skills hold specialized knowledge for a specific task.
 
| Location | Scope |
|---|---|
| `~/.claude/skills/` | Personal skills, available across all projects |
| `.claude/skills/` (in the project) | Project skills, shared across teammates |
 
- `CLAUDE.md` is always loaded in every conversation.
- `SKILL.md` is only loaded when Claude needs it or decides to use it.
- You can run a skill directly with `/skill-name`.
- To stop Claude from running a skill on its own, add `disable-model-invocation: true` to the skill's frontmatter.
 
---
 
## 8. Model Context Protocol (MCP)
 
Add an MCP server in Claude Code with:
 
```
claude mcp add --transport <type> <url>
```
 
Transport types:
 
| Type | Description |
|---|---|
| `http` | Hosted and managed by service providers, connects over the internet |
| `stdio` | For local processes, runs on your local machine |
 
### Scopes
 
| Scope | Where | Meaning |
|---|---|---|
| Local | Current project | Only for you |
| User | `~/.claude.json` | Available across all your projects |
| Project | `.mcp.json` in the project | Shared across the team and kept in version control, so every teammate gets the correct MCP servers |
 
- `/mcp` lets you disable MCP servers that are not needed in a project, which saves context.
 
---
 
## 9. Hooks
 
- Hooks are **deterministic**: they always run.
- An instruction in `CLAUDE.md` is followed most of the time, but sometimes it is not. Hooks make sure something runs every time, with no exceptions.
- Hooks are configured in the `settings.json` file.
 
Hook events:
 
- `UserPromptSubmit`
- `PreToolUse`
- `PostToolUse`
- `Notification`
- `Stop`
 
Example structure (a `PostToolUse` hook):
 
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write|MultiEdit",
        "hooks": [
          {
            "type": "command",
            "command": "<your command here>"
          }
        ]
      }
    ]
  }
}
```
 
- `matcher`: the trigger rule that makes the hook run.
- `type` / `command`: the thing it will do.
 
### PreToolUse vs PostToolUse
 
- **PreToolUse**: can block tool use that is destructive or not needed. You can hardcode your own rules here. Use it for **blocking**.
- **PostToolUse**: use it for **formatting and logging**.
 
---
 
## Key takeaways
 
- Claude Code is a loop, not a chatbot: gather context, act, verify.
- Context is the scarce resource. Manage it with `/compact`, `/clear`, `/context`, subagents, and by disabling unused MCP servers.
- Put persistent knowledge in `CLAUDE.md`, specialized knowledge in skills, and guaranteed behavior in hooks.
- Always review the diff: unrequested changes, weakened tests, and unnecessary dependencies are the usual problems.
 
