# Plugin Architecture — Index

> **Last updated:** 2026-04-08

## How to Use This Index

1. Run `rg -n -i "<task keywords>" docs/plugin/**/0-index.md` using 1-3 task-specific terms.
2. Read the matching rows in the tables below.
3. Open the linked docs and update the rows that match your task.

## Lookup Table

| Split Doc | Search Terms | Use / Update When |
| --- | --- | --- |
| [`1-gateway-core.md`](1-gateway-core.md) | gateway, WC_Payment_Gateway, payment methods, order status, supports, hooks | Core gateway class changes, payment method registration, order status mapping |
| [`2-api-integration.md`](2-api-integration.md) | api, client, authentication, headers, endpoints, requests, responses, errors | API client changes, endpoint additions, auth flow modifications |
| [`3-webhook-system.md`](3-webhook-system.md) | webhook, callback, signature, verification, events, notification, IPN | Webhook handler changes, new event types, signature verification |
