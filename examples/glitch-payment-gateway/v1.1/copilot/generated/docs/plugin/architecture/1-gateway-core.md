# Gateway Core Architecture

<!-- Overview of the main WC_Payment_Gateway subclass, payment method registration, and order status mapping. -->

<!-- Updated: 2026-04-08 -->

---

## Architecture

<!-- Key files: includes/class-glitch-gateway.php -->
<!-- Extends WC_Payment_Gateway -->
<!-- Registers with woocommerce_payment_gateways filter -->

## Key Behaviors

<!-- Payment method supports: products, refunds -->
<!-- Order status mapping: Glitch statuses → WooCommerce statuses -->
<!-- Payment flow: initiate → redirect/embed → verify → complete -->

## Common Patterns

<!-- Gateway ID convention, method title/description, icon handling -->
