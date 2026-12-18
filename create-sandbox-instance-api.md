# Create a standalone sandbox instance

`POST https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances`

Create a sandbox instance from an environment. Each instance has an independent runtime environment, file system, and lifecycle, and does not depend on a business session. After creation succeeds, the instance ID is returned. It starts with `sbi-` and can be used to bind a session to the sandbox instance.

The lifecycle of a sandbox instance is controlled by `ttl_seconds` and `expiration_policy`: After the specified duration of continuous inactivity with no active sessions is reached, `pause` pauses the instance and preserves the disk, and `delete` deletes the instance and shared files.

> **Tip**

* > When creating an instance, you must provide either `environment_id` or `template_id`. They are mutually exclusive, and you must provide exactly one of them.

* > For new integrations, we recommend using `environment_id`. You can view the preset environment ID on the [Environments](https://ai.byteplus.com/ark/region:ap-southeast-1/managed-agents/environments) page (Environment \> Preset environments tab) in the console.

* > You can use `config_overrides` to override the source environment's environment variables, network policy, runtime specifications, and mount configuration during creation.

* > A sandbox binding is fixed when the session is created. Existing sessions cannot switch to another sandbox instance. To bind a sandbox, specify it when [creating the session](create-session-api.md).

* > The `Idempotency-Key` in the create request ensures idempotency. Reusing the same idempotency key returns the instance created by the first request and does not create another one. If you use the same idempotency key but pass different request parameters, the server returns 409 `Conflict`.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Header parameters

> Passed in HTTP request headers.

**Idempotency\-Key** `string` `Required`  |  Idempotency key

Idempotency key, which ensures repeated requests do not create multiple instances. The key must be 1 to 128 characters long and can contain only printable ASCII characters, from space to `~`.

### Body parameters

**name** `string` `Required`  |  Instance name

The instance name, used to identify and manage the sandbox instance in the current project.

**config_overrides** `object`  |  Configuration overrides

Optional override configuration used during creation. You can adjust environment variables, network policies, runtime specifications, and customer mounts during creation without modifying the source template.

**env** `object`  |  Environment variable overrides

`config_overrides.env`

Overridden environment variables. If omitted, the template values are inherited. `{}` clears all environment variables.

**mounts** `object[]`  |  Mount override

`config_overrides.mounts`

Customer mount configuration, up to 5 entries. When provided, it fully replaces the template mounts.

**access** `string` `Required`  |  Access permissions

`config_overrides.mounts.access`

Mount access permissions.`read_only` means read\-only inside the container, and `read_write` means readable and writable inside the container.

**bucket** `string` `Required`  |  Bucket

`config_overrides.mounts.bucket`

TOS bucket name. It must be 3 to 63 characters long, contain only lowercase letters, digits, and hyphens, start and end with a letter or digit, and match the instance access region.

**mount_id** `string` `Required`  |  Mount ID

`config_overrides.mounts.mount_id`

The mount ID is used to identify the mount configuration within an instance and distinguish between multiple mounts. It must be 1 to 64 characters long, can contain letters, digits, underscores, and hyphens, and must start with a letter or digit.

**mount_path** `string` `Required`  |  Mount path

`config_overrides.mounts.mount_path`

The mount path inside the container. It must be a standard absolute directory path, for example, `/mnt/data`. It cannot contain `..`, `//`, or invisible characters such as line breaks.

**region** `string` `Required`  |  Region

`config_overrides.mounts.region`

TOS region, for example, `ap-southeast-1`. It must match the instance access region.

**prefix** `string`  |  Prefix

`config_overrides.mounts.prefix`

The mount object prefix. It must be a relative directory and cannot contain backslashes, invisible characters such as line breaks, empty path segments, or `.` or `..` path segments. If this parameter is omitted, the bucket root directory is mounted. If it does not end with `/`, the server automatically appends it.

**type** `string`  |  Mount type

`config_overrides.mounts.type`

Mount type. Fixed as `tos`; can be omitted.

**networking** `object`  |  Outbound network policy override

`config_overrides.networking`

Overridden outbound network policy. When provided, it fully replaces the template configuration.

**type** `string` `Required`  |  Outbound network policy type

`config_overrides.networking.type`

Outbound network access mode.`unrestricted` allows access to all external networks; `limited` allows access only to the domain names required for platform operation, the domain names in `allowed_hosts`, and the software repository domain names added after `allow_package_managers` is enabled.

Valid values:

* `unrestricted`: It means that the targets to visit are not restricted, but the platform's general security blocking policies still apply.

* `limited`: Allows access only to explicitly configured domain names and network rules required for platform operation.

**allow_package_managers** `boolean`  |  Allow package managers

`config_overrides.networking.allow_package_managers`

Whether access to package manager repositories (pip, npm, apt and so on) is allowed in limited outbound mode.

**allowed_hosts** `string[]`  |  Allowed domains

`config_overrides.networking.allowed_hosts`

The list of external domain names that the sandbox is allowed to directly access in limited outbound mode.

> **Tip**

> Each item must be a domain name and may include a leftmost wildcard (for example, `*.example.com`). Do not enter a protocol prefix, port, or path, and do not enter an IP address directly (for example, `192.0.2.1`).

**spec** `string`  |  Specification override

`config_overrides.spec`

Runtime specification override. Valid values: `1x`, `2x`, `4x`, and `8x`.

Valid values:

* `1x`, `2x`, `4x`, and `8x`: correspond to 2, 4, 8, and 16 vCPUs, respectively. Each vCPU is paired with 2 GiB of memory.

**description** `string`  |  Instance description

Description of the instance purpose.

**environment_id** `string`  |  Environment ID

The source environment ID. It can be a custom environment (starting with `env-`) or a preset environment (for example, starting with `env_preset_`). Mutually exclusive with `template_id`. You must provide exactly one of them.

**expiration_policy** `string` `Default pause`  |  Expiration policy

The action to take after the business TTL expires. Shared sandbox instances created with `template_id` support only `pause`.

Valid values:

* `pause` (default): Pauses the instance and preserves the disk.

* `delete`: Deletes the instance and files.

**metadata** `object`  |  Custom metadata

Custom metadata, passed as string key\-value pairs to help associate and manage resources.

**runtime** `string`  |  Runtime type

The sandbox runtime type. Valid values:

* `loop` (default): A sandbox instance of the platform's built\-in engine, corresponding to the general agent.

* `codex`: A sandbox instance for Codex Agent.

* `dsh`: A sandbox instance for DeepSeek Harness Agent.

Select a value based on the agent type of the agent. The session bound to the instance must match the agent type of the agent. If omitted, the default is `loop`.

**template_id** `string`  |  Template ID

Template ID starting with `env_preset_`. You can view it in the console. Mutually exclusive with `environment_id`. You must provide exactly one of them.

**template_version** `string`  |  Template version

The template version number. Use it only with `template_id`. If this parameter is omitted, the latest current version is frozen.

**ttl_seconds** `integer`  |  Idle timeout

The number of seconds of continuous inactivity after there are no active sessions. After this duration is reached, the instance is handled according to `expiration_policy`: `pause` pauses the instance and preserves the disk, and `delete` deletes the instance and shared files. If this parameter is omitted, the default is 86400 (24 hours). The range is 60 to 604800 (1 minute to 7 days).

**Range**: `[60, 604800]`

## Response parameters

**config_snapshot** `object`  |  Configuration snapshot

The configuration snapshot frozen at creation. Subsequent changes to the source environment do not affect existing instances.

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

**region** `string`  |  Region

`config_snapshot.mounts.region`

TOS region, for example, `ap-southeast-1`. It must match the instance access region.

**prefix** `string`  |  Prefix

`config_snapshot.mounts.prefix`

The mount object prefix. It must be a relative directory and cannot contain backslashes, invisible characters such as line breaks, empty path segments, or `.` or `..` path segments. If this parameter is omitted, the bucket root directory is mounted. If it does not end with `/`, the server automatically appends it.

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

The source environment ID. When created with `environment_id`, this is that ID; when created with `template_id`, it may be an empty string.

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

The type identifier of the response object is fixed as `sandbox_instance` and is used to distinguish response bodies for different resource types in the Ark API.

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

**expiration_policy** `string` `Default pause`  |  Expiration policy

The action to take after the business TTL expires.

Valid values:

* `pause` (default): Pauses the instance and preserves the disk.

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

The source template ID. When the instance is created with `template_id`, the corresponding ID is returned; when the instance is created by referencing a preset environment with `environment_id`, the corresponding source template ID is returned.

**template_version** `string`  |  Template version

The template version number. When the instance is created by referencing a preset environment with `environment_id`, the corresponding template version is returned.
