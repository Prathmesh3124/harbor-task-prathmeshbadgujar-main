# JSON Invoice Rollup

Read the invoice export at `/app/invoices.json` and write an aggregated rollup to `/app/rollup.json`.

## Input

`/app/invoices.json` is a JSON array of invoice objects. Each invoice has:

- `invoice_id` (string)
- `customer` (string)
- `status` (string)
- `currency` (string)
- `line_items` (array of objects with `sku`, `qty`, and `unit_price_cents`)

## Rules

1. Include only invoices where `status` is exactly `"paid"` **and** `currency` is exactly `"USD"`.
2. Ignore every other invoice (other statuses, other currencies).
3. An invoice's revenue in cents is the sum of `qty * unit_price_cents` across its `line_items`.
4. Aggregate customer revenue from the included invoices only.
5. Aggregate SKU totals (`qty_sold` and `revenue_cents`) from the included invoices only.

## Output

Write pretty-printed JSON (2-space indent, trailing newline) to `/app/rollup.json` with this exact shape:

```json
{
  "currency": "USD",
  "invoice_count": <int>,
  "total_revenue_cents": <int>,
  "customers": [
    {
      "customer": "<name>",
      "invoice_count": <int>,
      "revenue_cents": <int>
    }
  ],
  "sku_totals": [
    {
      "sku": "<sku>",
      "qty_sold": <int>,
      "revenue_cents": <int>
    }
  ]
}
```

Sorting requirements:

- `customers` must be sorted by `revenue_cents` descending, then by `customer` ascending for ties.
- `sku_totals` must be sorted by `sku` ascending.
