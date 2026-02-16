# CLAUDE.md Standards

AI-readable program documentation.

## Required Sections

### Header

```markdown
# Program Name

One-line description of what the program does.

## Summary

- 2-5 bullet points
- Key functionality
- Notable constraints
```

### Source Structure

```markdown
## Source Structure

\`\`\`
program/
├── src/
│   ├── lib.rs           # Entry point, instruction dispatch
│   └── state.rs         # Account structs (if separate)
└── tests/
    └── test.rs          # Integration tests
\`\`\`
```

### Accounts Table

```markdown
## Accounts

### AccountName (type: compressed/PDA/regular)

| Field | Type | Hashing | Description |
| ----- | ---- | ------- | ----------- |
| `owner` | `Pubkey` | `#[hash]` | Account owner |
| `value` | `u64` | None | Stored value |

**Address derivation:**
\`\`\`rust
derive_address(&[b"seed", key.as_ref()], &tree, &program_id)
\`\`\`
```

### Instructions Table

```markdown
## Instructions

| Discriminator | Instruction | Accounts | Logic |
| ------------- | ----------- | -------- | ----- |
| 0 | `Create` | signer (mut), remaining_accounts | Validates tree. Derives address. Calls `new_init()`. |
| 1 | `Update` | signer (mut), remaining_accounts | Calls `new_mut()`. Modifies state. Invokes Light System. |
```

### Security Table

```markdown
## Security

| Check | Location | Description |
| ----- | -------- | ----------- |
| Address tree validation | `create:60-63` | Rejects if `tree != ADDRESS_TREE_V2` |
| Owner verification | All mutations | Owner in account hash verification |
```

### Errors Table

```markdown
## Errors

| Code | Name | Description |
| ---- | ---- | ----------- |
| 1 | `Unauthorized` | Signer is not authorized |
| 2 | `Overflow` | Arithmetic overflow |
```

## Anti-Patterns

| Avoid | Why |
| ----- | --- |
| "handles account operations" | Vague - say what it does |
| "robust", "comprehensive" | Marketing language |
| Separate "Key Concepts" sections | Integrate into descriptions |
| "This program..." intros | Redundant - just describe |

## Reference Examples

- `/home/tilo/Workspace/program-examples/counter/CLAUDE.md`
- `/home/tilo/Workspace/program-examples/zk/zk-id/CLAUDE.md`