# Rust Program Standards

## Native Solana Programs

### File Structure

```rust
// 1. External crates
use borsh::{BorshDeserialize, BorshSerialize};
use light_macros::pubkey;
use light_sdk::{...};
use solana_program::{...};

// 2. Constants
pub const ID: Pubkey = pubkey!("...");
pub const LIGHT_CPI_SIGNER: CpiSigner = derive_light_cpi_signer!("...");

// 3. Entry point
entrypoint!(process_instruction);

// 4. Instruction discriminator
#[repr(u8)]
pub enum InstructionType {
    Create = 0,
    Update = 1,
    Close = 2,
}

// 5. Account structs
#[derive(Debug, Default, Clone, BorshSerialize, BorshDeserialize, LightDiscriminator, LightHasher)]
pub struct MyAccount {
    #[hash]
    pub owner: Pubkey,
    pub value: u64,
}

// 6. Instruction data
#[derive(BorshSerialize, BorshDeserialize)]
pub struct CreateInstructionData {
    pub proof: ValidityProof,
    pub value: u64,
}

// 7. Error enum
#[derive(Debug, Clone)]
pub enum MyError {
    Unauthorized = 1,
    Overflow = 2,
}

// 8. Dispatcher
pub fn process_instruction(...) -> Result<(), ProgramError> {
    match instruction_type {
        InstructionType::Create => create(...),
        InstructionType::Update => update(...),
        InstructionType::Close => close(...),
    }
}

// 9. Handlers
pub fn create(...) -> Result<(), ProgramError> { ... }
```

### Naming Conventions

| Element | Pattern | Example |
| ------- | ------- | ------- |
| Account struct | `<Name>Account` | `CounterAccount` |
| Instruction data | `<Action>InstructionData` | `CreateInstructionData` |
| Error enum | `<Program>Error` | `CounterError` |
| Handler function | `snake_case` verb | `create_counter` |
| Constants | `SCREAMING_SNAKE` | `LIGHT_CPI_SIGNER` |

### LightAccount Lifecycle

| Method | Use |
| ------ | --- |
| `new_init()` | Create new account |
| `new_mut()` | Update existing account |
| `new_close()` | Close (can reinitialize) |
| `new_burn()` | Permanently destroy |
| `new_empty()` | Reinitialize closed account |

### CPI Pattern

```rust
LightSystemProgramCpi::new_cpi(LIGHT_CPI_SIGNER, proof)
    .with_light_account(account)?
    .invoke(light_cpi_accounts)?;
```

### Error Handling

- Use `?` propagation
- Custom errors: `ProgramError::Custom(N)`
- Arithmetic: `checked_add/sub/mul/div`

## Anchor Programs

### Structure Differences

```rust
#[program]
pub mod my_program {
    pub fn create(ctx: Context<Create>, value: u64) -> Result<()> { ... }
}

#[derive(Accounts)]
pub struct Create<'info> {
    #[account(mut)]
    pub signer: Signer<'info>,
}

#[account]
pub struct MyAccount {
    pub value: u64,
}

#[error_code]
pub enum MyError {
    #[msg("Unauthorized")]
    Unauthorized,
}
```

### Light SDK with Anchor

```rust
use light_sdk::anchor::*;
// Cargo.toml: features = ["anchor"]
```

## Reference Examples

- Native: `/home/tilo/Workspace/program-examples/counter/native/src/lib.rs`
- Anchor: `/home/tilo/Workspace/program-examples/counter/anchor/programs/counter/src/lib.rs`