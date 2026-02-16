---
name: use-agent
description: Coordinate multiple Claude Code sessions to work on a task in parallel using agent teams. Use when splitting work across roles (reviewer, analyst, implementer), running parallel subtasks, or when "/use-agent [task]" is invoked. Covers team creation, task assignment, messaging, and cleanup. Use Haiku for lookups and simple edits, Opus for everything else.
---

# Agent team coordination

Create an agent team to work on: $ARGUMENTS

## Setup

Set `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` in environment or settings.json if not already enabled.

## Team architecture

- **Team lead**: Main session that spawns teammates and coordinates
- **Teammates**: Separate Claude instances working on assigned tasks
- **Task list**: Shared work items teammates claim and complete
- **Mailbox**: Messaging system for inter-agent communication

## Process

1. Describe the overall task
2. Define the team structure (roles/perspectives needed)
3. Divide work into independent parallel units
4. Spawn teammates, assign tasks, coordinate via mailbox
5. Clean up team when done (active teammates consume tokens)

## Best practices

- Design independent roles that can work in parallel
- Keep spawn prompts focused (reduces token usage)
- Use Haiku for lookups and simple edits, Opus for everything else
- Use Shift+Up/Down to select and message teammates
- Use Shift+Tab to enter Delegate mode (coordinates through teammates only)

## Example prompt

"Create a team with three perspectives: security reviewer, performance analyst, and API design expert to review the authentication module"
