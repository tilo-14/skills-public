# Rust Test Standards

Standards for maintainable integration tests.

---

## 1. Setup Architecture

### Rich Default Setup

Do harmless setup once. Create variants only for different account states.

**Harmless operations** (include in default `setup()`):
- `freeze_authority: Some(...)` - no effect if never used
- Delegate approval - no effect if delegate never acts
- Standard token amount - consistent baseline

### One Struct Pattern

```rust
pub struct SetupContext {
    pub rpc: LightProgramTest,
    pub payer: Keypair,
    pub mint: Pubkey,
    pub ata: Pubkey,
    pub delegate: Keypair,
}
```

Single struct for all tests. Adding fields won't break existing tests (with `..`).

### Setup Variants

Create variants only when account **state** differs:

| Function | State | Use case |
|----------|-------|----------|
| `setup()` | Funded, unfrozen, delegate approved | Most tests |
| `setup_empty_ata()` | Zero balance | close, mint_to |
| `setup_frozen()` | Account frozen | thaw |

**Don't create variants for:**
- Optional features (freeze_authority presence)
- Different amounts (hardcode in test)
- Different decimals (standardize on 9)

---

## 2. Test Structure

### Destructure with `..`

```rust
// Good: Future-proof
let SetupContext { mut rpc, payer, ata, .. } = shared::setup().await;

// Bad: Breaks when struct changes
let SetupContext { rpc, payer, mint, ata, delegate } = shared::setup().await;
```

### Hardcode Constants

Constants belong in test body, not struct:

```rust
// Good: Self-contained
let initial_amount = 1_000_000u64;
assert_eq!(token.amount, initial_amount - burn_amount);

// Bad: Hidden dependency
assert_eq!(token.amount, ctx.initial_amount - burn_amount);
```

### Test File Organization

```rust
mod shared;

use light_client::rpc::Rpc;
use light_token_sdk::token::Burn;
use shared::SetupContext;
use solana_sdk::signer::Signer;

#[tokio::test(flavor = "multi_thread")]
async fn test_burn() {
    // Setup
    let SetupContext { mut rpc, payer, mint, ata, .. } = shared::setup().await;

    // Execute
    let burn_ix = Burn { /* ... */ }.instruction().unwrap();
    rpc.create_and_send_transaction(&[burn_ix], &payer.pubkey(), &[&payer])
        .await
        .unwrap();

    // Assert
    let token = /* fetch and deserialize */;
    assert_eq!(token.amount, expected);
}
```

---

## 3. Code Quality

### Naming

| Element | Convention | Example |
|---------|------------|---------|
| Setup function | `setup_<state>` | `setup_frozen()` |
| Test function | `test_<operation>` | `test_burn` |
| Context struct | `<Scope>Context` | `SetupContext` |
| Amounts | Descriptive suffix | `initial_amount`, `burn_amount` |
| Transaction | `tx` | `let tx = ...` |

### Formatting

Multi-argument function calls: one argument per line.

```rust
// Good
const { mint, transactionSignature } = await createMintInterface(
    rpc,
    payer,
    mintAuthority,
    null, // freezeAuthority
    9, // decimals
    mintSigner,
    { commitment: 'confirmed' },
);

// Bad
const { mint, transactionSignature } = await createMintInterface(rpc, payer, mintAuthority, null, 9, mintSigner, { commitment: 'confirmed' });
```

### Error Handling

Use `.unwrap()` in tests. Panics produce clear failure messages.

```rust
// Good
rpc.create_and_send_transaction(&[ix], &payer.pubkey(), &[&payer])
    .await
    .unwrap();
```

### Assertions

Test one thing. Skip implementation details.

```rust
// Good: Focused
assert_eq!(token.amount, initial_amount - burn_amount);

// Avoid: Over-testing
assert_eq!(token.owner, expected_owner);
assert_eq!(token.mint, expected_mint);
assert_eq!(token.amount, expected_amount);
```

---

## 4. Anti-Patterns

### Struct Proliferation

```rust
// Bad
pub struct SetupContext { /* ... */ }
pub struct SetupWithDelegateContext { /* ... */ }
pub struct SetupWithFreezeContext { /* ... */ }

// Good: One struct
pub struct SetupContext { /* all fields */ }
```

### Setup Function Explosion

```rust
// Bad: Combinatorial
setup()
setup_with_freeze()
setup_with_delegate()
setup_with_freeze_and_delegate()

// Good: Rich default + state variants
setup()           // Full features
setup_empty_ata() // Different balance
setup_frozen()    // Different frozen state
```

### Over-Parameterization

```rust
// Bad
pub async fn setup(amount: u64, decimals: u8, with_freeze: bool) -> SetupContext

// Good
pub async fn setup() -> SetupContext  // Sensible defaults
```

### Leaking Constants

```rust
// Bad: Constant in struct
pub struct SetupContext {
    pub initial_amount: u64,  // Always 1_000_000
}

// Good: Test defines constant
let initial_amount = 1_000_000u64;
```

---

## 5. Quick Reference

| Pattern | Rule |
|---------|------|
| Struct count | One per scope |
| Setup variants | Only for state differences |
| Destructuring | Always use `..` |
| Constants | Hardcode in test body |
| Assertions | One per behavior |
| Error handling | `.unwrap()` |

### Checklist

- [ ] Use existing `SetupContext`
- [ ] Use `..` when destructuring
- [ ] Hardcode constants in test
- [ ] One test function per instruction
- [ ] Name after operation (`test_burn`)
- [ ] Minimal assertions
- [ ] No new variants unless state differs
