# README Standards

Minimal, actionable documentation.

## Program README

```markdown
# Program Name

One sentence describing what the program does.

## Build

\`\`\`bash
cargo build-sbf
\`\`\`

## Test

\`\`\`bash
cargo test-sbf
\`\`\`

## Disclaimer

Reference implementation, not audited.
```

## TypeScript Example README

```markdown
# Example Name

One sentence describing the example.

## Operations

- `create-mint.ts` - Creates compressed token mint
- `transfer.ts` - Transfers compressed tokens

## Setup

\`\`\`bash
npm install
\`\`\`

## Run

\`\`\`bash
npm run create-mint
\`\`\`

## Documentation

https://zkcompression.com
```

## What NOT to Include

| Avoid | Why |
| ----- | --- |
| Prerequisites everyone knows | Node.js, Rust installation |
| Verbose file-by-file explanations | Code is self-documenting |
| Marketing language | "Robust", "powerful", "comprehensive" |
| Emojis | Unprofessional |
| Badges | Unless required by org |
| Long setup sections | Keep minimal |

## Reference Examples

- `/home/tilo/Workspace/examples-light-token/README.md`
- `/home/tilo/Workspace/program-examples/counter/anchor/README.md`