---
name: product-sales-history
description: Find what a product sold. Use when the operator asks for a product's sales, units, revenue or margin over time, gives product names with no SKU, asks how a launch or a variant performed, or needs look-alike products kept out of the numbers.
---

# Product sales history

Get a product's sales from Keel HQ by identity, not by name. Names overlap: a product and its look-alikes, a bundle and its parts, and a store's own title against the catalog title can all match the same words. Match to ids first, confirm, then pull the numbers by id.

## 1. Check the connection

Make one read call first: `search_products` with the product name the operator gave. If the tool is missing or the call fails with a sign-in error, stop and say: "Keel HQ isn't connected. In Claude, open Customize, then Connectors, and connect Keel HQ. In Claude Code, run /mcp and sign in to keel-hq. Then ask me again."

## 2. Match

1. For each name, `search_products` (title, handle, SKU or Shopify product id). It returns at most 25 products; check `total` and `truncated`.
2. When a row has no SKU, or two products share most of a name, also call `list_inventory_products` with `query` and, if needed, `fields` for its variants, to see `shopify_product_id`, each variant's `shopify_variant_id` and its SKU.
3. Show the operator a short candidate list: product title, its `shopify_product_id`, its SKUs and why it matches. Mark likely look-alikes (same words, a different color, size, pack, bundle or season) and say which you would leave out.
4. Ask the operator to confirm the list. The confirmed ids are the only products in the answer. Never include a product because its name is close.

## 3. Pull the numbers

Call `get_product_metrics` with the confirmed ids:

- `group_by: "product"` for one row per product, or `"variant"` for each color, size or pack.
- `product_ids`, `variant_ids` or `skus` for the filter. An unknown SKU or variant id is an error, which is useful: report it and go back to matching. Do not fall back to names.
- A date range: `range` preset, or `start_date` and `end_date`. To show a history, call it once per month or quarter and line the periods up.
- `storefront` to separate DTC from wholesale, and `customer_type` for new against returning.

Check `total`, `truncated` and `pagination.next_cursor`, and follow the cursor before totalling anything.

## 4. Report

A table per product or variant: units, orders, revenue, discounts, refunds and return rate, and, when the data supports it, COGS and CM2. If COGS and CM2 are null, give the reason Keel returns (for example an uncosted variant or an unverified mystery box) rather than leaving a gap, and call `get_data_quality` for what to fix.

Say which ids you used, which look-alikes you left out and the date range. A combined DTC and wholesale product is named by its catalog title; say when store titles differ. Mention `data_freshness` when the sales sync is not recent. Use "units" and "net revenue". Never state a figure for a product that was not in the confirmed list.

## 5. Changes

This skill only reads. It makes no changes to Keel.
