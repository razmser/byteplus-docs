# Chat & Generation

Data\-plane workflows and the records they produce: the `+chat`, `+gen` and `+understand` workflows, plus the domains that query their sessions and tasks afterwards.

* Open\-ended dialogue uses `+chat`; tasks with a defined output format use `+understand`; generation uses `+gen`.

* `chat` and `gen` manage data\-plane artifacts after the fact (`get` / `list` / `delete`) and never start a new call themselves;

* The standard Responses and generation paths of all three workflows accept a temporary API key / base URL / endpoint for reproducible scripts and CI runs; native ASR and Agent Plan TTS credential restrictions are documented in their sections.

## +chat

Fast chat / reasoning via the Responses API (multimodal with @file)

```Bash
arkcli +chat <prompt>
```

|Flag |Type |Description |
|---|---|---|
|`--model` |string |Model name or endpoint ID (defaults to active profile's Resources.Text.Default if omitted) |
|`--input` |string_slice |Input asset reference, e.g. @photo.jpg; repeatable for multiple files |
|`--stream` |bool |Stream the response incrementally |
|`--previous-response-id` |string |Continue from a prior response id |
|`--instructions` |string |System\-style instructions prepended to the prompt |
|`--temperature` |string |Sampling temperature (float, e.g. 0.7) |
|`--top-p` |string |Nucleus sampling top_p (float, e.g. 0.9) |
|`--max-output-tokens` |int |Cap on tokens emitted in the assistant reply |
|`--store` |bool |Persist this response so previous\-response\-id can resume from it later |
|`--reasoning-effort` |string |Reasoning depth: minimal \| low \| medium \| high |
|`--tools` |string_slice |Quick tool by type, e.g. \-\-tools web_search; repeat for multiple. For function tools use \-\-tools\-file. |
|`--tools-file` |string |Path to a JSON file holding a tools array (full SDK shape). Merged after \-\-tools entries. |
|`--tool-choice` |string |Tool invocation policy: auto \| required \| none |
|`--max-tool-calls` |int |Cap the number of tool calls per turn |
|`--caching` |string |Server\-side prompt cache: enabled \| disabled |
|`--cache-prefix` |bool |Enable prefix\-cache mode (only meaningful with \-\-caching enabled) |
|`--thinking` |string |Internal reasoning: auto \| enabled \| disabled |
|`--expire-at` |int |Expiry timestamp for the stored response (epoch seconds; only meaningful with \-\-store) |
|`--include-events` |bool |Stream mode only: emit each SDK event as one NDJSON line on stdout instead of human\-readable text |
|`--text-format` |string |Output format: text \| json_object \| json_schema |
|`--text-schema` |string |Path to a JSON Schema file (required when \-\-text\-format=json_schema) |
|`--text-schema-name` |string |Name to attach to the JSON Schema (default: arkcli_response) |
|`--text-strict` |bool |Force strict schema compliance (only meaningful with \-\-text\-format=json_schema) |
|`--no-progress` |bool |Suppress the periodic stderr heartbeat shown during non\-stream calls |

## +gen

Generate an asset from a prompt or input assets. Images are returned inline; video generation returns a task ID immediately — pass \-\-wait to block until the task is ready. `--modality audio` provides Seed Audio generation, track separation, and video dubbing.

```Bash
arkcli +gen <prompt>
```

|Flag |Type |Description |
|---|---|---|
|`--model` |string |Generation model name or endpoint ID (defaults to active profile's Resources..Default if omitted) |
|`--modality` |string |Optional modality assertion: image \| video \| audio. The selected model/contract determines the execution backend. When omitted, ArkCLI resolves the Endpoint's bound model and output_modalities; image is the default only when the model is also omitted |
|`--input` |string_slice |Reference asset; repeat for multiple. Local path with @ prefix or speaker:// voice ID, or http(s)/file/tos URL. Role prefixes: first:/last:/ref:/none:; audio tasks also accept separate: (track separation) and dubbing: (video dubbing) |
|`--name` |string |Optional task name override |
|`--version` |string |Model version override |
|`--size` |string |Image output size |
|`--image-count` |int |Number of images to generate (image task; \>1 enables sequential auto) |
|`--n` |int |Alias of \-\-image\-count (image task); takes precedence when both are set |
|`--resolution` |string |Asset resolution |
|`--duration` |int |Video duration in seconds |
|`--frames` |int |Video frame count (overrides duration on supporting models) |
|`--seed` |int |Seed for deterministic generation |
|`--watermark` |bool |Whether to add a watermark; for Seed Audio this is an audible watermark (BytePlus rejects it) |
|`--show-url` |bool |Print full pre\-signed URLs in human/table output (default: shortened to?…); JSON always retains the full URL |
|`--generate-audio` |bool |Whether to generate synchronized audio |
|`--guidance-scale` |string |Classifier\-free guidance scale (image task; float, e.g. 7.5) |
|`--optimize-prompt` |bool |Whether to apply server\-side prompt optimization (image task) |
|`--output-format` |string |Image: jpeg \| png; Seed Audio: wav (default) \| mp3 \| pcm \| ogg_opus |
|`--response-format` |string |Image response format: url \| b64_json (image task; server default url) |
|`--prompt-thinking` |string |Optimize\-prompt thinking mode: auto \| enabled \| disabled (image task; only relevant when \-\-optimize\-prompt is set) |
|`--prompt-mode` |string |Optimize\-prompt mode: standard \| fast (image task) |
|`--sequential` |string |Sequential image generation: auto \| disabled. Empty keeps arkcli's automatic behavior (enabled when \-\-image\-count \> 1); pass disabled to force single\-image generation even with \-\-image\-count \> 1 |
|`--ratio` |string |Output aspect ratio override, e.g. 16:9 / 9:16 / 1:1 (video task) |
|`--camera-fixed` |bool |Lock the virtual camera (video task) |
|`--return-last-frame` |bool |Return last frame URL alongside final video (video task) |
|`--draft` |bool |Draft mode: faster + cheaper, lower quality (video task) |
|`--service-tier` |string |Service tier override (video task) |
|`--safety-id` |string |Caller\-supplied safety identifier (video task) |
|`--execution-expires-after` |int |Server\-side task TTL in seconds (video task) |
|`--priority` |int |Scheduling priority 0\-9, higher = sooner (video task; gated by per\-model supported_params) |
|`--callback-url` |string |URL to receive task lifecycle event POSTs (video task; created/running/succeeded/failed) |
|`--wait` |bool |Block until the async generation task finishes (default: false — submit and return the task ID immediately for polling with 'arkcli gen get'); after a timeout, the server\-side task continues |
|`--timeout` |string |Accepts Go durations such as 20m or 1h. Used with \-\-wait and ignored without it |
|`--extra-body` |string |Forward\-compat JSON object whose keys merge into the top\-level wire request, e.g. \-\-extra\-body '{"new_field":"value"}' (video task) |
|`--tools` |string_slice |Enable a tool; currently supports web_search. Repeatable. |
|`--stream` |bool |Stream image generation frames as NDJSON (image task only); each line is one image_generation.\* event JSON |
|`--save-to` |string |Directory to save generated asset locally (default: current dir; pass \-\-save\-to="" to disable) |
|`--param` |string_slice |Pass a documented wire parameter as key=value; repeatable. Uses the v2 Generation Contract path and contract validation; \-\-force skips contract validation |
|`--inline-local` |bool |Embed local \-\-input images as base64 data URLs instead of uploading to TOS, for TOS outages or deliberate no\-upload runs. Images only; inlined video/audio is rejected by the data plane with HTTP 400 |
|`--force` |bool |Skip Generation Contract parameter validation and submit as\-is; the server is the final authority (escape hatch for a stale model catalog) |
|`--open` |bool |Open the generated asset(s) with the OS default app after download. Default: auto — opens only when stdout is an interactive terminal (a human ran it), stays quiet under agents/pipes/CI. Pass \-\-open to force on, \-\-no\-open to force off. |
|`--no-open` |bool |Never auto\-open the generated asset(s), even on an interactive terminal (overrides the auto/\-\-open default). |
|`--no-gallery` |bool |Do not copy generated images into the product state gallery (also controlled by ARKCLI_NO_GALLERY) |

### Seed Audio

With \-\-modality audio, select a documented Seed Audio model or an Endpoint bound to one. Seed Audio supports text\-to\-audio, multimodal reference audio, track separation with \-\-input separate:, and video dubbing with \-\-input dubbing:; these task types are mutually exclusive. Audio returns a request_id and artifacts synchronously, not an async task ID, so gen get/list/delete do not apply.

|Flag |Type |Description |
|---|---|---|
|`--speaker` |string_slice |Reference audio or voice ID; supports speaker:// and is repeatable; limits depend on the model contract |
|`--sample-rate` |int |Sample rate; mp3/wav/pcm default to 44100, while ogg_opus defaults to and requires 48000 |
|`--speech-rate` |int |Speech\-rate adjustment from \-50 to 100 (default: 0); not supported for track separation or video dubbing |
|`--loudness-rate` |int |Loudness adjustment from \-50 to 100 (default: 0); not supported for track separation or video dubbing |
|`--pitch-rate` |int |Pitch adjustment from \-12 to 12 (default: 0); not supported for track separation or video dubbing |
|`--target-language` |string |Video dubbing target language, such as zh, en, or ja; see gen describe \-\-modality audio for all choices |
|`--glossary` |string_slice |Video dubbing term or hot\-word entry; repeatable and mutually exclusive with \-\-custom\-subtitle |
|`--dialogue-enhancement` |string |Video dubbing dialogue enhancement: off (default) \| low \| medium \| high |
|`--custom-subtitle` |string |External SRT subtitle HTTP(S) URL or TOS URI for video dubbing; mutually exclusive with \-\-glossary |
|`--include` |string_slice |Additional artifact, such as video_url, subtitles.srt, or subtitles.jsonl; repeatable |

```Bash
arkcli +gen --modality audio \
  --model <seed-audio-model-or-endpoint> \
  --output-format mp3 \
  --save-to ./audio \
  "Hello from Seed Audio."
```

Use `arkcli gen describe --modality audio` for the complete audio fields and model support matrix. \-\-param can pass contract fields not expanded in this table.

## +understand

Multimodal understanding (image/doc/video) through Responses API sub\-skills or the native speech\-recognition path; omit the sub\-skill to auto\-route by \-\-input modality

```Bash
arkcli +understand <sub-skill|prompt> [prompt]
```

|Flag |Type |Description |
|---|---|---|
|`--input` |string_slice |Input asset, e.g. @photo.jpg; repeatable. Local image/video/doc files upload automatically. |
|`--model` |string |Override the sub\-skill's default model (name or endpoint ID) |
|`--stream` |bool |Stream the response incrementally |
|`--system-prompt-override` |string |Completely replace the sub\-skill's built\-in system prompt |
|`--system-prompt-append` |string |Append extra instructions after the sub\-skill's built\-in system prompt |
|`--temperature` |string |Sampling temperature (float, e.g. 0.7) |
|`--top-p` |string |Nucleus sampling top_p (float, e.g. 0.9) |
|`--max-output-tokens` |int |Cap on tokens emitted in the reply |
|`--reasoning-effort` |string |Reasoning depth: minimal \| low \| medium \| high |
|`--thinking` |string |Internal reasoning: auto \| enabled \| disabled |
|`--store` |bool |Persist this response so it can be retrieved later |
|`--no-progress` |bool |Suppress the periodic stderr heartbeat shown during non\-stream calls |
|`--timeout` |string |Maximum time for local file preparation and inference (for example 2m or 10m) |

## chat

Conversation record management: `chat get` inspects history, `chat delete` removes records, `chat list-input-items` lists session inputs.

* Data\-plane artifacts: records are produced by Responses API calls such as `+chat`; this domain handles post\-hoc query and cleanup;

* Read\-mostly; deletion has a confirmation gate.

### chat delete

Delete a stored response by ID

```Bash
arkcli chat delete <response-id>
```

### chat get

Fetch a stored response by ID

```Bash
arkcli chat get <response-id>
```

|Flag |Type |Description |
|---|---|---|
|`--include` |string_slice |Include hint (image_url\|audio_url\|encrypted_content); repeat for multiple. If the server returns `Invalid value for 'include'`, the account or model may not support these values — retry without the flag |

### chat list\-input\-items

Page through a stored response's input items

```Bash
arkcli chat list-input-items <response-id>
```

|Flag |Type |Description |
|---|---|---|
|`--after` |string |Cursor: list items after this item ID |
|`--before` |string |Cursor: list items before this item ID |
|`--limit` |int |Page size (1\-100, server default 20) |
|`--order` |string |Sort order: asc \| desc (server default desc) |
|`--include` |string_slice |Include hint (image_url\|audio_url\|encrypted_content); repeat for multiple. If the server returns `Invalid value for 'include'`, the account or model may not support these values — retry without the flag |

## gen

Generation task record management: `gen get` queries task details and results, `gen list` shows history, and `gen delete` removes records. `gen describe` inspects the Generation Contract compiled from official generation documentation.

* Tasks are produced by the `+gen` workflow; this domain handles post\-hoc query, retrieval, and cleanup;

* Video tasks execute asynchronously — poll status until generation completes. Seed Audio and TTS return directly and do not enter the async task domain.

### gen describe

Inspect the Generation Contract compiled from official generation documentation, including modalities, models, request fields, execution lanes, and support matrices. By default, ArkCLI chooses between cached and live documentation automatically; \-\-docs\-source cache reads only the cache, while live forces the live source. \-\-rollback restores the previous last\-known\-good contract and cannot be combined with \-\-refresh or \-\-docs\-source.

```Bash
arkcli gen describe
arkcli gen describe --modality audio --refresh
```

|Flag |Type |Description |
|---|---|---|
|`--modality` |string |Output one modality only: image \| video \| audio |
|`--refresh` |bool |Force a live refresh of the official generation documentation |
|`--docs-source` |string |Documentation source: auto (default) \| cache \| live |
|`--rollback` |bool |Restore the previous last\-known\-good Generation Contract |

### gen delete

Delete an async content\-generation task by ID (must confirm with \-\-yes when non\-interactive)

```Bash
arkcli gen delete <task-id>
```

|Flag |Type |Description |
|---|---|---|
|`--yes` |bool |Skip interactive confirmation (inline\-friendly) |

### gen get

Fetch an async content\-generation task by ID (auto\-downloads the asset once the task has succeeded)

```Bash
arkcli gen get <task-id>
```

|Flag |Type |Description |
|---|---|---|
|`--save-to` |string |Directory to save the asset locally once the task succeeded (default: current dir; pass \-\-save\-to="" to disable) |
|`--open` |bool |Open the downloaded asset with the OS default app. Default: auto — opens only on an interactive terminal, stays quiet under agents/pipes/CI. Pass \-\-open to force on, \-\-no\-open to force off. |
|`--no-open` |bool |Never auto\-open the downloaded asset, even on an interactive terminal (overrides the auto/\-\-open default). |
|`--wait` |bool |Wait for the task to finish; default false returns the current snapshot immediately. A wait timeout returns the latest snapshot while the server\-side task continues |
|`--timeout` |string |Wait limit used with \-\-wait; accepts Go durations such as 20m or 1h; ignored without \-\-wait |

```Bash
arkcli gen get <task-id> --wait --timeout 20m
```

After a wait timeout, rerun the same gen get to continue polling; do not create another task with +gen.

### gen list

Page through async content\-generation tasks (video / future modalities)

```Bash
arkcli gen list
```

|Flag |Type |Description |
|---|---|---|
|`--page-num` |int |1\-indexed page number; server default applies when omitted |
|`--page-size` |int |Page size; server default applies when omitted |
|`--status` |string_slice |Filter by task status: succeeded \| failed \| running \| queued \| cancelled; repeat the flag or use comma\-separated values; the current list accepts only one status |
|`--model` |string |Filter by model name or endpoint ID |
|`--service-tier` |string |Filter by service tier override |
|`--task-id` |string_slice |Filter by task ID; repeat for multiple |

### gen gallery

Local gallery management: images produced by `+gen` are archived into a gallery under the product state directory; this command only touches local state and never calls the control plane.

```Bash
arkcli gen gallery list
```

```Bash
arkcli gen gallery clean --older-than 168h --yes
```

|Flag |Type |Description |
|---|---|---|
|`--older-than` |duration |Only remove files older than this duration (e.g. 168h); mutually exclusive with \-\-all |
|`--all` |bool |Delete all regular files in the gallery; mutually exclusive with \-\-older\-than |
|`--yes` |bool |Skip interactive confirmation |
