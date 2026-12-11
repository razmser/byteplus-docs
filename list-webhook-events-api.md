# List webhook events

`GET https://ark.ap-southeast.bytepluses.com/api/v3/webhook_endpoints/{endpoint_id}/events`

Query the event envelopes associated with a specified webhook endpoint in the last 7 days. The list is sorted by event occurrence time in descending order and supports exact filtering by event ID or event type.

Event retries do not create duplicate list items. Query results come from the frozen envelopes saved at delivery time and do not reread business resources. Each event also returns the delivery information for that event for the current endpoint, but per\-retry details are not provided.

You can still query the endpoint after it is disabled. After an endpoint is deleted, you can still query associated events that have not expired within the 7\-day tombstone retention period.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Path parameters

**endpoint_id** `string` `Required`  |  Endpoint ID

Webhook endpoint ID, which starts with `wep-`. You can obtain this ID from the response of the create or list endpoint API.

### Query parameters

> Passed as URL query string.

**event_id** `string`  |  Event ID filter

Filter by exact webhook event ID. Enter an event ID that starts with `whe-`; if omitted, no event ID filter is applied.

**event_type** `string`  |  Event type filter

Filter by exact event type. Supports the business events listed in the webhook event structure reference and the `webhook.test` test event; if omitted, all types are returned. Options: `session.status_run_started` / `session.status_idled` / `session.status_terminated` / `span.outcome_evaluation_end` / `session.error` / `session.thread_status_running` / `session.thread_status_idle` / `session.thread_status_terminated` / `session.updated` / `session.deleted` / `output_file.created` / `output_file.updated` / `output_file.deleted` / `agent.created` / `agent.updated` / `agent.deleted` / `environment.created` / `environment.updated` / `environment.deleted` / `memory_store.created` / `memory_store.deleted` / `vault.created` / `vault.deleted` / `vault_credential.created` / `vault_credential.deleted` / `vault_credential.refresh_failed` / `webhook.test`.

**limit** `integer` `Default 20`  |  Events per page

Number of webhook events returned per page.

**Range**: `[1, 100]`

**page** `string`  |  Next page identifier

Next page identifier. Pass the `next_page` in the response of the previous page as is; if `next_page` is omitted, the query starts from the first page.

## Response parameters

**data** `object[]`  |  Webhook event list

The list of webhook events associated with this endpoint within the retention period, sorted by event occurrence time in descending order. Each item is the complete event envelope saved during delivery; if there are no matching results, an empty array is returned.

**created_at** `string`  |  Occurrence time

`data.created_at`

Event occurrence time in RFC 3339 format.

**data** `object`  |  Event data

`data.data`

The event type, resource ID, and associated context required by the event. For parameter semantics for each event, see [Webhook event structure reference](webhook-events-reference.md).

**id** `string`  |  Resource ID

`data.data.id`

The resource ID that triggered the event. Thread events return the owning session ID; test events return the endpoint ID being tested.

**type** `string`  |  Event type

`data.data.type`

Webhook event type. For supported values and trigger conditions, see [Webhook event structure reference](webhook-events-reference.md).

**file_path** `string`  |  File path

`data.data.file_path`

The full file path under the outputs directory in the sandbox, starting with `/mnt/session/outputs/`. This parameter is returned only for output file events.

**sandbox_instance_id** `string`  |  Sandbox instance ID

`data.data.sandbox_instance_id`

The instance ID of the shared sandbox instance file, mutually exclusive with `session_id`. This parameter is returned only for output file events.

**session_id** `string`  |  Session ID

`data.data.session_id`

The session ID of the regular session file, mutually exclusive with `sandbox_instance_id`. This parameter is returned only for output file events.

**session_thread_id** `string`  |  Thread ID.

`data.data.session_thread_id`

The session thread ID whose status changed. This parameter is returned only for thread status events.

**vault_id** `string`  |  Vault ID

`data.data.vault_id`

The vault ID that the credential belongs to. This parameter is returned only for vault credential events.

**id** `string`  |  Event ID

`data.id`

Webhook event ID, starting with `whe-`. This value is the same as the `webhook-id` request header in the callback request.

**type** `string`  |  Object type

`data.type`

Object type, fixed as `event`.

**delivery** `object`  |  Delivery information

`data.delivery`

Delivery information for this event for the current endpoint. This parameter is returned only by the query API. This parameter is omitted if the delivery record has been cleaned up or was never created.

**status** `string`  |  Delivery status

`data.delivery.status`

Delivery status.`PENDING` means waiting for delivery, including waiting for the first delivery attempt or a retry; `RUNNING` means delivery is in progress; `SUCCEEDED` means delivery succeeded; `FAILED` means delivery failed eventually; `CANCELED` means delivery that has not started or is waiting for retry is canceled when the endpoint is disabled or the subscribed event type is removed; `EXPIRED` means delivery did not complete within the 24\-hour delivery window.

**attempt_count** `integer`  |  Attempt count

`data.delivery.attempt_count`

Number of delivery attempts made to the callback URL.

**created_at** `string`  |  Delivery creation time

`data.delivery.created_at`

Time when the delivery record was created, in RFC 3339 format.

**finished_at** `string`  |  Delivery completion time

`data.delivery.finished_at`

Time when the delivery completed (succeeded, ultimately failed, was canceled, or expired), in RFC 3339 format. `null` is returned if the delivery has not completed.

**last_error_code** `string`  |  Latest failure error code

`data.delivery.last_error_code`

Error code for the most recent delivery failure; returns `null` if the delivery succeeded or has not failed yet.

Valid values:

* `unsafe_url`: The callback URL is unsafe and is rejected by the server.

* `invalid_url`: The callback URL is invalid.

* `redirect`: The callback URL returns a redirect.

* `http_retryable`: A retryable HTTP error.

* `http_rejected`: The callback URL rejects the delivery.

* `invalid_certificate`: TLS certificate validation failed.

* `network_error`: A network error.

* `attempt_result_unknown`: The delivery result still cannot be confirmed after multiple retries.

* `endpoint_not_found`: The endpoint does not exist.

* `delivery_scope_mismatch`: The event does not match the endpoint scope.

* `signing_unavailable`: The signing key is unavailable.

* `expired`: The delivery window was exceeded.

**next_page** `string / null`  |  Next page identifier

Next page identifier. A string is returned when there are more events; `null` is returned when the last page has been reached.
