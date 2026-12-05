# SimReady

SimReady builds existing Studio model assets or HTTPS GLB files into simulation\-ready asset packages. You can also request Validation in the same submission. The typical flow is: view parameters → submit a build → query the task → download the asset package, validation report, or video.

This guide is for Studio users logged in through SSO. Complete [Authentication and configuration](seed3d-studio-cli-auth-and-configuration.md) first. Replace placeholders such as `<BUILD_TASK_ID>` and `<ARTIFACT_ID>` in commands with the actual returned IDs.

|Command |Purpose |
|---|---|
|`s3dcli simready schema` |View submission parameter definitions returned by the current platform |
|`s3dcli simready submit` |Submit a build for a model asset or HTTPS GLB URL, optionally requesting validation |
|`s3dcli simready task list` |Query tasks with pagination, or recover a submission by idempotency key |
|`s3dcli simready task show` |View a build task and its validation results |
|`s3dcli simready task cancel` |Request cancellation of a build task |
|`s3dcli simready artifact show` |Obtain a temporary download link and metadata for an artifact |
|`s3dcli simready artifact download` |Download an artifact locally and verify its integrity |

## Parameter definitions: `simready schema`

Fetch SimReady request parameter definitions from the platform to check optional parameters and server\-side defaults.

```Bash
s3dcli simready schema
```

This command requires login and platform access; it is not an offline schema. Successfully reading parameter definitions does not mean that build or validation services are enabled for the current account.

## Build submission: `simready submit`

Create a build task from an existing model asset or HTTPS GLB URL. The command returns an acceptance result without waiting for the build or validation to finish.

Save the following as `build.json`. Replace `<MODEL_ASSET_ID>` with an actual model asset ID readable by the current account, and set a unique `idempotency_key` for this logical task:

```json
{
  "idempotency_key": "chair-simready-001",
  "input_asset_id": "<MODEL_ASSET_ID>",
  "validation": {
    "requested": true
  }
}
```

```Bash
s3dcli simready submit --input @build.json
```

|Parameter |Type |Description |
|---|---|---|
|`--input` |string |`@<JSON_FILE_PATH>`; file size must not exceed 64 KiB. Specify either this or `--input-url` |
|`--input-url` |string |A directly downloadable HTTPS GLB URL; mutually exclusive with `--input` |
|`--idempotency-key` |string |Required with `--input-url`; with `--input`, include it in the JSON |

Query existing model assets with [asset list --type model](seed3d-studio-cli-generation-and-assets.md). You can also replace `input_asset_id` with the JSON field `input_url`; exactly one must be provided. The URL must use public HTTPS (port 443), be no longer than 8192 bytes, and contain no username, password, or fragment. The download must be a self\-contained GLB with embedded textures, up to 100 MiB. Local file paths are not accepted. If validation is not needed, omit the entire `validation` object or explicitly set `"requested": false`.

URL shortcut submission:

```Bash
s3dcli simready submit --input-url <MODEL_GLB_URL> --idempotency-key chair-url-001
```

When physical parameters or validation options are needed, use `--input @build.json`.

### Input fields

JSON uses the snake_case field names below. Unknown fields, duplicate fields, `null`, and empty strings are rejected. Omit optional fields that are not needed.

