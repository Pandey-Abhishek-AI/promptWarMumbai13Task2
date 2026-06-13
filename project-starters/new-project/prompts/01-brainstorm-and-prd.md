# Prompt 01: Brainstorm and Create PRD (New Project)

Run this **before any code**. Copy everything below the line into your AI coding tool.

---

```
Read AGENTS.md.

I want to build: [DESCRIBE YOUR PRODUCT IDEA]

Do not write application code.

## Phase 1: Brainstorm

Act as product manager, solution architect, security reviewer, UX expert, and QA lead.

Help me brainstorm:
1. Who are the users?
2. What problem are we solving?
3. What workflows are needed?
4. What edge cases may exist?
5. What security concerns should be considered?
6. What accessibility requirements should be included?
7. What scalability needs should be planned?
8. What test coverage is required?
9. What should be in scope for MVP?
10. What should be explicitly out of scope?

Ask clarifying questions. Wait for my answers before Phase 2.

## Phase 2: Challenge (after I answer)

Challenge the idea. Find missing requirements, unclear assumptions, UX gaps, security risks, scalability risks, integration risks, and testing gaps.

## Phase 3: Write PRD

After I confirm, create docs/prd.md using project-starters/new-project/templates/prd.md as structure.

Include all sections from the playbook Prompt 3 (Requirement Document):
problem statement, goals, non-goals, personas, journeys, functional/non-functional requirements, security, accessibility, responsive design, performance, scalability, data, API, error handling, testing, acceptance criteria, out-of-scope, open questions.

Flag assumptions with [ASSUMPTION].
```
