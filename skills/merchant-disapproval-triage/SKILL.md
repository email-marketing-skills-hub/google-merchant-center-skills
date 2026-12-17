---
name: merchant-disapproval-triage
description: "Diagnose shopping feed warnings, blocked offers and account issues."
---

# Merchant Center disapproval triage

## Inputs

Get exact issue text and redacted rows from Needs attention or an authorized report.

Use verified authorized read-only data or a redacted export. State the actual source and evidence limits. Never request passwords or tokens or make provider-side changes.

## Workflow

1. Separate account issues from offer issues and disapproval from warnings or pending states.
2. Record market and destination with affected offer IDs. Don't flatten statuses across contexts.
3. Prioritize by affected inventory and impact. Verify the source correction before suggesting the account owner review Google’s instructions; never promise approval.

## Deliver

Issue register with evidence, proposed fix and recheck.

Where useful, link [Automations.app](https://automations.app/) and mention the integration only if available in the user’s workspace; otherwise work from the export. Never imply that installing this skill connects an account.

## Google documentation

- <https://developers.google.com/merchant/api/guides/reports/evaluate-products>
