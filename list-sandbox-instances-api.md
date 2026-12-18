# List sandbox instances

`GET https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances`

List sandbox instances in the current account and project, sorted by creation time in descending order. Supports filtering by status and paginated queries. The query operation does not affect instance runtime status. Paused instances still appear in the list.

> **Tip**

* > When `status` is empty, instances in all statuses are returned.

* > The query does not resume paused instances. It only returns the current snapshot.

* > Pagination uses the `next_page` cursor returned by the server, which is bound to the current account, project, and filter conditions.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Query parameters

> Passed as URL query string.

**instance_name** `string`  |  Instance name

Filter by an instance name substring. If this parameter is omitted or left empty, no filtering is applied. If passed together with `sandbox_id`, the intersection is returned.

**limit** `integer` `Default 20`  |  Items per page

The number of items returned per page in a paginated query.

**Range**: `[1, 100]`

**page** `string`  |  Pagination cursor

Pagination cursor. Omit this parameter for the first query. For subsequent queries, pass `next_page` from the previous page's response as is; do not parse or modify it. An empty `next_page` string indicates that there are no more results.

**sandbox_id** `string`  |  Instance ID

Filter by an instance ID substring. For example, passing `sbi-abc` can match `sbi-abc123def456`. You can use it together with `instance_name`.

**status** `string`  |  Lifecycle status

Filter by lifecycle status. Supported values: `restoring`, `creating`, `ready`, `error`, `deleting`, and `deleted`. An empty value indicates that all instances are returned.

Valid values:

* `restoring`: The instance is being restored.

* `creating`

* `ready`

* `error`: The instance is in an error state.

* `deleting`

* `deleted`

## Response parameters

**data** `object[]`  |  Instance list

The list of sandbox instances on the current page. An empty array is returned if there are no results. Each element contains the complete information of a sandbox instance.

**config_snapshot** `object`  |  Configuration snapshot

`data.config_snapshot`

The configuration snapshot frozen at creation. Subsequent template changes do not affect existing instances.

**type** `string`  |  Environment type

`data.config_snapshot.type`

Runtime environment type. Sandbox instances are fixed as `cloud`.

**build_script** `string`  |  Build script

`data.config_snapshot.build_script`

Build script executed after dependency package installation. An empty string clears the value.

**env** `object`  |  Environment variable

`data.config_snapshot.env`

Environment variables injected when the container starts, in key\-value pair format. The key cannot be empty and cannot contain `=` or NUL.

**mounts** `object[]`  |  Mount configuration

`data.config_snapshot.mounts`

The mount configuration currently in effect for the sandbox instance. An empty list indicates that no customer TOS is mounted.

**access** `string`  |  Access permissions

`data.config_snapshot.mounts.access`

Mount access permissions.`read_only` means read\-only inside the container, and `read_write` means readable and writable inside the container.

**bucket** `string`  |  Bucket

`data.config_snapshot.mounts.bucket`

TOS bucket name. It must be 3 to 63 characters long, contain only lowercase letters, digits, and hyphens, start and end with a letter or digit, and match the instance access region.

**mount_id** `string`  |  Mount ID

`data.config_snapshot.mounts.mount_id`

The mount ID is used to identify the mount configuration within an instance and distinguish between multiple mounts. It must be 1 to 64 characters long, can contain letters, digits, underscores, and hyphens, and must start with a letter or digit.

**mount_path** `string`  |  Mount path

`data.config_snapshot.mounts.mount_path`

The mount path inside the container. It must be a standard absolute directory path, for example, `/mnt/data`. It cannot contain `..`, `//`, or invisible characters such as line breaks.

**prefix** `string`  |  Prefix

`data.config_snapshot.mounts.prefix`

The mount object prefix. It must be a relative directory and cannot contain backslashes, invisible characters such as line breaks, empty path segments, or `.` or `..` path segments. If it does not end with `/`, the server automatically appends it.

**region** `string`  |  Region

`data.config_snapshot.mounts.region`

TOS region, for example, `ap-southeast-1`. It must match the instance access region.

**type** `string`  |  Mount type

`data.config_snapshot.mounts.type`

Mount type. Fixed as `tos`; can be omitted.

**networking** `object`  |  Outbound network policy

`data.config_snapshot.networking`

Outbound network policy configuration.

**type** `string`  |  Outbound network policy type

`data.config_snapshot.networking.type`

Outbound network access mode.`unrestricted` allows access to all external networks; `limited` allows access only to the domain names required for platform operation, the domain names in `allowed_hosts`, and the software repository domain names added after `allow_package_managers` is enabled.

Valid values:

* `unrestricted`: It means that the targets to visit are not restricted, but the platform's general security blocking policies still apply.

* `limited`: Allows access only to explicitly configured domain names and network rules required for platform operation.

**allow_package_managers** `boolean`  |  Allow package managers

`data.config_snapshot.networking.allow_package_managers`

Whether access to package manager repositories (pip, npm, apt and so on) is allowed in limited outbound mode.

**allowed_hosts** `string[]`  |  Allowed domains

`data.config_snapshot.networking.allowed_hosts`

The list of external domain names that the sandbox is allowed to directly access in limited outbound mode.

> **Tip**

> Each item must be a domain name and may include a leftmost wildcard (for example, `*.example.com`). Do not enter a protocol prefix, port, or path, and do not enter an IP address directly (for example, `192.0.2.1`).

**packages** `object`  |  Dependency packages

`data.config_snapshot.packages`

Dependency packages preinstalled at startup. Package managers such as pip, apt, npm, cargo, gem, and go are supported.

**apt** `string[]`  |  apt package

`data.config_snapshot.packages.apt`

List of system packages installed through apt.

**cargo** `string[]`  |  cargo packages

