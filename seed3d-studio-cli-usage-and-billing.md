# Usage and billing

Query inference usage for Studio models, account balance, and monthly bills. These commands are read\-only and are available only for accounts logged in locally. Platform\-managed sessions are not supported. All dates use Beijing time (Asia/Shanghai).

Usage is near\-real\-time invocation statistics. Bills show settlement amounts after billing. They use different accounting bases and cannot replace each other.

## usage show

View token, image, and request counts for Studio models over a date range.

```Bash
s3dcli usage show
s3dcli usage show --from 2026-11-01 --to 2026-11-07
s3dcli usage show --to 2026-11-07 --interval hour --model <MODEL_NAME>
```

|Parameter |Type |Description |
|---|---|---|
|`--from` |string |Start date in `YYYY-MM-DD` format; defaults to 6 days before `--to` |
|`--to` |string |End date in `YYYY-MM-DD` format (inclusive); defaults to today |
|`--interval` |string |Defaults to `day`; use `hour` for hourly statistics |
|`--model` |string |Includes only the specified model; may be repeated for up to 20 models |

The query window is limited to 31 days. The result includes `points` (daily or hourly details), `totals` (overall totals), `model_totals` (totals by model), and `model_names`. Metrics include `total_tokens`, `input_tokens`, `output_tokens`, `cache_tokens_hit`, `request_count`, and image count fields when available. Metrics that were not collected are omitted. Values are returned as strings to avoid loss of precision for large numbers.

## billing balance

View the current account balance.

```Bash
s3dcli billing balance
```

The result includes `available_balance`, `cash_balance`, `credit_limit`, `arrears_balance`, `freeze_amount`, and `currency`. Generation tasks may fail if the account is in arrears or its available balance is insufficient.

## billing list

View billing details by month.

```Bash
s3dcli billing list
s3dcli billing list --month 2026-10 --limit 50
s3dcli billing list --month 2026-10 --limit 50 --offset 50
```

|Parameter |Type |Description |
|---|---|---|
|`--month` |string |Billing period in `YYYY-MM` format; defaults to the current month |
|`--limit` |int |Records per page; defaults to `20`, range 1–100 |
|`--offset` |int |Starting record offset; defaults to `0` |

The result includes `items`, `total`, `offset`, `limit`, and `currency`. Each record includes `expense_date`, `product`, `billing_mode`, `bill_category`, `original_bill_amount`, `discount_bill_amount`, `payable_amount`, `paid_amount`, `unpaid_amount`, and the associated project. When `total` is greater than `offset + limit`, increase `--offset` to read the next page. An empty page does not mean there are no more records.

Bills reflect issued billing results and usually lag behind actual invocations. For recent invocations, check `usage show` first.
