# Claude Code in Action
 
**Path:** Claude Forward Deployed Engineer (FDE) Path, Course 06
**Provider:** Claude Academy (Anthropic)
**Completed:** December 17, 2026
**Certificate:** [claude-code-in-action-badge.pdf](./claude-code-in-action-badge.pdf)
**Course link:** https://academy.claude.com/courses/claude-code-in-action
 
---
 
## Overview
 
Claude Code 101 covered the fundamentals: the agentic loop, context management, CLAUDE.md, subagents, skills, MCP and hooks. This course is about running Claude Code on real, long-running work and making its output trustworthy.
 
The course revolves around four questions:
 
1. How do I keep a long session on track?
2. How do I make Claude follow my team's rules every time?
3. How do I verify what Claude built, instead of trusting its own claim?
4. How do I package and share all of this across a team?
 
---
 
## 1. Steering Long Sessions
 
In a long session, the risk is drift: Claude slowly loses the thread, or context fills with noise. The fix is to **scope** the work up front and **steer** it along the way.
 
### Scope: plan before building
 
- Use **Plan mode** to build a thorough plan before any code is written.
- A good plan lets Claude implement without hiccups, because it has already mapped what it needs.
 
### Steer: manage the session while it runs
 
| Command | Purpose | Key detail |
|---|---|---|
| `/compact` | Compress the session to free up context | Always add instructions (for example, what to focus on). A bare compact risks dropping important details; instructions tell Claude what to emphasize. |
| `/rewind` | Restore an earlier checkpoint | Every submitted user prompt is a checkpoint. You can restore to one, or get a summary from that point onward. |
| `/goal` | Hand over more autonomy | Define what "done" looks like instead of listing steps, and give Claude something to verify its output against. |
| `/loop` | Re-run a prompt on a repeating interval | Useful for polling something external (for example Slack, or a deploy). Runs at the interval you set; stop it with `Esc`. |
 
**Takeaway:** `/compact` with instructions, `/rewind` for mistakes, `/goal` for outcome-driven autonomy, `/loop` for recurring checks.
 
---
 
## 2. Parallel Work with Worktrees
 
- Each agent or Claude session can have its own **worktree**, so parallel sessions never conflict.
- Start a session in a named worktree:
 
```bash
claude --worktree feature-auth
```
 
- When the session ends, Claude automatically removes the worktree if it is clean.
- A **`.worktreeinclude`** file at the repo root lists gitignored files (for example `.env`) that should be copied into each new worktree.
 
---
 
## 3. CLAUDE.md: Where It Lives and How to Write It
 
CLAUDE.md is loaded every time Claude starts. It can live in four places:
 
| Level | Location | Purpose |
|---|---|---|
| Managed policy | Org-level file | Controlled by the platform team; applies organization-wide |
| User | `~/.claude/CLAUDE.md` | Personal preferences that follow you across every project |
| Project | `CLAUDE.md` in the repo | Shared with the team through version control |
| Local | `CLAUDE.local.md` | Personal notes for this repo only; add to `.gitignore` so it is not committed |
 
### Splitting large files with imports
 
Break a big CLAUDE.md into focused files and import them:
 
```markdown
@.claude/conventions/code-style.md
```
 
### Phrasing rules
 
1. **Be specific and checkable.** "Use 2-space indentation" beats "format code nicely."
2. **Always name the replacement.** Do not just ban something; say what to use instead.
 
### Maintaining it
 
- CLAUDE.md is a **living document**. Each time Claude does something wrong, tell it to add a rule to CLAUDE.md.
- Treat it like **production code**: if you cannot justify a line, delete it.
- **The leaner the file, the more of it Claude follows.**
 
---
 
## 4. Choosing the Right Mechanism
 
Three tools, three jobs:
 
| Mechanism | Use it for |
|---|---|
| **CLAUDE.md** | Conventions |
| **Skills** | Procedures tied to a specific task |
| **Hooks** | Rules that cannot be skipped |
 
### Hooks
 
Hooks let you hard-code rules that run deterministically:
 
- **PreToolUse** runs before a tool call and is used for **blocking**.
- **PostToolUse** runs after a tool call and is used for **formatting and logging**.
 
### Skills can carry more than a SKILL.md
 
- A skill folder can include its own tools, scripts and reference files (for example `reference.md`).
- To keep `SKILL.md` lean, move detail into side docs and reference them from it.
 
---
 
## 5. The Verification Skill
 
The first skill worth building is a **verification skill**. After building a feature or refactoring, you double-check the result every time. Automating that check removes the repetition.
 
It fires on its own when its description matches the task, and it tells Claude to:
 
