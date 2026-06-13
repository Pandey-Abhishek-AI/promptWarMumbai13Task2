# AI-Native Engineering Playbook

> A portable guide for building secure, well-specified software with AI coding assistants.
> Drop this file into any project's `docs/` folder. Pair it with [`AGENTS.md`](../AGENTS.md) at the repo root.

---

## Table of Contents

- [Quick Start in a New Repo](#quick-start-in-a-new-repo)
- [Part A: AI-Native Engineering](#part-a-ai-native-engineering)
  - [Purpose](#purpose)
  - [What Is AI-Native Engineering?](#what-is-ai-native-engineering)
  - [Vibe Coding Like a Pro](#vibe-coding-like-a-pro)
  - [Core Principle](#core-principle)
  - [Recommended Workflow](#recommended-workflow)
  - [Recommended Tools](#recommended-tools)
  - [How to Start Any Project](#how-to-start-any-project)
  - [Mandatory Requirements](#mandatory-requirements)
  - [Common Mistakes](#common-mistakes)
  - [Minimum Output Artifacts](#minimum-output-artifacts)
  - [Final Rules](#final-rules)
- [Part B: Secure AI-Native Engineering](#part-b-secure-ai-native-engineering)
  - [Why Security Matters](#why-security-matters)
  - [Secure SDLC by Stage](#secure-sdlc-by-stage)
  - [Application Security Areas](#application-security-areas)
  - [AI-Generated Code Risks](#ai-generated-code-risks)
  - [Secure Use of AI Tools](#secure-use-of-ai-tools)
  - [Secrets and Credential Management](#secrets-and-credential-management)
  - [Cloud Security Checklist](#cloud-security-checklist)
  - [Open-Source License and Dependency Checks](#open-source-license-and-dependency-checks)
  - [Secure Code Review Checklist](#secure-code-review-checklist)
  - [CI/CD and DevSecOps Automation](#cicd-and-devsecops-automation)
  - [Infrastructure-as-Code Security](#infrastructure-as-code-security)
  - [Logging and Monitoring](#logging-and-monitoring)
  - [Secure Definition of Done](#secure-definition-of-done)
  - [Practical Team Rules](#practical-team-rules)
- [Part C: Development Checklists](#part-c-development-checklists)
  - [Before Development](#before-development)
  - [During Development](#during-development)
  - [After Development](#after-development)
- [Part D: Prompt Library](#part-d-prompt-library)
  - [Product and Planning Prompts](#product-and-planning-prompts)
  - [Implementation and Review Prompts](#implementation-and-review-prompts)
  - [Security Review Prompts](#security-review-prompts)

---

## Quick Start in a New Repo

1. Copy [`AGENTS.md`](../AGENTS.md) to the repo root — this is what your AI coding tool reads every session.
2. Copy this playbook to `docs/ai-native-engineering-playbook.md`.
3. Before writing code, run the [Before Development](#before-development) checklist.
4. Use the [Prompt Library](#part-d-prompt-library) to brainstorm, specify, build, and review.
5. Treat security as part of engineering from day one — not a pre-release afterthought.

---

## Part A: AI-Native Engineering

### Purpose

AI-native engineering is not about asking an AI tool to "build an app." It is about using AI as a product thinking, architecture, development, testing, and review partner.

The goal is to move from:

> **"Prompt and hope"**

to:

> **"Plan, specify, validate, build, test, and ship with AI."**

The engineer remains accountable. AI accelerates execution; the engineer owns correctness.

---

### What Is AI-Native Engineering?

AI-native engineering means working with AI throughout the full software lifecycle:

| Phase | Activities |
|---|---|
| Discovery | Problem discovery, requirement clarification, product brainstorming |
| Design | Technical planning, architecture design, task breakdown |
| Build | Code generation, testing, security review |
| Ship | Deployment, documentation, continuous improvement |

---

### Vibe Coding Like a Pro

**Bad vibe coding:**

```
Build me an LMS dashboard with AI.
```

**Good vibe coding:**

```
Help me design a secure, responsive, accessible LMS dashboard for role-based users.
First ask clarifying questions. Then create a product requirements document, user journeys,
data model, API contract, test plan, security checklist, and implementation tasks.
```

Professional vibe coding is structured collaboration with AI — not random prompting.

---

### Core Principle

## Do Not Start With Code

Start with:

1. Context
2. Problem
3. Users
4. Constraints
5. Requirements
6. Acceptance criteria
7. Architecture
8. Test strategy
9. Task breakdown

**Then** write code.

---

### Recommended Workflow

A strong AI-native workflow follows this sequence:

```
Idea
  → Brainstorm with AI
  → Clarify requirements
  → Generate PRD and BRD in Markdown
  → Validate the generated docs
  → Generate technical design
  → Generate implementation plan
  → Generate tasks
  → Build feature by feature
  → Test continuously
  → Review against requirements
  → Deploy
  → Document
```

This is **Spec-Driven Development** — specifications become the source of truth before implementation. [GitHub Spec Kit](https://github.com/github/spec-kit) follows this model.

```mermaid
flowchart LR
    Idea --> Brainstorm
    Brainstorm --> Clarify
    Clarify --> PRD
    PRD --> Validate
    Validate --> TechDesign
    TechDesign --> Tasks
    Tasks --> Implement
    Implement --> Test
    Test --> Review
    Review --> Fix
    Fix --> Deploy
    Deploy --> Document
    Document --> Improve
    Improve --> Brainstorm
```

**The development loop** (use repeatedly):

```
Ask → Clarify → Specify → Plan → Implement → Test → Review → Fix → Document
```

**Never use:**

```
Ask → Generate → Accept → Deploy
```

---

### Recommended Tools

#### GitHub Spec Kit

Repository: [github/spec-kit](https://github.com/github/spec-kit)

Use it to organize projects around:

- Requirements and specifications
- Implementation plans and task breakdowns
- AI agent instructions

Recommended for: new projects, team projects, AI-generated codebases, multi-agent workflows.

#### AI Coding Platforms

Engineers may use:

- **Cursor**
- **Claude Code**
- **GitHub Copilot**
- **Antigravity**
- **Gemini CLI**

The tool is less important than the workflow.

---

### How to Start Any Project

#### Step 1: Start With a Brainstorm, Not a Prompt

Before asking AI to code, ask it to brainstorm. See [Prompt 1: Brainstorm](#prompt-1-brainstorm).

#### Step 2: Ask AI to Challenge the Idea

Engineers should not only ask AI to agree — use AI to find gaps. See [Prompt 2: Challenge the Idea](#prompt-2-challenge-the-idea).

#### Step 3: Generate a Requirement Document

After brainstorming, create a proper PRD. See [Prompt 3: Requirement Document](#prompt-3-requirement-document).

#### Step 4: Technical Design and Tasks

Create architecture, API contracts, and a task breakdown. See [Prompt 4: Technical Design](#prompt-4-technical-design) and [Prompt 5: Task Breakdown](#prompt-5-task-breakdown).

#### Step 5: Implement One Task at a Time

Build feature by feature. See [Prompt 6: Implementation](#prompt-6-implementation).

#### Step 6: Review and Gap Analysis

Validate output against requirements. See [Prompt 7: Review](#prompt-7-review) and [Prompt 8: Gap Analysis](#prompt-8-gap-analysis).

---

### Mandatory Requirements

Every AI-native project should include these by default.

#### Functional Requirements

- User roles
- Workflows
- Screens
- Inputs and outputs
- Business rules
- Validations

#### Non-Functional Requirements

- Performance
- Scalability
- Reliability
- Maintainability
- Observability
- Error handling
- Logging

#### Security Requirements

- Authentication and authorization
- Input validation
- API key protection
- Environment variables (no secrets in frontend)
- Secure error messages
- Dependency vulnerability checks

#### Accessibility Requirements

- Keyboard navigation
- Semantic HTML
- Alt text
- Color contrast
- ARIA where needed
- Screen reader compatibility

#### Responsive Design Requirements

- Desktop, tablet, and mobile layouts
- Minimum viewport support
- Responsive tables, forms, and cards

#### Testing Requirements

- Unit tests
- Integration tests
- End-to-end tests
- API tests
- Accessibility tests
- Error case tests

#### DevOps Requirements

- GitHub repository with branching strategy
- CI pipeline (linting, formatting, test execution)
- Deployment pipeline
- Environment variable documentation

---

### Common Mistakes

| Mistake | Wrong | Right |
|---|---|---|
| Starting with code | "Build me this app." | "First help me define requirements, risks, architecture, and acceptance criteria." |
| Too little context | "Create dashboard." | "Create a dashboard for project managers to track sprint health, blockers, overdue tasks, and AI-generated risk summaries. Support desktop/mobile, role-based access, loading/error states, and export." |
| Accepting AI code without review | Trust generated output | Review for hallucinated APIs, skipped edge cases, insecure patterns, unused files |
| No persistent project context | Rely on chat history | Maintain PRD, technical design, task list, architecture diagram, and `AGENTS.md` |
| Not testing AI output | Treat generated code as finished | Build, test, review, and validate against requirements |

---

### Minimum Output Artifacts

| Artifact | Required |
|---|---|
| PRD | Yes |
| Technical design | Yes |
| Architecture diagram | Recommended |
| Task breakdown | Yes |
| AI instruction file (`AGENTS.md`) | Yes |
| Source code | Yes |
| Tests | Yes |
| README | Yes |
| Deployment guide | Yes |
| Gap analysis | Yes |

---

### Final Rules

**Before writing code, ask:**

> Do we know exactly what success looks like?

**During coding, ask:**

> Is the AI still following the requirements?

**After coding, ask:**

> Can we prove the implementation meets the requirements?

That is how engineers move from casual vibe coding to professional AI-native engineering.

---

## Part B: Secure AI-Native Engineering

### Why Security Matters

Modern engineering teams use AI assistants, cloud platforms, open-source libraries, APIs, CI/CD pipelines, containers, infrastructure-as-code, and third-party integrations. Each can introduce risk if handled improperly.

A small mistake — exposing an API key, using an unsafe library, misconfiguring cloud storage, or blindly accepting AI-generated code — can lead to:

- Customer data leakage
- Production downtime and financial loss
- Compliance issues and failed audits
- Damaged client trust and blocked enterprise deals

**Key message:** A feature is not complete until it is secure, reviewed, tested, and safely deployable.

Security is not only the security team's job. It is a core engineering responsibility.

---

### Secure SDLC by Stage

| Stage | Key Questions / Actions |
|---|---|
| **Requirements** | Does this handle sensitive data? Who should access it? What if misused? Compliance/privacy requirements? |
| **Architecture** | What systems connect? Where is sensitive data stored? Trust boundaries? Auth model? Third-party services? |
| **Development** | No hardcoded credentials; input validation; authorization checks; secure error handling; safe logging; secure dependencies |
| **Code Review** | Security issues, not only functionality; authn/authz; data exposure; dependency/license risks; AI-generated code quality; secrets in code |
| **Deployment** | Cloud permissions; secret handling; public exposure; encryption; logging/monitoring; backup/recovery; environment separation |
| **Monitoring** | Audit logs; alert on unusual access; track failed logins and deployments |

Every engineer must ask:

- Can this feature be misused?
- Can this data be exposed?
- Can this API be abused?
- Can this cloud configuration be exploited?
- Can this AI-generated code introduce risk?

---

### Application Security Areas

#### Broken Access Control

Users accessing data or actions they should not access.

**Example:** Changing `/orders/1001` to `/orders/1002` and seeing another customer's order.

**Always check:** Who is the user? What role? Do they own this resource? Is this action allowed?

#### Authentication Issues

Common problems: weak password handling, missing MFA, insecure password reset, long-lived tokens, insecure session cookies, no rate limiting on login.

#### Authorization Issues

Authentication confirms *who* the user is. Authorization confirms *what* they may do.

**Common mistake:** API checks login status but not whether the user may access the requested data.

> Authentication is not enough. Authorization is mandatory.

#### Injection Attacks

Untrusted input executed as a command or query.

Types: SQL injection, NoSQL injection, command injection, script injection, **prompt injection** (in AI systems).

**Mitigations:** Parameterized queries, input validation, output encoding, safe APIs, allowlists.

#### Sensitive Data Exposure

Sensitive data includes: passwords, API keys, tokens, personal/financial/health data, source code, private keys.

**Protect with:** Encryption, access control, masking, secure storage, safe logging.

#### Security Misconfiguration

Examples: public storage buckets, debug mode in production, default passwords, open database ports, excessive cloud permissions, exposed internal dashboards.

#### Vulnerable Dependencies

Before adding a dependency, check: license, known vulnerabilities, maintenance status, community trust, transitive dependencies, commercial usage restrictions.

---

### AI-Generated Code Risks

> **Key principle:** AI can assist development, but AI cannot own security responsibility.

AI-generated code may contain:

- Hardcoded credentials
- Missing authorization checks
- Insecure authentication
- Unsafe API design
- Weak input validation
- Insecure dependency suggestions
- Over-permissive cloud policies
- Poor error handling and unsafe logging
- Incomplete test cases

**Never copy AI-generated code directly into production without review.**

---

### Secure Use of AI Tools

**Do not paste into public AI tools:**

- Client data, production logs, API keys, passwords, tokens
- Private source code, database dumps, customer documents
- Contracts, vulnerability details, internal architecture diagrams

**Use instead:**

- Anonymized, sample, or synthetic data
- Approved enterprise AI tools
- Redacted logs
- Minimum required context

---

### Secrets and Credential Management

**Never commit:**

- AWS/Azure/GCP keys or service account keys
- Database passwords, JWT secrets, private keys, OAuth secrets, API tokens
- `.env` files or production configuration files

**Use:**

- AWS Secrets Manager / Systems Manager Parameter Store
- Azure Key Vault
- Google Secret Manager
- HashiCorp Vault
- GitHub Actions Secrets / GitLab CI/CD Variables

> **Important rule:** If a secret is committed to Git, assume it is compromised. Rotate it immediately.

---

### Cloud Security Checklist

| Area | Requirements |
|---|---|
| **Identity and Access** | Least privilege; avoid admin access for apps; use IAM roles over static keys; separate human and application access; rotate credentials |
| **Network** | Do not expose databases publicly; restrict SSH/RDP; use private subnets; control inbound/outbound traffic |
| **Storage** | Keep buckets private; enable encryption; block public access; restrict by role; monitor access logs |
| **Environment** | Separate dev/staging/production; avoid production data in dev; separate credentials per environment |
| **Monitoring** | Enable audit logs; monitor permission changes; alert on unusual access and failed logins |

---

### Open-Source License and Dependency Checks

Before adding a library, verify:

- [ ] License is safe for commercial use
- [ ] Package is actively maintained
- [ ] No known vulnerabilities
- [ ] No risky transitive dependencies
- [ ] Package is from a trusted source
- [ ] AI did not suggest a fake or unsafe package
- [ ] License does not require legal review

#### License Reference

| License Type | General Meaning | Action |
|---|---|---|
| MIT | Usually permissive | Generally safe |
| Apache 2.0 | Usually permissive | Generally safe |
| BSD | Usually permissive | Generally safe |
| GPL | Copyleft | Needs careful review |
| AGPL | High risk for SaaS/product use | Avoid without approval |
| Commercial | Requires paid/approved usage | Get approval |
| Unknown | Unclear terms | Avoid until clarified |

> Do not add GPL, AGPL, unknown, or commercial libraries without approval.

---

### Secure Code Review Checklist

Every pull request should be reviewed for security:

- [ ] Is authentication required?
- [ ] Is authorization correctly implemented?
- [ ] Can users access only their own data?
- [ ] Are inputs validated?
- [ ] Are database queries safe (parameterized)?
- [ ] Are errors exposing internal details?
- [ ] Are logs exposing sensitive data?
- [ ] Are secrets present in code or config?
- [ ] Are dependencies safe and licenses acceptable?
- [ ] Is rate limiting required?
- [ ] Are file uploads restricted?
- [ ] Are admin functions protected?
- [ ] Is AI-generated code reviewed carefully?

---

### CI/CD and DevSecOps Automation

Automate these checks in the pipeline:

- Secret scanning
- Dependency vulnerability scanning
- License scanning
- Static application security testing (SAST)
- Container image scanning
- Infrastructure-as-code scanning
- Branch protection and mandatory PR review
- Build/deployment approvals and audit trail

Manual review is important, but repeated checks should be automated.

---

### Infrastructure-as-Code Security

Review infrastructure code like application code.

Common risks:

- Public storage buckets
- Open ports to the internet
- Overly broad IAM policies
- Containers running as root
- Kubernetes secrets in plain text
- Missing resource limits and network policies
- Exposed admin dashboards
- Unencrypted storage
- Missing audit logs

Infrastructure changes should go through review and scanning before deployment.

---

### Logging and Monitoring

#### Events to Log

- Login and password reset attempts
- Failed authorization checks
- Admin actions and permission changes
- Token creation and revocation
- Data export events
- Deployment events
- API abuse patterns

#### Data NOT to Log

- Passwords, API keys, tokens, private keys, OTPs
- Session cookies
- Full credit card numbers
- Sensitive personal or customer information

Logs should help detect incidents without exposing sensitive information.

---

### Secure Definition of Done

A feature is not complete unless:

- [ ] Functionality is complete and acceptance criteria are met
- [ ] Authentication is implemented
- [ ] Authorization is verified
- [ ] Inputs are validated
- [ ] Sensitive data is protected
- [ ] Secrets are not committed
- [ ] Dependencies are reviewed; licenses are checked
- [ ] Logs are safe; errors do not expose internals
- [ ] Security test cases are added
- [ ] Deployment configuration is reviewed
- [ ] Monitoring is considered
- [ ] AI-generated code is security-reviewed

---

### Practical Team Rules

1. Do not hardcode secrets.
2. Do not commit `.env` files.
3. Do not blindly trust AI-generated code.
4. Do not use libraries without license and vulnerability checks.
5. Do not expose cloud resources publicly without approval.
6. Do not log sensitive data.
7. Do not skip authorization checks.
8. Do not use production data in development without approval.
9. Do not deploy without review.
10. Do not consider work complete until security is checked.

**Build fast, but build safely.**

---

## Part C: Development Checklists

### Before Development

#### Product Readiness

- [ ] Problem statement is clear
- [ ] Target users are defined
- [ ] MVP scope is clear
- [ ] Non-goals are documented
- [ ] Main user journeys are written
- [ ] Acceptance criteria are defined
- [ ] Edge cases are listed

#### Requirement Readiness

- [ ] Functional requirements documented
- [ ] Non-functional requirements documented
- [ ] Security requirements documented
- [ ] Accessibility requirements documented
- [ ] Responsive design requirements documented
- [ ] Performance expectations documented
- [ ] Testing expectations documented

#### Technical Readiness

- [ ] Tech stack selected
- [ ] Architecture diagram created
- [ ] Data model defined
- [ ] API contracts defined
- [ ] Auth approach defined
- [ ] Deployment target selected
- [ ] Environment variables listed

#### AI Context Readiness

- [ ] `AGENTS.md` (or equivalent) created
- [ ] Coding standards given to AI
- [ ] Folder structure defined
- [ ] Do/don't instructions written
- [ ] Testing expectations given to AI
- [ ] Security expectations given to AI

---

### During Development

#### Feature Development

- [ ] Build one feature at a time
- [ ] Ask AI to explain before coding
- [ ] Review generated code before accepting
- [ ] Keep commits small
- [ ] Validate against requirement document
- [ ] Update requirements if scope changes

#### AI Usage Discipline

- [ ] Do not blindly accept code
- [ ] Ask AI for alternatives
- [ ] Ask AI for risks
- [ ] Ask AI to write tests
- [ ] Ask AI to review its own output
- [ ] Ask another model/tool to review critical code

#### Code Quality

- [ ] Code is modular; no duplicate logic
- [ ] Error, loading, and empty states exist
- [ ] Forms have validation
- [ ] APIs return meaningful errors

#### Security

- [ ] No secrets committed
- [ ] Inputs validated
- [ ] Auth checks enforced; role access verified
- [ ] API errors do not leak sensitive data
- [ ] Dependencies checked

#### Testing

- [ ] Unit tests added
- [ ] Integration tests added
- [ ] E2E test flow added
- [ ] Accessibility checked
- [ ] Negative and edge cases tested

---

### After Development

#### Product Validation

- [ ] Product solves the original problem
- [ ] Main user journey works end-to-end
- [ ] Acceptance criteria are met
- [ ] Out-of-scope items were not accidentally added
- [ ] UX is understandable without explanation

#### Technical Validation

- [ ] App builds successfully; tests pass; linting passes
- [ ] No console errors, broken routes, or dead buttons
- [ ] APIs handle failures gracefully

#### AI Output Validation

- [ ] Generated code reviewed by engineer
- [ ] Architecture still matches plan
- [ ] No hallucinated dependencies
- [ ] No unused files/components
- [ ] No fake APIs or unintentional mock logic
- [ ] No hardcoded secrets

#### Deployment Validation

- [ ] App deployed successfully
- [ ] Environment variables configured
- [ ] Production build tested
- [ ] Public URL works; auth works in deployed environment
- [ ] Logs can be checked

#### Documentation Validation

- [ ] README updated with setup steps
- [ ] Environment variables documented
- [ ] Architecture and API documentation available
- [ ] Known limitations listed
- [ ] Gap analysis completed

---

## Part D: Prompt Library

Copy-paste these prompts into your AI coding tool. Replace bracketed placeholders with your project details.

### Product and Planning Prompts

#### Prompt 1: Brainstorm

```
I want to build [product idea].

Act as a product manager, solution architect, security reviewer, UX expert, and QA lead.

First, do not write code.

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
```

#### Prompt 2: Challenge the Idea

```
Challenge this product idea.

Find missing requirements, unclear assumptions, user experience gaps, security risks,
scalability risks, integration risks, and testing gaps.

Ask me clarifying questions before creating the final requirements document.
```

#### Prompt 3: Requirement Document

```
Based on our discussion, create a Product Requirements Document.

Include:
1. Problem statement
2. Goals
3. Non-goals
4. User personas
5. User journeys
6. Functional requirements
7. Non-functional requirements
8. Security requirements
9. Accessibility requirements
10. Responsive design requirements
11. Performance requirements
12. Scalability requirements
13. Data requirements
14. API requirements
15. Error handling requirements
16. Analytics requirements
17. Test coverage requirements
18. Acceptance criteria
19. Out-of-scope items
20. Open questions
```

#### Prompt 4: Technical Design

```
Create a technical design document.

Include:
- Architecture overview
- Frontend structure
- Backend structure
- Database schema
- API contracts
- Auth model
- Error handling and logging
- Testing strategy
- Deployment approach
```

#### Prompt 5: Task Breakdown

```
Break this into small implementation tasks.

Each task should include:
- Objective
- Files likely to change
- Acceptance criteria
- Test requirement
- Dependency on other tasks
```

---

### Implementation and Review Prompts

#### Prompt 6: Implementation

```
Implement Task [N] only.

Follow the technical design.
Do not implement future tasks.
Add tests.
Explain what changed.
```

#### Prompt 7: Review

```
Review the implementation against the requirement document and task acceptance criteria.

Find bugs, missing edge cases, security issues, accessibility gaps, and test gaps.
Do not modify code yet.
```

#### Prompt 8: Gap Analysis

```
Compare the current implementation against the requirement document.

Create a gap analysis table with:
1. Requirement
2. Implemented? Yes/No/Partial
3. Evidence from code
4. Missing work
5. Risk level (Critical / High / Medium / Low)
6. Recommended fix

Do not modify code yet. Only analyze.
```

Then follow up with:

```
Now create a prioritized fix plan for all gaps.

Group fixes into:
1. Critical before release
2. Important but not blocking
3. Nice to have

Implement only the critical fixes first.
Do not change unrelated files.
```

---

### Security Review Prompts

Use severity ratings: **Critical / High / Medium / Low**.

#### Prompt 9: Security Code Review

```
Act as a senior application security engineer. Review the following code for security risks.

Focus on:
1. Authentication and authorization flaws
2. Input validation issues
3. Injection risks
4. Hardcoded secrets
5. Sensitive data exposure
6. Error handling and information leakage
7. Logging of sensitive information
8. Insecure dependency usage
9. Race conditions or business logic abuse
10. Missing rate limiting or abuse prevention

For each issue, provide:
- Risk description
- Severity: Critical / High / Medium / Low
- Exact code location
- Exploit scenario
- Recommended fix
- Secure code example
```

#### Prompt 10: API Security Review

```
Act as an API security reviewer. Review this API design or code.

Check:
1. Is authentication required?
2. Is authorization enforced for each resource?
3. Can one user access another user's data?
4. Are request parameters validated?
5. Are IDs predictable?
6. Is rate limiting needed?
7. Are errors exposing internal details?
8. Are audit logs required?
9. Is sensitive data returned unnecessarily?
10. Are admin actions protected?

Return a security checklist and recommended fixes.
```

#### Prompt 11: AI-Generated Code Review

```
This code was generated using an AI coding assistant. Review it as if it may contain hidden security weaknesses.

Check:
1. Unsafe assumptions
2. Missing authorization
3. Hardcoded credentials
4. Insecure defaults
5. Overly broad permissions
6. Poor error handling
7. Insecure package choices
8. Missing security tests
9. Data leakage risks
10. Production-readiness gaps

Provide concrete fixes and secure alternatives.
```

#### Prompt 12: Cloud Deployment Review

```
Act as a cloud security architect. Review this deployment configuration.

Check:
1. Are IAM permissions least-privilege?
2. Are any resources publicly exposed?
3. Are secrets stored securely?
4. Is encryption enabled at rest and in transit?
5. Are logs and audit trails enabled?
6. Are security groups or firewall rules too open?
7. Are storage buckets private?
8. Is production separated from dev and test?
9. Are backups and recovery configured?
10. Are cost-abuse risks controlled?

Give a deployment risk report with recommended fixes.
```

#### Prompt 13: Dependency and License Review

```
Act as a software supply-chain and license compliance reviewer.

For the following dependencies, check:
1. License type
2. Whether the license is permissive, copyleft, commercial, or unknown
3. Known security vulnerabilities
4. Maintenance status
5. Popularity and trust signals
6. Transitive dependency risk
7. Whether it is safe for commercial product use
8. Recommended alternative if risky

Return a table with risk rating and recommended action.
```

#### Prompt 14: Infrastructure-as-Code Security Review

```
Act as an infrastructure security reviewer. Review this Terraform, Kubernetes, Docker, or GitHub Actions configuration.

Identify:
1. Public exposure risks
2. Over-permissive IAM or RBAC
3. Secret handling issues
4. Missing encryption
5. Missing logging
6. Dangerous defaults
7. Privileged containers
8. Network misconfiguration
9. Production-readiness issues
10. Compliance concerns

Give exact fixes with secure examples.
```

---

*AI-native engineering is not about typing fewer lines of code. It is about creating better requirements, better architecture, better tests, better documentation, and better products — faster and more safely.*
