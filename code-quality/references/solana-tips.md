# Code Quality Tips

Tips covering project structure, financial math, access control patterns, naming conventions, custom types, borrow checker patterns, macros.

---

## Tip 1: Project structure

Structure your project. If your whole code lives in a single lib.rs file, it becomes hard to work with (at the latest when a second person looks at your code). Split it up.

Proposed structure:

```
lib.rs
instructions/
  init.rs
  transfer.rs
state/
  global.rs
  lib.rs
```

Your `lib.rs` should just contain code to call the instruction handlers. Each instruction file, such as `init.rs`, shall contain the Accounts struct, validation functions, and the business logic/implementation of this instruction. Each state file, such as `global.rs`, shall contain an account definition, including implementations for that specific state account.

This will make it much easier for everyone working with your code. Anchor has a built-in command to generate your repository with this structure:

```bash
anchor init <NAME> --template multiple
```

**Key point:** Split code into instructions/ and state/ directories; keep lib.rs as the entry point only.

---

## Tip 8: Account struct layout

When designing the structure layouts for your program's onchain data, put fixed-size values at the beginning of your structure, while putting variable-size values (such as Options or Vectors) at the end.

This allows you to always read the fixed-size values at a static offset, which can be helpful for some RPC methods that require a fixed offset.

**Key point:** Fixed-size fields first, variable-size fields last for predictable offsets.

---

## Tip 9: PDA seed patterns

When deciding on the seeds for your PDAs, follow this pattern:

1. Start every seed with a static string, such as `"pool"`
2. Add a special character at the end of each seed prefix, e.g., `"pool"` -> `"pool:"`
3. Alternatively, ensure none of your seed prefixes is a substring of another seed prefix

Example: Different account seeds `"pool"` and `"pool_admin"` should be avoided because `"pool_admin"` starts with `"pool"`. However, `"pool:"` and `"pool_admin:"` is acceptable.

4. Next, use pubkeys in your seed. For example: `"pool:"` + `mint.key()`
5. At the end, add numerical IDs if necessary
6. Avoid using variable-length strings or bytes. If you must, put them at the very end of your seeds

Overall pattern: `static string + pubkey(s) + ID`

Keep it simple. Don't add unnecessary seeds. This pattern covers >90% of cases.

**Key point:** Use pattern `"prefix:" + pubkey + optional_id` for consistent, collision-free PDA derivation.

---

## Tip 20: Integer rounding in financial math

When doing financial math, you're typically using unsigned integers. Rounding occurs on any operation that yields a non-integer result, but is rounded to a whole integer. In Rust, these are generally rounded down.

Examples:
- `2_u32 / 3_u32 = 0_u32` (0.66)
- `3_u32 / 2_u32 = 1_u32` (1.50)
- `5_u32 / 3_u32 = 1_u32` (1.66)

What does this mean? It depends on what you're calculating:
- If calculating the amount of tokens the protocol should give to a user, rounding down is good
- If calculating the amount of tokens a user should give to the protocol, rounding down is bad

Generally, err to the protocol's advantage, otherwise you may become vulnerable to salami slicing attacks.

When reviewing your code, find places where rounding happens and think about whose advantage you're rounding toward. Make sure no user can gain an exploitable advantage.

**Key point:** Always round in the protocol's favor to prevent salami slicing attacks.

---

## Tip 23: Access control patterns

To gate access to your app to whitelisted users, there are several patterns:

**NFT-gated access:** The user provides a signer wallet and an NFT token account of a predefined collection they own. Check that they not only own this token account, but also that `amount = 1`. Otherwise, an attacker could bypass the check with an empty token account.

**Whitelist PDA:** Gate the sign-up instruction through a whitelist PDA with seeds like `["whitelist", whitelisted_user.key()]`. The whitelisted_user must sign the transaction and provide the PDA account, which has been previously created by the administrator.

**Single whitelist account:** A whitelist account with a `Vec<Pubkey>` containing whitelisted accounts. The PDA solution is recommended over this approach.

**Merkle tree:** Define the full whitelist through a single root hash. Users provide an inclusion proof to access the gated instruction. This method has very low on-chain footprint but requires more off-chain engineering to provide the full merkle tree to users and implement proof generation.

