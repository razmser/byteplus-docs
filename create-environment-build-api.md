# Build environment

`POST https://ark.ap-southeast.bytepluses.com/api/v3/environments/{environment_id}/builds`

Asynchronously build a snapshot based on the current custom environment or preset environment configuration.`environment_id` can be an environment ID starting with `env-` or a preset environment ID starting with `env_preset_`. When a preset environment ID is passed, the build uses the preset environment's latest published configuration; the build source does not affect subsequent instance creation or environment updates.

> **Tip**

* > When `environment_id` is a preset environment ID, the build uses the preset environment's latest published configuration.

* > `Idempotency-Key` ensures idempotency: The same idempotency key returns the original record, and a new key accepts an independent build.

* > A failure does not roll back the previous successful snapshot.

* > If prebuilding is not supported in a restricted network environment, 400 `InvalidParameter.LimitedNetworkSnapshotUnsupported` is returned.

* > The API returns HTTP 202 to indicate that the build has been accepted. After the request is accepted, track progress by [querying the build history](list-environment-builds-api.md): The status is initially `building`, then changes to `succeeded` or `failed`; `expiring` or `expired` may also appear when the snapshot is cleaned up after expiration.

* > If a build with the same configuration is in progress or an available snapshot already exists, HTTP 409 `SnapshotBuildInProgress` or `SnapshotAlreadyExists` is returned.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Path parameters

**environment_id** `string` `Required`  |  Environment or template ID

A custom environment ID starting with `env-` or a preset environment ID starting with `env_preset_`. When a preset environment ID is passed, the build uses the preset environment configuration.

### Header parameters

> Passed in HTTP request headers.

**Idempotency\-Key** `string` `Required`  |  Idempotency key

Idempotency key, which ensures repeated requests do not create multiple builds. The key must be 1 to 128 characters long and contain only non\-empty characters.

## Response parameters

**config_hash** `string`  |  Configuration hash

Hash value of the build configuration.

**created_at** `string`  |  Creation time

Build creation time, in RFC 3339 UTC format.

**environment_id** `string`  |  Source ID

Build source ID, which can be a custom environment ID or a preset environment ID.

**id** `string`  |  Build ID

Build ID.

**status** `string`  |  Build status

Build status.`building` indicates that the build has been accepted and is in progress; `succeeded` indicates that the build succeeded; `failed` indicates that the build failed; `expiring` indicates that the build snapshot is being cleaned up; `expired` indicates that the build snapshot has expired.

**completed_at** `string`  |  Completion time

Build completion time, in RFC 3339 UTC format. Not returned if the build is not complete.

**error_code** `string`  |  Error code

Error code when the build fails. A common value is `SNAPSHOT_BUILD_FAILED` (snapshot build failed); the server may also pass through error codes returned by the upstream build. This parameter is not returned when the build succeeds or is in progress.

**error_message** `string`  |  Error information

Description of the reason for the build failure.

**expires_at** `string`  |  Estimated expiration time

Estimated expiration time of the build snapshot, in RFC 3339 UTC format. Calculated by the server based on the snapshot retention policy; not returned if the start time cannot be determined.
