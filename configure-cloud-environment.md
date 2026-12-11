# Configure cloud environments

The agent executes tasks in the sandbox. The runtime language and software preinstalled in the sandbox, whether it can access the internet, and where artifacts are stored are all determined by the environment configuration. When you create a session, specify an environment configuration, and the platform starts the session's built\-in sandbox based on it. You can also create an independent sandbox instance directly and then bind it to the session.

Managed Agents supports two deployment modes: cloud\-hosted and self\-hosted. This topic describes only cloud\-hosted environments. In cloud\-hosted environments, environment configurations are further divided by source into custom environments and preset environments. If you need to execute tools or access internal network resources in enterprise infrastructure, choose a self\-hosted environment. For details, see [Self-hosted environment overview](self-hosted-environment-overview.md).

## Core concepts

**Environment** is a reusable template for the agent runtime environment. It defines the image category, dependency packages, networking policy, and artifact storage. There are two sources: custom environments (starting with `env-`, fully editable) and preset environments (starting with `env_preset_`, read\-only, and maintained by the platform).

**Sandbox instance** is the actual runtime resource created from an environment configuration. It determines the CPU, memory, disk, and file system actually used. There are two forms: A session built\-in sandbox is automatically created and reclaimed with the session; an independent sandbox instance (`sbi-`) has a lifecycle that you manage, and can share files across multiple sessions or be restored from a snapshot.

**A session** is the runtime container for agent tasks. It maintains conversation history and preserves sandbox state across multiple interactions, allowing the agent to remember what it did in previous turns.

