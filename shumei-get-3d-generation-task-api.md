# Retrieve a 3D generation task

`GET https://ark.ap-southeast.bytepluses.com/api/v3/contents/generations/tasks/{id}`

Queries the status of a Hitem3d generation task.

> **Note**

> Only historical data from the past 7 days can be queried. Time is calculated using UTC timestamps. The 7\-day range is based on the time when you actually submit the query request, to the second. The timestamp interval is `[T-7 days, T)`.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Path parameters

**id** `string` `Required`  |  Task ID

The ID of the Hitem3d generation task to query. This ID is returned by the task creation API.

## Response parameters

**id** `string`  |  Task ID

The Hitem3d generation task ID.

**model** `string`  |  Model name and version

The name and version of the model used by the task (`Model name-Version`)

**status** `string`  |  Task status

Task status and related information:

* `queued`: Task is queued.

* `running`: Task is running.

* `cancelled`: Task has been canceled. Canceled task records are automatically deleted after 24 hours. Only tasks in the `queued` state can be canceled.

* `succeeded`: Task succeeded.

* `failed`: Task failed.

**content** `object`  |  Output content

The output content of the Hitem3d generation task.

**file_url** `string`  |  File URL

`content.file_url`

The URL of the generated 3D model file. For information security, the generated 3D model file is removed after 24 hours. Transfer it to your own storage promptly.

> **Note**

* > The model automatically packages the generated 3D model file as a .zip file for download. The files in the archive use the format specified when you created the task.

* > We recommend configuring the data subscription feature provided by BytePlus TOS to automatically transfer model inference outputs to your own TOS bucket for long\-term backup or further processing. For details, see [TOS data subscription](https://docs.byteplus.com/en/docs/tos/data_subscription_overview).

**created_at** `integer`  |  Creation time

The time when the task was created. The value is a Unix timestamp in seconds.

**error** `object`  |  Error information

The error information. If the task succeeds, `null` is returned. If the task fails, error data is returned. For details, see [Error handling](error-codes.md).

**code** `string`  |  Error code

`error.code`

The error code.

**message** `string`  |  Error message

`error.message`

The error message.

**updated_at** `integer`  |  Update time

The time when the task's current status was last updated. The value is a Unix timestamp in seconds.

**usage** `object`  |  Token usage

The token usage of this request.

**completion_tokens** `integer`  |  Tokens consumed to generate 3D content

`usage.completion_tokens`

The number of tokens consumed by the model to generate the 3D model file. This can be used for billing reconciliation.

**total_tokens** `integer`  |  Total tokens

`usage.total_tokens`

The total number of tokens consumed by this request. 3D generation models do not count input tokens, so input tokens are 0 and `total_tokens` = `completion_tokens`.
