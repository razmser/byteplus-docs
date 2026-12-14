# Query CUA context details

`GET https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/{sandbox_id}/cua/v1/contexts/{context_id}`

Query the details of the specified CUA context.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Path parameters

**context_id** `string` `Required`  |  Context ID

Context ID, returned when the context is created and intended for locating the context.

**sandbox_id** `string` `Required`  |  Sandbox instance ID

Sandbox instance ID starting with `sbi-`.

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
