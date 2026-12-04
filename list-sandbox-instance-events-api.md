# Query sandbox instance events

`GET https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/{id}/events`

Query instance lifecycle events in descending order by event time. Events with the same timestamp are sorted in descending order by event ID. Subsequent pages use the time range from the initial query.

> **Tip**

* > `start_time` and `end_time` are in RFC 3339 format. Keep the time range unchanged during pagination.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Path parameters

**id** `string` `Required`  |  Sandbox instance ID

Sandbox instance ID starting with `sbi-`.

### Query parameters

> Passed as URL query string.

**end_time** `string`  |  End time

The end time is in RFC 3339 format and is exclusive.

**limit** `integer`  |  Items per page

The number of events returned per page. The range is 1\-100.

**Range**: `[1, 100]`

**page** `string`  |  Pagination cursor

Pagination cursor. Omit this parameter for the first query. For subsequent queries, pass `next_page` from the previous page's response as is; do not parse or modify it. An empty `next_page` string indicates that there are no more results.

**start_time** `string`  |  Start time

The start time is in RFC 3339 format and is inclusive.

## Response parameters

**data** `object[]`  |  Result list

Event list for the current page. Each element is a lifecycle event record.

**event** `string`  |  Event content

`data.event`

Event content that describes this lifecycle change.

**id** `string`  |  Event ID

`data.id`

Event ID, in the format of a string starting with `sbe-`.

**time** `string`  |  Event time

`data.time`

The time when the event occurred, as a UTC time in RFC 3339 format.

**event_type** `string`  |  Event type

`data.event_type`

The event type, indicating the lifecycle stage or operation that triggered the event, such as `creating`, `initializing`, `running`, `paused`, or `resuming`. Historical events may return `unknown`.

**next_page** `string`  |  Next page cursor

Pagination cursor for the next page. An empty string indicates that there are no more results.
