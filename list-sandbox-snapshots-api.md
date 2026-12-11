# List sandbox snapshots

`GET https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_snapshots`

Lists standalone snapshots under the current account and project. Supports filtering by status, environment configuration, or sandbox instance, sorted by creation time in descending order.

> **Tip**

* > `environment_id` and `sandbox_instance_id` can be used to filter by environment configuration source or instance source, respectively.

* > Pagination uses the `next_page` cursor returned by the server. Keep the same filters for subsequent pages.

* > If there are no snapshots, an empty array is returned.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Query parameters

> Passed as URL query string.

**environment_id** `string`  |  Environment ID

Filter by environment configuration source.

**limit** `integer` `Default 20`  |  Items per page

The number of items returned per page in a paginated query.

**Range**: `[1, 100]`

**page** `string`  |  Pagination cursor

Pagination cursor. Omit this parameter for the first query. For subsequent queries, pass `next_page` from the previous page's response as is; do not parse or modify it. An empty `next_page` string indicates that there are no more results.

**sandbox_instance_id** `string`  |  Sandbox instance ID

Filter by the sandbox instance ID of the snapshot source (starting with `sbi-`).

**status** `string`  |  Snapshot status

Filter by snapshot status: `creating`, `ready`, `failed`, `deleting`, `expired`, or `deleted`. If this parameter is omitted, all visible statuses are listed.

Valid values:

* `creating`

* `ready`

* `failed`

* `deleting`

* `expired`

* `deleted`

## Response parameters

**data** `object[]`  |  Snapshot list

Snapshot list for the current page. An empty array is returned if there are no results.

**config_snapshot** `object`  |  Configuration snapshot

`data.config_snapshot`

The configuration snapshot frozen in the snapshot.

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

The currently effective mount specifications for the standalone instance. An empty list indicates that no customer TOS is mounted.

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

In limited outbound mode, the list of external domain names that the sandbox can access directly. Each item is a domain name or IP address without a protocol prefix.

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

The time when the snapshot was created in UTC using RFC 3339 format.

**expires_at** `string`  |  Expiration time

`data.expires_at`

The snapshot expiration time in UTC using RFC 3339 format. Retained for 180 days from creation by default.

**id** `string`  |  Snapshot ID

`data.id`

The snapshot ID is a string that starts with `sbs-`. You can obtain it from the response to creating a snapshot or listing snapshots.

**name** `string`  |  Snapshot name

`data.name`

The snapshot name specified when the snapshot is created. It is used to identify the snapshot.

**status** `string`  |  Snapshot status

`data.status`

Snapshot status. Valid values: `creating`, `ready`, `failed`, `deleting`, `expired`, `deleted`.

**type** `string`  |  Resource type.

`data.type`

Resource type fixed as `sandbox_snapshot`.

**updated_at** `string`  |  Update time

`data.updated_at`

The time when the snapshot was last updated in UTC using RFC 3339 format.

**environment_id** `string`  |  Environment configuration source

`data.environment_id`

The custom cloud environment ID starting with `env-` used as the environment source. Mutually exclusive with `sandbox_instance_id`.

**error** `object`  |  Error information

`data.error`

The reason why snapshot creation failed. Returned when snapshot creation fails. It is still returned when a failed snapshot enters the `deleting` or `expired` status.

**code** `string`  |  Error code

`data.error.code`

Error code that identifies the failure reason, for example, `InternalServiceError`.

**message** `string`  |  Error information

`data.error.message`

Error details.

**sandbox_instance_id** `string`  |  Instance source

`data.sandbox_instance_id`

The sandbox instance ID from which the snapshot was created. Mutually exclusive with `environment_id`.

**next_page** `string`  |  Next page cursor

Pagination cursor for the next page. An empty string indicates that there are no more results.
