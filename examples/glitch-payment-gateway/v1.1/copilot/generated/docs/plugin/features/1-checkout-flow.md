# Checkout Flow

<!-- Payment initiation, redirect handling, embedded payment forms, and return URL processing. -->

<!-- Updated: 2026-04-08 -->

---

## Architecture

<!-- Key files: includes/class-glitch-checkout.php, templates/checkout/ -->
<!-- process_payment() → API initiate → redirect to Glitch / embed form -->
<!-- Return URL handling: verify transaction, update order status -->

## Key Behaviors

<!-- Redirect flow: WooCommerce checkout → Glitch hosted page → return URL → order confirmation -->
<!-- Embedded flow: payment form in WooCommerce checkout page via JS SDK -->
<!-- Cancel URL handling: customer cancels at Glitch → return to cart -->

## Common Patterns

<!-- WooCommerce order meta for tracking payment session ID -->
