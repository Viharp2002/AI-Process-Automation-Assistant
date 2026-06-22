# Environment Configuration

<!-- Sandbox/production mode switching, debug logging, and ZAR currency support. -->

<!-- Updated: 2026-04-08 -->

---

## Architecture

<!-- Key files: includes/class-glitch-logger.php, gateway settings -->
<!-- Sandbox mode: uses Glitch sandbox API base URL + test credentials -->
<!-- Production mode: uses Glitch live API base URL + live credentials -->

## Key Behaviors

<!-- Environment switching via admin toggle — changes API base URL -->
<!-- Debug logging: controlled by admin setting, writes to WooCommerce log system -->
<!-- ZAR-specific: amount formatting (cents), currency validation -->

## Common Patterns

<!-- WC_Logger integration, log context tags for filtering, sensitive data redaction in logs -->
