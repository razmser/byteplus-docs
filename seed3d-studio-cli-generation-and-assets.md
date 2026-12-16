# Generation and assets

Use these commands to view and activate Studio models, generate images and 3D models, query tasks, and view and download platform assets. Complete [Authentication and configuration](seed3d-studio-cli-auth-and-configuration.md) first. All commands below use the currently logged\-in user's Studio identity.

Commands start directly with `s3dcli`. No `studio`, `console`, or `generation` prefix is needed. Check parameters for your installed version with `s3dcli COMMAND --help`.

## Manage your projects

Sign in with your Console account to search, rename, or delete your own projects. Run `s3dcli project --help` to check which commands your installed version supports. In an Agent session, `project show` displays the project attached to that session.

```Bash
s3dcli project list
s3dcli project list --keyword <KEYWORD> --limit 20
s3dcli project list --keyword <KEYWORD> --limit 20 --cursor <NEXT_CURSOR>
```

Replace each placeholder, including the angle brackets, with its value. `--keyword` matches part of the project title and accepts up to 128 characters. `--limit` defaults to 50 and accepts 1–100. Read the matches from `result.items`. If the response includes `result.next_cursor`, pass it to `--cursor` with the same account and keyword.

Projects can share a title. Copy `project.project_id` from the intended list entry and use that ID for `<PROJECT_ID>` in the following commands.

```Bash
s3dcli project rename <PROJECT_ID> --title "<NEW_TITLE>"
```

After trimming leading and trailing whitespace, the new title must contain 1–256 characters and no control characters. On success, `result.project` contains the ID and new title.

```Bash
s3dcli project delete <PROJECT_ID> --yes
```

Check the project ID before passing `--yes`. Without it, the CLI does not delete the project. On success, `result.project_id` identifies the deleted project. If a rename or deletion times out, query the project list before retrying.

## Models and inference endpoints

### `models list`

View the models configured in the current Studio platform and the status of inference endpoints (EPs) bound to the current user, including models that have not been activated.

```Bash
s3dcli models list
```

Results are in `result.items`. Each item includes `provider_model`, `display_name`, `task_type`, and `status`, and may also include `endpoint_id`, `endpoint_status`, `model_service_state`, and error diagnostics.

This command does not activate models or create EPs. It queries models configured in Studio, not all ModelArk models or arbitrary EPs under the account. It does not provide prices, quotas, or pagination. `provider_model` is the model identifier in a status record; do not assume it is the `model_id` required for generation requests.

### `models activate`

Activate the entire group of models configured in the current Studio platform in one request. The platform creates or reuses EPs and establishes bindings.

```Bash
s3dcli models activate
s3dcli models list
```

This command does not accept model names or EP IDs and cannot activate just one model. Login, query, and generation commands do not activate models automatically.

Output is also in `result.items`. Exit code `0` or `ok=true` means that the request succeeded, not that every model is available. Check `status`, `endpoint_status`, `model_service_state`, and errors for each item. An `endpoint_id` or binding status of `Success` alone is insufficient to determine readiness. An item can be considered ready when the model service is available, the EP is `Running`, the binding is `Success`, and there are no errors. For intermediate states such as `Creating` or `ModelPending`, continue querying with `models list`. If an activation request times out or its result is unknown, query status before deciding whether to activate again.

### `models bind`

Console users can bind one Studio model to an existing inference endpoint. This command does not create an endpoint or activate the model group. Run `s3dcli models bind --help` to check whether your installed version supports it.

Replace `<PROVIDER_MODEL>` with the exact `provider_model` from `s3dcli models list`. Replace `<ENDPOINT_ID>` with the ID of an endpoint in the same account that serves that model. Start with a read\-only check:

```Bash
s3dcli models bind --provider-model <PROVIDER_MODEL> --endpoint-id <ENDPOINT_ID> --check-only
```

Exit code 0 means the check completed. If `result.passed` is `false`, read `result.checks` for the reason. `--check-only` never changes the binding and ignores `--replace`.

If `result.passed` is `true`, use `result.current_endpoint_id` to choose one command. If the field has no value, the model has no current binding (`models list` also shows no `endpoint_id` for that model). To bind it for the first time:

```Bash
s3dcli models bind --provider-model <PROVIDER_MODEL> --endpoint-id <ENDPOINT_ID>
```

To replace an existing binding, use the `result.current_endpoint_id` returned by the check in place of `<CURRENT_ENDPOINT_ID>`:

```Bash
s3dcli models bind --provider-model <PROVIDER_MODEL> --endpoint-id <ENDPOINT_ID> --replace <CURRENT_ENDPOINT_ID>
```

