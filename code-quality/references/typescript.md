# TypeScript Standards

Rules for `examples-light-token` and TypeScript client code.

## DO NOT

- Do NOT add JSDoc - existing examples have zero
- Do NOT add try/catch - let errors propagate
- Do NOT use explicit type annotations - rely on inference
- Do NOT add helper functions in example files
- Do NOT create custom types - use SDK types only
- Do NOT add verbose comments - setup comments only

## MATCH Existing Files

| Type | Template File |
|------|---------------|
| Action | `actions/transfer-interface.ts` |
| Instruction | `instructions/create-ata.ts` |
| README | Root `README.md` (operation list format) |

## Action Template (25-50 lines)

```typescript
import "dotenv/config";
import { Keypair } from "@solana/web3.js";
import { createRpc } from "@lightprotocol/stateless.js";
import { actionName } from "@lightprotocol/compressed-token";
import { homedir } from "os";
import { readFileSync } from "fs";

// devnet:
// const RPC_URL = `https://devnet.helius-rpc.com?api-key=${process.env.API_KEY!}`;
// localnet:
const RPC_URL = undefined;
const payer = Keypair.fromSecretKey(
    new Uint8Array(
        JSON.parse(readFileSync(`${homedir()}/.config/solana/id.json`, "utf8"))
    )
);

(async function () {
    const rpc = createRpc();
    const tx = await actionName(rpc, payer, ...args);
    console.log("Tx:", tx);
})();
```

## Instruction Template (35-60 lines)

```typescript
import "dotenv/config";
import { Keypair, Transaction, sendAndConfirmTransaction } from "@solana/web3.js";
import { createRpc } from "@lightprotocol/stateless.js";
import { instructionFunction } from "@lightprotocol/compressed-token";
import { homedir } from "os";
import { readFileSync } from "fs";

const rpc = createRpc();
const payer = Keypair.fromSecretKey(
    new Uint8Array(
        JSON.parse(readFileSync(`${homedir()}/.config/solana/id.json`, "utf8"))
    )
);

(async function () {
    const ix = instructionFunction(...args);
    const tx = new Transaction().add(ix);
    const signature = await sendAndConfirmTransaction(rpc, tx, [payer]);
    console.log("Tx:", signature);
})();
```

## Configuration

**tsconfig.json:**

```json
{
    "compilerOptions": {
        "target": "ES2020",
        "module": "Node16",
        "moduleResolution": "Node16",
        "strict": true,
        "esModuleInterop": true,
        "skipLibCheck": true,
        "forceConsistentCasingInFileNames": true
    }
}
```

**.prettierrc:**

```json
{
    "tabWidth": 4
}
```

## Import Order

1. Node built-ins (`os`, `fs`)
2. External packages (`@solana/web3.js`)
3. Internal modules (`./utils`)

```typescript
import "dotenv/config";

import { Connection, Keypair } from "@solana/web3.js";
import { createRpc } from "@lightprotocol/stateless.js";

import { myHelper } from "./utils";
```

## Naming Conventions

| Element | Pattern | Example |
| ------- | ------- | ------- |
| Functions | `camelCase` | `createMint`, `transferInterface` |
| Types/Interfaces | `PascalCase` | `TransferParams`, `MintConfig` |
| Constants | `SCREAMING_SNAKE` | `RPC_URL`, `DEFAULT_DECIMALS` |
| Files | `kebab-case` | `create-mint.ts`, `transfer-interface.ts` |

## Patterns

### Async Entry Point

```typescript
(async function () {
    const rpc = createRpc(process.env.RPC_URL!);
    const result = await doSomething(rpc);
    console.log(result);
})();
```

### Error Handling

- Let errors propagate in examples (easier to debug)
- Add try/catch only when recovery is needed

### SDK Usage

| Pattern | Use When |
| ------- | -------- |
| `*Interface` functions | Cross-standard compatibility |
| Action functions | One-transaction flows |
| Instruction functions | Custom transaction building |

## Dual API Pattern

```
typescript-client/
├── actions/           # High-level: createMint(), transfer()
└── instructions/      # Low-level: createMintInterface(), transferInterface()
```

- Actions: Complete operation in one call
- Instructions: Build transactions manually, combine operations

## Reference Examples

- `/home/tilo/Workspace/examples-light-token/typescript-client/`