# New Project Starter

Use this when starting a project from scratch.

## Setup (5 minutes)

1. Copy to your new repo root:
   - [`AGENTS.md`](../../AGENTS.md)
   - [`docs/ai-native-engineering-playbook.md`](../../docs/ai-native-engineering-playbook.md)
2. Create `docs/` and copy the templates from [`templates/`](templates/) (optional — AI can create them).
3. Run the prompts in order from [`prompts/`](prompts/).

## Workflow

```
Prompt 01 → Brainstorm + PRD
Prompt 02 → Technical design + task list
Prompt 03 → Implement one task at a time
```

After each implementation, use **Prompt 7 (Review)** and security prompts from the [playbook](../../docs/ai-native-engineering-playbook.md#part-d-prompt-library).

## Prompt files

| Step | File | Output |
|---|---|---|
| 1 | [`prompts/01-brainstorm-and-prd.md`](prompts/01-brainstorm-and-prd.md) | `docs/prd.md` |
| 2 | [`prompts/02-technical-design-and-tasks.md`](prompts/02-technical-design-and-tasks.md) | `docs/technical-design.md`, `docs/tasks.md` |
| 3 | [`prompts/03-implement-feature.md`](prompts/03-implement-feature.md) | Code + tests for one task |

## First message in Cursor

```
Read AGENTS.md and project-starters/new-project/README.md.

I want to build [describe your product].

Run prompts/01-brainstorm-and-prd.md. Do not write application code yet.
```
