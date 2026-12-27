---
title: Northwind
description: How Northwind's finance team cut their weekly report from a full working day to one hour by moving it to Example Cloud.
summary: Replacing manual slide assembly with a live read-only replica dashboard reduced Northwind's weekly reporting cycle from 8 hours to 1 hour while expanding visibility to 14 stakeholders.
layout: case-study
image: {path: /assets/images/customers/northwind.webp, alt: "Tiles of bar and line charts on a dark dashboard", width: 800, height: 600}
date: 2026-09-01
client: Northwind
role: Finance team
year: 2026
---
> Note: Northwind is a fictional example customer included with the Example Cloud starter template.

## Problem

Every Monday morning one analyst spent a full working day exporting spreadsheets, rebuilding charts, and pasting screenshots into a slide deck. By Tuesday afternoon the numbers were already stale, and leadership had no way to inspect the table behind a chart without requesting a new export.

## Approach

The team connected a read-only SQL replica and two budget spreadsheets to Example Cloud, configured five-minute refreshes, and switched Monday distribution to a single expiring link restricted to the company email domain.

## Before and after

| Metric | Before | After |
|---|---|---|
| Weekly prep time | 8 hours | 1 hour |
| Data freshness | Once per week | Every 5 minutes |
| Stakeholders with access | 4 deck recipients | 14 team members |
| Manual copy errors per quarter | 6 revisions | 0 reported |
| Link revocation and audit log | None | Enabled on all reports |

## Result

The report now updates itself ahead of the Monday review. The analyst spends one hour verifying variance alerts and sharing one link whose HTML table view works in browsers, screen readers, and printed PDFs.
