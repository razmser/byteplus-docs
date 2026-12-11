# Create a sandbox snapshot

`POST https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_snapshots`

Create an independent snapshot. When created from a sandbox instance, it saves the instance disk and platform uploads/outputs content; when an environment configuration ID is provided, the platform builds the snapshot based on that environment configuration. A snapshot is an independent resource that does not depend on a business session. You can create a new instance by using [Restore an instance from a snapshot](restore-sandbox-snapshot-api.md).

> **Tip**

* > `sandbox_instance_id` and `environment_id` are mutually exclusive. You must provide exactly one of them.

* > When creating a snapshot from a sandbox instance, the source instance must be in the `ready` status. If the instance is paused, 409 `Conflict` is returned.

* > External TOS content is not copied. Only the mount declarations are frozen, and authorization is performed again during restore.

* > Business processes and network connections are not covered by the restore guarantee.

* > A real snapshot is created even if the template does not have any packages installed.

* > `Idempotency-Key` guarantees idempotency. Retries with the same idempotency key and parameters do not create duplicate snapshots.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Header parameters

> Passed in HTTP request headers.

**Idempotency\-Key** `string` `Required`  |  Idempotency key

Idempotency key, which ensures repeated requests do not create multiple snapshots. The key must be 1 to 128 characters long and can contain only printable ASCII characters.

### Body parameters

**name** `string` `Required`  |  Snapshot name

The snapshot name specified when the snapshot is created. It is used to identify the snapshot.

> **Tip**

> It must be 3 to 64 characters long, start with a lowercase letter or digit, and contain only lowercase letters, digits, `-`, `_`, and `.`.

**environment_id** `string`  |  Environment configuration source

The custom cloud environment ID starting with `env-` used as the environment source. Mutually exclusive with `sandbox_instance_id`.

> **Tip**

> It must be an unarchived cloud\-hosted environment in the current project. Preset environment IDs starting with `env_preset_` are not supported.

**sandbox_instance_id** `string`  |  Sandbox instance ID

Existing sandbox instance ID starting with `sbi-`. Mutually exclusive with `environment_id`.

## Response parameters

**config_snapshot** `object`  |  Configuration snapshot

The configuration snapshot frozen in the snapshot.

**type** `string`  |  Environment type

`config_snapshot.type`

Runtime environment type. Sandbox instances are fixed as `cloud`.

**build_script** `string`  |  Build script

`config_snapshot.build_script`

Build script executed after dependency package installation. An empty string clears the value.

**env** `object`  |  Environment variable

`config_snapshot.env`

Environment variables injected when the container starts, in key\-value pair format. The key cannot be empty and cannot contain `=` or NUL.

**mounts** `object[]`  |  Mount configuration

`config_snapshot.mounts`

The currently effective mount specifications for the standalone instance. An empty list indicates that no customer TOS is mounted.

**access** `string`  |  Access permissions

`config_snapshot.mounts.access`

Mount access permissions.`read_only` means read\-only inside the container, and `read_write` means readable and writable inside the container.

**bucket** `string`  |  Bucket

`config_snapshot.mounts.bucket`

TOS bucket name. It must be 3 to 63 characters long, contain only lowercase letters, digits, and hyphens, start and end with a letter or digit, and match the instance access region.

**mount_id** `string`  |  Mount ID

`config_snapshot.mounts.mount_id`

The mount ID is used to identify the mount configuration within an instance and distinguish between multiple mounts. It must be 1 to 64 characters long, can contain letters, digits, underscores, and hyphens, and must start with a letter or digit.

**mount_path** `string`  |  Mount path

`config_snapshot.mounts.mount_path`

The mount path inside the container. It must be a standard absolute directory path, for example, `/mnt/data`. It cannot contain `..`, `//`, or invisible characters such as line breaks.

**prefix** `string`  |  Prefix

`config_snapshot.mounts.prefix`

The mount object prefix. It must be a relative directory and cannot contain backslashes, invisible characters such as line breaks, empty path segments, or `.` or `..` path segments. If it does not end with `/`, the server automatically appends it.

**region** `string`  |  Region

`config_snapshot.mounts.region`

TOS region, for example, `ap-southeast-1`. It must match the instance access region.

**type** `string`  |  Mount type

`config_snapshot.mounts.type`

Mount type. Fixed as `tos`; can be omitted.

**networking** `object`  |  Outbound network policy

`config_snapshot.networking`

Outbound network policy configuration.

**type** `string`  |  Outbound network policy type

`config_snapshot.networking.type`

