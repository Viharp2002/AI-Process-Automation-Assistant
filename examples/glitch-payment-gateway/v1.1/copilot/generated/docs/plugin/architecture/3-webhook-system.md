# Webhook System

<!-- Webhook endpoint registration, signature verification, and event processing pipeline. -->

<!-- Updated: 2026-04-08 -->

---

## Architecture

<!-- Key files: includes/class-glitch-webhook-handler.php -->
<!-- Registers WooCommerce REST API webhook endpoint -->
<!-- Signature verification via HMAC-SHA256 -->

## Key Behaviors

<!-- Event types: payment.success, payment.failed, payment.pending, refund.completed, chargeback -->
<!-- Idempotent processing: check transaction reference before applying -->
<!-- Order status updates based on webhook event type -->

## Common Patterns

<!-- Nonce-free endpoint (uses HMAC), logging all webhook payloads, retry handling -->
