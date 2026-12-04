# Create environment

`POST https://ark.ap-southeast.bytepluses.com/api/v3/environments`

Create an environment to configure the runtime environment for managed agents. After it is created, you can reference the environment by the returned environment ID when creating a session.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Body parameters

**config** `object` `Required`  |  Environment configuration

Defines the runtime mode and startup configuration of the environment.

> **Tip**

* > When creating a `cloud` environment, you must provide `config.networking` and select `unrestricted` or `limited` in `config.networking.type`.

* > When creating a `cloud` environment, you can configure the environment template, resource specification, dependency packages, prebuild script, environment variables, startup script, and artifact storage.

* > When creating a `self_hosted` environment, provide only `type` in `config`. Do not configure cloud sandbox parameters such as `networking`, `template_id`, `spec`, `packages`, `build_script`, `env`, `setup_script`, or `tos`.

* > The server validates the size of the complete `config`. If the current limit is exceeded, HTTP 400 `InvalidParameter` is returned, and the error message includes the maximum allowed number of bytes.

**type** `string` `Required`  |  Environment type

`config.type`

The runtime mode of the environment.`cloud` means the runtime environment is provided by ModelArk, and `self_hosted` means the runtime environment is provided by the caller.

**build_script** `string`  |  Prebuild script

`config.build_script`

A prebuild script that runs after dependency package installation is complete. It is used to download dependencies, compile projects, or generate files that can be reused by later sessions. The script content must use valid UTF\-8 encoding and cannot contain NUL characters.

> **Tip**

> Applies only to cloud\-hosted environments. If omitted, it defaults to an empty string, and no prebuild script is run.

**env** `object`  |  Environment variable

`config.env`

Environment variables used when the environment runs, passed in as string key\-value pairs consisting of variable names and variable values.

> **Tip**

> It can contain up to 64 key\-value pairs. All keys and values combined cannot exceed 32 KiB. Keys cannot be empty and cannot contain `=` or NUL characters. Values cannot contain NUL characters.

**networking** `object`  |  Outbound network policy

`config.networking`

The outbound network configuration of the environment. Required when creating a `cloud` environment; not required when creating a `self_hosted` environment.

**type** `string` `Required`  |  Outbound network policy type

`config.networking.type`

The outbound network mode of the environment. Options: `unrestricted`, `limited`.

> **Tip**

* > `unrestricted` means outbound destinations are not restricted, but the platform's general security blocking policies still apply.

* > `limited` means access is allowed only to destinations covered by the DNS/IP rules required by the platform, domain names in `allowed_hosts`, and additional package repository domains added when `allow_package_managers` is enabled.

* > `limited` is a fail\-closed policy: if no allowed domains are configured, the sandbox can still start normally, but all external network access is blocked.

**allow_package_managers** `boolean`  |  Allow package managers

`config.networking.allow_package_managers`

Whether access to package manager repositories is allowed in limited outbound mode.

> **Tip**

> When enabled, the platform adds package manager repository domains to the `limited` outbound rules for installing `apt`, `cargo`, `gem`, `go`, `npm`, and `pip` dependencies. When disabled or omitted, dependencies declared in `packages` do not automatically allow access to external package repositories.

> If package manager repository domains are not configured on the platform side, enabling this parameter causes the request to fail.

**allowed_hosts** `string[]`  |  Host allowlist

`config.networking.allowed_hosts`

The list of external domain names that the sandbox is allowed to directly access in limited outbound mode.

> **Tip**

* > Only bare domain names or leftmost wildcard domain names are supported, such as `example.com` and `*.example.com`.

* > URLs, ports, paths, query parameters, IP addresses, and `localhost` are not supported. Middle wildcards and multi\-level wildcards are also not supported.

* > Up to 64 domains are allowed. When omitted or passed as an empty array, no additional external domain names are allowed.

**packages** `object`  |  Dependency package configuration

`config.packages`

The dependency packages to install when creating a cloud environment. After the configuration is complete, sessions created with this environment can use these dependencies directly without running additional installation commands.

> **Tip**

> After leading and trailing whitespace is removed, each dependency package name cannot be empty, cannot contain NUL characters, and cannot start with a hyphen.

**apt** `string[]`  |  apt package

`config.packages.apt`

System packages installed through apt during the environment prebuild phase.

**cargo** `string[]`  |  Cargo packages

`config.packages.cargo`

Rust crates installed through Cargo during the environment prebuild phase.

**gem** `string[]`  |  gem packages

`config.packages.gem`

Ruby packages installed through RubyGems during the environment prebuild phase.

**go** `string[]`  |  Go packages

`config.packages.go`

Module dependencies installed through the Go toolchain during the environment prebuild phase.

**npm** `string[]`  |  npm packages

`config.packages.npm`

Node.js packages installed through npm during the environment prebuild phase.

**pip** `string[]`  |  pip package

