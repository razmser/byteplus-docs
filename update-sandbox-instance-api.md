# Update a sandbox instance

`POST https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/{id}`

Update the mutable parameters of a specified sandbox instance. Omitted parameters retain their original values.

> **Tip**

* > `ttl_seconds` and `expires_at` are mutually exclusive. You can provide only one.

* > The request body must provide at least one updatable parameter. An empty object or empty request body returns 400 `InvalidParameter`.

* > `expires_at` must be in the future and no more than 23.5 hours after the current time.

* > Passing `metadata` fully overwrites existing metadata. The key\-value pairs you pass replace the existing metadata, and passing `{}` clears all metadata.

* > Adjusting the expiration policy or TTL does not resume a paused instance.

* > Updating the network policy does not recreate running processes; for a paused instance, the policy is saved and the instance is not resumed.

* > An instance whose deletion has started cannot be modified.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Path parameters

**id** `string` `Required`  |  Sandbox instance ID

Sandbox instance ID starting with `sbi-`.

### Body parameters

**description** `string`  |  Instance description

Description of the instance purpose.

**expiration_policy** `string`  |  Expiration policy

Update the business expiration policy. If omitted, the current value is retained, the idle timer is not reset, and paused instances are not resumed. An instance whose deletion has started cannot be modified.

Valid values:

* `pause`: Pauses the instance and preserves the disk.

* `delete`: Deletes the instance and files.

**expires_at** `string`  |  Expiration time

The instance expiration time, in UTC using RFC 3339 format. Mutually exclusive with `ttl_seconds`. You can provide only one.

**metadata** `object`  |  Custom metadata

Custom metadata passed as string key\-value pairs. When provided, it overwrites the entire existing `metadata`; if omitted, it remains unchanged; if you pass an empty object `{}`, all key\-value pairs are cleared.

**name** `string`  |  Instance name

The new instance name.

**networking** `object`  |  Network policy

Update the instance network policy without recreating running processes. For a paused instance, the policy is saved and the instance is not resumed.

**type** `string` `Required`  |  Outbound network policy type

`networking.type`

Outbound network access mode.`unrestricted` allows access to all external networks; `limited` allows access only to the domain names required for platform operation, the domain names in `allowed_hosts`, and the software repository domain names added after `allow_package_managers` is enabled.

Valid values:

* `unrestricted`: It means that the targets to visit are not restricted, but the platform's general security blocking policies still apply.

* `limited`: Allows access only to explicitly configured domain names and network rules required for platform operation.

**allow_package_managers** `boolean`  |  Allow package managers

`networking.allow_package_managers`

Whether access to package manager repositories (pip, npm, apt and so on) is allowed in limited outbound mode.

**allowed_hosts** `string[]`  |  Allowed domains

`networking.allowed_hosts`

The list of external domain names that the sandbox is allowed to directly access in limited outbound mode.

> **Tip**

> Each item must be a domain name and may include a leftmost wildcard (for example, `*.example.com`). Do not enter a protocol prefix, port, or path, and do not enter an IP address directly (for example, `192.0.2.1`).

**ttl_seconds** `integer`  |  Idle timeout

The number of seconds of continuous inactivity after there are no active sessions. After this duration is reached, the instance is handled according to `expiration_policy`: `pause` pauses the instance and preserves the disk, and `delete` deletes the instance and shared files. Mutually exclusive with `expires_at`. You can provide only one. Range: 60 to 604800. If omitted, the current value is retained. After this duration is reached, the instance is handled according to `expiration_policy`. Range: 60 to 604800. If omitted, the current value is retained. After this duration is reached, the instance is handled according to `expiration_policy`.

**Range**: `[60, 604800]`

## Response parameters

**config_snapshot** `object`  |  Configuration snapshot

The configuration snapshot frozen at creation. Subsequent template changes do not affect existing instances.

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

The mount configuration currently in effect for the sandbox instance. An empty list indicates that no customer TOS is mounted.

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

The time when the instance was created in UTC using RFC 3339 format.

**environment_id** `string`  |  Environment ID

The source environment ID. The corresponding ID is populated when created from an environment. This is an empty string when the instance is created from a template.

**expires_at** `string`  |  Expiration time

The instance expiration time, in UTC using RFC 3339 format. After expiration, the instance is handled according to `expiration_policy`: `pause` pauses the instance and preserves the disk, and `delete` deletes the instance and shared files.

**id** `string`  |  Instance ID

The instance ID in the format of a string starting with `sbi-`.

**max_expires_at** `string`  |  Maximum expiration time

The latest time to which the instance can be extended in UTC using RFC 3339 format.

**name** `string`  |  Instance name

The instance name specified at creation. It must be unique among non\-deleted instances under the same account and project; after deletion, the name can be reused.

**runtime_status** `string`  |  Run status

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

The instance lifecycle status. Valid values: `restoring`, `creating`, `ready`, `error`, `deleting`, `deleted`.

**ttl_seconds** `integer`  |  Idle timeout

The number of seconds of continuous inactivity after there are no active sessions. After this duration is reached, the instance is handled according to `expiration_policy`: `pause` pauses the instance and preserves the disk, and `delete` deletes the instance and shared files.

**type** `string`  |  Object type

The type identifier of the response object fixed as `sandbox_instance`.

**updated_at** `string`  |  Update time

The time when the instance was last updated in UTC using RFC 3339 format.

**description** `string`  |  Instance description

The purpose of the instance.

**error** `object`  |  Error information

The reason for failures during asynchronous instance creation, running, or cleanup.`null` is returned when there is no error.

**code** `string`  |  Error code

`error.code`

Error code that identifies the failure reason, for example, `InternalServiceError`.

**message** `string`  |  Error information

`error.message`

Error details.

**expiration_policy** `string`  |  Expiration policy

The action to take after the business TTL expires.

Valid values:

* `pause`: Pauses the instance and preserves the disk.

* `delete`: Deletes the instance and files.

**metadata** `object`  |  Custom metadata

Custom metadata returned as string key\-value pairs.

**pause_reason** `string`  |  Pause reason

Pause reason. Returned only when the instance is pausing or paused. Valid values: `manual` (manual pause), `ttl` (automatic pause due to timeout), and `platform` (platform\-triggered).

**runtime** `string`  |  Runtime type

The sandbox runtime type. Valid values:

* `loop` (default): A sandbox instance of the platform's built\-in engine, corresponding to the general agent.

* `codex`: A sandbox instance for Codex Agent.

* `dsh`: A sandbox instance for DeepSeek Harness Agent.

This parameter may not be returned for legacy instances whose runtime type was not recorded.

**template_id** `string`  |  Template ID

The source template ID. The corresponding ID is returned when the instance is created from a template.

**template_version** `string`  |  Template version

The frozen template version number.
