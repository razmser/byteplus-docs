# List 3D generation tasks

`GET https://ark.ap-southeast.bytepluses.com/api/v3/contents/generations/tasks`

Queries Hyper3D generation tasks that match the filter parameters.

> **Note**

> Only historical data from the past 7 days can be queried. Time is calculated using UTC timestamps. The 7\-day range is based on the time when you actually submit the batch query request, to the second. The timestamp interval is `[T-7 days, T)`.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Query parameters

> Passed as URL query string.

**filter** `object`  |  Filters

Parameters used to filter results.

**model** `string`  |  Inference endpoint ID filter

`filter.model`

Inference endpoint ID used by the task, matched exactly. Copy the inference endpoint ID (a string starting with `ep-`) from the console's Online inference \> Model inference access point page, or obtain it through the Create inference endpoint API.

**status** `string`  |  Task status filter

`filter.status`

Filter tasks by status. Supported statuses and related information:

* `queued`: Task is queued.

* `running`: Task is running.

* `cancelled`: Task has been canceled. Canceled task records are automatically deleted after 24 hours. Only tasks in the `queued` state can be canceled.

* `succeeded`: Task succeeded.

* `failed`: Task failed.

**task_ids** `string[]`  |  Task ID filter

`filter.task_ids`

The Hyper3D generation task ID for exact matching. Multiple task IDs can be searched at the same time. Pass them by repeating the parameter name, for example, `filter.task_ids=id1&filter.task_ids=id2`.

**page_num** `integer` `Default 1`  |  Page number

Page number of the returned results.

**Min**: `1`

**page_size** `integer` `Default 20`  |  Results per page

The number of results displayed per page.

**Range**: `[1, 500]`

## Response parameters

**items** `object[]`  |  Task list

The list of Hyper3D generation tasks found.

**id** `string`  |  Task ID

`items.id`

The Hyper3D generation task ID.

**model** `string`  |  Model name and version

`items.model`

Model name and version used for this task in the format of `model name-version`.

**status** `string`  |  Task status

`items.status`

Task status and related information:

* `queued`: Task is queued.

* `running`: Task is running.

* `cancelled`: Task has been canceled. Canceled task records are automatically deleted after 24 hours. Only tasks in the `queued` state can be canceled.

* `succeeded`: Task succeeded.

* `failed`: Task failed.

**content** `object`  |  Output content

`items.content`

The output content returned when the Hyper3D generation task completes, including the URL for downloading the generated file.

**file_url** `string`  |  File URL

`items.content.file_url`

The URL of the generated 3D file. For information security, the generated 3D model file is removed after 24 hours. Transfer it to your own storage promptly.

> **Note**

* > The model automatically packages the generated 3D model file as a .zip file for download. The files in the archive use the format specified when you created the task.

* > We recommend configuring the data subscription feature provided by BytePlus TOS to automatically transfer model inference outputs to your own TOS bucket for long\-term backup or further processing. For details, see [TOS data subscription](https://docs.byteplus.com/en/docs/tos/data_subscription_overview).

**created_at** `integer`  |  Creation time

`items.created_at`

Unix timestamp (in seconds) of the task creation time.

**error** `object`  |  Error information

`items.error`

The error information. If the task succeeds, `null` is returned. If the task fails, error data is returned. For details, see [Error handling](error-codes.md).

**code** `string`  |  Error code

`items.error.code`

Error code.

**message** `string`  |  Error message

`items.error.message`

Error message.

**updated_at** `integer`  |  Update time

`items.updated_at`

Unix timestamp (in seconds) of the last update time of the task's current status.

**usage** `object`  |  Token usage

`items.usage`

Token usage of this request.

**completion_tokens** `integer`  |  Tokens consumed to generate 3D content

`items.usage.completion_tokens`

The number of tokens consumed by the model to generate 3D content. This can be used for billing reconciliation.

**total_tokens** `integer`  |  Total tokens

`items.usage.total_tokens`

The total number of tokens consumed by this request. 3D generation models do not count input tokens, so input tokens are 0 and `total_tokens` = `completion_tokens`.

**total** `integer`  |  Total tasks

Number of tasks that meet the filter conditions.
