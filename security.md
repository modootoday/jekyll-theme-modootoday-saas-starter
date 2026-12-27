---
title: Security
description: Trust and compliance overview for Example Cloud, covering encryption, tenant isolation, access controls, audit logging, and vulnerability disclosure.
summary: Example Cloud protects reporting data with TLS 1.3 encryption in transit, authenticated encryption at rest, isolated per-workspace storage, expiring shared links, two-factor administrative access, and a published RFC 9116 security.txt policy.
sources:
  - {title: "RFC 9116 — A File Format to Aid in Security Vulnerability Disclosure", url: "https://www.rfc-editor.org/rfc/rfc9116"}
  - {title: "W3C Content Security Policy Level 3", url: "https://www.w3.org/TR/CSP3/"}
  - {title: "OWASP Application Security Verification Standard", url: "https://owasp.org/www-project-application-security-verification-standard/"}
---
> Note: This page documents an illustrative trust and compliance posture for the Example Cloud SaaS starter template. Replace each control below with your organization's verified practices before launch.

## Encryption and transport

- All dashboard traffic, API requests, and read-only database connectors require HTTPS with TLS 1.3.
- Uploaded CSV files, cached report snapshots, and automated backups are encrypted at rest with per-environment managed keys.
- The public documentation site ships with strict Content Security Policy (`csp: strict`) and zero mixed-content assets or unsafe DOM sinks.

## Access controls and tenant isolation

- Production administration requires hardware-backed or time-based two-factor authentication with least-privilege roles.
- Workspaces are logically isolated at the query and storage layers so one team's reports and shared tokens cannot read another workspace's data.
- Shared report links support domain restrictions, configurable expiration windows, view-only download locks, and immediate token revocation.

## Operational controls summary

| Control area | Example baseline | Verification / artifact |
|---|---|---|
| Transport security | HTTPS only, TLS 1.3 | Strict CSP and automated checks |
| Data lifecycle | 30-day backup purge after deletion | [Privacy policy](../privacy/) |
| Sharing governance | Expiry policy preserved on copy | [Sharing controls](../features/sharing/) |
| Auditability | UTC event log for views and revocations | Business CSV export |
| Vulnerability intake | RFC 9116 `security.txt` | `/.well-known/security.txt` |

## Compliance readiness

Before deploying a live SaaS service built from this starter, align your internal controls with your target frameworks (such as SOC 2 Type II, ISO/IEC 27001, or regional privacy regulations) and publish only audited attestations. Do not list unverified certifications on a public trust page.

## Report a security issue

Please review the machine-readable policy at `/.well-known/security.txt` for the current disclosure channel and expiry date, or [contact the team](../contact/) with a concise reproduction summary. We aim to acknowledge valid security reports within one working day.
