# Skills (public)

AI agent skills for coding, content creation, and workflow automation. Works with [Claude Code](https://github.com/anthropics/claude-code), [Cursor](https://cursor.com), or any agent that supports the [Agent Skills Specification](https://agentskills.io).

## Skills

| Skill | Description |
|-------|-------------|
| `code-quality` | Code quality standards. Covers naming, structure, comments, tests, documentation. |
| `code-simplifier` | Simplifies and refines code for clarity, consistency, and maintainability. Removes AI artifacts from migrated code. |
| `doc-coauthoring` | Co-author documentation through a structured workflow. Proposals, technical specs, decision docs. |
| `frontend-design` | Create distinctive, production-grade frontend interfaces with high design quality. |
| `mcp-builder` | Build MCP (Model Context Protocol) servers that connect LLMs to external services. Python (FastMCP) and Node/TypeScript (MCP SDK). |
| `meta-claude-best-practices` | Best practices for agentic coding with Claude Code. Workflows, tips, multi-Claude setups, headless mode. |
| `remotion` | Best practices for Remotion — video creation in React. |
| `skill-creator` | Guide for creating new skills that extend Claude's capabilities with specialized knowledge, workflows, or tool integrations. |
| `use-agent` | Coordinate multiple Claude Code sessions in parallel using agent teams. |
| `workflow-auto` | Autonomous execution for long-running tasks. Task dependencies, agent teams, checkpoint commits, error recovery. |

### Additional skills from Anthropic

These skills are available from [anthropics/skills](https://github.com/anthropics/skills) under Anthropic's license:

| Skill | Description |
|-------|-------------|
| [`docx`](https://github.com/anthropics/skills/tree/main/skills/docx) | Create, read, edit, and manipulate Word documents. |
| [`xlsx`](https://github.com/anthropics/skills/tree/main/skills/xlsx) | Create, read, edit, and manipulate spreadsheets. |
| [`pdf`](https://github.com/anthropics/skills/tree/main/skills/pdf) | Read, combine, split, and manipulate PDF files. |
| [`pptx`](https://github.com/anthropics/skills/tree/main/skills/pptx) | Create and edit PowerPoint presentations. |

## Installation

### Claude Code

```
npx skills add tilo-14/skills-public
```

### Cursor

1. Open Settings (**Cmd+Shift+J** / **Ctrl+Shift+J**)
2. Navigate to **Rules & Commands** → **Project Rules** → **Add Rule** → **Remote Rule (GitHub)**
3. Enter: `https://github.com/tilo-14/skills-public.git`

## License

Apache 2.0 — see [LICENSE](LICENSE).