When binding, failed verification returns `ENDPOINT_VERIFICATION_FAILED`. If the current binding differs from the expected binding, the command returns `MODEL_ENDPOINT_STATE_CONFLICT`. Both errors produce a nonzero exit code and leave the binding unchanged.

Run `s3dcli models list` and check that the model's `endpoint_id` matches the target. If the request times out or reports a conflict, check the current binding before retrying. Previously submitted tasks keep their original endpoint. Replacing a binding does not delete the old endpoint or stop its billing.

## Image and 3D generation

### Input files and image sources

Both `image submit` and `3d submit` read JSON files with `--input @FILE`. The `@` is required; inline JSON in the argument is not accepted. The input must be a regular file of no more than 64 KiB. Unknown or duplicate fields are not allowed.

Use a new UUID v4 `idempotency_key` for each new generation request. The UUIDs below only illustrate the format; replace them for actual use. Do not use the same key for different inputs. Submissions may incur charges. A successful receipt means only that the request was accepted; query the task to confirm the final result. If a request times out or its response is abnormal, query existing tasks first to avoid resubmitting directly.

The `images` elements for both submission types support these forms:

|Image source |JSON element |Description |
|---|---|---|
|Local image |`{"kind":"file","path":"./chair.png"}` |The path is resolved relative to the input JSON directory. Supports JPEG, PNG, and WebP. Files must be nonempty and no larger than 10 MiB |
|Generated image asset |`{"kind":"asset","id":"<IMAGE_ASSET_ID>"}` |Uses an image asset ID accessible to the current user |
|Uploaded image resource |`{"kind":"resource","id":"<RESOURCE_ID>"}` |Uses a resource ID accessible to the current user |

For `file` inputs, the CLI uploads the image and registers it as a platform resource before submitting generation. No prior TOS upload is needed. Rerunning a submission with local files may create new uploaded resources, so it cannot be treated as a safe replay. When investigating a request with an unknown result, retain the original key and existing resource and task records.

### `image submit`

Submit an image generation task using text, with optional reference images.

Save the following as `image.json`, replacing `<IMAGE_MODEL_ID>` with an image generation model ID supported by Studio:

```json
{
  "idempotency_key": "33333333-3333-4333-8333-333333333333",
  "settings": {
    "model_id": "<IMAGE_MODEL_ID>",
    "prompt": "A wooden dining chair, the entire object visible, white background",
    "resolution": "1K",
    "ratio": "1:1",
    "count": 1,
    "output_format": "png"
  },
  "images": []
}
```

```Bash
s3dcli image submit --input @image.json
```

|Parameter |Type |Description |
|---|---|---|
|`--input` |string |Required. `@<JSON_FILE_PATH>` |

