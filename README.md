# Moto Reorder Alert

A tiny command-line tool that tracks inventory for one product — a 2lb tub of whey protein — and tells you the exact calendar date by which you need to place your next manufacturing order.

Plain text. Local files only. No database, no accounts, no cloud.

## Why this exists

Manufacturing lead times mean you can't wait until you're out of stock to reorder. This tool watches your daily sales, estimates how fast inventory is actually depleting, and converts that into a hard deadline: the last safe day to place the next order.

## How it works

1. You set a few config values once (lead time, safety buffer, minimum order quantity, and a starting inventory count tied to a date).
2. Once a day, you log how many units sold.
3. Whenever you run the tool, it reads your config and sales history and prints your current status — current inventory (computed, not manually tracked), sales averages, days of stock remaining, the reorder-by date, and how much to order.

All state lives in two plain text files in this folder. Nothing leaves your machine.

## Files

### `config.txt`

Set once, and only edited by hand when new stock physically arrives or you do a fresh physical count — never for day-to-day sales.

```
lead_time_days=14
safety_buffer_days=21
min_order_qty=43
inventory_as_of_date=2026-08-27
inventory_as_of_count=96
```

| Key | Meaning |
|---|---|
| `lead_time_days` | Days between placing a manufacturing order and receiving stock |
| `safety_buffer_days` | Extra cushion days on top of lead time, to absorb demand spikes or manufacturer delays |
| `min_order_qty` | Smallest quantity the manufacturer will produce per order |
| `inventory_as_of_date` | The date `inventory_as_of_count` was true — either the date new stock arrived, or the date you did a physical recount |
| `inventory_as_of_count` | Units on hand as of `inventory_as_of_date` |

Current inventory is never edited directly. It's always computed as:

```
inventory_as_of_count − (sum of units_sold logged on or after inventory_as_of_date, up to and including today)
```

**Convention: the count is taken at the start of `inventory_as_of_date`, before that day's sales happen.** That's why sales logged on `inventory_as_of_date` itself are subtracted too, not just sales on the days after it — the count doesn't already reflect that day's selling.

When new stock arrives or you recount, replace both `inventory_as_of_date` and `inventory_as_of_count` with the new date and the new true count. Everything before that date stops mattering.

**Set `inventory_as_of_date` to the day stock actually arrived (or the day you physically counted) — never to today's date in advance, and never to a future date.** If it's set to today but the stock hasn't landed yet, or if it's set to a future date, every number the tool prints (current inventory, days remaining, reorder-by date, suggested order quantity) will be wrong until you correct it to the real date.

### `sales_log.txt`

One line per day, appended by the tool when you log a sale. Format:

```
2026-08-25,14
2026-08-26,9
2026-08-27,22
```

Each line is `date,units_sold`. Only one entry per calendar date — logging again for today overwrites today's entry rather than duplicating it.

**Missing days count as zero.** Any calendar date with no log line, falling between the first date you ever logged and today, is treated as 0 units sold — for both the inventory calculation and the sales averages below. Dates before your first-ever log entry are not counted at all (there's no history there to assume anything about).

## Usage

Two commands:

```
reorder log <units_sold> [date]
```
Records units sold to `sales_log.txt`. Run this once daily, at day's end. `date` is optional (format `YYYY-MM-DD`) and defaults to today — pass it to backfill a day you missed. Future dates are rejected.

```
reorder status
```
Reads `config.txt` and `sales_log.txt`, and prints the report below. This is also what runs if you call the tool with no arguments.

## Status output

Running `reorder status` prints:

- **Current inventory** — computed from `config.txt` and every logged sale on or after `inventory_as_of_date`, as described above.
- **Average daily sales, trailing 7 days** — mean `units_sold` over the last 7 calendar days ending today (zero-filled for gaps), or fewer days if your first-ever log entry is more recent than that.
- **Average daily sales, trailing 30 days** — same, over the last 30 calendar days.
- **Estimated days of stock remaining** — `current_inventory ÷ trailing 7-day average`, **rounded down**. The 7-day average is used because it reacts faster to recent demand shifts. If the 7-day average is `0` (nothing logged yet, or nothing sold in the window), the tool prints `no sales logged yet, cannot estimate` in place of this line and the three below, rather than dividing by zero.
- **Reorder threshold** — shown as `Reorder threshold: 35 days (14 lead time + 21 buffer)`, i.e. `lead_time_days + safety_buffer_days` spelled out. Shown directly above the reorder-by date so the math behind it is visible, not just the result.
- **Reorder-by date** — `today + (days_of_stock_remaining − (lead_time_days + safety_buffer_days))`. In plain terms: the last calendar day you can still place an order and not run out before the new stock arrives. If that date is today or earlier, the tool prints **ORDER NOW** front and center instead of quietly listing a past date.
- **Suggested order quantity** — enough to cover the next 75 days of sales at the trailing 7-day average, rounded up to the nearest multiple of `min_order_qty`, with a floor of one `min_order_qty`:
  `max(min_order_qty, ceil((75 × trailing 7-day average) / min_order_qty) × min_order_qty)`

### Example — order due soon, not yet overdue

Illustrative numbers (not your real config), run on 2026-08-27, with `lead_time_days=14`, `safety_buffer_days=21`, `min_order_qty=43`:

```
Current inventory: 1200 units
Avg daily sales (7d):  31.0
Avg daily sales (30d): 29.4
Estimated days of stock remaining: 38
Reorder threshold: 35 days (14 lead time + 21 buffer)
Reorder by: 2026-08-30
Suggested order quantity: 2365 units
```

Reasoning: 1200 ÷ 31.0 = 38.7, rounded down to 38. Reorder-by = 2026-08-27 + (38 − 35) = 2026-08-27 + 3 = 2026-08-30. Order size: 75 × 31.0 = 2325, which needs 55 × 43 (2365) to cover, since 54 × 43 (2322) falls short.

### Example — overdue, using your actual config

With your real `lead_time_days=14`, `safety_buffer_days=21`, `min_order_qty=43`, and `inventory_as_of_count=96` (no restock or recount logged since), run on 2026-08-27 with light but steady sales:

```
Current inventory: 96 units
Avg daily sales (7d):  3.0
Avg daily sales (30d): 2.6
Estimated days of stock remaining: 32
Reorder threshold: 35 days (14 lead time + 21 buffer)
ORDER NOW — you are past your reorder-by date (was 2026-08-24)
Suggested order quantity: 258 units
```

Reasoning: 96 ÷ 3.0 = 32.0, rounded down to 32. Reorder-by = 2026-08-27 + (32 − 35) = 2026-08-27 − 3 = 2026-08-24, which has already passed. Order size: 75 × 3.0 = 225, which needs 6 × 43 (258) to cover, since 5 × 43 (215) falls short.

### Example — no data yet

```
no sales logged yet, cannot estimate
```
Printed whenever the trailing 7-day average is zero — either the log is empty, or every day in the window logged 0 units sold.

## Reorder logic

The core rule:

```
days_of_stock_remaining <= lead_time_days + safety_buffer_days
```

When true, you're at or past the point where an order must go out today to avoid a stockout. The tool doesn't place orders or send anything anywhere — it just does the math and tells you the date and quantity, in plain language, so you can act on it.

## What this tool deliberately doesn't do

- No multi-product support — one tub, one config, one log.
- No network calls, no email/SMS alerts, no integrations.
- No historical trend charts or forecasting beyond simple trailing averages.
- No automatic bump when you place a manufacturing order — inventory only increases when you update `inventory_as_of_date` / `inventory_as_of_count` after stock actually arrives or a physical recount.

## Status

Spec only — implementation not yet written.