|JSON field |Type |Required / constraints |
|---|---|---|
|`idempotency_key` |string |Required. 1–128 UTF\-8 bytes; cannot consist only of whitespace or contain control characters, and cannot use the `simready-validation/` prefix. The CLI does not generate it automatically. Retain the original value for the same logical submission |
|`input_asset_id` |string |Specify either this or `input_url`. Existing model asset ID, up to 32 bytes |
|`input_url` |string |Specify either this or `input_asset_id`. HTTPS GLB URL meeting the requirements above |
|`project_id` |string |Optional. Project ID, up to 64 bytes; ownership is validated by the platform |
|`physics` |object |Optional. If omitted, the platform handles physical parameters |
|`physics.mode` |string |Optional. Currently accepts only `auto` |
|`physics.scale_mode` |string |Optional. `preserve_aspect` or `fit_dimensions` |
|`physics.target_size` |object |Optional. Scales proportionally to the specified axis dimension; requires both `axis` and `value_m` |
|`physics.target_size.axis` |string |`x`, `y`, or `z` |
|`physics.target_size.value_m` |number |Target size in meters, range `(0, 1000]` |
|`physics.target_dimensions_m` |object |Must be provided together with explicit `scale_mode=fit_dimensions`. Includes all of `x`, `y`, and `z`, each in `(0, 1000]` meters; mutually exclusive with `target_size` |
|`physics.overrides.mass_kg` |number |Optional. Mass in kilograms, range `(0, 1000000]` |
|`physics.overrides.static_friction` |number |Optional. Static friction coefficient, range `[0, 10]` |
|`physics.overrides.dynamic_friction` |number |Optional. Dynamic friction coefficient, range `[0, 10]`; when both friction coefficients are provided, static friction must be greater than or equal to dynamic friction |
|`physics.overrides.restitution` |number |Optional. Coefficient of restitution, range `[0, 1]`; `0` is valid |
|`collision.mode` |string |Optional. Currently accepts only `repair` |
|`collision.on_failure` |string |Optional. Currently accepts only `fail` |
|`validation.requested` |boolean |Required when a `validation` object is provided. Indicates whether validation is requested |
|`validation.profile` |string |Optional. May be provided only when `requested=true`. 1–128 UTF\-8 bytes; cannot consist only of whitespace or contain control characters. Availability is determined by the platform; usually can be omitted |

Asset IDs and project IDs cannot contain whitespace, control characters, or `:/\?#`. Server\-side defaults for optional parameters are determined by the content returned by `simready schema`.

### Dimensions and physical parameters

The following example specifies all three dimensions using a bounding box aligned with Z\-up world axes, in meters. `fit_dimensions` scales each axis independently without swapping axes. Adjust the example values to match the actual object.

```json
{
  "idempotency_key": "chair-simready-dimensions-001",
  "input_asset_id": "<MODEL_ASSET_ID>",
  "physics": {
    "scale_mode": "fit_dimensions",
    "target_dimensions_m": {"x": 0.1, "y": 0.2, "z": 0.3},
    "overrides": {
      "mass_kg": 0.2,
      "static_friction": 0.6,
      "dynamic_friction": 0.5,
      "restitution": 0
    }
  },
  "collision": {"mode": "repair", "on_failure": "fail"},
  "validation": {"requested": true}
}
```

To specify only one axis dimension and preserve proportions, replace `physics` above with:

```json
{
  "scale_mode": "preserve_aspect",
  "target_size": {"axis": "z", "value_m": 0.12}
}
```

### Acceptance results and recovery by idempotency key

After a successful submission, obtain the build task ID from `result.task_id`. `result.status` is the current task status, and `result.input_asset_id` is the source model asset. For URL input, the latter field is not yet available during `PreparingInput`; query the task after a successful import to obtain it. `ok=true` means that this request succeeded, not that the build is complete. The submission response's `operation` is `simready.build.submit`; the corresponding command is still `s3dcli simready submit`.

Save the submission JSON, idempotency key, and task ID. If submission times out, the network is interrupted, or the result cannot be confirmed, query using the original idempotency key first:

```Bash
s3dcli simready task list --idempotency-key chair-simready-001
```

Check the returned `idempotency_key` and `input_asset_id`, then track the original task. An empty query result does not prove that the earlier request was not accepted. Do not directly resubmit with a different idempotency key, as this may create duplicate tasks.

## Task list queries: `simready task list`

Query SimReady build tasks and validation results with filters and pagination.

```Bash
s3dcli simready task list
s3dcli simready task list --input-asset-id <MODEL_ASSET_ID> --status Running --limit 20
s3dcli simready task list --idempotency-key chair-simready-001
```

