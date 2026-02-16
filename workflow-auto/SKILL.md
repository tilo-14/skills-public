---
name: workflow-auto
description: Autonomous execution for long-running tasks. Plans with task dependencies, agent teams for parallel work, checkpoint commits, error recovery. Use for any multi-step task requiring autonomous execution. Replaces workflow-loop.
allowed-tools: Bash(git:*), Bash(cargo:*), Bash(anchor:*), Bash(light:*), Bash(npm:*), Bash(pnpm:*), Read, Grep, Glob, Write, Edit, Task, TodoWrite, Skill, AskUserQuestion, mcp__deepwiki__ask_question, mcp__claude-code-docs__SearchClaudeCodeDocs
---

# Autonomous Execution

Run multi-step tasks to completion without user intervention.

## Core Principles

- NEVER STOP until the goal is reached
- USE AskUserQuestion liberally during planning — clarify everything upfront
- NEVER ASK questions during execution (all resolved in planning phase)
- ALWAYS RECOVER from errors autonomously
- USE SUBAGENTS and TEAMS when stuck or for parallel work

## Planning Phase

Before execution, the plan MUST be complete.

- Use AskUserQuestion for ANYTHING unclear — don't guess or assume
- Ask ALL questions upfront — nothing unresolved enters execution
- Identify potential blockers: permissions, dependencies, unknowns
- Write the plan file with YAML task format (below)

### Permissions

Request ALL needed permissions during planning. Use AskUserQuestion to confirm:
- Which tools and commands the task requires
- Any destructive or irreversible operations
- File system paths that will be modified

Once execution starts, work within granted permissions only. Do not attempt commands that trigger new permission prompts — find an alternative approach instead.

### Final Plan Review (REQUIRED)

Use AskUserQuestion to confirm before execution begins:
- Overall approach looks correct
- All permissions granted
- Ready to proceed with autonomous execution

Update the plan header:

```markdown
## IMPORTANT - Autonomous Execution Mode

- This plan must execute without user intervention
- All questions have been resolved in planning phase
- All permissions have been granted upfront
- Use subagents for research, parallel work, or when stuck
- If blocked, find alternative approach - do not stop
- Keep working until ALL todos are complete
```

## Plan Format

```yaml
goal: "One-sentence goal"
skills: [code-quality]  # invoke via Skill tool before execution

tasks:
  - id: 1
    desc: "Research existing patterns"
    execution: subagent
    depends_on: []
  - id: 2
    desc: "Write shared utilities"
    execution: team
    depends_on: [1]
    checkpoint: true
  - id: 3
    desc: "Write implementation"
    execution: team
    depends_on: [1]
    checkpoint: true
  - id: 4
    desc: "Run tests"
    execution: lead
    depends_on: [2, 3]
```

### Execution types

| Type | Tool | Use when |
|------|------|----------|
| `subagent` | Task tool (fire-and-forget) | Read-only research, codebase exploration |
| `team` | TeamCreate + SendMessage | 2+ parallel tasks that edit files |
| `lead` | Direct execution | Serial work, verification, final checks |

### Rules

- Tasks at same dependency level with `execution: team` run as parallel team workers
- Tasks with `execution: subagent` launch via Task tool in a single message
- `execution: lead` tasks run sequentially
- Maximum 10 concurrent agents (workers + subagents)
- `checkpoint: true` (default when files change) commits after completion

## Execution Protocol

1. **Load skills** — invoke each in `skills:` via Skill tool
2. **Track with TodoWrite** — create entries from plan, update in real time
3. **Dispatch by type:**
   - `subagent`: `Task(prompt="...", subagent_type="Explore")`
   - `team`: see [references/teams.md](references/teams.md)
   - `lead`: execute directly
4. **Review** — after each task that changes code, verify:
   - The task goal is achieved
   - No constraints violated (CLAUDE.md, plan requirements)
   - No regressions introduced
5. **Checkpoint** — see [references/checkpoints.md](references/checkpoints.md)
6. **Next task** — first task with all `depends_on` completed
7. **Generate new todos** — planning phases can create additional tasks during execution

## Error Recovery

1. **Retry** same approach (up to 3 attempts)
2. **Alternative** — different strategy or fresh subagent
3. **DeepWiki** — query relevant repo (table below)
4. **Skip and note** — continue with other tasks
5. **AskUserQuestion** — only for critical blockers with no alternative

### DeepWiki repos

| Topic | Repo |
|-------|------|
| Light Protocol | `Lightprotocol/light-protocol` |
| Solana | `blueshift-gg/blueshift-dashboard` |
| Anchor | `coral-xyz/anchor` |
| Claude Code | `anthropics/claude-code` |
| Agent Skills | `anthropics/skills` |

## Completion

1. ALL tasks marked completed in TodoWrite
2. Shut down any active team (`shutdown_request` to each worker)
3. Provide summary: what changed, what was skipped, open issues

## Activation Checklist

- [ ] Plan detailed enough for hours of autonomous work
- [ ] All questions asked and answered
- [ ] All permissions requested and granted
- [ ] No ambiguous requirements remain
- [ ] Success criteria clear

## Activation

1. Confirm checklist above
2. AskUserQuestion for final approval
3. "Autonomous mode activated." — begin execution

**WARNING:** Once execution starts, no stops for questions or permissions. Resolve everything NOW.