# Plugin Architecture — Index

> **Last updated:** 2026-04-08

## How to Use This Index

1. Run `rg -n -i "<task keywords>" docs/plugin/**/0-index.md` using 1-3 task-specific terms.
2. Read the matching rows in the tables below.
3. Open the linked docs and update the rows that match your task.

## Lookup Table

| Split Doc | Search Terms | Use / Update When |
| --- | --- | --- |
| [`1-gateway-core.md`](1-gateway-core.md) | gateway, payment methods, order status, supports, hooks, filters | Modifying gateway class, payment method registration, order status mapping |
| [`2-api-integration.md`](2-api-integration.md) | api, client, endpoints, authentication, headers, requests, errors, retry | Modifying API client, adding endpoints, changing auth or error handling |
| [`3-webhook-system.md`](3-webhook-system.md) | webhook, signature, hmac, events, idempotent, REST route, callback | Modifying webhook handler, adding event types, changing signature verification |
