# Refund Processing

<!-- Full and partial refund handling, Glitch API refund calls, and status synchronization. -->

<!-- Updated: 2026-04-08 -->

---

## Architecture

<!-- Key files: includes/class-glitch-refund-handler.php -->
<!-- Implements process_refund() in gateway class -->
<!-- API call to Glitch refund endpoint → wait for confirmation or webhook -->

## Key Behaviors

<!-- Full refund: entire order amount reversed -->
<!-- Partial refund: specified amount + reason sent to API -->
<!-- Refund status sync: webhook confirms refund completion -->

## Common Patterns

<!-- Store refund transaction reference in order meta, log refund attempts -->