|JSON field |Type |Description |
|---|---|---|
|`idempotency_key` |string |Required. UUID v4 |
|`settings.model_id` |string |Required. Studio image generation model ID, not an EP ID |
|`settings.prompt` |string |Required. Nonempty, up to 12 KiB |
|`settings.resolution` |string |Required. `1K`, `1.5K`, or `2K` |
|`settings.ratio` |string |Required. `1:1`, `3:4`, `4:3`, `2:3`, `3:2`, `16:9`, `9:16`, or `21:9` |
|`settings.count` |integer |Required. Number of images to generate, range `1..8` |
|`settings.output_format` |string |Required. `png` or `jpeg` |
|`images` |array |Required. Use `[]` for text\-only generation. Up to 10 reference images; see [Input files and image sources](seed3d-studio-cli-generation-and-assets.md#input-files-and-image-sources) for formats |

Image generation input does not use `target_face_level` or `topic_id`. The CLI validates the enum values above. Whether a specific model accepts the selected combination depends on the platform response.

The acceptance result includes `result.submission_id` and `result.status`. `submission_id` identifies a batch of submitted images, not a task ID. Run `task list --type image`, find the `tasks[].task_id` for that `submission_id`, then query it with `task show <TASK_ID>`.

### `3d submit`

Generate a 3D model from one image, or one Seed3D\-3.0 model from multiple views of the same object.

Save the following as `model.json`, and place `chair.png` in the same directory:

```json
{
  "idempotency_key": "44444444-4444-4444-8444-444444444444",
  "images": [{"kind": "file", "path": "./chair.png"}],
  "target_face_level": "Medium"
}
```

To generate one model from front and back photos, use the following `model.json` instead. The target environment must support Seed3D\-3.0.

```json
{
  "idempotency_key": "55555555-5555-4555-8555-555555555555",
  "images": [
    {"kind": "file", "path": "./front.png", "role": "front_view"},
    {"kind": "file", "path": "./back.png", "role": "back_view"}
  ],
  "seed3d_v3": {"geometry_quality": "medium"}
}
```

Both inputs use the same command. Use a new UUID v4 for each new task.

```Bash
s3dcli 3d submit --input @model.json
```

|Parameter |Type |Description |
|---|---|---|
|`--input` |string |Required. `@<JSON_FILE_PATH>` |

|JSON field |Type |Description |
|---|---|---|
|`idempotency_key` |string |Required. UUID v4 |
|`images` |array |Required. One image by default; Seed3D\-3.0 accepts 1–6 images. Supports the `file`, `asset`, and `resource` forms in [Input files and image sources](seed3d-studio-cli-generation-and-assets.md#input-files-and-image-sources) |
|`images[].role` |string |Seed3D\-3.0 only. Values: `front_view`, `back_view`, `left_view`, `right_view`, `top_view`, `bottom_view`. Omission means front view. A front view is required, and views must not be duplicated |
|`seed3d_v3.geometry_quality` |string |Enables multiview modeling. Values: `low`, `medium`, `high`, `xhigh`, `ultra`. Cannot be used with `target_face_level` |
|`target_face_level` |string |Required when `seed3d_v3` is not provided. `Low`, `Medium`, or `High`, with an uppercase first letter |
|`topic_id` |string |Optional. Associated platform topic ID |

3D generation input does not use `settings`. If an image has already been generated, replace `images` in the example with `[{"kind":"asset","id":"<IMAGE_ASSET_ID>"}]` to reference the image asset directly.

The acceptance result includes `result.task_id`, `result.status`, and the `topic_id` returned by the platform. Query progress with `task show <TASK_ID>`. After the model is successfully generated, use asset commands to view or download it.

## Task queries

### `task list`

Query the current user's recent image submissions or model outputs to recover task IDs.

```Bash
s3dcli task list --type image
s3dcli task list --type model
```

|Parameter |Type |Description |
|---|---|---|
|`--type` |string |Required. `image` or `model` |
|`--cursor` |string |Optional. For image submission history only. Use `result.next_cursor` from the previous page. |

`--type image` returns up to 20 image submissions per page. Each submission lists its task IDs under `tasks`. If `result.has_more` is `true`, replace `<NEXT_CURSOR>` below with the `result.next_cursor` value from that response. Run the command with the same account to get the next page:

```Bash
s3dcli task list --type image --cursor <NEXT_CURSOR>
```

When `result.has_more` is `false`, you have reached the last page. `--type model` returns only the first page of up to 20 model outputs, each with a `task_id`. Model history and Studio Agent sessions do not support `--cursor`.

### `task show`

View the status and result of one platform generation task.

```Bash
s3dcli task show <TASK_ID>
```

|Parameter |Type |Description |
|---|---|---|
|`TASK_ID` |string |Required positional argument. Platform task ID from `3d submit`, `task list`, or workflow results |

The result is in `result.task`. Check task status and output information. Accepted or running status does not mean generation succeeded. Neither an image `submission_id` nor an asset `asset_id` can be used as the task ID here. This command queries once; it does not wait for task completion or resubmit generation.

## Asset queries and downloads

### `asset list`

List assets associated with the current user's successfully generated image and model outputs.

```Bash
s3dcli asset list
s3dcli asset list --type image --limit 20
s3dcli asset list --type model --limit 20 --cursor <NEXT_CURSOR>
```

In the last command, replace `<NEXT_CURSOR>` with `result.pages.model.next_cursor` returned by the previous model list query.

|Parameter |Type |Description |
|---|---|---|
|`--type` |string |Optional. `image` or `model`; if omitted, reads one page of each type |
|`--limit` |integer |Optional. Number of outputs scanned per type per page; defaults to `20`, range `1..100` |
|`--cursor` |string |Optional. Next\-page cursor returned by the platform; requires the corresponding `--type` |

Each item in `result.items` includes `asset_id`, `type`, `creation_task_id`, and `create_time`. Retrieved results are sorted by creation time in descending order. `result.scope` is `current_user_output_assets`: the list excludes public material libraries, uploaded resources, and assets not associated with successful outputs.

Pagination information is in `result.pages.image` / `result.pages.model`, including `next_cursor`, `has_more`, `scanned_outputs`, and `returned_assets`. Asset entries are produced only when successful outputs are scanned, so the actual asset count may be smaller than `--limit`. Even an empty page may have a next page. Continue querying with the same account and type. Do not treat the page size or output count as the total asset count.

### `asset show`

View details of an image or model asset accessible to the current user.

```Bash
s3dcli asset show <ASSET_ID>
```

|Parameter |Type |Description |
|---|---|---|
|`ASSET_ID` |string |Required positional argument. Asset ID from a successful task, `asset list`, or workflow results |

The result is in `result.asset` and preserves image or model details returned by the platform. Use `asset download` to save the asset locally.

### `asset download`

Download an existing asset to a new local file.

```Bash
s3dcli asset download <IMAGE_ASSET_ID> --output ./chair.png
s3dcli asset download <MODEL_ASSET_ID> --output ./chair.glb
s3dcli asset download <MODEL_ASSET_ID> --variant preview --output ./chair-preview.webp
```

|Parameter |Type |Description |
|---|---|---|
|`ASSET_ID` |string |Required positional argument. Image or model asset ID |
|`--output` |string |Required. New file path; its parent directory must exist. Existing files or symbolic links cannot be overwritten |
|`--variant` |string |Optional. `original` (default) or `preview` |

|Asset type |`original` |`preview` |
|---|---|---|
|Image |Original image |Also the original image |
|Model |GLB model file |Textured WebP preview image |

The CLI preserves the filename specified by `--output` and does not convert file formats. Choose the extension according to the asset's actual format. The download limit is 5 GiB. Redirects and private\-network download targets are not supported. If the selected variant is unavailable, an error is returned. Wait for the command to succeed before using the target file.

A successful result includes `asset_id`, `variant`, `format`, `path`, `size_bytes`, and the local file's `sha256`. It does not output the signed download URL. Downloading does not create a generation task.

## Text\-to\-3D workflow

### `+text-to-3d`

Generate one image from text, then reference the image asset to generate one 3D model, and wait for the final result.

Save the following as `text-to-3d.json`, replacing `<IMAGE_MODEL_ID>` with an image generation model ID supported by Studio:

```json
{
  "schema_version": "studio.text-to-3d/v1",
  "prompt": "A wooden dining chair, the entire object visible, white background",
  "image": {
    "model_id": "<IMAGE_MODEL_ID>",
    "resolution": "1K",
    "ratio": "1:1",
    "output_format": "png"
  },
  "model": {"face_level": "medium"}
}
```

```Bash
s3dcli +text-to-3d --input @text-to-3d.json --timeout 20m
```

|Parameter |Type |Description |
|---|---|---|
|`--input` |string |JSON file for a new workflow, using `@FILE`; specify either this or `--resume` |
|`--resume` |string |`run_id` of an existing workflow; mutually exclusive with `--input` |
|`--timeout` |duration |Optional. Total execution time limit, including network requests; defaults to `20m`, must be greater than 0 and no more than `24h` |

|JSON field |Type |Description |
|---|---|---|
|`schema_version` |string |Required. Fixed at `studio.text-to-3d/v1` |
|`prompt` |string |Required. Nonempty UTF\-8 text, up to 12 KiB |
|`image.model_id` |string |Required. Studio image generation model ID |
|`image.resolution` |string |Optional. Defaults to `1K`; values are the same as for [image submit](seed3d-studio-cli-generation-and-assets.md#image-submit) |
|`image.ratio` |string |Optional. Defaults to `1:1`; values are the same as for [image submit](seed3d-studio-cli-generation-and-assets.md#image-submit) |
|`image.output_format` |string |Optional. Defaults to `png`; values are the same as for [image submit](seed3d-studio-cli-generation-and-assets.md#image-submit) |
|`model.face_level` |string |Optional. `low`, `medium`, or `high`, defaults to `medium`; values are lowercase here |

The input file also follows the 64 KiB limit and the rule against unknown or duplicate fields. The workflow always generates one image and does not accept `count`. The CLI creates idempotency keys for both stages; you do not need to provide them in the input.

Generation may incur charges. This command queries progress every 10 seconds. A timeout or Ctrl\-C stops only local waiting, without cancelling cloud tasks. Retain the returned `run_id` and resume using the same account and user:

```Bash
s3dcli +text-to-3d --resume <RUN_ID> --timeout 20m
```

The progress file is at `~/.s3dcli/workflows/<RUN_ID>.json` and must still exist for resumption. Resuming queries accepted stages and may proceed to submit the 3D stage if it has not started, which may incur new generation charges. To query only a known task, use `task show <TASK_ID>`.

Successful output contains `run_id`, the status of both stages, and asset details in `result`. Failure or suspension returns a nonzero exit code and preserves known progress in the error result. The workflow does not automatically resubmit if a submission result is unknown or a stage fails. For `WORKFLOW_SUBMISSION_UNKNOWN`, investigate the original task first; do not work around it by creating a new workflow.

The workflow does not automatically download the model. After success, save it with `asset download <MODEL_ASSET_ID> --output ./chair.glb`. For existing models, use [SimReady commands](seed3d-studio-cli-simready.md) to build simulation assets.
