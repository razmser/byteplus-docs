# Usage & Diagnostics

Usage, billing and diagnostics: inference volume, settlement amounts, plus health checks and error\-code attribution.

* `usage` reports inference volume (near real time, 5\-30 minute lag); `billing` reports settlement amounts (T+1, finance ledger) — the two must not be mixed;

* On any error, start with `doctor error` for error\-code attribution, then follow its routing advice;

* `doctor` also covers endpoint / model / metrics diagnostics and Ark media origin verification.

## billing

Query ModelArk itemized billing (settled amounts, token\-based charges), filterable by billing month, month range, Endpoint, API Key, and product code.

* Billing is the financial view: T+1 settlement amounts, distinct from the near\-realtime inference volume in the `usage` domain;

* Use it for reconciliation, per\-EP / per\-API\-Key cost breakdowns, and monthly cost review.

### billing list

List itemized ARK billing details (settlement amount × token usage) for a billing month or month range. Defaults to account\-wide ARK billing; pass \-\-endpoint/\-\-apikey/\-\-apikey\-sid to drill down, \-\-split\-dim apikey for API\-key attribution, or \-\-product to override the product set.

```Bash
arkcli billing list
```

|Flag |Type |Description |
|---|---|---|
|`--start` |string (required) |Single billing month in YYYY\-MM (max 24 months ago). Single month if used alone; pair with \-\-end for a range. Required. |
|`--end` |string |Range end month in YYYY\-MM (inclusive). Omit for single\-month query. Range capped at 24 months. |
|`--day` |string |Filter to a specific date in YYYY\-MM\-DD format within \-\-start (server\-side performance hint). Requires \-\-interval=day or \-\-interval=detail; incompatible with an \-\-end range. |
|`--interval` |string |Aggregation granularity: month (default) \| day \| detail |
|`--endpoint` |string |Filter to a specific endpoint ID (ep\-...). Mutually exclusive with \-\-apikey/\-\-apikey\-sid. |
|`--apikey` |string |Filter by API key value (ark\-...); the CLI automatically resolves it to the apikey SID. Mutually exclusive with \-\-endpoint/\-\-apikey\-sid. |
|`--apikey-sid` |string |Filter by API key SID (apikey\-{ts}\-{xxx}; from `arkcli api apikey.list`). Skips automatic resolution. Mutually exclusive with \-\-endpoint/\-\-apikey. |
|`--split-dim` |string |Slice account\-wide billing by API key: apikey. BytePlus does not support account\-wide endpoint splitting; use \-\-endpointfor one endpoint. Empty = account\-level totals (default). |
|`--product` |string_slice |Filter by billing product code (repeatable). For account\-level queries, omission uses the current product's built\-in ARK product set; explicit values override or extend that set. API\-key splitting uses the ARK product set applicable to API keys when omitted; endpoint\-scoped queries do not inject a product filter. The Product field on each returned row shows the actual product code. |
|`--project` |string_slice |Filter by project ID (repeatable). Defaults to the profile's selected project when unset (skipped only when profile has no project / 'account\-wide'); pass \-\-project= to clear, or \-\-projectto override. |
|`--instance-no` |string |Filter to a specific billing instance ID |
|`--bill-category` |string_slice |Filter by bill category (repeatable): consume\-use, consume\-new, consume\-renew, consume\-formalize, consume\-modify, consume\-trial, refund\-terminate, refund\-modify, transfer\-manual, transfer\-system |
|`--billing-mode` |string_slice |Filter by billing mode (repeatable): 1 (subscription) \| 2 (pay\-as\-you\-go) \| 3 (contract) \| 4 (fulfillment) |
|`--ignore-zero` |bool |Skip line items with discounted price = 0 |
|`--mine` |bool |Limit to bills attributed to resources owned by the current SSO sub\-user. Pair with \-\-mine\-by to choose attribution dimension. Subscription/account\-level bills (Coding Plan / Coding Plan Team) are excluded since they have no IAM owner. Mutually exclusive with \-\-endpoint/\-\-apikey/\-\-apikey\-sid/\-\-split\-dim. |
|`--mine-by` |string |Scope of \-\-mine: endpoint (default, infrastructure ownership — total spend on endpoints the caller deployed, regardless of the actual caller) \| apikey (cost causation — bills caused by the caller's API keys). The two views never overlap and cannot be added together: endpoint rolls up by the infrastructure used; apikey rolls up by who paid. Default aligns with usage stats \-\-mine\-by. |
|`--limit` |int |Pagination mode: return at most N rows per wire call (1\-300). In multi fan\-out (\-\-end / \-\-mine), this applies per fan\-out; total returned ≤ limit × fanout_count. Always check is_truncated + partial_failures summary before summing. |
|`--offset` |int |Pagination mode: skip N rows per wire call. Loop offset += limit until offset \>= total_records (single fan\-out) or use shell loop for multi fan\-out. |
|`--output` |string |Write the full Output (items + summary + partial_failures) to FILE as JSON; stdout shows metadata only (items omitted). Auto\-raises the internal page cap to 1000 (300k rows) so large accounts can dump full detail in one go; an explicit \-\-page\-limit=N takes precedence. |

## dashboard

Show the interactive startup dashboard with local CLI status and suggested next actions. The dashboard renders once and then returns to the shell.

```Bash
arkcli dashboard
```

Running `arkcli` without a subcommand in an interactive terminal also opens the dashboard. Non\-interactive invocations print help instead. Set `ARKCLI_NO_DASHBOARD=1` to make bare `arkcli` print help; the explicit `arkcli dashboard` command still opens the dashboard in an interactive terminal.

## doctor

Run CLI health checks (installation / connectivity / configuration)

```Bash
arkcli doctor
```

### doctor env

Show the resolved runtime environment and routing configuration, including `product`, `environment`, `profile`, `region`, `site`, and `routes`; `effects` reports the execution constraints. This command loads configuration read\-only, performs no network requests or file writes, and launches no subprocesses.

```Bash
arkcli doctor env
```

### doctor monitor

VMP observability workflows: metric collection, snapshots, watch, capacity and error analysis around endpoints (arkcli v1.0.49). Workflow commands only read control\-plane data; `watch` polls locally until Ctrl+C.

```Bash
arkcli doctor monitor collect --endpoint <endpoint-id> --metric request.rpm.by_api --summary-only
```

|Subcommand |Description |
|---|---|
|`monitor collect` |Collect metric series; \-\-endpoint selects the endpoint (mutually exclusive with \-\-mine / \-\-model / \-\-name\-regex / \-\-status), repeatable \-\-metric, \-\-window (default 5m) / \-\-step / \-\-range time window, \-\-summary\-only prints the summary without raw samples |
|`monitor snapshot` |Capture a point\-in\-time metric snapshot of the endpoint selected via \-\-endpoint |
|`monitor watch` |Continuous watch on the endpoint selected via \-\-endpoint; \-\-interval (default 15s), \-\-duration (default 5m), \-\-alert\-on threshold alerting, \-\-alert\-for consecutive\-alert count |
|`monitor top` |Top endpoints by usage |
|`monitor capacity` |Capacity view; \-\-include\-free\-quota includes free quota |
|`monitor compare` |Cross\-window / cross\-version comparison; \-\-baseline\-start / \-\-baseline\-end, \-\-max\-qps, \-\-max\-latency\-delta\-pct, \-\-max\-error\-rate\-delta |
|`monitor errors` |High\-frequency error aggregation |
|`monitor alert list` |List alert instances; \-\-workspace\-id, \-\-template\-id, \-\-page\-size (default 50) |
|`monitor alert templates` |List VMP alert templates |
|`monitor alert template --template-id <id>` |Show a single alert template |

### doctor +verify\-origin

Check whether 1\-20 images or videos carry ModelArk generation\-origin features

```Bash
arkcli doctor +verify-origin <media-url> [media-url...]
```

|Flag |Type |Description |
|---|---|---|
|`--query-id` |string_slice |Resume an existing verification by QueryID without creating a task; repeat the flag up to 20 times |
|`--timeout` |string |Maximum wait time for the entire batch, for example 2m or 10m (default: 2m0s) |
|`--yes` |bool |After reviewing the price, confirm once for the whole batch and create all verification tasks |

### doctor account

Diagnose the current account (identity / real\-name verification / balance / IAM / VMP / TOS)

```Bash
arkcli doctor account
```

### doctor error

Diagnose an Ark error code and provide the relevant troubleshooting guidance

```Bash
arkcli doctor error <code>
```

### doctor infer\-endpoint

Diagnose an inference endpoint (status, model, usage, quota pressure)

```Bash
arkcli doctor infer-endpoint <endpoint-id>
```

|Flag |Type |Description |
|---|---|---|
|`--auto-bind` |bool |When BytePlus VMP and the ModelArk service\-linked role are ready but no workspace is bound, reuse the first workspace or create ark_default and bind ModelArk telemetry (if the subscription / SLR is missing, only provide the cloud\-product activation link; do not enable it for the user) |
|`--window` |string |Lookback window in Go duration syntax (e.g. 1h, 24h; '7d' is not supported by time.ParseDuration) |

### doctor metrics

Query named PromQL metrics from VMP (catalog\-driven)

```Bash
arkcli doctor metrics <id>
```

|Flag |Type |Description |
|---|---|---|
|`--auto-bind` |bool |When BytePlus VMP and the ModelArk service\-linked role are ready but no workspace is bound, reuse the first workspace or create ark_default and bind ModelArk telemetry (if the subscription / cross\-service authorization is missing, still provide the cloud\-product activation link; do not enable it for the user) |
|`--filter` |stringArray |Inject an extra label\-matcher (repeatable, label=value); template must declare a ${@filters} directive (default: []) |
|`--format` |string |Output format (only when running `doctor metrics <id>` directly; list/describe always print JSON): json \| scalar \| table |
|`--param` |stringArray |Bind a catalog parameter (repeatable, key=value) (default: []) |
|`--step` |string |Sample step (Go duration; default = window/60 clamped to [10s,60s]) |
|`--window` |string |Lookback window (Go duration; '7d' not supported) (default: 1h) |
|`--start` |string |Fixed start time in RFC3339 format; requires \-\-end and cannot be combined with an explicit \-\-window |
|`--end` |string |Fixed end time in RFC3339 format; requires \-\-start and cannot be combined with an explicit \-\-window |
|`--workspace-id` |string |VMP workspace UUID (default: auto\-resolve via ark telemetry config) |

### doctor metrics describe

Show one catalog entry's full metadata (JSON output only)

```Bash
arkcli doctor metrics describe <id>
```

### doctor metrics list

List all named PromQL queries in the catalog (JSON output only)

```Bash
arkcli doctor metrics list
```

### doctor metrics raw

Run an arbitrary PromQL query (must reference an ark_\* metric)

```Bash
arkcli doctor metrics raw
```

|Flag |Type |Description |
|---|---|---|
|`--auto-bind` |bool |When BytePlus VMP and the ModelArk service\-linked role are ready but no workspace is bound, reuse the first workspace or create ark_default and bind ModelArk telemetry (if the subscription / cross\-service authorization is missing, still provide the cloud\-product activation link; do not enable it for the user) |
|`--format` |string |Output format: json \| scalar \| table |
|`--promql` |string |PromQL expression (required) |
|`--step` |string |Sample step (Go duration; default auto) |
|`--window` |string |Lookback window (Go duration; '7d' not supported) (default: 1h) |
|`--start` |string |Fixed start time in RFC3339 format; requires \-\-end and cannot be combined with an explicit \-\-window |
|`--end` |string |Fixed end time in RFC3339 format; requires \-\-start and cannot be combined with an explicit \-\-window |
|`--workspace-id` |string |VMP workspace UUID (default: auto\-resolve) |

### doctor model

Diagnose a foundation model (existence, endpoints, usage, error rate, quota)

```Bash
arkcli doctor model <model-name>
```

|Flag |Type |Description |
|---|---|---|
|`--auto-bind` |bool |When BytePlus VMP and the ModelArk service\-linked role are ready but no workspace is bound, reuse the first workspace or create ark_default and bind ModelArk telemetry (if the subscription / SLR is missing, only provide the cloud\-product activation link; do not enable it for the user) |
|`--window` |string |Lookback window (Go duration syntax, e.g. 1h, 24h) |

## usage

ModelArk usage queries: `usage stats` (tokens/requests, 5\-30 min delay), `usage plan` (plan quota snapshot), `usage plan-details` (Agent Plan per\-model time series, in\-plan vs out\-of\-plan), `usage balance` (free quota / media asset library / plan), `usage seats --with-usage` (team seat usage).

* stats reports inference volume (near realtime); billing reports settled amounts (T+1 financial view) — never mix the two;

* Coding Plan only has a quota snapshot, no per\-model plan details — do not use stats as a substitute for plan details.

### usage balance

Query the account balance from one of three perspectives: free\-quota (per\-model free inference quota / resource package balance), media\-asset (asset library / media library capacity), or plan (subscription plan balance)

```Bash
arkcli usage balance
```

|Flag |Type |Description |
|---|---|---|
|`--type` |string (required) |Balance type (required): free\-quota \| media\-asset \| plan |
|`--model` |string |[free\-quota] Filter to a single foundation model name (e.g. `seed-2-0-pro`) |
|`--modality` |string |[free\-quota] FoundationModelDomain enum: LLM \| ComputerVision \| Audio \| Embedding \| Router (no aliases) |
|`--page-number` |int |[free\-quota] Page number (1\-based) |
|`--page-size` |int |[free\-quota] Page size (default 20) |
|`--project` |string |[media\-asset] Project scope; defaults to active profile project |
|`--product` |string |[plan] Plan id: agent\-plan \| agent\-plan\-team \| coding\-plan \| coding\-plan\-team \| agent\-plan\-team\-shared\-pool (full Agent Plan support since arkcli v1.0.66) |
|`--project-name` |string |[shared package] Defaults to the active profile's concrete project; an empty or account\-wide project requires an explicit \-\-project\-name or a project\-bound profile (arkcli v1.0.64) |
|`--all` |bool |[plan] Query all 4 base SKUs (personal × 2 + team × 2), even if not subscribed; enterprise administrators also receive the Agent Plan Team shared package |
|`--seat` |string |[plan] Filter to a specific SeatID (team\-edition only) |

### usage plan

Query Agent Plan / Coding Plan quota and period usage

```Bash
arkcli usage plan
```

|Flag |Type |Description |
|---|---|---|
|`--product` |string |Plan product id: agent\-plan \| agent\-plan\-team \| coding\-plan \| coding\-plan\-team \| agent\-plan\-team\-shared\-pool (shared package exposes only the monthly period and requires an enterprise administrator, arkcli v1.0.64). Default = auto\-discover active subscriptions; enterprise administrators can also discover the shared package. |
|`--plan` |string |Mutually exclusive alias of \-\-product (arkcli v1.0.64) |
|`--type` |string |Pass agent\-plan\-team\-shared\-pool with \-\-plan agent\-plan\-team to query shared\-package usage (arkcli v1.0.64) |
|`--project-name` |string |[shared package] Defaults to the active profile's concrete project; an empty or account\-wide project requires an explicit \-\-project\-name or a project\-bound profile (arkcli v1.0.64) |
|`--all` |bool |Query all 4 base SKUs (personal × 2 + team × 2), even if not subscribed; enterprise administrators also receive the Agent Plan Team shared package. Mutually exclusive with \-\-product. |
|`--seat` |string |[team/shared package, admin] Specific SeatID; defaults to the caller's bound seat |
|`--seat-ids` |string |Mutually exclusive alias of \-\-seat; accepts exactly one SeatID (arkcli v1.0.64) |
|`--render` |bool |Render plan quota as a human\-readable usage card instead of JSON (arkcli v1.0.45) |

### usage plan\-details

Query Agent Plan usage details (per\-model time series) for personal or team subscription. Requires \-\-start; \-\-end defaults to today; \-\-interval defaults to Day. Coding Plan has no per\-model details endpoint — do not use stats as a substitute for plan details.

```Bash
arkcli usage plan-details
```

|Flag |Type |Description |
|---|---|---|
|`--start` |string (required) |Start date (YYYY\-MM\-DD). Required. Backend limits range ≤ 31 days, history ≤ 6 months. |
|`--end` |string |End date (YYYY\-MM\-DD, inclusive). Default = today. |
|`--interval` |string |Query granularity: Day \| Hour |
|`--model` |string_slice |Filter by customer\-facing model/harness ObjectName (repeatable). Omit to skip group\-by\-model. |
|`--product` |string |agent\-plan (default, personal) \| agent\-plan\-team \| agent\-plan\-team\-shared\-pool (shared package, arkcli v1.0.64) |
|`--plan` |string |Mutually exclusive alias of \-\-product (plan family): agent\-plan \| agent\-plan\-team \| coding\-plan \| coding\-plan\-team (arkcli v1.0.64) |
|`--type` |string |Pass agent\-plan\-team\-shared\-pool with \-\-plan agent\-plan\-team to query shared\-package details (arkcli v1.0.64) |
|`--project-name` |string |[shared package] Defaults to the active profile's concrete project; an empty or account\-wide project requires an explicit \-\-project\-name or a project\-bound profile (arkcli v1.0.64) |
|`--seat` |string_slice |[team] SeatID (repeatable, single call ≤ 1000); defaults to the caller's bound seat |
|`--seat-ids` |string_slice |Mutually exclusive alias of \-\-seat; comma\-separated SeatIDs (arkcli v1.0.64) |
|`--all-seats` |bool |[team, admin] Fetch all seat IDs in the team, then query them in batches (overridden by \-\-seat if both given) |
|`--seat-user-id` |string_slice |[team] Server\-side filter by sub\-user ID (repeatable, admin\-scope) |
|`--seat-user-name` |string_slice |[team] Server\-side filter by sub\-user name (repeatable, admin\-scope) |

### usage seats

List Agent Plan Team / Coding Plan Team seats (admin view). Requires admin permission; sub\-user calls return AccessDenied.

```Bash
arkcli usage seats
```

|Flag |Type |Description |
|---|---|---|
|`--product` |string (required) |Team plan id (required): agent\-plan\-team \| coding\-plan\-team |
|`--biz-info` |string |Filter by tier: small/medium/large/max (AgentPlan) \| lite/pro (CodingPlan) |
|`--billing-status` |string_slice |Filter by billing status (repeatable): Pending / Running / Expired / Reclaimed |
|`--seat-status` |string |Filter by seat status: Idle / Active |
|`--user-id` |string_slice |Filter by sub\-user ID (repeatable; \>1 triggers client\-side fan\-out per user, results merged & deduped by SeatID) |
|`--user-name` |string_slice |Filter by sub\-user name (repeatable; \>1 triggers client\-side fan\-out) |
|`--seat-id` |string_slice |Filter to specific SeatID(s) (repeatable; bypasses project filter) |
|`--project` |string |Project scope. Resolution order: this flag \> the literal `default`. `plans buy --plan *-team` always creates seats in `default`, so the active profile project is ignored here; falling back to the profile project would silently return an empty list when the profile project is not `default`. |
|`--page-size` |int |Page size (default 100) |
|`--page-number` |int |1\-based page number; pass to disable auto\-paginate and fetch a single page |
|`--sort-by` |string |Sort field |
|`--sort-order` |string |Sort order: ASC \| DESC |
|`--with-usage` |bool |[Team product only] Join per\-seat usage: Agent Plan shows used, total, and percent; Coding Plan shows percent only. Adds afp_usage / coding_usage to each row. |

### usage stats

Query inference usage (tokens / requests) by date range, filterable by model, endpoint, or API key

```Bash
arkcli usage stats
```

|Flag |Type |Description |
|---|---|---|
|`--start` |string (required) |Start date in YYYY\-MM\-DD format (required) |
|`--end` |string |End date in YYYY\-MM\-DD format, defaults to today |
|`--interval` |string |Query granularity: Day \| Hour |
|`--endpoint` |string |Filter by endpoint ID |
|`--model` |string |Filter by model name |
|`--apikey` |string |Exact match on the full API key (retained for compatibility) |
|`--apikey-suffix` |string |Fuzzy match on the API key suffix, such as the last 12 characters; unlike \-\-apikey, this does not require the full key |
|`--mine` |bool |Limit to resources owned by the current SSO sub\-user; pair with \-\-mine\-by |
|`--mine-by` |string |Scope of \-\-mine: endpoint (default) \| apikey |
|`--by` |string |Group dimensions: model, endpoint, apikey |
|`--show-window-detail` |bool |Break down per\-call billing windows in the response |