1. Run the test suites
2. Read the diff
3. Check that no test was weakened just to make it pass
4. Check for changes that were not asked for
5. Check for dependencies added for a single feature
6. Return evidence with a clear pass or fail
 
Stored in `.claude/skills/`, it means the **whole team inherits the same verification**, so all code is checked the same way.
 
---
 
## 6. Permission Modes
 
Six modes, from most to least restrictive in spirit:
 
| Mode | Behavior | Best for |
|---|---|---|
| **Manual** | Read-only; asks permission for everything | Maximum caution |
| **Accept Edits** | Accepts file edits and bash commands | When you review the code yourself |
| **Plan** | Researches and plans without acting | Scoping work |
| **Auto** | Accepts everything, with a classifier reviewing each action | Autonomous work with a safety net |
| **Don't Ask** | Only pre-approved tools run; everything else is blocked | CI pipelines |
| **Bypass Permissions** | Skips all permission checks | Dangerous; avoid outside isolated environments |
 
**Important:** the Auto mode classifier checks **intent**, not **correctness**. Pair it with a **Stop hook** that runs the tests to check the work is actually right.
 
---
 
## 7. Restoring Context and Automation
 
- **SessionStart hook with `compact` as the matcher** re-adds plain text to context after a compact, restoring critical details.
- **`/schedule`** creates routine tasks that run on Anthropic's cloud infrastructure.
- For more control and your own environment, use **headless mode**. The `-p` flag pipes data through your own script:
 
```bash
claude -p "your prompt"
```
 
- **`--bare`** skips auto-discovery of plugins, skills and similar config, giving a fresh Claude. It suits **CI**, where you want the run to depend less on the machine's setup.
 
---
 
## 8. Verifying Claude's Work
 
Claude can claim the tests pass when they do not. Do not rely on the claim; build verification into the workflow.
 
1. **Stop and PostToolUse hooks** guarantee the tests actually run, instead of relying on Claude's word.
2. **Independent subagent reviewer.** Run a subagent that reviews the code with a fresh mind and no context on how it was built.
3. **Inspect the changes directly.** Run `git diff <commit>` against the commit Claude started from, then `git status` to list new files Claude touched.
4. **Exit-code feedback loop.** A hook that exits with a failure code (exit 2) feeds the failure straight back into Claude, which reads it and fixes the problem without being asked.
 
---
 
## 9. Claude Code Plugins
 
A **plugin** is one installable unit that packages everything together: MCP servers, agents, subagents, skills, hooks and config files.
 
### Sharing with a team
 
Centralize plugins in a marketplace so teammates can install them:
 
```bash
/plugin marketplace add your-org/claude-plugins
/plugin install <plugin>@<marketplace>
```
 
### Plugins and existing config
 
Plugins do not overwrite your configuration; they run alongside it. For example, your own PreToolUse hook and a plugin's PreToolUse hook **stack** and both run.
 
### Plugin structure
 
```
<plugin-name>/
  .claude-plugin/plugin.json
  skills/<skill-name>/SKILL.md
  agents/<agent-name>.md
  hooks/hooks.json
  .mcp.json
```
 
---
 
## Quick Reference
 
| Need | Use |
|---|---|
| Scope a task before coding | Plan mode |
| Shrink context safely | `/compact` with focus instructions |
| Undo to an earlier point | `/rewind` |
| Autonomous, outcome-driven work | `/goal` |
| Recurring check or poll | `/loop` |
| Parallel sessions without conflict | `claude --worktree <name>` |
| Team-wide conventions | Project `CLAUDE.md` |
| Personal, uncommitted notes | `CLAUDE.local.md` |
| Task procedure | Skill |
| Rule that must never be skipped | Hook |
| Guarantee tests run | Stop and PostToolUse hooks |
| Unbiased review | Fresh-context subagent reviewer |
| Reproducible CI runs | `--bare`, Don't Ask mode, `-p` |
| Share setup with a team | Plugin and marketplace |
 
---
 
## Key Takeaways
 
1. **Scope first, then steer.** Plan mode up front; compact with instructions, rewind and goals along the way.
2. **Keep CLAUDE.md lean.** Every line must earn its place; specific, checkable rules that name the replacement.
3. **Match the tool to the job.** CLAUDE.md for conventions, skills for procedures, hooks for non-negotiables.
4. **Never trust a claim of success.** Verify with hooks, diffs and a fresh-context reviewer.
5. **Auto mode checks intent, not correctness.** Always pair it with a test-running Stop hook.
6. **Package what works.** Plugins turn a personal setup into something the whole team inherits.
