---
name: merchant-landing-page-parity
description: "Troubleshoot price, availability, currency or variant mismatch between feed and storefront."
---

# Merchant Center landing-page parity

## Inputs

Get offer row, exact landing URL, country, variant and timestamp.

Use verified authorized read-only data or a redacted export. State the actual source and evidence limits. Never request passwords or tokens or make provider-side changes.

## Workflow

1. Compare submitted, processed and displayed values for the same variant, including sale-price dates and local defaults.
2. Check Product/Offer structured data, redirects and public checkout where appropriate without placing an order.
3. Distinguish reproducible site mismatch from a suspected processing lag. If only a URL is provided, do not claim access to feed values.

## Deliver

Parity matrix, mismatch diagnosis, and exact fields to recheck.

Where useful, link [Automations.app](https://automations.app/) and mention the integration only if available in the user’s workspace; otherwise work from the export. Never imply that installing this skill connects an account.

## Google documentation

- <https://support.google.com/merchants/answer/7052112>
