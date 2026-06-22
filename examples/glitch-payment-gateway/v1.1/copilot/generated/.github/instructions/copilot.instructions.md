---
description: Glitch Payment Gateway project coding guidelines — auto-doc sync for plugin, features, and infrastructure
applyTo: '*'
---

# Glitch Payment Gateway — Copilot Instructions

## Project Overview

WooCommerce payment gateway plugin for Glitch, a major South African payment provider. Enables merchants to accept payments via card, instant EFT, digital wallets, and bank transfers — with full webhook handling, refund processing, and order status synchronization.

- **Plugin bootstrap:** `glitch-payment-gateway.php` — Main plugin file, hooks registration
- **Includes:** `includes/` — Core PHP classes (gateway, API client, webhooks, refunds, checkout, admin, transaction manager, logger)
- **Admin:** `admin/views/` — Admin-specific view templates
- **Templates:** `templates/checkout/` — WooCommerce checkout templates
- **Assets:** `assets/css/`, `assets/js/` — Front-end and admin assets
- **Languages:** `languages/` — i18n translation files
- **Tests:** `tests/phpunit/` — PHPUnit test suite
- **Docs:** `docs/` — Architecture, deployment, and task documentation

## Stack

- **CMS:** WordPress 6.x
- **E-commerce:** WooCommerce 8.x
- **Language:** PHP 8.1+
- **Database:** MySQL (via WordPress `$wpdb` and WooCommerce CRUD APIs)
- **Package manager:** Composer
- **Testing:** PHPUnit + WooCommerce test helpers
- **Linting:** PHPCS with WordPress Coding Standards (WPCS)
- **Styling:** WordPress admin CSS + custom admin styles
- **Auth:** WordPress nonces + WooCommerce session
- **JS:** Vanilla JS (checkout integration) — no build step
- **Currency:** ZAR (South African Rand) — amounts in cents
- **Containerization:** Docker (WordPress + MySQL)

---

## CRITICAL: Never Push to Live

You must **never** push, deploy, or sync code to the live/production environment. All live deployments are the user's responsibility. This includes:

- Running any deploy command that targets production
- Triggering any CI/CD pipeline that pushes to live
- Using `git push` to production branches
- Invoking any deploy action aimed at the live server

You may deploy to **local** or **staging** environments only.

---

## CRITICAL: Always Follow task.instructions.md

Before starting **any** task, you **MUST** read and follow the rules in `.github/instructions/task.instructions.md`. This includes:

- Planning before implementation (Plan Node)
- Writing checklists to `docs/task/todo.md` **for planned, multi-step work** (features, refactors, multi-step tasks) — not for every ad-hoc single-message request or quick fix
- Updating `docs/task/lessons.md` after any user correction
- Verification before marking work complete (3-tier verification gate pipeline)
- The full Task Management Protocol

These rules apply to **every** task — including ad-hoc chat requests, quick fixes, and multi-step implementations. **Never skip this.** If `task.instructions.md` is missing or unreadable, stop and report it to the user. You are not permitted to proceed without it — only the user may waive this requirement.

> **The `manage_todo_list` IDE tool is NOT a substitute for `docs/task/todo.md`.** For planned multi-step work, you MUST write task checklists to the file. The IDE tool is supplementary only — the file is the mandatory source of truth. Quick fixes and iterative changes during a session don't need individual todo entries.

---

## CRITICAL: Document & Commit at Batch Boundaries (Session-Aware)

During iterative chat sessions, you do NOT run the full logging/doc-sync/commit cycle after every single message. Instead, **implement changes immediately** but **defer** the documentation and commit cycle until a **batch boundary**.

### What is a batch boundary?

A batch boundary occurs when ANY of the following is true:

1. **User signals completion** — says "done", "that's good", "commit", "push", "wrap up", or similar
2. **User changes topic** — moves to a clearly different task or feature area
3. **You reach ~5 accumulated changes** — auto-trigger if many small changes have piled up without a commit
4. **Session is ending** — user says goodbye or you detect the conversation is wrapping up
5. **User explicitly asks to commit** — always commit immediately when asked

### At each batch boundary, run the full cycle ONCE:

