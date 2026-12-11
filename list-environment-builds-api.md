# Query environment build history

`GET https://ark.ap-southeast.bytepluses.com/api/v3/environments/{environment_id}/builds`

Query the build history of a custom environment or preset environment under the current account and project, sorted by build time in descending order. Pass a custom environment ID or preset environment ID to `environment_id`. When you pass a preset environment ID, the build history of that preset environment is returned.

> **Tip**

* > Omit `before` for the first query, and pass back the `next_cursor` returned on the previous page for subsequent queries.

* > The last page omits `next_cursor`.

* > If `limit` is omitted, the default value 20 is used. The range is 1 to 100.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Path parameters

**environment_id** `string` `Required`  |  Environment or template ID

A custom environment ID starting with `env-` or a preset environment ID starting with `env_preset_`. When you pass a preset environment ID, the build history of that preset environment is returned.

### Query parameters

> Passed as URL query string.

**before** `string`  |  Pagination cursor

Pagination cursor. Omit this parameter for the first query. For subsequent queries, pass `next_cursor` from the previous page's response as is; do not parse or modify it. When the response does not contain `next_cursor`, there are no more results.

**limit** `integer` `Default 20`  |  Items per page

The number of items returned per page in a paginated query.

**Range**: `[1, 100]`

## Response parameters

**items** `object[]`  |  Build record list

The list of build records on the current page. An empty array is returned if there are no results.

**config_hash** `string`  |  Configuration hash

`items.config_hash`

Hash value of the build configuration.

**created_at** `string`  |  Creation time

`items.created_at`

Build creation time, in RFC 3339 UTC format.

**environment_id** `string`  |  Source ID

`items.environment_id`

Build source ID, which can be a custom environment ID or a preset environment ID.

**id** `string`  |  Build ID

`items.id`

Build ID.

**status** `string`  |  Build status

`items.status`

Build status.`building` indicates that the build has been accepted and is in progress; `succeeded` indicates that the build succeeded; `failed` indicates that the build failed; `expiring` indicates that the build snapshot is being cleaned up; `expired` indicates that the build snapshot has expired.

**completed_at** `string`  |  Completion time

`items.completed_at`

Build completion time, in RFC 3339 UTC format. Not returned if the build is not complete.

**error_code** `string`  |  Error code

`items.error_code`

Error code when the build fails. A common value is `SNAPSHOT_BUILD_FAILED` (snapshot build failed); the server may also pass through error codes returned by the upstream build. This parameter is not returned when the build succeeds or is in progress.

**error_message** `string`  |  Error information

`items.error_message`

Description of the reason for the build failure.

**expires_at** `string`  |  Estimated expiration time

`items.expires_at`

Estimated expiration time of the build snapshot, in RFC 3339 UTC format. Calculated by the server based on the snapshot retention policy; not returned if the start time cannot be determined.

**next_cursor** `string`  |  Next page cursor

Pagination cursor for the next page. An absent or empty string indicates that there are no more results.
