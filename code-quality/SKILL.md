---
name: code-quality
description: Code quality standards for Light Protocol. Use when reviewing, writing, or refactoring code. Covers naming, structure, comments, tests, documentation. Triggers on code review requests, quality checks, or writing production code.
---

# Code Quality Standards

Produce consistent, non-verbose, high-quality code.

## Core Principles

1. **Word-by-word precision** - Every word must earn its place
2. **Describe exactly what happens** - Not what it "handles" or "manages"
3. **Remove before adding** - Delete unnecessary code, comments, imports
4. **Code is documentation** - Self-documenting code beats comments

## Language Precision

| Avoid | Use Instead |
| ----- | ----------- |
| handles | calls, invokes, executes |
| manages | stores, updates, deletes |
| processes | parses, validates, transforms |
| enables | (delete - describe what it does) |
| provides | (delete - describe what it does) |
| operations | create, update, close, transfer |
| comprehensive | (delete) |
| robust | (delete) |

## Comments

**Rule:** Why, not what. Max 1-2 per function unless explaining cryptography.

**Good:**
```rust
// Truncate to BN254 field size
```

**Bad:**
```rust
// Get the account
```

## Domain References

| Domain | Reference |
| ------ | --------- |
| Rust programs | [references/rust-programs.md](references/rust-programs.md) |
| Rust client | [references/rust-client.md](references/rust-client.md) |
| TypeScript | [references/typescript.md](references/typescript.md) |
| CLAUDE.md | [references/claude-md.md](references/claude-md.md) |
| README | [references/readme.md](references/readme.md) |
| Solana tips | [references/solana-tips.md](references/solana-tips.md) |
| Rust tests | [references/rust-tests.md](references/rust-tests.md) |
| AI cleanup | Use `code-simplifier` skill |
| Prose quality | Use `code-slop` skill |

## Checklist

Before submitting:

- [ ] No vague verbs (handles, manages, processes)
- [ ] No promotional language (robust, comprehensive, powerful)
- [ ] No redundant comments restating code
- [ ] No unused imports or dead code
- [ ] Consistent naming per domain conventions
- [ ] `cargo fmt` / `prettier` applied

**For examples:**

- [ ] New examples match existing file structure exactly
- [ ] No comments added unless existing examples have them
- [ ] Error handling matches existing (`.unwrap()` / propagation)
- [ ] README follows existing format (operation list, minimal)