**Key point:** NFT gating requires `amount = 1` check; PDA whitelists are simpler; merkle trees minimize on-chain storage.

---

## Tip 24: Never use floats for asset values

What's the best way to represent $420.69? A floating point might sound like a good candidate. This is a horrible idea.

Why? Because the number represents an asset value that must be precise. Floats inherently approximate numbers due to the way they work - floats use binary fractions while finance requires exact decimal numbers.

Examples of float imprecision:
- `0.1 + 0.2 = 0.30000000000000004`
- `0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 = 0.9999999999999999`

Additionally, letting users provide floating point inputs can lead to unexpected bugs because floats implement special numbers such as `+0` and `-0`, `NaN`, `+inf` and `-inf`.

Instead, always use integers, ideally unsigned. Represent $420.69 as `42069` (cents) or scale up to `42069000` for more precision in calculations.

**Key point:** Use unsigned integers with defined precision (cents, basis points) instead of floats.

---

## Tip 30: Empty vector validation

A bug pattern occurs when Vectors are used and their content is verified one by one in a for loop. What happens when the vector is empty? The for loop is entirely skipped and the checks pass, executing the code after the for loop.

Sometimes this isn't an issue, but sometimes the code after the for loop should only execute when valid elements were present.

The solution: Require that the vector isn't empty before processing.

**Key point:** Always validate `!vec.is_empty()` when post-loop logic assumes elements were processed.

---

## Tip 65: Custom traits for Anchor structs

Define and implement your own traits for Anchor's structures to improve code quality.

You may have a dozen different instructions each with their own accounts, but sharing higher-level patterns. For example, each instruction may have an authority, a PDA, and a complex way to check authorization. This authorization check can be the same across instructions, but the accounts may differ.

Define a trait for a subset of your instructions to get the correct involved accounts per instruction, then define the authorization function once on the generic trait.

Light Protocol uses this pattern, and GMX implements their authorization system the same way.

You can also define traits on account types to define common functions such as getting the account size or an invariant check.

**Key point:** Extract shared validation logic into traits implemented across instruction account structs.

---

## Tip 66: Nested Anchor account structs

You can define sub-structures within your Anchor Accounts structs. Using this pattern, define common combinations of accounts as their own Accounts struct and implement common functions on the nested struct.

For example, admin instructions may always require a global account and an admin signer. Put these accounts (global and admin) into their own structure, define their relationship once, then use this structure whenever you implement another admin function without reimplementing the constraints or validation.

Many bugs come from copy-paste errors or supposedly duplicate code that actually differs. Using patterns like this reduces code duplication and the possibility for errors.

**Key point:** Nest common account combinations into reusable sub-structs to eliminate copy-paste errors.

---

## Tip 69: Block scopes for borrow checker

When developing Solana programs, you'll often run into borrow checker issues as you manipulate account data. One elegant solution is using block scopes to limit variable lifetimes.

This pattern helps you:
- Control when borrows are released
- Prevent "cannot borrow as mutable because it is also borrowed as immutable" errors
- Keep your code cleaner by limiting variable scope to where it's needed
- Avoid unnecessary cloning of data

Block scopes are a lightweight way to tell the borrow checker exactly what you intend, without complex lifetime annotations or unsafe code.

**Key point:** Use `{ }` block scopes to release borrows early and avoid mutable/immutable conflicts.

---

## Tip 72: Unified vs per-pool vaults

When managing user deposits with Solana accounts, there are two main approaches:

**Unified program vault:** A global PDA such as `"vault"` where all deposits to different pools and from different users are sent. When two users deposit into two different pools, the program updates each Pool account's balances, but deposited tokens end up in the same token account. This makes it easy to track TVL but is potentially more vulnerable - an attacker who finds a way to steal funds from the main vault could drain all funds at once.

**Multiple vaults (per user or per pool):** The protocol creates new ATAs for each pool. Funds deposited by user 1 into pool 1 are in the ATA for pool 1. Because the pool itself is a PDA, use the pool as the signer for withdrawals instead of a global authority PDA. This protects funds in one pool from attacks targeting another pool.

