# Keel HQ plugin

Keel HQ is the operations platform for DTC brands: inventory, cash flow, reports and ads in one place. This plugin connects your AI assistant to your Keel HQ workspace and adds five skills that teach it Keel's common jobs.

## What it does

| Skill | Use it to |
| --- | --- |
| `reorder-check` | See what to reorder this week, from reorder points, 90-day sell-through, lead times and open purchase orders |
| `cash-runway-check` | Read the 14-week cash forecast, find the week cash gets tight and see what moves it |
| `month-end-review` | Walk through the monthly report: net revenue, CM1, CM2, CM3 and net profit, and what changed against last month |
| `supplier-invoice-to-po` | Turn a supplier's invoice into a purchase order, an invoice on that order and the attached file |
| `product-sales-history` | Find a product's sales by SKU or product id, even when the rows have no SKU, and keep look-alike products out |

## What it runs, sends and fetches

The plugin contains skill instructions in Markdown, three small manifests and an icon. It has no scripts, no hooks and no code to run.

The only thing it connects to is Keel HQ's MCP server at `https://app.keelhq.io/api/mcp`, declared in `.mcp.json`. Everything the skills read or change goes through that server and nowhere else. The one other request it can lead to is the invoice file upload in `supplier-invoice-to-po`: Keel's `request_invoice_file_upload` tool returns a short-lived upload link on Keel, and only when you ask to attach a file does the assistant send that one file to that link. The plugin sends nothing to any other service, fetches nothing from the web, and stores no keys or passwords. Sign-in is Keel's own OAuth: your assistant opens a Keel sign-in page, you approve the connection, and Keel gives the assistant a token that you can revoke in Keel at any time.

## Reading and changing data

Reading is the default. A connection can only change your workspace when an owner or admin approved it with changes allowed. Even then, every skill that writes shows you what it will change and waits for an explicit yes before it calls a write tool. Keel keeps each change undoable for 7 days.

Keel's payment tools only record a payment that already happened. Nothing in this plugin moves money.

## Install

### Claude on the web and Cowork

1. Open **Customize** and choose **Plugins**.
2. Find **Keel HQ** in the directory and add it. To try a local copy, choose **Add**, then **Upload plugin**, and upload a zip of this folder.
3. Connect the Keel HQ connector when asked and sign in to Keel.

### Claude Code

1. Run `/plugin`, find **Keel HQ** in the directory and install it.
2. Run `/mcp`, choose `keel-hq` and sign in to Keel.

To try a local copy first, clone this repository and run `claude --plugin-dir ./keel-plugin`. Its skills appear as `/keel-hq:reorder-check` and so on.

### Codex

Add this repository as a plugin source in Codex, enable **Keel HQ**, and sign in when the Keel HQ server asks. The Codex manifest is `.codex-plugin/plugin.json`.

### Cursor

Add this repository as a plugin in Cursor. The manifest is `.cursor-plugin/plugin.json`. Then open the MCP settings and sign in to `keel-hq`.

## Privacy and support

- Privacy policy: https://keelhq.io/privacy
- Support: https://keelhq.io/support
- Terms of service: https://keelhq.io/terms
- Documentation: https://docs.keelhq.io
- Website: https://keelhq.io

Licensed under the MIT license, see `LICENSE`.
