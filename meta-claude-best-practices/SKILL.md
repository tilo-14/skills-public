---
name: meta-best-practices
description: Best practices for agentic coding with Claude Code. Use when asking about workflows, tips, optimization, multi-Claude setups, headless mode, or how to use Claude Code effectively.
---

# Claude Code Best Practices

Reference from Anthropic's official guide (Apr 2025).

## 1. Customize Your Setup

### CLAUDE.md Files

Create CLAUDE.md files to document:
- Bash commands (`npm run build`, `npm run typecheck`)
- Code style guidelines
- Testing instructions
- Repository etiquette
- Developer environment setup

**Locations:**
- Repo root (checked in) - shared with team
- `CLAUDE.local.md` (gitignored) - personal
- Parent directories - for monorepos
- `~/.claude/CLAUDE.md` - global for all sessions

**Tip:** Press `#` to add instructions that Claude auto-incorporates into CLAUDE.md.

### Tool Allowlist

Manage with:
- "Always allow" when prompted
- `/permissions` command
- Edit `.claude/settings.json`
- `--allowedTools` CLI flag

### GitHub CLI

Install `gh` for GitHub interactions (PRs, issues, comments).

---

## 2. Give Claude More Tools

### Bash Tools

Claude inherits your shell. Document custom tools in CLAUDE.md or tell Claude to run `--help`.

### MCP Servers

Configure in:
- Project config (`.mcp.json`)
- Global config
- Use `--mcp-debug` for troubleshooting

### Custom Slash Commands

Store templates in `.claude/commands/`:

```text
.claude/commands/fix-github-issue.md
```

Use `$ARGUMENTS` for parameters. Invoke with `/project:fix-github-issue 1234`.

---

## 3. Common Workflows

### Explore, Plan, Code, Commit

1. Ask Claude to read files (tell it NOT to code yet)
2. Ask for a plan using "think" / "think hard" / "ultrathink"
3. Have Claude implement
4. Commit and create PR

### Test-Driven Development

1. Write tests (tell Claude NOT to create mock implementations)
2. Confirm tests fail
3. Commit tests
4. Write code to pass tests (don't modify tests)
5. Commit code

### Visual Iteration

1. Give Claude screenshot capability (Puppeteer MCP, etc.)
2. Provide visual mock
3. Iterate until result matches mock

### Safe YOLO Mode

```bash
claude --dangerously-skip-permissions
```

Use in containers without internet access.

---

## 4. Optimize Your Workflow

### Be Specific

Bad: `add tests for foo.py`

Good: `write a new test case for foo.py, covering the edge case where the user is logged out. avoid mocks`

### Give Images

- Paste screenshots (macOS: cmd+ctrl+shift+4, then ctrl+v)
- Drag and drop
- Provide file paths

### Course Correct

- Ask for plan before coding
- Press **Escape** to interrupt
- Double-tap **Escape** to edit previous prompt
- Ask Claude to undo changes

### Use /clear

Reset context between tasks to avoid distraction from old content.

### Checklists for Complex Tasks

Have Claude write errors/tasks to a Markdown checklist, then address one by one.

---

## 5. Headless Mode

```bash
claude -p "your prompt" --output-format stream-json
```

**Use cases:**
- Issue triage (GitHub events)
- Subjective code review/linting
- CI/pre-commit hooks

---

## 6. Multi-Claude Workflows

### Separate Review

1. Claude #1 writes code
2. `/clear` or new terminal
3. Claude #2 reviews
4. Claude #3 edits based on feedback

### Multiple Checkouts

- 3-4 git checkouts in separate folders
- Run Claude in each with different tasks
- Cycle through to check progress

### Git Worktrees

```bash
git worktree add ../project-feature-a feature-a
cd ../project-feature-a && claude
```

Clean up: `git worktree remove ../project-feature-a`

### Headless Fan-Out

Loop through tasks programmatically:

```bash
claude -p "migrate foo.py from React to Vue. Return OK or FAIL." --allowedTools Edit Bash(git commit:*)
```

---

## Quick Reference

| Trigger | Thinking Level |
|---------|----------------|
| "think" | Low |
| "think hard" | Medium |
| "think harder" | High |
| "ultrathink" | Maximum |

| Command | Purpose |
|---------|---------|
| `/clear` | Reset context |
| `/permissions` | Manage tool allowlist |
| `/init` | Generate CLAUDE.md |
| `#` | Add to CLAUDE.md |
| Escape | Interrupt |
| Escape x2 | Edit previous prompt |