0. **Pre-verification gates (BLOCKING — must ALL pass before proceeding to steps 1–7):**
   - **a. Agent Self-Evaluation Gate** — Ask yourself: *"Is what I implemented the best solution for this problem?"* If NO, re-implement. Iterate until genuinely YES. See `task.instructions.md` → Agent Self-Evaluation Gate.
   - **b. Visual Verification Gate** — If UI/front-end is affected: open browser via Chrome MCP tools, resize to proper dimensions, take screenshots, visually confirm. **HTML inspection, DOM analysis, `curl`, and reading source code do NOT count.** If purely back-end, auto-passes. See `task.instructions.md` → Visual Verification Gate.
   - **c. User Verification Gate** — ONLY after (a) and (b) pass: STOP. Summarize changes and verification results. Include `Not Tested` list. Ask: "Would you like to test this before I proceed with docs and commit?" Wait for user response.
   - **d. Scenario Evidence Rule** — Every required behavior-path scenario must be executed end-to-end. **Test Fixture Rule:** Create temporary fixtures for untestable paths; clean up after.
   - **e. Status/Cache Matrix Rule** — If task touches publish-status or cache-invalidation, run the full transition matrix.
   - Trivial changes (typos, comment edits, data-only updates) may skip all gates.
   - **CRITICAL: Steps 1–7 below are LOCKED until step 0 completes.**
1. **Log agent observations (BLOCKING GATE)** — Follow `.github/instructions/agent-observations.instructions.md`. If zero observations, state: "Observations: none." **Silence is a violation.**
2. **Update the daily task log** — `docs/task/logs/YYYY-MM-DD.md`
3. **Update affected documentation** — per `doc-sync.instructions.md`. Only for significant changes.
4. **Rebuild docs (if applicable)** — N/A for this project (no doc build step).
5. **Get explicit user approval before committing** — Present **3 numbered commit message options**. Ask: "Ready to commit and push?"
6. **Verification gate (BLOCKING)** — Confirm all required verification steps passed.
7. **Commit & push (ONLY after explicit user approval)** — follow `commit.prompt.md`.

### Between batch boundaries:

- Implement changes as requested — no logging/commit overhead
- Keep mental track of changes (the conversation is the record)

---

## CRITICAL: Never Auto-Commit or Auto-Push

When ready to commit:
1. Summarize what changed
2. Present **3 numbered commit message options** (concise → descriptive)
3. Wait for user to pick one
4. After committing, ask before pushing

Follow **all** rules in `commit.prompt.md`. **The user decides when to commit — not you.**

---

## CRITICAL: Date-Prefix All Generated Files

Files in date-scoped directories MUST use `YYYY-MM-DD-{slug}.md`:
- **Plans:** `docs/task/planning/draft/YYYY-MM-DD-{slug}.md`
- **Reports:** `docs/reports/YYYY-MM-DD-{slug}.md`

Exceptions: `todo.md`, `lessons.md`, `YYYY-MM-DD.md` logs, observation logs, existing reference docs.

---

## CRITICAL: No Backups in Source Directories

Never create `.bak`, `.backup.json`, `.old`, `.orig`, `.tmp` files or hidden backup directories in source code. Use `docs/backups/` if needed.

---

## MANDATORY: Auto-Update Documentation

When working on files under `includes/`, documentation sync rules apply automatically via `.github/instructions/doc-sync.instructions.md`.

### Quick Triage — Which Doc to Read First

| If this is broken… | Read first |
|---------------------|------------|
| Payments not processing / gateway errors | [architecture/1-gateway-core.md](docs/plugin/architecture/1-gateway-core.md) |
| API calls failing / auth errors | [architecture/2-api-integration.md](docs/plugin/architecture/2-api-integration.md) |
| Webhooks not arriving / signature invalid | [architecture/3-webhook-system.md](docs/plugin/architecture/3-webhook-system.md) |
| Checkout redirect broken / payment form issues | [features/1-checkout-flow.md](docs/plugin/features/1-checkout-flow.md) |
| Refunds failing / partial refund errors | [features/2-refund-processing.md](docs/plugin/features/2-refund-processing.md) |
| Admin settings not saving / mode switching | [features/3-admin-settings.md](docs/plugin/features/3-admin-settings.md) |
| Duplicate charges / missing transaction refs | [features/4-transaction-management.md](docs/plugin/features/4-transaction-management.md) |
| Wrong environment / debug logs missing | [features/5-environment-config.md](docs/plugin/features/5-environment-config.md) |

---

## CRITICAL: Route Doc Work Through Index Tables

When working inside `includes/`, you **MUST** start by searching the split index tables:

```bash
rg -n -i "<task keywords>" docs/plugin/**/0-index.md
```

Use 1–3 task-specific terms. **Never skip this search step.**

---

## Related Instruction Files

