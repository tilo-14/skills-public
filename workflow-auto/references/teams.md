# Team Coordination

Create a team when the plan has 2+ tasks with `execution: team` at the same dependency level.

## Lifecycle

### 1. Create team

```
TeamCreate(team_name="<goal-slug>", description="<goal>")
```

### 2. Spawn workers

For each parallel `execution: team` task:

```
Task(
  prompt="<task desc + context from prior tasks>",
  subagent_type="general-purpose",
  team_name="<team-name>",
  name="<task-slug>"
)
```

Name workers after their task (e.g., "common-writer", "test-writer").

### 3. Assign tasks

```
TaskCreate(title="<task desc>", team_name="<team-name>")
TaskUpdate(task_id="<id>", owner="<worker-name>", status="in_progress")
```

### 4. Monitor

Workers send results via SendMessage when done, then go idle. Idle is normal — means "waiting", not "broken". Messages arrive automatically.

### 5. Next wave

When all team tasks at a dependency level complete:

- Assign unblocked tasks to existing workers or spawn new ones
- Or proceed to `lead` tasks

### 6. Shutdown

```
SendMessage(type="shutdown_request", recipient="<worker>", content="All tasks complete")
```

Wait for shutdown_response from each worker.

## Error handling

1. Send error context to worker, ask to retry
2. After 3 attempts, spawn fresh worker for same task
3. Still stuck: reassign to lead

## Rules

- Max 10 agents total (workers + subagents)
- Refer to workers by NAME, not UUID
- SendMessage for communication (plain text, not JSON)
- TaskUpdate to mark tasks completed
- Broadcast sparingly — costs scale with team size