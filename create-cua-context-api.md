# Create a CUA context

`POST https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/{sandbox_id}/cua/v1/contexts`

Create a continuous context. Subsequent tasks can run in the same context and share conversation history and desktop operation records. A context is bound to one sandbox instance and cannot be used across instances.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Path parameters

**sandbox_id** `string` `Required`  |  Sandbox instance ID

Sandbox instance ID starting with `sbi-`.

### Body parameters

**title** `string`  |  Context title

The context title, which is used for display and identification.

## Response parameters

**data** `object`  |  Business data

The business data returned by the API. For the parameter structure, see the object description under data below.

**context** `object`  |  Context information

`data.context`

Context summary information, including the context ID and title.

**context_id** `string`  |  Context ID

`data.context.context_id`

Context ID, returned when the context is created and intended for locating the context.

**title** `string`  |  Context title

`data.context.title`

Context title, which can be specified during creation and is used for display and identification.

**sandbox_id** `string`  |  Sandbox instance ID

`data.sandbox_id`

Sandbox instance ID, the same as sandbox_id in the request path.

**context_id** `string`  |  Context ID

`data.context_id`

Context ID, the same as `context.context_id`.

**error** `object`  |  Error information

Error information. Null on success. On failure, it contains an error code and error message.

**ok** `boolean`  |  Success flag

Whether the request was successful. Fixed as true on success.

**request_id** `string`  |  Request ID

Request ID, used for troubleshooting.
