---
name: reorder-check
description: Work out what to reorder this week. Use when the operator asks what to reorder, what is running low or out of stock, how many days of cover a product has, whether a purchase order is late, or what is on order.
---

# Reorder check

Answer "what should I reorder this week?" from Keel HQ's own reorder points, 90-day sales pace, supplier lead times and open purchase orders. Use Keel's numbers; do not recompute a reorder point yourself.

## 1. Check the connection

Make one read call first: `get_reorder_settings`. If the tool is missing or the call fails with a sign-in error, stop and say: "Keel HQ isn't connected. In Claude, open Customize, then Connectors, and connect Keel HQ. In Claude Code, run /mcp and sign in to keel-hq. Then ask me again." Do not guess at figures.

## 2. Read

1. `get_reorder_settings` for the workspace's global reorder threshold and safety days.
2. `list_inventory_products` with `needs_restock: true`, sorted by `days_of_cover` ascending. While `truncated` is true, call again with `cursor` set to the previous page's `next_cursor` before you name the short list; a cut page is not the whole list. Each row carries `restock` (`now` or `soon`), `reorder_threshold`, `stockout_date`, `on_order_units` and `lead_days`. A null `restock` with a `restock_reason` of `no_lead_time` or `on_order` is not an error: say why it was not flagged.
3. `list_purchase_orders` with `status` placed, then shipped, to see what is already on the way and its expected arrival. Follow `next_cursor` while the page is cut, so no order on the way is missed. Only placed and shipped orders count as stock on order.
4. `get_supplier_performance` for each supplier of a flagged product, for quoted against actual lead time and days late.
5. For any product the operator asks about by name or SKU, `get_inventory_product` with its SKU for stock by storefront, velocity and cover. It leaves out `image_url`, `tags` and `weekly_sales` unless `fields` asks for them; you do not need them here. For a recent trend, ask for `weekly_units` in `fields`.
6. `get_data_quality` once, if a flagged product looks odd (negative stock, a SKU mismatch, no cost). Say what to fix in Keel before trusting the number.

## 3. Report

Lead with the short list: products flagged `now`, then `soon`. For each, give the product, units on hand, days of cover (90-day and 30-day when they differ), stockout date, units already on order, supplier lead time and a plain recommendation. When the 30-day pace is faster or slower than the 90-day one (`velocity_trend`), say so.

Mention the `data_freshness` of the stock figures when it is not fresh. Use "units", "days of cover" and "reorder point". Do not call the reorder point a forecast.

## 4. Changes

This skill reads by default. Offer a change only when the operator asks for one, and never make it without an explicit yes in this conversation:

- To enter an order, call `list_purchase_orders` first so an order already in Keel is not entered twice, then use the `supplier-invoice-to-po` skill's order steps with `create_purchase_order`. Quantities are whole units. Create it as a draft unless the operator says placed.
- To change the workspace reorder settings, show the values from `get_reorder_settings` next to the new ones, wait for a yes, then call `update_reorder_settings`.
- To change a supplier's lead time, show the current value, wait for a yes, then call `update_lead_times`.

Before each change, show exactly what will change. After it, show the before and after the tool returns. If a write tool is refused because the connection is read-only, relay the message: an owner or admin has to allow changes for this connection in Keel.
