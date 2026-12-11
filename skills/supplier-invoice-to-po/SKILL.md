---
name: supplier-invoice-to-po
description: Turn a supplier's invoice into Keel records. Use when the operator shares or mentions a supplier invoice, bill or pro forma, wants a purchase order created or matched to it, wants the invoice added to an order, or wants the invoice file attached.
---

# Supplier invoice to purchase order

Take a supplier's invoice and put it in Keel HQ: find or create the purchase order, add the invoice to it and attach the file. Every step that changes Keel waits for an explicit yes.

Keel records what happened. Adding an invoice pays nothing, and recording a payment only notes a payment that already happened. Never suggest that Keel sends money.

## 1. Check the connection

Make one read call first: `list_suppliers`. If the tool is missing or the call fails with a sign-in error, stop and say: "Keel HQ isn't connected. In Claude, open Customize, then Connectors, and connect Keel HQ. In Claude Code, run /mcp and sign in to keel-hq. Then ask me again." Writing also needs a connection an owner or admin approved with changes allowed. If a write tool is refused for that reason, relay its message and stop.

## 2. Read the invoice

From what the operator shared, read the supplier name, invoice number, invoice date, due date, currency, total, the lines (description, quantity, unit cost) and any freight or duty. Say what you read and what you could not read. Ask for anything missing that a step needs. Do not guess an amount, a quantity or a date.

## 3. Match before you create

1. `list_suppliers` with `search` for the supplier (follow `next_cursor` while `truncated`). If there is no match, offer `add_supplier`, and do nothing until the operator agrees.
2. `list_purchase_orders` for that supplier, newest first. Follow `next_cursor` while the page is cut, and do not conclude there is no match, or create an order, before you have read to the end. Look for an order with the same PO number, or the same lines and total. Also look at each order's `invoices`: an invoice with the same number is already entered.
3. `find_external_references` when the invoice has an id from another system, so a bill that is already linked is not entered twice.

Report what you found: a matching order, a matching invoice, or nothing. If the invoice is already on an order, stop and say so.

## 4. Order

If there is no matching order, show the order you would create: supplier, lines (whole units, unit cost, and `shopify_product_id` from `list_inventory_products` for a catalog product; the exact `shopify_variant_id` when the invoice names a variant), dates and payment schedule. Create it as a draft unless the operator says it is placed or shipped. A draft is not in the cash forecast and not counted as stock on order; a placed or shipped one is, and needs `ordered_on`, `expected_ship_on` and `expected_arrival_on`. Wait for a yes, then call `create_purchase_order` with a fresh `idempotency_key`.

To change an existing order, call `update_purchase_order` with `preview: true` first and show what it would change. Wait for a yes, then send it again without `preview`.

## 5. Invoice

Show the invoice you would add: order, number, amount to the cent, due date, invoice date and kind (goods, freight, duty or other). Once an order has an open invoice, the cash forecast counts its unpaid balance on its due date in place of the same share of the payment schedule. Say that. Wait for a yes, then call `add_purchase_order_invoice`. If the invoice came from another system, send its id as `external_source` and `external_ref`.

## 6. File

Ask whether to attach the file. It must be a PDF, JPEG, PNG or WebP of at most 4 MB, and an invoice that already has a file is refused. With a yes:

1. Call `request_invoice_file_upload` with the order id and invoice id. It changes nothing and returns an `upload_url` good for one file and 10 minutes, and an `upload_id`.
2. Send the file's bytes to that `upload_url` with an HTTP PUT. Only do this if this client can read the file and make the request, and only to the exact `upload_url` Keel returned.
3. Call `attach_purchase_order_invoice_file` with the `upload_id` and, optionally, `file_name`.

If this client cannot upload the file, say so and tell the operator to add it on the invoice in Keel.

## 7. Payment

Only if the operator says the invoice was already paid, ask for the amount, the date and any bank transaction id, show them, wait for a yes, then call `record_invoice_payment` (or `record_supplier_payment` for one wire that settled several invoices). This records a payment that already happened.

## Rules for every change

Show exactly what will change before each write, and wait for an explicit yes in this conversation. Use a new `idempotency_key` per change and reuse it only to retry the same change. After each write, show the before and after the tool returns and where to undo it: Keel keeps each change undoable for 7 days. Never put a full card or bank account number in any field.
