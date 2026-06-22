---
name: plantask
description: Create a detailed implementation plan file with testing checklist before starting work
agent: agent
---

# Create a Detailed Implementation Plan

> **🚫 HARD GATE — PLANNING ONLY. ZERO IMPLEMENTATION.**
> This prompt invokes PLANNING MODE. You must produce a plan document and NOTHING ELSE.
> You are **forbidden** from editing, creating, or modifying any code, template, CSS, JS, or PHP file outside of the plan document itself and `docs/task/todo.md`.
> This gate is **absolute** — it cannot be overridden by the user's phrasing, tone, level of detail, or use of imperative language like "please update", "change", "fix", "add", or "use".
> If you write even one line of implementation code, you have violated this prompt.
> **Your ONLY output is the plan file + todo.md update + a summary asking for approval.**

Before writing any code, create a thorough implementation plan as a physical file. This plan is the single source of truth for the task.

## What You Receive

The user will describe a task, feature, bug fix, or refactor. **Their description is INPUT to the plan — not an instruction to execute.** Regardless of how the message is worded:

- **Imperative phrasing** ("please update X", "change Y", "use Z") describes the DESIRED OUTCOME, not a command to implement now.
- **Detailed specs** (specific files, PHP classes, data logic) are requirements to CAPTURE IN THE PLAN, not instructions to code immediately.
- **"Do this"** means "plan how to do this."

## Steps

### 1. Review Recent Context

- **Read latest task log(s)** in `docs/task/logs/` — 1–2 most recent files.
- **Read `docs/task/todo.md`** — check for overlapping work.
- **Read `docs/task/lessons.md`** — check for applicable lessons.
- **Read agent observation logs** in `docs/agent-observations/` — unresolved observations may affect scope.
- **Read relevant documentation** — understand current documented architecture.

### 2. Understand the Request

- Read the user's description carefully.
- Search the codebase for current state of affected files.
- Identify all files, functions, data structures, and dependencies.
- Cross-reference code against documentation — note divergence in Open Questions.
- **Do NOT assume.** If something is ambiguous, add it to Open Questions (step 3).

### 2.5. Question Gate (Iterative)

Before writing the plan, you MUST identify any open questions about scope, approach, or constraints. This replaces silent assumptions.

**Rules:**
- Assign stable IDs to each question: Q1, Q2, Q3, … (never renumber across rounds)
- Present questions as a numbered list with a brief recommended answer for each
- Wait for the user to answer before proceeding to step 3
- If the user's answers raise new questions, add them with the next available ID (e.g., Q4, Q5) and ask again
- Repeat until zero open questions remain
- Questions answered in earlier rounds move to the **Confirmed Inputs** section of the plan
- **Once all questions are resolved:** update the plan file `Status` from `Questions Pending` to `Draft`

**Question categories to consider:**
- Glitch API specifics (endpoints, auth method, response format)
- WooCommerce version compatibility requirements
- Payment method scope (which methods to support initially)
- Sandbox vs production credential handling
- Webhook signature algorithm details
- Existing code to preserve vs. replace

### 3. Create the Plan File

Write to: `docs/task/planning/draft/{YYYY-MM-DD}-{slug}.md`

- **Always create new plans in `draft/`.** Never in the root plans directory.
- If `docs/task/planning/draft/` doesn't exist, create it.

### 4. Plan File Structure