The multi-pool approach is recommended. Advantages:
- Isolates risk between pools
- No write-lock on a single main vault for all pools
- Easier "proof of reserves" - compare a pool's internal balance against actual token holdings

Trade-off: Getting a protocol's TVL requires finding all pools and their token accounts instead of checking one main vault.

**Key point:** Prefer per-pool vaults for risk isolation and avoiding global write-locks.

---

## Tip 80: Naming conventions

Naming distinguishes great code from bad code. Variables, structures, instructions, enums, types, and modules all need clear names.

**State accounts:** Use capitalized nouns describing the object. Examples: `User`, `Global`, `Pool`. Avoid `Config` (unclear what it configures) - prefer `ProgramConfig`, `FeeConfig`, or `GlobalConfig`.

**Instructions:** Follow the schema `subject-verb-object`:
- Subject: authorized party who can execute
- Verb: what the instruction does
- Object: what this is done to

Good examples: `user_withdraw_lp`, `admin_collect_fees`, `public_init_user`, `public_crank_market`. For public instructions, you may leave out the `public_` prefix.

Bad examples: `withdraw`, `withdraw_fees`, `new_user`, `crank`.

**Input account variables:** Use descriptive names in your Anchor instruction definition structs. Call the signer `authority` or `payer` (use `payer` only when they pay for fees like rent). Never use `owner`. Call mints `mint`, not `token`.

**Fields within structures/accounts:** Make the type self-evident. Bad: `Order.locked` (is it bool, enum, amount? What's locked?). Better: `Order.locked_fee_amount`.

For numeric fields, be specific: `fee_bps` (basis points), `fee_lamports` (lamports). Consider custom types instead of raw `u64`.

**Enums:** Each state name should clearly convey meaning. For a governance proposal that's live for voting, `State::Voting` is better than `State::Proposed` (Voting implies proposed and conveys ongoing action). Avoid ambiguous names like `State::Live` (could mean voting or implemented).

**Key point:** Use subject-verb-object for instructions; make types self-evident in field names; avoid ambiguous terms like `owner`, `config`, `live`.

---

## Tip 82: When to use macros

Macros are shortcuts to generate code at compile time. They generate repeatable code so you don't have to write it out every time. Unlike functions, macros operate at compile time and can incorporate your syntax, such as variable names.

**Types of macros:**
- **Declarative macros:** Simple pattern-matching macros that match syntax patterns and generate code
- **Procedural macros:** Like functions operating on AST TokenStream objects, turning them into code (requires extra dependencies)
- **Derive macros:** Automatically implement traits for structs and enums, e.g., `#[derive(Accounts)]`
- **Attribute macros:** Apply attributes to items, e.g., `#[account(mut)]`

**Use cases for custom macros:**
- Debugging functions with enhanced information (current instruction, line number)
- CU logging wrappers
- Custom assertion macros
- Shortcuts for transfers, fee calculations, safe math
- Derive macros for validation functions or account size calculation
- Attribute macros for custom constraints (e.g., `admin_only` macro)

Bugs often arise from copy-paste errors when developers copy fee calculation logic 10 times or token transfer logic 20 times. Create one sound implementation as a macro that you use anywhere in your program.

**Useful tool:** `cargo-expand` (`cargo install cargo-expand`, then `cargo expand`) rolls out all macros and generates the code so you can review the actual generated code.

**Key point:** Use macros to eliminate copy-paste errors in repeated patterns like transfers and fee calculations.

---

## Tip 93: Custom types for type safety

When writing Solana programs you'll use `u64` for different things: amount of lamports, amount of tokens, slot number, and so on. This leads to situations where helper functions meant for lamports might be used for token amounts or slots.

Introduce type safety into your program. For example, introduce a `Lamports` type and a `TokenBalance` type, ensuring they're never intermixed. Then implement functions on those types, such as `apply_fee`.

Note that `type Lamports = u64;` is useless as it doesn't enforce type safety.

For actual type safety, use a newtype struct:

```rust
struct Lamports(u64);
```

Then implement functions on that struct. Access the inner value using `.0` or by implementing a custom accessor function.

**Key point:** Use newtype structs (`struct Lamports(u64)`) instead of type aliases for true type safety.

---
