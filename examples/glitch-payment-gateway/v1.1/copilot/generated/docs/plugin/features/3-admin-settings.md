# Admin Settings

<!-- WooCommerce settings API integration, credential management, and environment switching. -->

<!-- Updated: 2026-04-08 -->

---

## Architecture

<!-- Key files: includes/class-glitch-admin-settings.php, admin/views/ -->
<!-- Uses WC_Payment_Gateway::init_form_fields() for settings definition -->
<!-- Settings stored in wp_options via WooCommerce settings API -->

## Key Behaviors

<!-- Settings fields: enable/disable, title, description, API key, API secret, sandbox toggle -->
<!-- Payment method toggles: card, EFT, wallets, bank transfer -->
<!-- Debug logging toggle: writes to WooCommerce log -->

## Common Patterns

<!-- Conditional field display based on sandbox mode, credential validation on save -->
