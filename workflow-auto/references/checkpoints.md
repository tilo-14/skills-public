# Checkpoints

Commit after each task with `checkpoint: true` or any task that changed files.

## Commit format

```bash
git add -A && git commit -m "[auto] Task {id}: {desc}"
```

Body: files changed (abbreviated if >10).

## Skip when

- `checkpoint: false`
- No file changes
- `subagent` tasks (read-only)

## Recovery from interruption

### Find last checkpoint

```bash
git log --oneline --grep="\[auto\]"
```

### Check status

Read TodoWrite: which tasks are completed, in_progress, pending.

### Resume

Start from first non-completed task. Dependencies satisfied (checkpoints exist).

### In-progress task at interruption

Working tree may have partial changes:

- **Keep:** complete the task manually
- **Rollback:** `git reset --hard HEAD`, re-dispatch

## Rollback to specific task

```bash
git log --oneline --grep="\[auto\] Task"
git reset --hard <commit-hash>
```

Mark later tasks as pending in TodoWrite, re-run.