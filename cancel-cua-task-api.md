# Cancel CUA task

`POST https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/{sandbox_id}/cua/v1/tasks/{task_id}/cancel`

Requests cancellation of a task and returns the cancellation result and the task's current phase. Cancellation does not destroy the sandbox instance.

> **Tip**

* > Cancellation is asynchronous: `cancel_requested` means the request has been accepted. Use the query or wait API to confirm that the task has entered `cancelled`.

* > The request does not require a request body.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Path parameters

**sandbox_id** `string` `Required`  |  Sandbox instance ID

Sandbox instance ID starting with `sbi-`.

**task_id** `string` `Required`  |  Task ID

Task ID, which is the `invocation_id` returned when the task is submitted.

## Response parameters

**data** `object`  |  Business data

The business data returned by the API. For the parameter structure, see the object description under data below.

**agent_hint** `string`  |  Cancellation description

`data.agent_hint`

Description of the cancellation operation.

**cancel_requested** `boolean`  |  Cancellation accepted

`data.cancel_requested`

Whether the cancellation request has been accepted.

**invocation_id** `string`  |  Task ID

`data.invocation_id`

Task ID, which is the invocation_id returned when the task is submitted.

**outcome** `string`  |  Task phase

`data.outcome`

The task's current phase. Fixed as `cancelled` after cancellation is complete. Options: `in_progress` / `needs_input` / `completed` / `failed` / `cancelled`.

**sandbox_id** `string`  |  Sandbox instance ID

`data.sandbox_id`

Sandbox instance ID, the same as sandbox_id in the request path.

**error** `object`  |  Error information

Error information. Null on success. On failure, it contains an error code and error message.

**ok** `boolean`  |  Success flag

Whether the request was successful. Fixed as true on success.

**request_id** `string`  |  Request ID

Request ID, used for troubleshooting.
