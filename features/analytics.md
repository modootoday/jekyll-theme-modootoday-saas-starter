---
title: Analytics
description: Dashboards from the data you already have. Connect a spreadsheet or a database and see every number your team watches on one page.
summary: Example Cloud ingests spreadsheets, read-only SQL replicas, and CSV uploads on a five-minute cycle, rendering each chart alongside an accessible HTML data table.
layout: feature
actions: [{label: See pricing, url: /pricing/}]
features:
  - {title: Any source, text: Connect spreadsheets, read-only SQL databases, and schema-checked CSV uploads.}
  - {title: Live numbers, text: Scheduled sync jobs refresh every chart on a five-minute cadence.}
  - {title: Readable, text: Every chart ships with a plain HTML table view for screen readers and print.}
cta: {label: Start free, url: /pricing/}
sources:
  - {title: "W3C WCAG 2.2 — Info and Relationships", url: "https://www.w3.org/TR/WCAG22/#info-and-relationships"}
  - {title: "Example Cloud Security Overview", url: "/security/"}
---
Every dashboard also renders as a semantic HTML table, so reports remain readable, searchable and printable without JavaScript.

## Architecture overview

![Example Cloud reporting architecture showing sources flowing through encrypted ingestion and the isolated reporting engine to dashboards, shared links, alerts, and audit logs](../assets/images/architecture.svg){: width="880" height="360" }

## Supported data connectors

| Source type | Connection method | Default refresh | Max upload / query window |
|---|---|---|---|
| Spreadsheets | Read-only OAuth sync | 5 minutes | 100,000 rows per sheet |
| SQL databases | TLS 1.3 read-only replica | 5 minutes | 90-day rolling window |
| CSV uploads | Browser or API upload | On upload | 25 MB per file |

## Operational metrics

| Metric | Free | Team | Business |
|---|---|---|---|
| Refresh interval | 15 minutes | 5 minutes | 5 minutes |
| Alert evaluation | Manual check | Email digest | Email and chat alerts |
| Table export | Print view | CSV | CSV and audit log export |

These figures describe the illustrative product specification of the Example Cloud starter template.
