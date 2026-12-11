---
name: cash-runway-check
description: Check how long cash lasts. Use when the operator asks about cash runway, the cash forecast, which week cash gets tight, whether they can afford a purchase order, or what is due out soon.
---

# Cash runway check

Read Keel HQ's 14-week cash forecast and say where cash gets tight and what moves it. Keel records and forecasts cash; it never moves money, and nothing here pays a bill or a supplier.

## 1. Check the connection

Make one read call first: `get_cash_forecast`. If the tool is missing or the call fails with a sign-in error, stop and say: "Keel HQ isn't connected. In Claude, open Customize, then Connectors, and connect Keel HQ. In Claude Code, run /mcp and sign in to keel-hq. Then ask me again."

## 2. Read

1. `get_cash_forecast` gives each week's inflows, outflows, `net_cash_flow`, `ending_cash` and `below_minimum`, plus `minimum_cash`, `opening_cash`, `first_week_below_minimum` and `lowest_week`. Read `forecast_refresh` first. If its `state` is not fresh, say the forecast may be out of date, whatever the synced sources say.
2. `get_cash_dashboard` for balances, runway, upcoming bills, debts and cash alerts. `total_cash`, opening cash and runway use the available balance, not the raw balance, because a restricted amount is held back. `shopify_payments_balance` is display only and is already in the forecast as recent sales, so never add it to cash.
3. `list_purchase_orders` when a large supplier payment drives a tight week, to name the order and its payment dates. Follow `next_cursor` if the page is cut.
4. `list_bills` and `list_debts` when the operator asks what is due. Both are paged: while `truncated` is true, call again with `cursor` set to `next_cursor` before saying a bill or debt is not there.
5. `get_insights` with `module: "cash"` for what Keel thinks needs attention. If `withheld` has entries, say which checks did not run and why. Never call the business all clear on an empty list alone.

## 3. Report

Give, in this order: opening cash and the minimum cash line, the first week below the minimum (or "no week falls below the minimum"), the lowest week and its ending cash, then the three biggest outflows behind it. Name `edited_inputs`, the figures a person typed over the computed ones, so the operator knows which are not Keel's own estimate.

For "what moves it", point at the real levers in the data: a supplier payment that could move, an open invoice due date, ad spend (the forecast takes the trailing seven complete days of ad spend, spread over each week), a bill, a debt payment. State each as an option, with the weeks it would affect. Do not invent figures, and do not apply a scenario: Keel's forecast has none applied.

Say when a source is stale, using `figure_freshness` and `data_freshness`.

## 4. Changes

This skill reads by default. If the operator asks to update a balance or a bill, show what will change and wait for an explicit yes, then use `update_cash_account_balance`, `add_bill`, `update_bill` or `mark_bill_paid`. `mark_bill_paid` only records that a bill was paid. If a write tool is refused because the connection is read-only, relay the message: an owner or admin has to allow changes for this connection in Keel.
