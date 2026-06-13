# Prompt 02: Technical Design and Task List (New Project)

Run after `docs/prd.md` exists.

Copy everything below the line into your AI coding tool.

---

```
Read AGENTS.md and docs/prd.md.

Do not write application code yet.

## Part 1: Technical design

Create docs/technical-design.md using project-starters/new-project/templates/technical-design.md.

Include:
- Architecture overview (mermaid diagram)
- Tech stack recommendation with trade-offs
- Folder structure
- Database schema
- API contracts
- Auth model
- Error handling and logging
- Environment variables (names only)
- Testing strategy
- Deployment approach
- Security considerations

Align every major component with PRD requirements (reference FR-IDs).

## Part 2: Task breakdown

Create docs/tasks.md using project-starters/new-project/templates/tasks.md.

Break MVP into small tasks. Each task must include:
- TASK-ID (TASK-001, …)
- Status: Todo
- Priority
- Objective
- Depends on
- Files likely to change
- Acceptance criteria (checkboxes)
- Test requirement
- PRD reference

Order tasks so dependencies are respected. First implementable task should be clearly identified.

## Output

After creating both files, tell me:
1. Recommended tech stack and why
2. The TASK-ID to implement first
3. Any open decisions I must make before coding
```
