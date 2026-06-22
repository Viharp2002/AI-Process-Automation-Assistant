# Transaction Management

<!-- Transaction reference storage, idempotency enforcement, and duplicate prevention. -->

<!-- Updated: 2026-04-08 -->

---

## Architecture

<!-- Key files: includes/class-glitch-transaction-manager.php -->
<!-- Stores Glitch transaction references as WooCommerce order meta -->
<!-- Prevents duplicate captures and duplicate webhook processing -->

## Key Behaviors

<!-- Unique reference generation per payment attempt -->
<!-- Idempotency key sent with API requests to prevent duplicate charges -->
<!-- Webhook deduplication: check if event already processed before applying -->

## Common Patterns

<!-- Order meta keys: _glitch_transaction_id, _glitch_payment_reference, _glitch_webhook_processed -->