`config.packages.pip`

Python packages installed through pip during the environment prebuild phase.

**type** `string`  |  Configuration type

`config.packages.type`

The type identifier of the dependency package configuration.

Value is fixed to `packages`.

**setup_script** `string`  |  Startup script

`config.setup_script`

An initialization script that runs during the startup phase of each session sandbox. It is used to prepare directories, short\-lived data, or runtime configuration required for this run. Initialization logic that needs to read environment variables, session files, or other runtime resources should be placed in this script.

**spec** `string` `Default 1x`  |  Resource specification

`config.spec`

The CPU and memory specification used when creating the cloud environment.`1x`, `2x`, `4x`, and `8x` correspond to 2, 4, 8, and 16 vCPUs, respectively. Each vCPU is paired with 2 GiB of memory. If omitted, `1x` is used by default.

**template_id** `string` `Default base`  |  Template ID

`config.template_id`

The logical template ID used when creating a cloud environment: `base` is suitable for general command\-line and code execution tasks; `browser` is suitable for web access, page parsing, and browser automation tasks; if omitted, `base` is used.

**tos** `object`  |  Artifact storage configuration

`config.tos`

Specifies the persistent storage location for agent artifacts.

> **Tip**

* > If `tos` is omitted, agent artifacts are stored in ModelArk default storage. Files in the default storage are retained only temporarily; download them before the platform TTL expires. For long\-term retention, configure your own TOS bucket and manage the object lifecycle yourself.

* > When `tos` is configured, both `bucket` and `prefix` must be provided.

* > `bucket` must be 3 to 63 bytes long. It can contain only lowercase letters, digits, and hyphens, and must start and end with a lowercase letter or digit.

* > `prefix` can be up to 512 bytes long. It must be a relative directory and cannot contain backslashes, control characters, empty path segments, or `.` or `..` path segments.

* > The bucket must be in the same region as the current API access region, and the current project must have read and write permissions.

* > After you configure `tos`, when the platform registers artifacts from the outputs directory, it uses `{prefix}outputs/{env-id}/{session-id}/` as the write prefix for the Files API. The final object path is determined by `tos.object_key` in the Files API response and usually also includes `ark_processed/{file_id}/{file_type}/{filename}`.

* > When you call the Files API directly and pass in `tos[prefix]`, no environment ID or session ID is appended, but the Files API still generates a server\-side processing directory under that prefix. This rule also does not represent the sandbox mount directory for `type: tos` in `resources`.

**bucket** `string`  |  TOS bucket

`config.tos.bucket`

The name of the TOS bucket that stores agent artifacts.

**prefix** `string`  |  Object prefix

`config.tos.prefix`

The base directory prefix for agent artifacts in the TOS bucket. When the platform registers outputs artifacts, it uses `{prefix}outputs/{env-id}/{session-id}/` as the write prefix for the Files API.

The final object path is determined by `tos.object_key` in the Files API response and usually also includes `ark_processed/{file_id}/{file_type}/{filename}`.

**name** `string` `Required`  |  Environment name

The name of the environment, used to identify and manage the environment in the current project.

> **Tip**

> The name must be 3 to 64 characters long. It can contain only lowercase letters, digits, periods, underscores, and hyphens, and must start with a lowercase letter or digit. Names must be unique within the same project.

**description** `string`  |  Environment description

Used to describe the purpose of the environment, up to 300 characters.

**metadata** `object`  |  Custom metadata

Used to record the business attributes of the environment. Pass it in as string key\-value pairs to make it easier to associate and manage resources.

> **Tip**

> It can contain up to 16 key\-value pairs. Keys can be up to 64 characters long, and values can be up to 512 characters long.

**scene** `string` `Default default`  |  Scene tag

The business scene that the environment belongs to. Options: `default`, `dreams`.

## Response parameters

**created_at** `string`  |  Creation time

The time when the environment was created, in UTC using RFC 3339 format.

**id** `string`  |  Environment ID

The environment ID is generated by the server and starts with `env-`.

**name** `string`  |  Environment name

Environment name.

**type** `string`  |  Object type

Object type. Fixed to `environment`.

**updated_at** `string`  |  Update time

The time when the environment was last updated, in UTC using RFC 3339 format.

**archived_at** `string`  |  Archive time

The time when the environment was first archived, in UTC using RFC 3339 format. If the environment has not been archived, this parameter is not returned.

**config** `object`  |  Environment configuration

The currently effective runtime configuration of the environment.

**type** `string`  |  Environment type

`config.type`

The runtime mode of the environment.`cloud` means the runtime environment is provided by ModelArk, and `self_hosted` means the runtime environment is provided by the caller.

**build_script** `string`  |  Prebuild script

`config.build_script`

The prebuild script configured for the environment. It runs after dependency packages are installed.

**env** `object`  |  Environment variable

`config.env`

