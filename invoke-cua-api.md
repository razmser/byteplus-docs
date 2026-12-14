# Submit a CUA invocation

`POST https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/{sandbox_id}/cua/v1/invocations`

Submit an invocation that is not bound to a context. The parameters are mostly the same as for submitting a task, but `context_id` and `artifact_checks` are not supported.

> **Tip**

* > Either the `Idempotency-Key` request header or body `idempotency_key` must be provided.

* > The `invocation_id` returned by the invocation is used to query, answer, and cancel the invocation; use the context task API when you need continuous context.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Path parameters

**sandbox_id** `string` `Required`  |  Sandbox instance ID

Sandbox instance ID starting with `sbi-`.

### Header parameters

> Passed in HTTP request headers.

**Idempotency\-Key** `string`  |  Idempotency key

Idempotency key. Either this header or the body `idempotency_key` must be provided; if both are present, they must match after leading and trailing whitespace is removed.

### Body parameters

**objective** `string` `Required`  |  Task objective

The task objective described in natural language.

**disable_ask_user** `boolean`  |  Disable questions

Whether to prevent the invocation from asking the user questions.

**idempotency_key** `string`  |  Idempotency key

Idempotency key. Either this parameter or the `Idempotency-Key` request header must be provided.

**model_ref** `string`  |  Model reference

CUA model reference. If this parameter is omitted, the instance's default model is used.

**title** `string`  |  Invocation title

Invocation title, used for display and identification.

**wait_ms** `integer`  |  Wait duration

This request waits for task progress for at most this many milliseconds. When this parameter is set to 0, the request is accepted asynchronously and returns immediately.

**Range**: `[0, 60000]`

## Response parameters

**data** `object`  |  Business data

The business data returned by the API. For the parameter structure, see the object description under data below.

**diagnostics** `object`  |  Diagnostic information

`data.diagnostics`

Diagnostic information. Intended for identifying the cause when the task fails.

**input_request** `object`  |  Question waiting to be answered

`data.input_request`

Question waiting to be answered. Contains the question content when the phase is `needs_input`. In other phases, it is null.

**invocation_id** `string`  |  Task ID

`data.invocation_id`

Task ID, which is the invocation_id returned when the task is submitted. Returned when the task is submitted. Subsequent query, wait, answer, cancel, and artifact retrieval operations use it as the task ID.

**next_action** `object`  |  Next action

`data.next_action`

Next action recommended by the platform. The structure is maintained by the platform.

**outcome** `string`  |  Task phase

`data.outcome`

Task phase. Valid values: `in_progress`, `needs_input`, `completed`, `failed`, `cancelled`.

**platform** `object`  |  Platform information

`data.platform`

Platform execution information. The structure is maintained by the platform.

**progress** `object`  |  Execution progress

`data.progress`

Execution progress. The structure is maintained by the platform and may be extended in future versions.

**result** `object`  |  Task result

`data.result`

Task result. Contains the final delivery information when the task is completed. In other phases, it is null.

**sandbox_id** `string`  |  Sandbox instance ID

`data.sandbox_id`

Sandbox instance ID, which is the ID starting with `sbi-` returned when the instance is created.

**context_id** `string`  |  Context ID

`data.context_id`

Continuous context ID to which the task belongs. Returned only when a task is submitted in a context.

**model_selection** `object`  |  Model selection

`data.model_selection`

Model selection information actually used for this task.

**catalog_revision** `string`  |  Catalog version

`data.model_selection.catalog_revision`

Model catalog version.

**execution_profile_ref** `string`  |  Execution configuration

`data.model_selection.execution_profile_ref`

Execution configuration reference.

**model_ref** `string`  |  Model reference

`data.model_selection.model_ref`

Model reference actually used.

**source** `string`  |  Model source

`data.model_selection.source`

Model source, such as request\-specified or instance default.

**error** `object`  |  Error information

Error information. Null on success. On failure, it contains an error code and error message.

**ok** `boolean`  |  Success flag

Whether the request was successful. Fixed as true on success.

**request_id** `string`  |  Request ID

Request ID, used for troubleshooting.
