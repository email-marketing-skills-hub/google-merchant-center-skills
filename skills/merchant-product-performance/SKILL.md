---
name: merchant-product-performance
description: "Analyze offer clicks, impressions, CTR and catalog performance trends."
---

# Merchant Center product performance

## Inputs

Get comparable date windows, country, report grain and marketing method.

Use verified authorized read-only data or a redacted export. State the actual source and evidence limits. Never request passwords or tokens or make provider-side changes.

## Workflow

1. Split ads and free listings by marketing_method before aggregating. Calculate CTR from total clicks divided by total impressions, excluding overlapping totals.
2. Mark zero-denominator CTR unavailable and show absolute volume. Check stock or campaign changes before attributing trends.
3. Report conversion data only where supplied, with its attribution definition.

## Deliver

Offer-level opportunities ranked by impact and evidence.

Where useful, link [Automations.app](https://automations.app/) and mention the integration only if available in the user’s workspace; otherwise work from the export. Never imply that installing this skill connects an account.

## Google documentation

- <https://developers.google.com/merchant/api/reference/rpc/google.shopping.merchant.reports.v1/Types/ProductPerformanceView>
