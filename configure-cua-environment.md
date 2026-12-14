# Configure the CUA desktop environment

CUA (Computer Use Agent) lets an agent use a cloud computer like a human: view the desktop, click, type, and open apps and browsers. Tasks that require a graphical interface, such as office editing, image design, and cross\-application operations, can be assigned to an agent by using CUA.

A CUA desktop sandbox adds desktop capabilities to a standard sandbox instance and reuses its environment configuration, instance lifecycle, network, storage, and permissions. You can let your own agent control each action, or directly give a natural language objective to the platform for managed execution.

> **Tip**

> This is a beta feature. To use it, submit a [Ticket](https://console.byteplus.com/workorder/create?step=2&SubProductID=P00001514).

## Choose a usage method

|Your goal |Typical scenario |Recommended method |Whether it is required to build your own agent |
|---|---|---|---|
|Control each desktop action yourself |Use your own agent for web automation and desktop software operations |Desktop operations (MCP) |Yes |
|Provide an objective directly in natural language |Process spreadsheets in batches, generate reports, and organize data across applications |CUA task execution |No |

You can combine the two methods: for example, use MCP to complete several fixed steps first, and then submit a CUA task to handle the rest. The following sections start with prerequisites and then describe the two methods.

## Prerequisites

Before using CUA, complete three steps: create a CUA environment, create a sandbox instance, and wait until the desktop is ready.

### Create a CUA environment

CUA desktop capabilities are enabled through the environment image category and, like `base` and `browser`, are a value of `config.template_id`. CUA images are available only in **custom environments** and are not provided in preset environments. Before use, create a custom environment that uses the `computer` or `windows-aio` image.

|Image category |Operating system |Supported use cases |Specification |
|---|---|---|---|
|`computer` |Linux |Linux desktop software and browser automation |4C8G / 8C16G / 16C32G (`2x` / `4x` / `8x`) |
|`windows-aio` |Windows |Windows\-only software, such as WPS for Windows, Lark, and VS Code |4C8G / 8C16G / 16C32G (`2x` / `4x` / `8x`) |

The two images come with different preinstalled desktop software. For the full list, see [cloud sandbox reference](cloud-sandbox-reference.md#environment-templates).

When creating a CUA environment:

```bash
curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/environments" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "cua-demo",
    "config": {
      "type": "cloud",
      "template_id": "computer",
      "spec": "2x",
      "cua": {"model_ref": "<model_ref>"}
    }
  }'
```

> **Tip**

* > CUA images support only the `2x`, `4x`, and `8x` specifications. The default is `2x`, and `1x` is not supported. The specific available specifications are subject to the options available during actual creation.

* > `config.cua.model_ref` specifies the default model for subsequent CUA tasks. It stores the model reference, not an API key or credentials. Enter the exact `items[].model_ref` value returned by the API for querying the catalog of models available to CUA. The format may vary by environment, for example, `ark-ma/deepseek-v4-flash`. If this parameter is omitted, the platform default model is used.

* > When you create a sandbox instance from this environment, the default model is frozen into the instance configuration. Updating the environment does not affect existing instances.

* > For the list of preinstalled software and image differences, see [cloud sandbox reference](cloud-sandbox-reference.md#environment-templates).

### Create a sandbox instance

Use the `environment_id` of the CUA environment to create an independent sandbox instance. The returned ID that starts with `sbi-` is the `sandbox_id` used by all subsequent desktop APIs:

```bash
curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{
    "name": "cua-demo",
    "environment_id": "env-cua-demo",
    "ttl_seconds": 3600
  }'
```

To specify a separate CUA model for this instance, pass `config_overrides.cua.model_ref` during creation. If omitted, the environment's default model is inherited.

When a session needs to use the desktop, bind this instance through `sandbox.sandbox_id` when creating the session. The instance is still an independent sandbox instance. The session does not own its lifecycle. In the following examples, `$SANDBOX_ID` refers to the ID that starts with `sbi-` returned when the instance is created.

### Wait until the desktop is ready

A running sandbox instance does not mean the desktop is ready for operations. After creating the instance, query the instance details first and check `desktop_readiness`:

```bash
# View the overall desktop status and each service status
curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/$SANDBOX_ID" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  | jq '.desktop_readiness'
```

Call the desktop APIs only after the desktop is ready:

```bash
while :; do
  STATUS=$(curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/$SANDBOX_ID" \
    -H "Authorization: Bearer $ARK_API_KEY" \
    | jq -r '.desktop_readiness.status // "unknown"')
  echo "desktop_readiness=$STATUS"
  [ "$STATUS" = "ready" ] && break
  sleep 5
done
```

* When `desktop_readiness.status` is `ready`, the desktop can be operated. `unavailable` indicates that the desktop is temporarily unavailable, and `unknown` indicates that the service status has not been determined yet.

* `desktop_readiness.services` lists service names: `display`, `screenshot`, `input`, `computer_mcp`. The current status of each service may return `unknown`. Use the overall `status` as the source of truth.

* Evaluate instance status and desktop status separately. Do not use the instance `status` as a substitute for desktop readiness.

## Desktop operations (MCP)

After obtaining a CUA sandbox instance, you can use the desktop MCP endpoint to call environment information, terminal, file, screenshot, keyboard and mouse, UI, and browser tools. The endpoint uses standard Streamable HTTP MCP transport:

|Action |Method |Description |
|---|---|---|
|Send message |`POST` |Send MCP JSON\-RPC messages, including `initialize`, `tools/list`, and `tools/call` |
|Subscribed events |`GET` |Subscribe to the server message stream over SSE with an established `Mcp-Session-Id` |
|Close session |`DELETE` |Close the MCP transport session without affecting the sandbox instance |

```bash
# Initialize the MCP session; the response headers return Mcp-Session-Id
curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/$SANDBOX_ID/cua" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Accept: application/json, text/event-stream" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"my-client","version":"0.1.0"}}}'

# Send a JSON-RPC message
curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/$SANDBOX_ID/cua" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Accept: application/json, text/event-stream" \
  -H "Content-Type: application/json" \
  -H "Mcp-Session-Id: $SESSION_ID" \
  -d '{"jsonrpc": "2.0", "id": 2, "method": "tools/call", "params": {"name": "computer_screenshot", "arguments": {}}}'
```

You can also connect to this URL directly by using an MCP client that supports Streamable HTTP. The client completes the `initialize`, `tools/list`, and `tools/call` handshakes. The response headers of the first `initialize` request return `Mcp-Session-Id`, which must be included in subsequent requests.

Use `tools/list` to get the tool list and parameter schema. Different images support different tools. The same desktop allows only one active input source at a time, either a human or an agent. After the MCP connection expires, you must reestablish it.

Screenshot, mouse, and keyboard tools share several parameters: `point` is the screenshot coordinates, `frame_ref` is the screenshot frame reference, `start_point` and `end_point` are used for dragging, `key` is a key or key combination, such as `ctrl s`, and `text` is the input text.

### Environment and files

|Tool name |Feature |
|---|---|
|`environment_describe` |View the operating system, user, working directory, displays, resources, and supported tools. We recommend calling this tool before submitting a task to check the path and shell. |
|`environment_software` |View installed software and versions. |
|`environment_takeover` |A human takes over desktop control. After takeover, old agent input becomes invalid. |
|`environment_release` |Return desktop control. The agent continues after observing the desktop again. |
|`terminal` |Run commands in the guest and return stdout, stderr, and the exit code. |
|`process` |View and manage guest processes. |
|`read_file`, `write_file`, `search_files`, `patch`, `export_file` |Read, write, search, modify, and export guest files. |
|`execute_code` |Execute code snippets. The syntax and return values are determined by the schema returned by `tools/list`. |
|`computer_batch` |Execute desktop actions in batches. The specific parameters are determined by the schema. |

### Screenshot

|Tool name |Feature |Main parameters |
|---|---|---|
|`computer_screenshot` |Capture the current desktop screen |Optional `window_ref`, which specifies the window to be captured. If this parameter is omitted, the entire desktop is captured. |

Screenshots are the basis for the model to decide the next action. View the screen first, then decide.

### Mouse

Coordinates are based on the frame returned by the most recent `computer_screenshot`, with the origin at the upper\-left corner of the screenshot.

|Tool name |Feature |Main parameters |
|---|---|---|
|`computer_click` |Left\-click |`point`, `frame_ref` |
|`computer_double_click` |Double\-click with the left button |`point`, `frame_ref` |
|`computer_right_click` |Right\-click |`point`, `frame_ref` |
|`computer_middle_click` |Middle\-click |`point`, `frame_ref` |
|`computer_triple_click` |Triple\-click with the left button |`point`, `frame_ref` |
|`computer_move_to` |Move the mouse |`point`, `frame_ref` |
|`computer_drag` |Drag |`start_point`, `end_point`, `frame_ref` |
|`computer_mouse_down` |Press a mouse button |`point`, `frame_ref` |
|`computer_mouse_up` |Release a mouse button |`point`, `frame_ref` |
|`computer_scroll` |Scroll wheel |`point`, direction, scroll amount |

### Keyboard

|Tool name |Feature |Main parameters |
|---|---|---|
|`computer_key` |Key or key combination |`key`, such as `ctrl s` |
|`computer_hold_key` |Hold down |Based on the actual schema |
|`computer_type` |Input text |`text` |
|`computer_wait` |Wait |Based on the actual schema |

### Structured UI

Read the desktop UI element tree, including apps, windows, and controls, and directly locate buttons and input boxes without relying on screenshot coordinates.

|Category |Purpose |Tool name |
|---|---|---|
|Window management |List apps and windows, and activate a specified window |`computer_ui_list_apps`, `computer_ui_list_windows`, `computer_ui_activate_window` |
|Element search |Read the element tree, search by conditions, read values, properties, and focus, and wait for elements to appear |`computer_ui_inspect`, `computer_ui_search`, `computer_ui_get_value`, `computer_ui_get_properties`, `computer_ui_get_focused`, `computer_ui_wait_for` |
|Control operations |Click, double\-click, right\-click, move to, hover over, drag, set values, focus, scroll, scroll into view, and invoke default actions by element reference |`computer_ui_click`, `computer_ui_double_click`, `computer_ui_right_click`, `computer_ui_move_to`, `computer_ui_hover`, `computer_ui_drag`, `computer_ui_set_value`, `computer_ui_focus`, `computer_ui_scroll`, `computer_ui_scroll_into_view`, `computer_ui_invoke`, and others |

### Browser

Directly operate Chrome in the sandbox without using desktop screenshots to locate it.

|Category |Purpose |Tool name |
|---|---|---|
|Page management |List, create, switch, and close tabs, and open a specified URL |`browser_list_pages`, `browser_new_page`, `browser_select_page`, `browser_close_page`, `browser_navigate_page` |
|Web page reading |Read a DOM snapshot or page screenshot |`browser_take_snapshot` (DOM snapshot), `browser_take_screenshot` |
|Web page interaction |Click, fill forms, type, press keys, hover, scroll, drag, upload files, handle dialogs, and wait for conditions |`browser_click`, `browser_fill`, `browser_fill_form`, `browser_type_text`, `browser_press_key`, `browser_hover`, `browser_scroll`, `browser_drag`, `browser_upload_file`, `browser_handle_dialog`, `browser_wait_for`, and others |

## CUA task

Instead of writing your own agent loop, submit the natural\-language objective to the platform. The platform automatically loops through screenshot capture, reasoning, actions, and callbacks. The task API returns a unified wrapper: The business parameters are in `data`, and `data.invocation_id` is the task ID. Use it as the task ID for subsequent queries, waits, answers, cancellations, and artifact retrieval.

### Submit a task

The desktop working directory varies by image. Before submitting a task, you can use MCP `environment_describe` to view `working_directory`, or use a relative path directly in the task. For a Linux desktop, it is usually `/root/Desktop/workspace`.

```bash
curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/$SANDBOX_ID/cua/v1/tasks" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{
    "objective": "Open input.xlsx in the working directory, summarize the data from each sheet, and save it as summary.xlsx",
    "model_ref": "<model_ref>",
    "wait_ms": 0
  }'
```

|Arguments |Required |Description |
|---|---|---|
|`objective` |Yes |The task objective described in natural language |
|`Idempotency-Key` |Yes |Idempotency key. You can also use `idempotency_key` in the body; specify one of the two. |
|`model_ref` |No |CUA model reference. If omitted, the instance's default model is used. |
|`wait_ms` |No |Number of milliseconds to wait for this request. `0` means the request is accepted asynchronously and returns immediately. The maximum is 60000. |
|`disable_ask_user` |No |Disables task questions. When this parameter is set to `true`, the task will not enter `needs_input`. |
|`context_id` |No |Continuous context ID |
|`artifact_checks` |No |List of artifact checks. Validates sha256 by path, up to 8 items. |

### Task phase

|Stage |Description |
|---|---|
|`in_progress` |In progress |
|`needs_input` |Waiting for your input or confirmation |
|`completed` |Completed successfully. Results and artifacts are available. |
|`failed` |Execution failed. `diagnostics` contains diagnostic information. |
|`cancelled` |Cancelled |

### Query and wait

```bash
# Query the current phase
curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/$SANDBOX_ID/cua/v1/tasks/$TASK_ID" \
  -H "Authorization: Bearer $ARK_API_KEY"

# Long-poll until the phase changes
curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/$SANDBOX_ID/cua/v1/tasks/$TASK_ID/watch" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"wait_ms": 3000}'
```

When `outcome` is `in_progress`, you can continue waiting; when it is `needs_input`, answer the task; when it is in a terminal state, use the returned result directly. After the task enters a terminal state, you can also use `GET /v1/tasks/$TASK_ID/result` to get the result.

### Answer and cancel

```bash
# Answer the task question
curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/$SANDBOX_ID/cua/v1/tasks/$TASK_ID/answer" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"answer": "Save as summary.xlsx"}'

# Cancel the task (no request body required)
curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/$SANDBOX_ID/cua/v1/tasks/$TASK_ID/cancel" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -X POST
```

The cancellation is asynchronous: `cancel_requested` in the response means the request has been accepted. Use the query or wait API to confirm that the task has entered `cancelled`. Cancellation does not destroy the sandbox instance.

### Get artifacts

```bash
# Artifact list
curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/$SANDBOX_ID/cua/v1/tasks/$TASK_ID/artifacts" \
  -H "Authorization: Bearer $ARK_API_KEY"

# Download by artifact ID
curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/$SANDBOX_ID/cua/v1/artifacts/$ARTIFACT_ID/content?task_id=$TASK_ID" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  --output result.zip
```

Each artifact in the artifact list contains `id`, `name` (optional), `mime_type` (optional), and `content_url` (an authenticated download URL). `content_url` can be requested directly, or you can download the artifact again by artifact ID.

### End\-to\-end example

Chain submission, waiting, result retrieval, and artifact download into a minimal closed loop. The example depends on `curl` and `jq`:

```bash
CUA="https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/$SANDBOX_ID/cua/v1"

# 1. Submit the task. wait_ms=0 means asynchronous acceptance
TASK_ID=$(curl -sS -X POST "$CUA/tasks" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"objective": "Open the browser, search for today's weather in Beijing, save the result as weather.md, and deliver it as an artifact", "wait_ms": 0}' \
  | jq -er '.data.invocation_id')

# 2. Long-poll until the task leaves in_progress
while :; do
  OUTCOME=$(curl -sS -X POST "$CUA/tasks/$TASK_ID/watch" \
    -H "Authorization: Bearer $ARK_API_KEY" \
    -H "Content-Type: application/json" \
    -d '{"wait_ms": 5000}' | jq -r '.data.outcome')
  echo "outcome=$OUTCOME"
  [ "$OUTCOME" != "in_progress" ] && break
done

# 3. Read the result
curl -sS "$CUA/tasks/$TASK_ID/result" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  | jq '.data | {outcome, result}'

# 4. Download all artifacts
curl -sS "$CUA/tasks/$TASK_ID/artifacts" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  | jq -r '.data.artifacts[] | "\(.id)\t\(.name)"' \
  | while IFS=$'\t' read -r ARTIFACT_ID ARTIFACT_NAME; do
      curl -sS --get "$CUA/artifacts/$ARTIFACT_ID/content" \
        --data-urlencode "task_id=$TASK_ID" \
        -H "Authorization: Bearer $ARK_API_KEY" \
        -H "Accept: application/octet-stream" \
        --output "./${ARTIFACT_NAME}"
    done
```

If the wait request returns `needs_input`, call the answer API first, then continue waiting. If it returns `failed` or `cancelled`, read `diagnostics` to identify the cause.

### Continuous context

Maintain conversation history across multiple tasks, so the model knows what previous operations did.

```bash
# Create a context
curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/$SANDBOX_ID/cua/v1/contexts" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"title": "Data processing workflow"}'

# Submit a task in the context
curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/$SANDBOX_ID/cua/v1/contexts/$CONTEXT_ID/tasks" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"objective": "Read survey.csv and calculate the percentage of each option"}'
```

Context management APIs:

* List contexts: `GET /v1/contexts`

* Query details: `GET /v1/contexts/$CONTEXT_ID`

* Append notes: `POST /v1/contexts/$CONTEXT_ID/notes`

* View the timeline: `GET /v1/contexts/$CONTEXT_ID/timeline`

A context is bound to one sandbox instance and cannot be used across instances.

### Standalone invocations

Single invocations that are not bound to a context use `POST /v1/invocations`. The parameters are basically the same as those for submitting a task, but `context_id` and `artifact_checks` are not supported. Use the returned `invocation_id` with invocation APIs to query, respond to, and cancel the invocation; if you need continuous conversation history, use continuous contexts and context task APIs instead.

## Model management

**Model reference (** **`model_ref`** **)**  is the model identifier in the platform model catalog, such as `ark-ma/deepseek-v4-flash` (subject to values returned by the model catalog). When you create an environment configuration or instance, only the format is validated (1 to 256 characters). The platform validates whether the model is available when you submit a task.

### Query available models

After any CUA desktop instance is created, you can query the currently available model references:

```bash
curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/$SANDBOX_ID/models" \
  -H "Authorization: Bearer $ARK_API_KEY"
```

Response parameter:

* `items`: model catalog

* `default_model_ref`: instance default model

* `catalog_revision`: catalog version

* `next_cursor`: next\-page cursor; null when there is no more data.

When creating an environment configuration, you can omit `model_ref` at first, and the instance runs with the platform default model; to specify a different model, take `model_ref` from the list and add it to the environment configuration or instance override.

### Change the instance default model

When creating an instance, you can override the environment default model (`config_overrides.cua.model_ref`); existing instances can also be updated live. To update an instance, pass the `cua` object with `model_ref` set to the model reference:

```bash
curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/$SANDBOX_ID" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"cua": {"model_ref": "<model_ref>"}}'
```

After the change, subsequent tasks that do not specify `model_ref` use the new default model. Updating an instance does not affect the environment configuration.

## Next step

* Return to sandbox instance configuration. See [Configure sandbox instances](sandbox-instance-overview.md)

* Bind a CUA instance in a session. See [Start a session](start-session.md)

* Call through the E2B SDK. See [E2B SDK compatibility](e2b-compatibility.md)

* Return to the overall cloud environment configuration. See [Configure a cloud environment](configure-cloud-environment.md)

* CUA API reference: [Submit a task](submit-cua-task-api.md), [Wait for a task](wait-cua-task-api.md), [Get results](get-cua-task-result-api.md), [Download artifacts](download-cua-task-artifact-api.md), [Contexts](create-cua-context-api.md), [Standalone invocations](invoke-cua-api.md), [Desktop MCP](call-desktop-mcp-api.md)
