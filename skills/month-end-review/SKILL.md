---
name: month-end-review
description: Review a finished month. Use when the operator asks how last month went, wants the monthly report, month-end numbers, net revenue, CM1, CM2, CM3 or net profit, or what changed compared with the month before.
---

# Month-end review

Walk through a month's results from Keel HQ's monthly report and say what changed against the month before. Use Keel's definitions: CM1 is net revenue less COGS, CM2 takes off variable costs, CM3 takes off ad spend, and net profit takes off fixed costs and tracked-debt interest.

## 1. Check the connection

Make one read call first: `get_monthly_report` for the month asked about. If the tool is missing or the call fails with a sign-in error, stop and say: "Keel HQ isn't connected. In Claude, open Customize, then Connectors, and connect Keel HQ. In Claude Code, run /mcp and sign in to keel-hq. Then ask me again." If there is simply no report for that month, say reports are created on request in Reports in Keel, and fall back to `get_totals` below.

## 2. Read

1. Default the month to the last complete calendar month. Ask only if the operator's wording is ambiguous.
2. `get_monthly_report` for that month and for the month before (`year` and `month`). Read its `data_quality` before quoting any margin: it lists fields withheld as null and fields that are estimates.
3. `get_totals` with `start_date` and `end_date` for any month with no report, or to check a figure. A full month equals the Overview for that month.
4. `get_data_quality` once. Start any margin comment with `uncosted_revenue`: margins that depend on COGS are withheld below 90% COGS coverage.
5. `get_metric_definitions` when the operator asks what a figure means.

## 3. Report

A short table: net revenue, orders, AOV, CM1 and CM1 %, CM2, CM3, ad spend, MER, net profit, each beside last month with the change. Then three to five lines on what moved and why, using the report's own breakdowns (channels, new against returning customers, products, ad spend, refunds, discounts). Quote the report's written summary only when the operator wants it.

Call it CM1 %, never "gross margin", even though the report fields are named `gross_profit` and `gross_margin_pct`. Say "net revenue" for product sales plus shipping less refunds. Use "workspace", not "organization".

If a figure is null, say why from `data_quality` instead of leaving a gap. If a source is not fresh, say so using `data_freshness`. Never present an estimate as a booked figure.

## 4. Changes

This skill only reads. It makes no changes to Keel. If the review turns up something to fix, such as an uncosted product, point at the Keel page named in the `fix_href` and let the operator do it.
