---
description: Documentation sync rules — which docs to update when code changes
applyTo: 'includes/**'
---

# Documentation Sync Rules

These rules apply when modifying files under `includes/`. They define which documentation to update and when.

---

## MANDATORY: Auto-Update Documentation

Whenever you implement changes, you **MUST** update the relevant documentation files. Never skip this step. **If you are unsure which docs to update, consult the Documentation Trigger Map below and ask the user if needed — do not skip doc updates because you're uncertain.** Only the user may waive documentation requirements.

### Documentation Timing Gate (BLOCKING — requires user verification first)

**You may NOT update documentation, update task logs, or perform any batch-boundary step until ALL of the following gates have passed in order:**

1. **Agent Self-Evaluation Gate** — You confirmed this is the best solution (see `task.instructions.md` → Agent Self-Evaluation Gate).
2. **Visual Verification Gate** — If the work affects front-end/UI/visual elements, you opened a browser, took screenshots, and visually confirmed (see `task.instructions.md` → Visual Verification Gate). HTML inspection, DOM queries, and `curl` do NOT count.
3. **User Verification Gate** — The user has either tested and confirmed, OR explicitly waived testing (see `task.instructions.md` → User Verification Gate).

**If the user has not yet responded to the verification prompt, you may NOT:**
- Edit any file in `docs/`
- Edit any file in `docs/task/logs/`
- Edit any file in `docs/agent-observations/`
- Stage, commit, or push any changes

**Scenario Evidence Requirement (BLOCKING):** Documentation is blocked until all required behavior-path scenarios were executed end-to-end.

**Untested Disclosure Requirement (BLOCKING):** The verification summary must include an explicit `Not Tested` section listing every unexecuted check/scenario (or `Not Tested: none`).

**CRITICAL — NO SKIPPING:** You are never permitted to bypass this timing gate on your own judgment.

### Update "Last updated" Date on Every Doc Edit

Whenever you edit **any** markdown file in `docs/`, you **MUST** also update its `> **Last updated:** YYYY-MM-DD` line (or `<!-- Updated: YYYY-MM-DD -->` comment) to today's date.

---

## Documentation Trigger Map

### 1. `docs/plugin/architecture/1-gateway-core.md` — Gateway Core

**Update when:**
- `includes/class-glitch-gateway.php` is modified
- Payment method registration changes (`woocommerce_payment_gateways` filter)
- Gateway `supports` array changes
- Order status mapping logic changes

**What to document:**
- Gateway class structure and public methods
- Payment method capabilities (supports array)
- WooCommerce order status ↔ Glitch status mapping table
- Hook/filter registration

### 2. `docs/plugin/architecture/2-api-integration.md` — API Client

**Update when:**
- `includes/class-glitch-api-client.php` is modified
- New API endpoints added or endpoint signatures change
- Authentication mechanism changes
- Error handling or retry logic changes

**What to document:**
- API endpoint inventory (method, path, purpose)
- Authentication headers and key management
- Request/response format for each endpoint
- Error codes and handling strategy

### 3. `docs/plugin/architecture/3-webhook-system.md` — Webhooks

**Update when:**
- `includes/class-glitch-webhook-handler.php` is modified
- New webhook event types are handled
- Signature verification logic changes
- Webhook endpoint URL or registration changes

**What to document:**
- Supported event types and their order status effects
- Signature verification algorithm and implementation
- Webhook endpoint registration (REST API route)
- Idempotent processing logic

### 4. `docs/plugin/features/1-checkout-flow.md` — Checkout

**Update when:**
- `includes/class-glitch-checkout.php` is modified
- `templates/checkout/` templates change
- Payment initiation flow changes (redirect vs embedded)
- Return URL or cancel URL handling changes

**What to document:**
- Checkout flow diagram (initiate → redirect/embed → verify → complete)
- Return URL verification steps
- Template file inventory and purpose
- JavaScript SDK integration (if embedded flow)

### 5. `docs/plugin/features/2-refund-processing.md` — Refunds

**Update when:**
- `includes/class-glitch-refund-handler.php` is modified
- `process_refund()` logic changes in gateway class
- Refund webhook handling changes
- New refund types or partial refund logic changes

**What to document:**
- Refund flow (admin action → API call → webhook confirmation)
- Partial refund rules and limitations
- Refund status synchronization logic
- Error handling for failed refunds

### 6. `docs/plugin/features/3-admin-settings.md` — Admin

**Update when:**
- `includes/class-glitch-admin-settings.php` is modified
- `admin/views/` templates change
- New settings fields added or existing fields modified
- Environment switching logic changes

**What to document:**
- Settings field inventory (field name, type, purpose, default)
- Admin view templates and their rendering context
- Credential validation logic
- Conditional field display rules

### 7. `docs/plugin/features/4-transaction-management.md` — Transactions

**Update when:**
- `includes/class-glitch-transaction-manager.php` is modified
- Order meta key names change
- Idempotency key generation logic changes
- Duplicate detection or prevention logic changes

**What to document:**
- Order meta key inventory (key, purpose, format)
- Idempotency key generation and usage
- Duplicate webhook processing prevention
- Transaction reference lifecycle

### 8. `docs/plugin/features/5-environment-config.md` — Environment

**Update when:**
- `includes/class-glitch-logger.php` is modified
- Sandbox/production URL switching logic changes
- Debug logging behavior changes
- Currency handling or amount formatting changes

**What to document:**
- Environment-specific API base URLs
- Debug log format and WC_Logger integration
- Sensitive data redaction rules in logs
- ZAR amount formatting (cents conversion)

### Split Documentation Routing

**Routing:** Always search the `0-index.md` files first, then update the matching grouped docs:

```bash
rg -n -i "<task keywords>" docs/plugin/**/0-index.md
```

**Only update top-level aggregate docs when the user explicitly asks.**

---

## Task Ledger (Daily Files in `docs/task/logs/`)

Whenever you complete a task, you **MUST** append/update entries in today's daily task log file:

- `docs/task/logs/YYYY-MM-DD.md`

If the file doesn't exist yet, create it with the header format defined in `task.instructions.md`.

**Column definitions:**
- `Title` — Action-oriented, specific enough to be searchable
- `Description` — Concise, outcome-focused
- `Start Date` / `End Date` — `MM/DD/YYYY` format
- `Category` — One of: `Gateway`, `API`, `Webhooks`, `Checkout`, `Refunds`, `Admin`, `Security`, `Bug`, `Docs`
- `Type` — `Task` or `Sprint`

**Never skip the task ledger update.** If you encounter an error, report it to the user and wait.

---

## Documentation Format Guidelines

- Use Markdown with clear headers and tables
- Include code snippets for function signatures and usage examples
- Keep entries concise
- Use tables for reference data
- Date-stamp significant additions with `<!-- Added: YYYY-MM-DD -->`
- Group related items under logical sections
- When adding to an existing doc, append to the relevant section — don't restructure unless necessary
