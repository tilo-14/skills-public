# AI Artifact Removal

Polish migrated code by removing AI artifacts and verifying code quality.

## Reference Examples

Use these as quality standards:
- `/home/tilo/Workspace/program-examples/counter`
- `/home/tilo/Workspace/program-examples/zk/zk-id`
- `/home/tilo/Workspace/examples-zk-compression`

## Workflow

### 1. Remove AI fluff from documentation

**Delete:**
- "This comprehensive...", "This powerful..."
- "seamlessly", "efficiently", "robust"
- "enables", "provides", "facilitates"
- "In this guide...", "This section will..."
- Emojis

**Keep:** Technical facts, code examples, error conditions

### 2. Clean up code

**Remove:**
- Emojis in code/comments
- Verbose `msg!()` logs (keep only essential ones)
- Redundant code paths
- AI-generated comments ("This function does X")
- Unnecessary imports

**Verify:**
- Consistent formatting: `cargo fmt`
- Clean error messages (no fluff)
- Minimal comments (code is self-documenting)

### 3. Build

```bash
cargo build-sbf
```

Fix any compilation errors.

### 4. Test

```bash
cargo test-sbf
```

All tests must pass.

## Anti-patterns

| AI Fluff | Replace with |
|----------|--------------|
| "This comprehensive function handles..." | Delete or use precise verb |
| "seamlessly integrates" | "calls" or "invokes" |
| "enables users to" | Delete, describe what it does |
| "powerful", "robust", "efficient" | Delete |
| "In order to" | "To" |
| Comments restating obvious code | Delete |

## Quality Checklist

- No emojis anywhere
- No marketing language
- `cargo fmt` applied
- `cargo build-sbf` succeeds
- `cargo test-sbf` passes
- Only essential `msg!()` logs remain
- Comments explain "why", not "what"
