---
title: Privacy policy
description: What Example Cloud collects, why it needs it, how long it keeps it, and how deletion requests are handled.
layout: legal
effective: 2026-01-01
updated: 2026-12-20
version: "3"
---
This policy explains what the illustrative Example Cloud service collects and how long records are retained.

## What we collect

- Account contact details (email address and workspace role).
- Report definitions, uploaded CSV files, and cached snapshots from connected read-only sources.
- Security and audit metadata (timestamp, link identifier, and action type) for shared reports.

## Retention schedule

| Record category | Retention period | Deletion behavior |
|---|---|---|
| Account profile | While the account is active | Removed on deletion request |
| Reports and cached data | Plan window (30 days to 3 years) | Purged from active storage on delete |
| Encrypted backups | 30 days rolling | Automatically overwritten after 30 days |
| Audit trail events | 90 days (Team) or 1 year (Business) | Anonymized after workspace removal |

## Protection and deletion

Data is encrypted in transit with TLS 1.3 and at rest using authenticated encryption. See the [Security overview](../security/) for technical controls and how to contact the security team.