![图片](https://arkdocs-en.tos-ap-southeast-1.volces.com/flowcharts/managed-agent/environment-concepts-v4.svg)

### Relationship between environments and sessions

* Multiple sessions can reference the same environment, but each session starts an independent built\-in sandbox, and their file system states are isolated from each other.

* Updates to a custom environment take effect in place and are not versioned. If you update it frequently, we recommend recording changes on the business side so you can trace which version of the configuration a session used. Preset environments have version numbers. When creating a sandbox instance, you can pin a version.

* After a custom environment is updated or archived, existing sessions continue to use the configuration saved when they were created. After the environment is archived, it can no longer be used to create new sessions.

* Before deleting a custom environment, you must delete all associated sessions, including terminated and archived sessions.

## Two sources of environments

Environments have two sources: custom environments and preset environments.

|Source |Identifier |Configuration flexibility |
|---|---|---|
|Custom environment |Starts with `env-` |Fully editable: image category, sandbox specification, dependency packages, networking policy, and artifact storage |
|Preset environment |Starts with `env_preset_` |Read\-only: environment configurations such as the image, dependencies, and network cannot be edited |

Use cases:

* The task fits one of the platform's preset scenarios: running and debugging code, web access and automation, audio, video, and image processing, data analysis and visualization, and Lark document generation. Select the corresponding preset environment. See [Use preset environments](https://docs.byteplus.com/en/docs/178/121443#use-preset-environment).

* Preset environments do not meet your requirements, such as when you need to pin dependency versions, customize a network outbound allowlist, or operate desktop software: Create a custom environment, and configure the image, dependencies, network, and storage as needed.

## Use preset environments

When you do not need custom configuration, use the preset environment ID directly as `environment_id`. The platform starts the sandbox based on the preset environment, and you do not need to create an environment configuration first. You can view the preset environment ID on the **Environment \> Preset environments** tab of the **Environments** page in the console.

The read\-only property of a preset environment means that the environment configuration itself cannot be edited. For override methods when creating an instance or session, see [Use environment configurations](https://docs.byteplus.com/en/docs/178/121443#use-environment).

|Preset environment ID |Purpose |Description |
|---|---|---|
|`env_preset_code-runner` |Code execution |Preinstalled with Python, Node.js, Go, and other runtimes, suitable for command execution, script running, and code debugging |
|`env_preset_browser-ops` |Browser operations |Preinstalled with Chromium and browser automation dependencies, suitable for web page access, page parsing, and automation tasks. |
|`env_preset_media-studio` |Multimedia processing |Preinstalled with FFmpeg, image processing libraries, and other dependencies, suitable for audio and video conversion and image processing. |
|`env_preset_data-analysis` |Data analysis |Preinstalled with data science libraries such as pandas, numpy, and matplotlib, suitable for data processing and visualization. |
|`env_preset_feishu-office` |General office work (Lark) |Preinstalled with dependencies related to Lark document processing, suitable for document generation and office automation. |

Each preset environment includes a complete runtime configuration: image category (`config.template_id` is `base` or `browser`), specification, preinstalled packages, network, and more.

> **Tip**

> When you use `template_id` to specify a preset environment template, you can also pass `template_version` to pin the version. When you pass a preset environment ID by using `environment_id`, the latest published configuration is used, and you cannot pass `template_version`.

## Create a custom environment

You can create a custom environment in the console or by using the [Create environment API](create-environment-api.md). Configure the following items as needed when creating it:

* **Runtime type**: Select a managed environment.

* **Image type**: Select `base` (code execution) or `browser` (browser use).

* **Sandbox size**: Select the CPU and memory specification for the cloud sandbox. If no option is selected, `1x` is used by default.

* **Preinstalled packages**: Configure the system packages and language dependencies installed during the prebuild phase.

* **Build script**: Configure a script that runs after dependencies are installed to download dependencies in advance, compile the project, or generate caches.

* **Environment variables**: Configure non\-sensitive key\-value pairs to inject into the sandbox process.

* **Output storage**: Optional. When you need to retain agent artifacts long\-term, select your own TOS directory. If you do not select one, ModelArk public TOS bucket is used.

> **Tip**

> Use a clear and unique name when creating an environment, so you can distinguish different purposes such as development, testing, and production.

### Create an environment by using the API

Create an environment by directly specifying the configuration:

```bash
environment=$(
  curl -sS --fail-with-body "https://ark.ap-southeast.bytepluses.com/api/v3/environments" \
    -H "Authorization: Bearer $ARK_API_KEY" \
    -H "Content-Type: application/json" \
    -d @- <<'EOF'
{
  "name": "<ENVIRONMENT_NAME>",
  "config": {
    "type": "cloud",
    "networking": {
      "type": "unrestricted"
    },
    "template_id": "browser",
    "spec": "4x",
    "packages": {
      "pip": ["pandas"],
      "apt": ["curl"]
    },
    "build_script": "python -c \"import pandas; print('prebuild ready')\"",
    "env": {
      "MY_KEY_0": "value_0",
      "MY_KEY_1": "value_1"
    }
  }
}
EOF
)

ENVIRONMENT_ID=$(jq -er '.id' <<<"$environment")

echo "Environment ID: $ENVIRONMENT_ID"
```

The main configuration items for creating an environment are as follows:

* **`name`**: The environment name, which must be unique in the current project.

* **`description`**: The description of the environment.

* **`config.type`**: The runtime environment type. For a cloud\-hosted environment, the value is `cloud`.

* **`config.networking.type`**: The outbound network access policy for the sandbox. `unrestricted` does not restrict access targets, but it is still subject to the platform's general security blocking policies. `limited` allows access only to explicitly configured domain names and network rules required for platform operation.

* **`config.template_id`**: The image category of the cloud environment. `base` is the default image and is suitable for standard command\-line and code execution tasks; `browser` includes preinstalled browser runtime dependencies and is suitable for tasks that need to access web pages or perform browser automation. For image differences, see [Environment template](cloud-sandbox-reference.md#environment-templates).

* **`config.spec`**: The cloud sandbox specification. If this parameter is not configured, `1x` is used by default. `1x`, `2x`, `4x`, and `8x` correspond to 2, 4, 8, and 16 vCPUs, respectively. Each vCPU is paired with 2 GiB of memory. For optional specifications and resource mappings, see [Sandbox specifications](cloud-sandbox-reference.md#sandbox-specs).

* **`config.packages`**: Install system packages and language dependencies during the prebuild phase. After configuration, sessions that use this environment can use these dependencies directly without reinstalling them. Dependency versions can be explicitly specified. If no version is specified, the latest version is installed.

   |Parameter |Package manager |Example |
   |---|---|---|
   |`apt` |System packages (apt\-get) |`"ffmpeg"` |
   |`cargo` |Rust (cargo) |`"ripgrep@14.0.0"` |
   |`gem` |Ruby (gem) |`"rails:7.1.0"` |
   |`go` |Go modules |`"golang.org/x/tools/cmd/goimports@latest"` |
   |`npm` |Node.js (npm) |`"express@4.18.0"` |
   |`pip` |Python (pip) |`"pandas==2.2.0"` |

* **`config.env`**: Environment variables injected into the sandbox process. Configure this when the agent needs to read non\-sensitive business parameters, such as a time zone or service address.

* **`config.build_script`**: Use this first. It runs after `config.packages` installation is complete and is used to download dependencies in advance, compile projects, or generate files that later sessions can reuse. The script is included when the sandbox snapshot is prewarmed.

* **`config.tos`**: The TOS storage location for the agent's final artifacts. Configure this when you need to retain reports, files, or code generated by the agent long\-term. If this is not configured, artifacts use ModelArk public TOS.

> **Note**

> `config.networking`, `config.template_id`, `config.spec`, `config.packages`, `config.build_script`, `config.env`, and `config.tos` apply only to `cloud` environments. When creating or updating a self\-hosted environment, pass only `config.type: self_hosted`.

> **Tip**

> The server validates the size of the complete `config`. If the configuration after creation or update exceeds the current limit, the API returns HTTP 400 `InvalidParameter`, and the error message includes the maximum allowed number of bytes. The update API validates the complete merged configuration.

### Prepare dependencies and build content for sessions

When you create an environment, you can prepare dependencies and build artifacts in advance for use by multiple sessions.

Choose `config.packages` or `config.build_script` based on whether the content needs to be reused across multiple sessions.

|Your requirement |Recommended configuration |Result |
|---|---|---|
|Each session needs direct access to the same set of system packages, language dependencies, or fixed\-version tools. |`config.packages` |Sessions created with this environment can use these dependencies directly without running installation commands again. |
|Compile the project, download base model files, or generate caches so that later sessions can reuse the content. |`config.build_script` |The script runs after dependency installation is complete. The generated files, caches, and build artifacts can be used by later sessions. |

> **Tip**

> Use `config.packages` and `config.build_script` first for dependency installation, compilation, downloads, and cache generation to avoid repeated installation or builds each time a session starts.

### Configure outbound network policy

Cloud environments support two outbound network policies. When selecting a policy, first determine whether the agent's tool execution needs to access arbitrary public internet targets or only a small number of fixed domain names.

|Policies |Supported use cases |Key configuration |
|---|---|---|
|`unrestricted` |The sandbox needs to access multiple public internet targets that are not fixed, such as general web crawling, temporary resource downloads, or debugging external APIs. |You only need to set `config.networking.type` to `unrestricted`. |
|`limited` |The sandbox should access only fixed external services, such as enterprise APIs, specified object storage domains, or fixed callback URLs. |Set `config.networking.type` to `limited` and list the allowed domain names in `allowed_hosts`. |

To create a cloud environment with limited outbound access, see the following example:

```bash
environment=$(
  curl -sS --fail-with-body "https://ark.ap-southeast.bytepluses.com/api/v3/environments" \
    -H "Authorization: Bearer $ARK_API_KEY" \
    -H "Content-Type: application/json" \
    -d @- <<'EOF'
{
  "name": "<ENVIRONMENT_NAME>",
  "config": {
    "type": "cloud",
    "networking": {
      "type": "limited",
      "allowed_hosts": [
        "api.example.com",
        "*.example-cdn.com"
      ],
      "allow_package_managers": true
    },
    "packages": {
      "pip": ["requests"]
    }
  }
}
EOF
)

ENVIRONMENT_ID=$(jq -er '.id' <<<"$environment")

echo "Environment ID: $ENVIRONMENT_ID"
```

The limited outbound access policy includes the following configuration items:

* `allowed_hosts`: The list of external domain names that the sandbox can access directly, up to 64 domain names. Only bare domain names or leftmost wildcard domain names are supported, such as `api.example.com` and `*.example-cdn.com`. Do not enter URLs, ports, paths, query parameters, IP addresses, or `localhost`.

* `allow_package_managers`: Whether to additionally allow package managers to access the platform\-configured package repository domains. After this is enabled, the sandbox can access the corresponding package repositories for `apt`, `cargo`, `gem`, `go`, `npm`, and `pip` dependencies. When it is disabled or omitted, `packages` will not automatically allow access to external package repositories.

   > **Note**

   > `limited` is a fail\-closed policy. If `allowed_hosts` is omitted and `allow_package_managers` is not enabled, the sandbox does not allow access to additional external domain names. After you update an environment, only sessions created or upgraded later use the new policy. Existing sessions continue to use the configuration frozen at creation time.

### Configure artifact storage

When you need to store artifacts long\-term in your own TOS bucket, configure `config.tos` for the environment. To continue using ModelArk public TOS, omit this parameter. `config.tos` controls the persistent location used when the platform registers output artifacts with the Files API. It is not the same as the sandbox mount directory with `type: tos` in `resources`.

> **Tip**

> `config.tos` only determines the artifact storage location. When you need to read from or write to a TOS directory in the sandbox, sessions that are not bound to a dedicated sandbox instance use `resources[type=tos]`; sessions bound to a dedicated sandbox instance are mounted through `config_overrides.mounts` when the instance is created. For details, see [Configure instance\-level TOS mounts](sandbox-instance-overview.md#configure-instance-tos-mounts).

|Your configuration |Artifact location |What you need to do |
|---|---|---|
|Do not configure `config.tos` |ModelArk managed TOS bucket |You need to download the required files before the platform TTL expires. When a session is deleted, the platform cleans up associated artifacts in the default storage. |
|Configure `config.tos` |Your TOS bucket. When the platform registers artifacts from the outputs directory, the Files API writes them with the prefix `{prefix}outputs/{env-id}/{session-id}/`; the final object path is based on `tos.object_key` in the response. |Manage the object lifecycle in TOS. Deleting a session does not delete objects in the bucket. |

To write artifacts to your own TOS bucket, the following conditions must be met:

* The target bucket has been authorized in the ModelArk project. For details, see [User TOS authorization](project-configuration.md#4eb1b277).

* The bucket and the Managed Agents service must be deployed in the same region. Cross\-region buckets are rejected during the precheck phase.

* `bucket` and `prefix` must be provided together. You cannot configure only one of the two parameters.

* `prefix` uses a relative path, such as `ark-files/`. The prefix does not need to be created in advance.

* When the platform registers artifacts from the outputs directory, it appends `outputs/{env-id}/{session-id}/` after this prefix as the Files API write prefix. The final object path is determined by `tos.object_key` in the response and usually also includes `ark_processed/{file_id}/{file_type}/{filename}`.

* When you call the Files API directly and pass in `tos[prefix]`, no environment ID or session ID is appended, but the Files API still generates a server\-side processing directory under that prefix.

The following example shows how to create an environment with artifact storage and update the storage location for subsequent sessions:

```Bash
# Create an environment that stores outputs in your TOS bucket.
environment=$(
  curl -sS --fail-with-body "https://ark.ap-southeast.bytepluses.com/api/v3/environments" \
    -H "Authorization: Bearer $ARK_API_KEY" \
    -H "Content-Type: application/json" \
    -d @- <<'EOF'
{
  "name": "<ENVIRONMENT_NAME>",
  "config": {
    "type": "cloud",
    "networking": {
      "type": "unrestricted"
    },
    "tos": {
      "bucket": "<TOS_BUCKET>",
      "prefix": "ark-files/"
    }
  }
}
EOF
)

ENVIRONMENT_ID=$(jq -er '.id' <<<"$environment")
echo "Environment ID: $ENVIRONMENT_ID"
# Example output: Environment ID: env-20260723142038-xxxxx

# Replace the output storage configuration for future sessions.
updated_environment=$(
  curl -sS --fail-with-body "https://ark.ap-southeast.bytepluses.com/api/v3/environments/$ENVIRONMENT_ID" \
    -H "Authorization: Bearer $ARK_API_KEY" \
    -H "Content-Type: application/json" \
    -d @- <<'EOF'
{
  "config": {
    "tos": {
      "bucket": "<NEW_TOS_BUCKET>",
      "prefix": "new-prefix/"
    }
  }
}
EOF
)

jq '{id, tos: .config.tos}' <<<"$updated_environment"
# Example output:
# {
#   "id": "env-20260723142038-xxxxx",
#   "tos": {"bucket": "<NEW_TOS_BUCKET>", "prefix": "new-prefix/"}
# }
```

> **Note**

> Update the environment first, and then create sessions that need to use the new storage configuration. Existing sessions continue to use the storage configuration from when they were created and do not automatically switch to the new bucket or `prefix`.

## Environment build

The dependency packages configured in `config.packages` and the build script in `config.build_script` are processed during the prebuild phase to generate a sandbox **snapshot**. Subsequent sandbox instances start directly from the snapshot (warm start), avoiding repeated dependency installation on each startup.

> A snapshot is a prebuilt sandbox image used to accelerate sandbox instance startup. The platform automatically determines the snapshot validity period based on the stability of the snapshot contents:

* **Static snapshot**: Contains only fixed\-version dependencies (such as `pandas==2.2.0`) and does not have `config.build_script` configured. Such snapshots have stable contents and are valid for **120 hours after their last use**.

* **Dynamic snapshot**: Contains `latest` version dependencies or has `config.build_script` configured. Such snapshots **automatically expire 24 hours after creation**. After expiration, the first creation of the next instance is a cold start, and the platform automatically generates a new snapshot.

When you run an asynchronous build, pass a custom environment ID or a preset environment ID:

```Bash
curl -sS -X POST "https://ark.ap-southeast.bytepluses.com/api/v3/environments/$ENVIRONMENT_ID/builds" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)"
```

After the request is accepted, track the progress through [query build history](list-environment-builds-api.md) until the status changes to `succeeded` or `failed`. A failure does not roll back previously successful build results.

After the build succeeds, pass the same `environment_id` when creating subsequent instances, and the platform automatically uses the built image.

> **Note**

> Environments whose outbound network policy is `limited` or `denied_hosts` do not support prebuilds: Automatic builds are skipped, and manual builds return 400 `InvalidParameter.LimitedNetworkSnapshotUnsupported` (`denied_hosts` returns `DeniedHostsNetworkSnapshotUnsupported`). Adding `allowed_hosts` or enabling `allow_package_managers` does not escape this limitation.

## Use an environment

After an environment is created, you can use it in two ways: start a built\-in sandbox based on the environment when creating a session, or create a standalone sandbox instance and bind it to a session.

### Use in a session

When creating a session, pass `environment_id` to use the runtime configuration and artifact storage configuration from that environment. The built\-in sandbox for a session is automatically created and reclaimed with the session.

```bash
session=$(
  curl -sS --fail-with-body "https://ark.ap-southeast.bytepluses.com/api/v3/sessions" \
    -H "Authorization: Bearer $ARK_API_KEY" \
    -H "Content-Type: application/json" \
    -d @- <<EOF
{
  "agent": "$AGENT_ID",
  "environment_id": "$ENVIRONMENT_ID",
  "title": "Quickstart session"
}
EOF
)

SESSION_ID=$(jq -er '.id' <<<"$session")

echo "Session ID: $SESSION_ID"
```

If only a specific task needs to use a different runtime configuration, you can use environment overrides when creating the session to override dependency packages, environment variables, output storage, and more, without modifying the reusable environment configuration. For details, see [Override environment configuration (optional)](start-session.md#override-environment-config).

### Create a standalone sandbox instance

Create a standalone sandbox instance when you need to manage the sandbox lifecycle yourself, share files across multiple sessions, or restore from a snapshot. Pass the environment configuration ID (custom environment or preset environment) to `environment_id`:

```bash
curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{
    "name": "analysis-workspace",
    "environment_id": "env_preset_code-runner",
    "ttl_seconds": 3600
  }'
```

Standalone sandbox instances support `config_overrides` (environment variables, outbound network policy, runtime specifications, and TOS mounts) and instance\-level parameters such as `ttl_seconds` and `expiration_policy`. For the complete process for creating and binding sessions and managing the lifecycle, see [Configure sandbox instances](sandbox-instance-overview.md).

## Manage environments

Preset environments are read\-only and cannot be updated, archived, or deleted. The list, view, update, archive, and delete operations in this section apply to custom environments.

```bash
# List environments
environments=$(
  curl -sS --fail-with-body "https://ark.ap-southeast.bytepluses.com/api/v3/environments" \
    -H "Authorization: Bearer $ARK_API_KEY"
)

# Retrieve a specific environment
environment=$(
  curl -sS --fail-with-body "https://ark.ap-southeast.bytepluses.com/api/v3/environments/$ENVIRONMENT_ID" \
    -H "Authorization: Bearer $ARK_API_KEY"
)

# Update environment name, description, and prebuild config
environment=$(
  curl -sS --fail-with-body "https://ark.ap-southeast.bytepluses.com/api/v3/environments/$ENVIRONMENT_ID" \
    -H "Authorization: Bearer $ARK_API_KEY" \
    -H "Content-Type: application/json" \
    -d @- <<'EOF'
{
  "name": "<UPDATED_ENVIRONMENT_NAME>",
  "description": "<UPDATED_ENVIRONMENT_DESC>",
  "config": {
    "spec": "8x",
    "build_script": "python -c \"print('updated prebuild')\""
  }
}
EOF
)

# Archive an environment while retaining its configuration
environment=$(
  curl -sS --fail-with-body \
    "https://ark.ap-southeast.bytepluses.com/api/v3/environments/$ENVIRONMENT_ID/archive" \
    -H "Authorization: Bearer $ARK_API_KEY" \
    -H "Content-Type: application/json" \
    -d '{}'
)

# Delete an environment (only if no sessions reference it)
curl -sS --fail-with-body -X DELETE \
  "https://ark.ap-southeast.bytepluses.com/api/v3/environments/$ENVIRONMENT_ID" \
  -H "Authorization: Bearer $ARK_API_KEY"
```

When updating an environment, you can modify its name, description, and runtime configuration. For parameter rules and impact scope, see [Update environment](update-environment-api.md).

When you no longer want new sessions to use an environment but still need to keep its configuration for queries, choose [Archive environment](archive-environment-api.md). When you are sure you no longer need to keep the environment, delete all associated sessions first, and then [Delete environment](delete-environment-api.md).

Archiving only changes the availability of the environment configuration. It does not migrate or back up the cloud sandbox, temporary artifacts in ModelArk public TOS, or objects in your own TOS bucket. Existing sessions continue to use the environment configuration saved at creation time.

## Preinstalled runtimes

Cloud sandboxes include common language runtimes, databases, and tools by default. To confirm the specific built\-in versions, directory purposes, or full list, see [Cloud sandbox reference](cloud-sandbox-reference.md).

## Next step

After the environment is configured, pass `environment_id` when creating a session to run the agent (see [Start session](start-session.md)). If you need to manage the sandbox lifecycle yourself, share files across multiple sessions, or restore from a snapshot, create a standalone sandbox instance. For details, see [Configure sandbox instances](sandbox-instance-overview.md).