| When working on… | Read… |
|-------------------|-------|
| **ALL tasks (always read first)** | **`.github/instructions/task.instructions.md`** |
| **Rate limit prevention (always active)** | **`.github/instructions/ratelimitting.instructions.md`** |
| **Source code changes (doc sync rules)** | **`.github/instructions/doc-sync.instructions.md`** |
| **Pre-commit observations (source code work)** | **`.github/instructions/agent-observations.instructions.md`** |
| Browser verification of UI changes | `.github/instructions/devtools.instructions.md` |
| Admin UI elements, settings page styles | `.github/instructions/ui-design.instructions.md` |
| Documenting completed work | `.github/prompts/document-task.prompt.md` |
| Planning a task before implementation | `.github/prompts/plan-task.prompt.md` |
| Executing a planned task | `.github/prompts/execute-plan.prompt.md` |
| Generating a report | `.github/prompts/report.prompt.md` |
| Committing and pushing changes | `.github/prompts/commit.prompt.md` |
| Batch-committing all uncommitted changes | `.github/prompts/commit-all.prompt.md` |
| Merging dev into master | `.github/prompts/merge-master.prompt.md` |

> **`.github/instructions/task.instructions.md` applies to EVERY task. Read it before starting ANY work.**

---

## MANDATORY: Browser Verification Before Completion

After **every** feature, bug fix, or change that touches the UI or WooCommerce checkout/admin, you **MUST** verify via Chrome DevTools MCP tools before marking complete. See `.github/instructions/devtools.instructions.md`.

---

## MANDATORY: Element IDs on Every Rendered Element

Every HTML-producing element you create **MUST** have a descriptive `id` attribute.

### Naming Convention

`{page-or-feature}-{section}-{element}` in kebab-case.

### What Must Have an ID

- All container elements, interactive controls, tables, dialogs, form labels
- Dynamic list items use the item's unique key in the `id`

### Hard Rules

1. No element may be rendered without an `id`.
2. Dynamic list items use the item's unique key.
3. Nested elements maintain parent hierarchy in their `id` prefix.
4. If any element is missing an `id`, the code is incomplete.

### PHP Template Examples

```php
<div id="glitch-settings-container">
  <table id="glitch-settings-table" class="form-table">
    <tr id="glitch-settings-api-key-row">
      <th id="glitch-settings-api-key-label"><?php esc_html_e( 'API Key', 'glitch-payment-gateway' ); ?></th>
      <td id="glitch-settings-api-key-field">
        <input type="text" id="glitch-settings-api-key-input" name="api_key" />
      </td>
    </tr>
  </table>
</div>
```

---

## MANDATORY: Task Tracking

Follow the full lifecycle in `.github/instructions/task.instructions.md`:

1. Add item(s) to `docs/task/todo.md` before implementation
2. Create `docs/task/planning/draft/{YYYY-MM-DD}-{slug}.md` for multi-step tasks
3. Track progress, move completed items
4. Append to daily log `docs/task/logs/YYYY-MM-DD.md`

### Task Ledger — Daily Log Files

```markdown
# Task Log — MM/DD/YYYY

> 0 tasks

| Title | Description | Start Date | End Date | Category | Type |
| --- | --- | --- | --- | --- | --- |
```

- **Category:** One of: `Gateway`, `API`, `Webhooks`, `Checkout`, `Refunds`, `Admin`, `Security`, `Bug`, `Docs`
- **Type:** `Task` (single-scope) or `Sprint` (grouped multi-item)
- Prefer feature-focused consolidation over file-by-file rows

---

## Coding Conventions

### PHP

- Follow **WordPress Coding Standards** (WPCS) — tabs for indentation, Yoda conditions
- Prefix all functions and classes with `glitch_` or `Glitch_`
- Use `wp_remote_post()` / `wp_remote_get()` for HTTP — never raw cURL
- Sanitize all input: `sanitize_text_field()`, `absint()`, `esc_attr()`
- Escape all output: `esc_html()`, `esc_attr()`, `esc_url()`, `wp_kses()`
- Use WordPress nonces for all admin form submissions
- Use WooCommerce CRUD methods — never direct `$wpdb` queries for orders

### Security

- Never log full credit card numbers, CVVs, or API secrets
- Redact sensitive data in debug logs (mask all but last 4 chars)
- Validate HMAC signatures on every webhook before processing
- Use idempotency keys for all payment-initiating API calls
- Validate `$_GET['key']` and order ownership on return URLs

### File Naming

- PHP classes: `class-glitch-{name}.php` (WordPress convention)
- Templates: `{template-name}.php` in `templates/` directory
- Assets: `glitch-{name}.css` / `glitch-{name}.js`
- Always use lowercase with hyphens (kebab-case)

---

## Dev Server & Build

```bash
cd /path/to/glitch-payment-gateway
docker compose up -d          # WordPress + MySQL on http://localhost:8080
composer install               # Install PHP dependencies
composer test                  # Run PHPUnit tests
composer lint                  # Run PHPCS with WPCS rules
docker compose down            # Stop containers
```

- **WP Admin:** `http://localhost:8080/wp-admin/`
- **Credentials:** admin / password
- **WooCommerce Settings:** WooCommerce → Settings → Payments → Glitch
