# Workflows

These workflows run the stock, ordering and purchasing side of a building-materials
distributor with several warehouses. Google Sheets acts as the database. The main
sheets are:

| Sheet            | Holds                                                         |
| ---------------- | ------------------------------------------------------------- |
| `CleanWarehouse` | Stock count per warehouse and SKU, with a `last_updated` time |
| `CleanLeads`     | Supplier and lead time per SKU                                |
| `StockMovements` | Every stock change since the last count (+ receipts, − sales) |
| `Orderslog`      | Customer orders, one row per fulfilment line                  |
| `PurchaseOrders` | Purchase orders and their status                              |

Current stock for a warehouse and SKU is the last count plus every movement logged
after it. The order, reorder and purchase-order workflows all calculate it this way,
so they agree on how much stock there is.

## Data preparation

### Stock and lead-time cleanup
`Duomenu_tvarkymas_Stock_and_Leads.json` ("data cleanup"; run manually)

Takes the raw warehouse export and the manufacturer lead-time list and writes clean
copies to `CleanWarehouse` and `CleanLeads`. Product names come in Lithuanian and
English, with and without diacritics ("armatūra 12mm", "rebar 12mm"), and are
mapped to one SKU code. Duplicate rows are merged: for lead times the fastest
supplier wins; for stock, rows that disagree are flagged as conflicts.

### Supplier document extractor
`Supplier_Doc_Extractor_v2_CleanLeads_enrich_.json` (form upload)

Takes an uploaded supplier PDF (price list, quote or invoice), extracts the text,
and asks Claude to return the supplier, document date, currency and line items as
JSON. The result is logged to `InboundDocuments`, and every line with a SKU and a
price updates that SKU's supplier and latest price in `CleanLeads`.

## Orders

### Order intake and fulfilment routing
`Warehouse_Automation_v5_backorder_split_.json` (form submission)

A staff member enters an order: customer, SKU, quantity and warehouse. The workflow
decides how to fill it, in this order of preference:

1. the requested warehouse, if it has enough (about 2 days);
2. another warehouse that has enough on its own, as a transfer (about 5 days);
3. the manufacturer, with a delivery date of lead time + 2 days to place the
   order + 3 days buffer.

If the customer accepts a split delivery and the requested warehouse has some
stock, that part ships now and the rest comes by transfer or from the
manufacturer. Each line goes to `Orderslog`, stock leaving a warehouse is logged
to `StockMovements`, and each manufacturer line creates a `PENDING` purchase
order.

### Customer shipment notifications
`Customer_Shipment_Notifications_v2_split_aware_.json` (new row in `Orderslog`)

Sends the customer one email per order. A split order gets a single email that
lists each part and its expected date. Every email is logged to
`NotificationLog`, and orders with no email address are logged there too, so they
can be followed up by hand.

## Purchasing

### Low-stock reorder alerts
`Low_Stock_Reorder_Alerts.json` (daily at 08:00), first version

Compares stock in each warehouse with a reorder point per SKU and posts a Slack
message listing what to reorder, how much (up to a target level), and from which
supplier.

`Low_Stock_Reorder_Alerts_v4_PO_writer_.json` is the current version. It uses
current stock (count plus movements), skips items that already have an open
purchase order so the same alert doesn't repeat every day, and writes the proposed
orders straight to `PurchaseOrders` as `PENDING`. The reorder points in both are
example values.

### Purchase order lifecycle
`PurchaseOrders_Lifecycle_v2_firm_date_email_.json` (every 15 minutes)

Moves purchase orders through their statuses:

- When someone sets `placed_at` on a `PENDING` order, it becomes `PLACED` and gets
  an expected date of placed date + lead time + buffer. The customer whose order
  is waiting on it is emailed that date, once.
- When an order is marked `RECEIVED`, the incoming stock is added to
  `StockMovements` exactly once.

## Other

### Inbound email triage
`Inbound_Email_Triage_Gmail_Claude_.json` (new Gmail message)

Asks Claude to classify each new email as sales lead, support, invoice or spam,
with a confidence score. Each category gets a Gmail label and is forwarded to the
right inbox with a Slack alert; spam is only labelled. If the response can't be
parsed, the email is treated as support, so nothing gets dropped.

### Webhook ingest
`Webhook_Ingest.json` (HTTP webhook)

Appends each incoming webhook payload (for example a website contact form) as a
row in a contact sheet.
