# List work items

`GET https://ark.ap-southeast.bytepluses.com/api/v3/environments/{environment_id}/work`

Query work items in a specified self\-hosted environment with pagination. Use this to view work item status and troubleshoot tasks. Results are sorted by creation time from newest to oldest.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Path parameters

**environment_id** `string` `Required`  |  Environment ID

The environment ID to operate on, starting with `env-`. Enter the ID obtained from the create environment or list environments API.

### Query parameters

> Passed as URL query string.

**limit** `integer` `Default 50`  |  Items per page

The maximum number of items returned per page. Values greater than 200 are treated as 200.

> **Tip**

> If omitted or a non\-positive number is passed, the server returns up to 50 items per page.

**page** `string`  |  Next page identifier

Pagination cursor. Omit this parameter for the first query. For subsequent queries, pass `next_page` from the previous page's response as is; do not parse or modify it. When the response does not contain `next_page`, there are no more results.

> **Tip**

1. > Do not pass `page` for the first request, for example, `GET /api/v3/environments/{environment_id}/work?limit=20`.

2. > When the response contains `next_page`, pass it as is in the next request, for example, `GET /api/v3/environments/{environment_id}/work?limit=20&page=<NEXT_PAGE>`.

3. > When the response does not contain `next_page`, there are no more results. Do not generate or modify this value yourself.

## Response parameters

**data** `object[]`  |  Work item list

The list of work items on the current page.

**created_at** `string`  |  Creation time

`data.created_at`

The time recorded when the server created the work item, in RFC 3339 format.

**data** `object`  |  Work payload

`data.data`

Session information corresponding to the work item.

**id** `string`  |  Session ID

`data.data.id`

The session ID corresponding to the work item. It can be used to call session\-related APIs.

**type** `string`  |  Payload type

`data.data.type`

Currently fixed as `session`, indicating that `data.id` points to a session.

**environment_id** `string`  |  Environment ID

`data.environment_id`

The ID of the environment to which the work item belongs, starting with `env-`.

**id** `string`  |  Work identifier

`data.id`

Work ID, starting with `sesn-`.

**state** `string`  |  Current state

`data.state`

The current state of the work item: `queued`, `starting`, `active`, `stopping`, `stopped`.

**type** `string`  |  Object type

`data.type`

Type identifier, fixed to `work`.

**updated_at** `string`  |  Update time

`data.updated_at`

The time of the most recent state transition of the work item, in RFC 3339 format.

**acknowledged_at** `string`  |  Acknowledgment time

`data.acknowledged_at`

The time when the work item was successfully acknowledged by the worker, in RFC 3339 format; this parameter is not returned if it has not been acknowledged.

**latest_heartbeat_at** `string`  |  Latest heartbeat time

`data.latest_heartbeat_at`

The time when the server most recently received a work item heartbeat, in RFC 3339 format; this parameter is not returned if no heartbeat has been received.

**started_at** `string`  |  Start time

`data.started_at`

The time when the work item started execution, in RFC 3339 format; this parameter is not returned if execution has not started.

**stop_reason** `string`  |  Stop reason

`data.stop_reason`

The reason for the most recent stop of the work item. This parameter is returned only after the work item enters the `stopped` state. If no reason was saved for a historical stop record, it is handled as `others`.

* `lease_expired`: The heartbeat lease expired.

* `worker_abnormal`: The worker encountered an exception.

* `user_cancelled`: The task was canceled by the user.

* `admin_stopped`: The task was stopped by an administrator.

* `completed`: The worker completed execution normally.

* `others`: Other stop reasons.

**stop_requested_at** `string`  |  Stop request time

`data.stop_requested_at`

The time when the server received the stop request for the work item, in RFC 3339 format; this parameter is not returned if no stop request has been received.

**stopped_at** `string`  |  Stop time

`data.stopped_at`

The time when the work item entered the `stopped` state, in RFC 3339 format; this parameter is not returned if the work item has not stopped.

**tags** `object[]`  |  Resource tags

`data.tags`

The list of resource tags associated with the current work item.

**key** `string`  |  Tag key

`data.tags.key`

The key of the resource tag, used to identify the tag associated with the current work item.

**value** `string`  |  Tag value

`data.tags.value`

The value of the resource tag, used to describe the value of the current work item under this tag key; this parameter is not returned if no value is set.

**next_page** `string`  |  Next page identifier

The next page identifier is generated by the server. If this parameter is returned, there are more results; if it is not returned, the last page has been reached.

> **Tip**

> Pass this value as is to the `page` parameter of the next request.