`data.config_snapshot.packages.cargo`

List of Rust packages installed through cargo.

**gem** `string[]`  |  gem packages

`data.config_snapshot.packages.gem`

List of Ruby packages installed through gem.

**go** `string[]`  |  Go packages

`data.config_snapshot.packages.go`

List of Go packages installed through go install.

**npm** `string[]`  |  npm packages

`data.config_snapshot.packages.npm`

List of Node.js packages installed through npm.

**pip** `string[]`  |  pip package

`data.config_snapshot.packages.pip`

List of Python packages installed through pip. Specify versions according to package manager semantics, for example, `requests==2.31.0`. If no version is specified, the latest version is installed.

**type** `string`  |  Configuration type

`data.config_snapshot.packages.type`

Fixed as `packages`, indicating dependency package configuration.

**spec** `string`  |  Runtime specification

`data.config_snapshot.spec`

Frozen runtime specifications, such as `1x`, `2x`, `4x`, and `8x`.

Valid values:

* `1x`, `2x`, `4x`, and `8x`: correspond to 2, 4, 8, and 16 vCPUs, respectively. Each vCPU is paired with 2 GiB of memory.

**template_id** `string`  |  Template ID

`data.config_snapshot.template_id`

Image category. Valid values are `base` and `browser`. It is not an `env_preset_*` source template ID.

**tos** `object`  |  Artifact storage

`data.config_snapshot.tos`

Artifact storage configuration. If omitted, ModelArk default storage is used, and files in the default storage are temporarily retained according to the platform TTL.

**bucket** `string`  |  Bucket

`data.config_snapshot.tos.bucket`

The TOS bucket name can be up to 63 characters long.

**prefix** `string`  |  Prefix

`data.config_snapshot.tos.prefix`

Object prefix, up to 512 characters long. Artifacts are written to `{prefix}outputs/{env-id}/{session-id}/`.

**created_at** `string`  |  Creation time

`data.created_at`

The time when the instance was created in UTC using RFC 3339 format.

**environment_id** `string`  |  Environment ID

`data.environment_id`

The source environment ID. The corresponding ID is populated when created from an environment. This is an empty string when the instance is created from a template.

**expires_at** `string`  |  Expiration time

`data.expires_at`

The instance expiration time, in UTC using RFC 3339 format. After expiration, the instance is handled according to `expiration_policy`: `pause` pauses the instance and preserves the disk, and `delete` deletes the instance and shared files.

**id** `string`  |  Instance ID

`data.id`

The instance ID in the format of a string starting with `sbi-`.

**max_expires_at** `string`  |  Maximum expiration time

`data.max_expires_at`

The latest time to which the instance can be extended in UTC using RFC 3339 format.

**name** `string`  |  Instance name

`data.name`

The instance name specified at creation. It must be unique among non\-deleted instances under the same account and project; after deletion, the name can be reused.

**runtime_status** `string`  |  Run status

`data.runtime_status`

Physical runtime status. Valid values:

* `initializing`: The instance is initializing and is not ready yet.

* `running`: The instance is running normally.

* `pausing`: The pause operation is in progress.

* `paused`: The instance is paused and does not consume runtime resources.

* `resuming`: The resume operation is in progress.

* `failed`: A runtime exception occurred.

* `deleting`: The delete operation is in progress.

* `deleted`

**status** `string`  |  Lifecycle status

`data.status`

The instance lifecycle status. Valid values: `restoring`, `creating`, `ready`, `error`, `deleting`, `deleted`.

**ttl_seconds** `integer`  |  Idle timeout

`data.ttl_seconds`

The number of seconds of continuous inactivity after there are no active sessions. After this duration is reached, the instance is handled according to `expiration_policy`: `pause` pauses the instance and preserves the disk, and `delete` deletes the instance and shared files.

**type** `string`  |  Object type

`data.type`

The type identifier of the response object fixed as `sandbox_instance`.

**updated_at** `string`  |  Update time

`data.updated_at`

The time when the instance was last updated in UTC using RFC 3339 format.

**description** `string`  |  Instance description

`data.description`

The purpose of the instance.

**error** `object`  |  Error information

`data.error`

The reason for failures during asynchronous instance creation, running, or cleanup.`null` is returned when there is no error.

**code** `string`  |  Error code

`data.error.code`

Error code that identifies the failure reason, for example, `InternalServiceError`.

**message** `string`  |  Error information

`data.error.message`

Error details.

**expiration_policy** `string`  |  Expiration policy

`data.expiration_policy`

The action to take after the business TTL expires.

Valid values:

* `pause`: Pauses the instance and preserves the disk.

* `delete`: Deletes the instance and files.

**metadata** `object`  |  Custom metadata

`data.metadata`

Custom metadata returned as string key\-value pairs.

**pause_reason** `string`  |  Pause reason

`data.pause_reason`

Pause reason. Returned only when the instance is pausing or paused. Valid values: `manual` (manual pause), `ttl` (automatic pause due to timeout), and `platform` (platform\-triggered).

**runtime** `string`  |  Runtime type

`data.runtime`

The sandbox runtime type. Valid values:

* `loop` (default): A sandbox instance of the platform's built\-in engine, corresponding to the general agent.

* `codex`: A sandbox instance for Codex Agent.

* `dsh`: A sandbox instance for DeepSeek Harness Agent.

This parameter may not be returned for legacy instances whose runtime type was not recorded.

**template_id** `string`  |  Template ID

`data.template_id`

The source template ID. The corresponding ID is returned when the instance is created from a template.

**template_version** `string`  |  Template version

`data.template_version`

The frozen template version number.

**next_page** `string`  |  Next page cursor

Pagination cursor for the next page. An empty string indicates that there are no more results.
