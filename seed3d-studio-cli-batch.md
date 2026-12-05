# Batch submission

`batch submit` submits a group of existing single\-task JSON files to Studio sequentially. It supports `image`, `3d`, and `simready`, with one type per batch. It waits only for submission receipts, not for generation to finish.

## Usage

First, prepare JSON for each task following the [image / 3D](seed3d-studio-cli-generation-and-assets.md) or [SimReady](seed3d-studio-cli-simready.md) guide. Each item retains its own `idempotency_key`, which must be unique within the batch. SimReady accepts `input_asset_id` or `input_url`.

`batch.json`:

```json
{"inputs":["chair.json","table.json"]}
```

Paths in the manifest do not include `@`. Relative paths are resolved from the manifest's directory; local image paths in each task are still relative to that task's JSON file. The manifest and each task JSON file must not exceed 64 KiB. Each batch contains 1–1000 items. Do not modify input files during execution.

```Bash
s3dcli batch submit --type simready --input @batch.json --output receipts.jsonl
```

|Parameter |Description |
|---|---|
|`--type` |Required: `image`, `3d`, or `simready` |
|`--input` |Required: `@<MANIFEST_FILE_PATH>`, containing an `inputs` array of paths |
|`--output` |Required: a new JSONL receipt file; its parent directory must exist, and existing files are not overwritten |

Regular users reuse SSO. Managed Agents reuse the host identity and cost confirmation. Task JSON is the same as for the corresponding single\-task command. The batch command does not bypass cost confirmation. Local parameter validation is completed for the entire batch first. If validation fails, no tasks are submitted.

## Results

* Before each item is sent, the receipt file records `phase=submitting`. After the response, an `accepted` or `error` record with the same `index` is appended. Each record is flushed to disk. `index` starts at 0; check the last record for each item.

* `accepted` means that the platform has accepted the request. `receipt.correlation` contains `task_id` or the image Console's `submission_id`. Use `task list/show` or `simready task show` to query the final status.

* The terminal summary contains `total`, `accepted`, `errors`, `not_submitted`, and receipts for each item. If all items are accepted, the command exits with `0` and outputs to stdout. Partial failure or interruption exits with `1`, with the complete summary in stderr. Input errors exit with `2`.

* After one item fails, subsequent items are still submitted. **There are no automatic retries**. Ctrl\-C stops further submissions without cancelling accepted cloud tasks. Failure to write the receipt file also stops further submissions immediately.

* Items with `error` or only `submitting` may already have been accepted by the server. Query them first; do not rerun the entire batch directly with new keys. For SimReady, use `simready task list --idempotency-key KEY` to recover tasks. Include only items confirmed to need submission in a new manifest, and use a new receipt file.

The first version does not provide concurrency parameters, automatic resumption, batch waiting, or batch downloads, and does not support `--dry-run`.