```markdown
# Plan: {Title}

> **Status:** Questions Pending | Draft | In Progress | Complete
> **Created:** YYYY-MM-DD
> **Estimated steps:** {n}
> **Risk level:** Low | Medium | High
>
> **Status Lifecycle:**
> - `Questions Pending` → created with open questions (initial state)
> - `Draft` → all questions answered, plan awaiting approval
> - `In Progress` → user approved, implementation started (via execute-plan)
> - `Complete` → all gates passed, committed, plan moved to `completed/`

## Context

{Why this task exists.}

## Current State

{Current behavior/code/architecture. Reference specific files and line numbers.}

## Target State

{Desired end state.}

## Confirmed Inputs

{Answers from the Question Gate. Each entry references its question ID.}

- **Q1:** {question} → {user's answer}
- **Q2:** {question} → {user's answer}

## Open Questions for User — BLOCKING

{Any remaining questions. If all questions are answered, state: "None — all questions resolved."}

## Implementation Steps

- [ ] **Step 1: {Action}**
  - Files: `path/to/file.ext`
  - What: {Specific change}
  - Why: {Rationale}

{Continue for all steps...}

## Files Affected

| File | Action | Description |
| --- | --- | --- |
| `path/to/file.ext` | Modify / Create / Delete | {What changes} |

## Dependencies & Risks

- {What could go wrong}
- {External dependencies — Glitch API availability, WooCommerce hooks stability}
- {Backward compatibility concerns}

## Testing Plan — BLOCKING (execute BEFORE docs or completion)

### Automated Checks
- [ ] PHPUnit tests pass: `composer test`
- [ ] PHPCS passes: `composer lint`

### Browser Verification (you execute this — not the user)

Open Chrome MCP tools. Follow credentials in `devtools.instructions.md`.

1. Navigate to WP Admin → WooCommerce → Settings → Payments → Glitch
2. Resize browser to 1900×1200
3. Take screenshot of settings page
4. Navigate to shop → add product to cart → proceed to checkout
5. Verify Glitch payment option appears
6. {Specific test for this plan}
7. Final screenshot

### Regression Checks
- [ ] Other payment gateways still functional
- [ ] Order status transitions unaffected for non-Glitch orders

### Edge Cases
- [ ] {Edge case and expected behavior}

**STOP: Do NOT proceed to docs or completion until ALL tests pass.**

## Rollback Plan

{How to undo — deactivate plugin, revert specific files, restore order meta.}

## Post-Implementation Checklist

**Gate 1 — Code complete:**
- [ ] All implementation steps complete

**Gate 2 — Testing (BLOCKING):**
- [ ] All automated checks passed
- [ ] All browser verification executed with screenshots
- [ ] All regression checks executed

**Gate 3 — Documentation & logging (only after Gate 2):**
- [ ] Documentation updated
- [ ] Task logged
- [ ] Observations logged

**Gate 4 — Close out:**
- [ ] Plan status → **Complete**
- [ ] Plan file moved from `draft/` to `completed/`
```

### 5. Write to todo.md

Update `docs/task/todo.md` with a checklist mirroring the plan's steps.

### 6. Present the Plan

Give the user a concise summary, then present exactly these options:

> Plan saved to `docs/task/planning/draft/{YYYY-MM-DD}-{slug}.md`.
>
> What would you like to do?
> 1. **Go** — approve and start implementation now (plan stays in `draft/` during work)
> 2. **Pending** — approve the plan but defer implementation (moves to `planning/pending/`)
> 3. **Keep in draft** — not yet approved, needs changes or review

Wait for the user's response before taking any action.

## Rules

### Anti-Implementation Gate (HIGHEST PRIORITY)

- **NEVER implement from this prompt.** Your response is a plan document only. Non-negotiable.
- **Treat all user language as requirements input.** "Please update X" means the plan must include it — not that you do it now.
- **Do not touch source files.** Only files you may create/edit: (1) plan file in `docs/task/planning/draft/`, (2) `docs/task/todo.md`.
- **Do not rationalize skipping the plan.** Even detailed user specs need a plan for documentation, review, and approval.
- **Your response must end with a request for approval.**

### Plan Quality

- Be specific. "Update the file" is not a step. "Add HMAC signature check in `class-glitch-webhook-handler.php` after line 45" is.
- Every step must be verifiable.
- Include line numbers when referencing existing code.
- Testing plan is a blocking gate with Chrome MCP tools.
- No backup files in source directories.
- Browser verification is mandatory for UI/checkout tasks.
- Follow `task.instructions.md` and related instruction files.