Environment variables used when the environment runs, returned as string key\-value pairs.

**networking** `object`  |  Outbound network policy

`config.networking`

The currently effective outbound network configuration of the environment. For a `self_hosted` environment, the server always returns `type` fixed as `unrestricted`.

**type** `string`  |  Outbound network policy type

`config.networking.type`

The outbound network mode of the environment. Options: `unrestricted`, `limited`.

> **Tip**

* > `unrestricted` means outbound destinations are not restricted, but the platform's general security blocking policies still apply.

* > `limited` means access is allowed only to destinations covered by the DNS/IP rules required by the platform, domain names in `allowed_hosts`, and additional package repository domains added when `allow_package_managers` is enabled.

* > `limited` is a fail\-closed policy: if no allowed domains are configured, the sandbox can still start normally, but all external network access is blocked.

**allow_package_managers** `boolean`  |  Allow package managers

`config.networking.allow_package_managers`

Whether access to package manager repositories is allowed in limited outbound mode.

> **Tip**

> When enabled, the platform adds package manager repository domains to the `limited` outbound rules for installing `apt`, `cargo`, `gem`, `go`, `npm`, and `pip` dependencies. When disabled or omitted, dependencies declared in `packages` do not automatically allow access to external package repositories.

> If package manager repository domains are not configured on the platform side, enabling this parameter causes the request to fail.

**allowed_hosts** `string[]`  |  Host allowlist

`config.networking.allowed_hosts`

The list of external domain names that the sandbox is allowed to directly access in limited outbound mode.

> **Tip**

* > Only bare domain names or leftmost wildcard domain names are supported, such as `example.com` and `*.example.com`.

* > URLs, ports, paths, query parameters, IP addresses, and `localhost` are not supported. Middle wildcards and multi\-level wildcards are also not supported.

* > Up to 64 domains are allowed. When omitted or passed as an empty array, no additional external domain names are allowed.

**packages** `object`  |  Dependency package configuration

`config.packages`

The dependency packages configured for the environment.

**apt** `string[]`  |  apt package

`config.packages.apt`

System packages installed through apt during the environment prebuild phase.

**cargo** `string[]`  |  Cargo packages

`config.packages.cargo`

Rust crates installed through Cargo during the environment prebuild phase.

**gem** `string[]`  |  gem packages

`config.packages.gem`

Ruby packages installed through RubyGems during the environment prebuild phase.

**go** `string[]`  |  Go packages

`config.packages.go`

Module dependencies installed through the Go toolchain during the environment prebuild phase.

**npm** `string[]`  |  npm packages

`config.packages.npm`

Node.js packages installed through npm during the environment prebuild phase.

**pip** `string[]`  |  pip package

`config.packages.pip`

Python packages installed through pip during the environment prebuild phase.

**type** `string`  |  Configuration type

`config.packages.type`

The type identifier of the dependency package configuration.

Value is fixed to `packages`.

**setup_script** `string`  |  Startup script

`config.setup_script`

The startup script configured for the environment. It runs when each session sandbox starts.

**spec** `string`  |  Resource specification

`config.spec`

The cloud sandbox resource specification currently in effect for the environment.`1x`, `2x`, `4x`, and `8x` correspond to 2, 4, 8, and 16 vCPUs, respectively. Each vCPU is paired with 2 GiB of memory.

**template_id** `string`  |  Template ID

`config.template_id`

The cloud environment template currently used by the environment.`base` means the base template, and `browser` means the browser task template.

**tos** `object`  |  Artifact storage configuration

`config.tos`

Persistent storage location for agent artifacts.

> **Tip**

> If `tos` is omitted, agent artifacts are stored in ModelArk default storage. Files in the default storage are retained only temporarily; download them before the platform TTL expires. For long\-term retention, configure your own TOS bucket and manage the object lifecycle yourself.

**bucket** `string`  |  TOS bucket

`config.tos.bucket`

The name of the TOS bucket that stores agent artifacts.

**prefix** `string`  |  Object prefix

`config.tos.prefix`

The base directory prefix for agent artifacts in the TOS bucket. When the platform registers outputs artifacts, it uses `{prefix}outputs/{env-id}/{session-id}/` as the write prefix for the Files API.

The final object path is determined by `tos.object_key` in the Files API response and usually also includes `ark_processed/{file_id}/{file_type}/{filename}`.

**description** `string`  |  Environment description

A description of the environment's purpose.

**metadata** `object`  |  Custom metadata

The custom business attributes of the environment, returned as string key\-value pairs.

**scene** `string`  |  Scene tag

The business scene that the environment belongs to. Options: `default`, `dreams`.

**tag** `string`  |  Resource source

The source type of the environment.`template` means a platform preset template, and `environment` means an environment created under the account.

**template_version** `string`  |  Template version

The template version number when the environment source is a template; this parameter is not returned for regular environments.
