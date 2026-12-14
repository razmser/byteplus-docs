# Download CUA task artifact

`GET https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/{sandbox_id}/cua/v1/artifacts/{artifact_id}/content`

Download artifact content by artifact ID and task ID. The response is a raw byte stream.

> **Tip**

* > `task_id` must be the ID of the task that the artifact belongs to.

* > The response `Content-Disposition` header contains the file name.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Path parameters

**artifact_id** `string` `Required`  |  Artifact ID

The artifact ID, which comes from `artifacts[].id` in the artifact list response.

**sandbox_id** `string` `Required`  |  Sandbox instance ID

Sandbox instance ID starting with `sbi-`.

### Query parameters

> Passed as URL query string.

**task_id** `string` `Required`  |  Task ID

The ID of the task that the artifact belongs to, which is the `invocation_id` returned when the task is submitted.

## Response parameters

This API has no response\-specific parameters. On success the HTTP status is `200` and the response `Result` is an empty object `{}`.
