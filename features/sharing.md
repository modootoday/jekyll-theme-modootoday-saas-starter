---
title: Sharing
description: Share a report with one link and choose who can open it, for how long and whether they can download the data behind it.
summary: Shared links let external stakeholders view live reports without creating an account, while workspace admins enforce expiration windows, download rules, and revocable access logs.
layout: feature
actions: [{label: See pricing, url: /pricing/}]
features:
  - {title: One link, text: Send a report without requiring an account on the receiving side.}
  - {title: Your rules, text: Restrict access by domain or expiry date and disable raw CSV downloads.}
  - {title: An audit trail, text: Record every link view, download, copy and revocation event.}
cta: {label: Start free, url: /pricing/}
---
Links can be revoked immediately from the report's settings. Copying a report preserves the original expiry policy rather than resetting it.

## Access policy options

| Setting | Options | Default |
|---|---|---|
| Audience | Anyone with the link, or verified email domain | Verified domain |
| Expiry window | 7 days, 30 days, 90 days, or custom date | 30 days |
| Raw data download | Allowed or view-only | View-only |
| Link revocation | Immediate token invalidation | Enabled for owners |

## Audit trail fields

Every access event logs a timestamp in UTC, the anonymized link identifier, the action taken (`view`, `download`, `copy`, or `revoke`), and the actor role. Teams on Business plans can export audit records alongside report snapshots.