Outbound network access mode.`unrestricted` allows access to all external networks; `limited` allows access only to the domain names required for platform operation, the domain names in `allowed_hosts`, and the software repository domain names added after `allow_package_managers` is enabled.

Valid values:

* `unrestricted`: It means that the targets to visit are not restricted, but the platform's general security blocking policies still apply.

* `limited`: Allows access only to explicitly configured domain names and network rules required for platform operation.

**allow_package_managers** `boolean`  |  Allow package managers

`config_snapshot.networking.allow_package_managers`

Whether access to package manager repositories (pip, npm, apt and so on) is allowed in limited outbound mode.

**allowed_hosts** `string[]`  |  Allowed domains

`config_snapshot.networking.allowed_hosts`

The list of external domain names that the sandbox is allowed to directly access in limited outbound mode.

> **Tip**

> Each item must be a domain name and may include a leftmost wildcard (for example, `*.example.com`). Do not enter a protocol prefix, port, or path, and do not enter an IP address directly (for example, `192.0.2.1`).

**packages** `object`  |  Dependency packages

`config_snapshot.packages`

Dependency packages preinstalled at startup. Package managers such as pip, apt, npm, cargo, gem, and go are supported.

**apt** `string[]`  |  apt package

`config_snapshot.packages.apt`

List of system packages installed through apt.

**cargo** `string[]`  |  cargo packages

`config_snapshot.packages.cargo`

List of Rust packages installed through cargo.

**gem** `string[]`  |  gem packages

`config_snapshot.packages.gem`

List of Ruby packages installed through gem.

**go** `string[]`  |  Go packages

`config_snapshot.packages.go`

List of Go packages installed through go install.

**npm** `string[]`  |  npm packages

`config_snapshot.packages.npm`

List of Node.js packages installed through npm.

**pip** `string[]`  |  pip package

`config_snapshot.packages.pip`

List of Python packages installed through pip. Specify versions according to package manager semantics, for example, `requests==2.31.0`. If no version is specified, the latest version is installed.

**type** `string`  |  Configuration type

`config_snapshot.packages.type`

Fixed as `packages`, indicating dependency package configuration.

**spec** `string`  |  Runtime specification

`config_snapshot.spec`

Frozen runtime specifications, such as `1x`, `2x`, `4x`, and `8x`.

Valid values:

* `1x`, `2x`, `4x`, and `8x`: correspond to 2, 4, 8, and 16 vCPUs, respectively. Each vCPU is paired with 2 GiB of memory.

**template_id** `string`  |  Template ID

`config_snapshot.template_id`

Image category. Valid values are `base` and `browser`. It is not an `env_preset_*` source template ID.

**tos** `object`  |  Artifact storage

`config_snapshot.tos`

Artifact storage configuration. If omitted, ModelArk default storage is used, and files in the default storage are temporarily retained according to the platform TTL.

**bucket** `string`  |  Bucket

`config_snapshot.tos.bucket`

The TOS bucket name can be up to 63 characters long.

**prefix** `string`  |  Prefix

`config_snapshot.tos.prefix`

Object prefix, up to 512 characters long. Artifacts are written to `{prefix}outputs/{env-id}/{session-id}/`.

**created_at** `string`  |  Creation time

The time when the snapshot was created in UTC using RFC 3339 format.

**expires_at** `string`  |  Expiration time

The snapshot expiration time in UTC using RFC 3339 format. Retained for 180 days from creation by default.

**id** `string`  |  Snapshot ID

The snapshot ID is a string that starts with `sbs-`. You can obtain it from the response to creating a snapshot or listing snapshots.

**name** `string`  |  Snapshot name

The snapshot name specified when the snapshot is created. It is used to identify the snapshot.

**status** `string`  |  Snapshot status

Snapshot status. Valid values: `creating`, `ready`, `failed`, `deleting`, `expired`, `deleted`.

**type** `string`  |  Resource type.

Resource type fixed as `sandbox_snapshot`.

**updated_at** `string`  |  Update time

The time when the snapshot was last updated in UTC using RFC 3339 format.

**environment_id** `string`  |  Environment configuration source

The custom cloud environment ID starting with `env-` used as the environment source. Mutually exclusive with `sandbox_instance_id`.

**error** `object`  |  Error information

The reason why snapshot creation failed. Returned when snapshot creation fails. It is still returned when a failed snapshot enters the `deleting` or `expired` status.

**code** `string`  |  Error code

`error.code`

Error code that identifies the failure reason, for example, `InternalServiceError`.

**message** `string`  |  Error information

`error.message`

Error details.

**sandbox_instance_id** `string`  |  Sandbox instance ID

The sandbox instance ID from which the snapshot was created. Mutually exclusive with `environment_id`.
