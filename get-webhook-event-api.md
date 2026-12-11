# Get webhook event

`GET https://ark.ap-southeast.bytepluses.com/api/v3/webhook_endpoints/{endpoint_id}/events/{event_id}`

Query the event envelope associated with a specified webhook endpoint in the last 7 days. The response is the frozen envelope saved at delivery time. It is consistent with the callback request body and includes the delivery information for this event for the current endpoint.

The API does not reread business resources or provide per\-retry details. Events can still be queried after the endpoint is disabled; after the endpoint is deleted, associated events that have not expired can still be queried during the 7\-day tombstone retention period.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Path parameters

**endpoint_id** `string` `Required`  |  Endpoint ID

Webhook endpoint ID, which starts with `wep-`. You can obtain this ID from the response of the create or list endpoint API.

**event_id** `string` `Required`  |  Event ID

Webhook event ID, starting with `whe-`. The event must have been associated with the specified endpoint and must still be within the 7\-day retention period.

## Response parameters

**created_at** `string`  |  Occurrence time

Event occurrence time in RFC 3339 format.

**data** `object`  |  Event data

The event type, resource ID, and associated context required by the event. For parameter semantics for each event, see [Webhook event structure reference](webhook-events-reference.md).

**id** `string`  |  Resource ID

`data.id`

The resource ID that triggered the event. Thread events return the owning session ID; test events return the endpoint ID being tested.

**type** `string`  |  Event type

`data.type`

Webhook event type. For supported values and trigger conditions, see [Webhook event structure reference](webhook-events-reference.md).

**file_path** `string`  |  File path

`data.file_path`

The full file path under the outputs directory in the sandbox, starting with `/mnt/session/outputs/`. This parameter is returned only for output file events.

**sandbox_instance_id** `string`  |  Sandbox instance ID

`data.sandbox_instance_id`

The instance ID of the shared sandbox instance file, mutually exclusive with `session_id`. This parameter is returned only for output file events.

**session_id** `string`  |  Session ID

`data.session_id`

The session ID of the regular session file, mutually exclusive with `sandbox_instance_id`. This parameter is returned only for output file events.

**session_thread_id** `string`  |  Thread ID.

`data.session_thread_id`

The session thread ID whose status changed. This parameter is returned only for thread status events.

**vault_id** `string`  |  Vault ID

`data.vault_id`

The vault ID that the credential belongs to. This parameter is returned only for vault credential events.

**id** `string`  |  Event ID

Webhook event ID, starting with `whe-`. This value is the same as the `webhook-id` request header in the callback request.

**type** `string`  |  Object type

Object type, fixed as `event`.

**delivery** `object`  |  Delivery information

Delivery information for this event for the current endpoint. This parameter is returned only by the query API. This parameter is omitted if the delivery record has been cleaned up or was never created.

**status** `string`  |  Delivery status

`delivery.status`

Delivery status.`PENDING` means waiting for delivery, including waiting for the first delivery attempt or a retry; `RUNNING` means delivery is in progress; `SUCCEEDED` means delivery succeeded; `FAILED` means delivery failed eventually; `CANCELED` means delivery that has not started or is waiting for retry is canceled when the endpoint is disabled or the subscribed event type is removed; `EXPIRED` means delivery did not complete within the 24\-hour delivery window.

**attempt_count** `integer`  |  Attempt count

`delivery.attempt_count`

Number of delivery attempts made to the callback URL.

**created_at** `string`  |  Delivery creation time

`delivery.created_at`

Time when the delivery record was created, in RFC 3339 format.

**finished_at** `string`  |  Delivery completion time

`delivery.finished_at`

Time when the delivery completed (succeeded, ultimately failed, was canceled, or expired), in RFC 3339 format. `null` is returned if the delivery has not completed.

**last_error_code** `string`  |  Latest failure error code

`delivery.last_error_code`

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
