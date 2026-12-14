# Query CUA context timeline

`GET https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/{sandbox_id}/cua/v1/contexts/{context_id}/timeline`

Query chronological interaction events in the context, including task submissions, responses, and notes, returned in the order in which they occurred.

> **Tip**

* > Timelines have a limit on the number of returned items and are truncated according to platform policy if the limit is exceeded.

* > The event structure is maintained by the platform and may be extended in different versions.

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

**context_id** `string`  |  Context ID

`data.context_id`

Context ID, returned when the context is created and intended for locating the context.

**items** `object[]`  |  Timeline events

`data.items`

Timeline event list. The event structure is maintained by the platform and returned in the order in which events occurred.

**sandbox_id** `string`  |  Sandbox instance ID

`data.sandbox_id`

Sandbox instance ID, the same as sandbox_id in the request path.

**error** `object`  |  Error information

Error information. Null on success. On failure, it contains an error code and error message.

**ok** `boolean`  |  Success flag

Whether the request was successful. Fixed as true on success.

**request_id** `string`  |  Request ID

Request ID, used for troubleshooting.
