# Rust Client Examples

Rules for `examples-light-token-rust-client`.

## DO NOT

- Do NOT add comments - existing examples have near-zero
- Do NOT use `Result<T, E>` or `?` - use `.unwrap()`
- Do NOT create custom error types
- Do NOT add doc comments
- Do NOT add helper functions in example files
- Do NOT change the setup context pattern

## MATCH Existing Files

| Type | Template File |
|------|---------------|
| Action | `example-actions/wrap.rs` |
| Instruction | `example-instructions/approve.rs` |
| Setup | `src/lib.rs` (context structs) |

## Action Template (15-35 lines)

```rust
use light_token_client::actions::ActionName;
use rust_client::{setup_function, ContextStruct};

#[tokio::main]
async fn main() {
    let ContextStruct {
        mut rpc,
        payer,
        field,
        ..
    } = setup_function().await;

    ActionName {
        field: value,
    }
    .execute(&mut rpc, &payer, &signer)
    .await
    .unwrap();
}
```

## Instruction Template (20-40 lines)

```rust
use light_client::rpc::Rpc;
use light_token::instruction::InstructionName;
use rust_client::{setup, SetupContext};
use solana_sdk::{signature::Keypair, signer::Signer};

#[tokio::main]
async fn main() {
    let SetupContext {
        mut rpc,
        payer,
        ata,
        ..
    } = setup().await;

    let ix = InstructionName {
        token_account: ata,
        owner: payer.pubkey(),
        amount: 500_000u64,
    }
    .instruction()
    .unwrap();

    rpc.create_and_send_transaction(&[ix], &payer.pubkey(), &[&payer])
        .await
        .unwrap();
}
```

## Setup Context Structs

Extend `src/lib.rs` following existing patterns:

```rust
pub struct SetupContext {
    pub rpc: LightProgramTest,
    pub payer: Keypair,
    pub mint: Pubkey,
    pub ata: Pubkey,
    pub decimals: u8,
}
```

Use `..` destructuring to ignore unused fields.

## Import Order

1. Light Protocol crates
2. `rust_client` (local setup)
3. `solana_sdk`

## Reference Examples

- `/home/tilo/Workspace/examples-light-token-rust-client/rust-client/`