|Parameter |Type |Description |
|---|---|---|
|`--project-id` |string |Optional. Filters by project ID |
|`--idempotency-key` |string |Optional. Exact match for the idempotency key used in submission |
|`--input-asset-id` |string |Optional. Filters by source model asset ID |
|`--status` |string |Optional. Filters by build status: `Queued`, `Running`, `Succeeded`, `PartiallySucceeded`, `Failed`, `Cancelled`; case\-sensitive |
|`--cursor` |string |Optional. `next_cursor` returned by the previous page |
|`--limit` |integer |Optional. Tasks per page; defaults to `20`, range `1–100` |

The task list is in `result.items`. If `result.next_cursor` is present, use the same account and filters and pass that value to read the next page:

```Bash
s3dcli simready task list --input-asset-id <MODEL_ASSET_ID> --status Running --limit 20 --cursor <NEXT_CURSOR>
```

`--status` filters build status. Check `validation` in each task for validation status.

## Single\-task queries: `simready task show`

View build progress, artifacts, and associated validation results.

```Bash
s3dcli simready task show <BUILD_TASK_ID>
```

|Parameter |Type |Description |
|---|---|---|
|`BUILD_TASK_ID` |Positional argument |Required. SimReady build task ID returned by submission |

Task details are in `result`. Query with the build task ID, not a regular image generation task ID, 3D generation task ID, or Validation subtask ID. If the returned task type or ID does not match, the CLI reports `SIMREADY_TASK_MISMATCH`.

Check build and validation results separately:

* **`status`**: Build task status. A successful query does not mean that the build succeeded; also check errors in the task.

* **`validation.status`** **, ** **`validation.verdict`**: Validation execution status and verdict. A build status of `Succeeded` does not mean that validation passed.

* **`validation.failure_reasons`**: Reasons for validation failure. Validation results may also include artifact IDs for reports and videos.

If `validation` is missing, do not infer that validation passed. For downloads, use the specific artifact ID returned by the task, not the task ID or source model asset ID.

## Task cancellation: `simready task cancel`

Request cancellation of a SimReady build task on the platform.

```Bash
s3dcli simready task cancel <BUILD_TASK_ID>
s3dcli simready task show <BUILD_TASK_ID>
```

|Parameter |Type |Description |
|---|---|---|
|`BUILD_TASK_ID` |Positional argument |Required. Build task ID to cancel |

`cancel_requested=true` or `execution_state=stopping` means that stopping has been requested; it does not prove that execution has ended. Continue using `simready task show` to confirm the final status.

## Download links: `simready artifact show`

Obtain a short\-lived download link for an asset package, report, or video, without downloading the file locally.

```Bash
s3dcli simready artifact show <ARTIFACT_ID>
```

|Parameter |Type |Description |
|---|---|---|
|`ARTIFACT_ID` |Positional argument |Required. Artifact ID from task details |

The returned `result` includes `artifact_id`, `url`, `expire_time`, `size_bytes`, and `sha256`. After a link expires, run this command again to obtain a new link. This command checks metadata and expiration. Since the file is not downloaded, its bytes have not yet been verified.

## Artifact downloads: `simready artifact download`

Download the specified artifact locally and compare its actual size and SHA\-256 with platform metadata.

```Bash
s3dcli simready artifact download <PACKAGE_ARTIFACT_ID> --output ./simready.zip
s3dcli simready artifact download <REPORT_ARTIFACT_ID> --output ./report.json
s3dcli simready artifact download <VIDEO_ARTIFACT_ID> --output ./validation.mp4
```

|Parameter |Type |Description |
|---|---|---|
|`ARTIFACT_ID` |Positional argument |Required. Artifact ID from task details |
|`--output` |string |Required. New local file path; its parent directory must exist |

The output filename is determined by `--output`. The CLI does not automatically change the extension or extract asset packages. Existing files or symbolic links are not overwritten. Each artifact is limited to 5 GiB, with a file download timeout of 15 minutes. Only public HTTPS downloads are allowed, and redirects are not followed.

Each download queries the artifact again and checks metadata, link expiration, size, and SHA\-256. Wait for the command to succeed before reading the local file. A successful result includes `result.artifact_id`, `result.path`, `result.size_bytes`, and `result.sha256`. It does not return the signed download URL.
