# Configure sandbox instances

The built\-in session sandbox is prepared automatically when a session is created, which is enough for most tasks. However, in some scenarios you need more control over the sandbox instance. For example, each session startup may require several minutes to reinstall dependencies, or you may want to keep the task environment after a run so you can continue using it next time.

An **independent sandbox instance** solves this problem: You create the sandbox instance and manage its lifecycle yourself; you control creating, pausing, resuming, and destroying it.

Recommended methods for different scenarios are as follows:

|Scenario |Recommended method |Why |
|---|---|---|
|Tasks discarded after completion with no need to retain the environment |Built\-in session sandbox |No management required; the platform automatically reclaims it. |
|Faster startups are desired over time\-consuming dependency installation. |Build the [environment](configure-cloud-environment.md#environment-builds) first, then create a sandbox instance. |Build once, then start in seconds. |
|Multiple sessions sharing the instance file system and runtime state or retaining the environment between tasks |Independent sandbox instance |Multiple sessions can bind to the same instance; pausing preserves the disk, and resuming lets you continue using it. |
|Need to view CPU, memory, and disk usage |Independent sandbox instance |Query resource metrics |

## Core concepts

### Sandbox instance source: environments

Sandbox instances are created from **environments**, with the source specified by `environment_id` during creation. Environments come in two types: **custom environments** (created by you, with IDs starting with `env-`) and **preset environments** (provided by the platform, read\-only, with IDs starting with `env_preset_`).

|Source |Description |
|---|---|
|Custom environment |This is an environment that you create. You can edit all settings. When creating an instance, you can override environment variables, outbound network policies, sandbox specifications, and TOS mounts (`config_overrides`). |
|Preset environment |This is a read\-only environment provided by the platform, with fixed images and dependencies. `config_overrides` is also supported when creating an instance. In the console, only options for sandbox specifications, lifecycle, and TOS mounts are provided. |

When you use a custom environment, it is suitable for scenarios where the specifications, network, dependencies, and storage have already been configured. You must first [configure a cloud environment](configure-cloud-environment.md). To get started quickly when you do not need custom dependencies, create an instance directly from a preset environment.

You can also pass `template_id` when creating an instance for compatibility with existing integrations. For new integrations, use `environment_id` consistently.

### Relationship between sandbox instances and sessions

After a sandbox instance is created, an MA session can bind to it. After the session is bound, commands and tools executed by the agent in the session run in this sandbox instance.

Multiple sessions can bind to the same sandbox instance. For example, your development and test environments can share the same dependencies and files. Archiving or deleting a session does not affect the sandbox instance. The session only "uses" the sandbox instance; it does not own it.

> **Tip**

> Idle time is measured based on "no active sessions": As long as one bound session is still active, the sandbox instance will not be paused because of a timeout.

If you want the session to manage the sandbox automatically, use the built\-in session sandbox directly. You do not need to create and bind a sandbox instance first.

### Resource boundaries for shared instances

When multiple sessions are bound to the same sandbox instance, they share the instance file system and instance\-level TOS mounts. Skills, vaults, and session resources still take effect per session.

|Resource |Owner |Behavior when sharing an instance |
|---|---|---|
|Instance file system |Sandbox instance |All sessions bound to the instance read and write the same files. The platform does not provide file isolation across sessions. |
|TOS mount |Sandbox instance |Configured through `config_overrides.mounts` when creating the instanceAccessible to all sessions bound to the instance |
|Skills |Agent configuration used by the session |Each session installs skills based on the snapshot of its own agent configuration. Sharing an instance does not cause a session to inherit skills from another session. |
|Vaults |Session |Bound through the session's `vault_ids`Sharing an instance does not automatically share vaults or their credentials. |
|Files API files and memory |Session |Bound through the `file` and `memory_store` types in session `resources`TOS types cannot be passed when binding an instance. |

> **Tip**

* > Skills are installed to the sandbox's `/mnt/skills` directory during session initialization. When multiple sessions share an instance, a skill with the same name uses the most recently installed version; skills with different names can coexist.

* > Vaults remain bound by session. To isolate credentials for different users, continue passing their respective `vault_ids` when creating sessions.

* > After an instance is bound, the session's `resources` cannot be used for TOS mounts. TOS directories are configured uniformly when the instance is created. For details, see [Configure instance\-level TOS mounts](https://docs.byteplus.com/en/docs/178/128333#configure-instance-tos-mounts).

To configure skills, see [Skills](skills.md). To configure vaults, see [Use Vaults authentication](use-vaults-authentication.md).

## Create a sandbox instance

The following examples store the API key in `$ARK_API_KEY`, and `https://ark.ap-southeast.bytepluses.com/api/v3` is the service endpoint.

A built\-in environment ID is in the format `env_preset_code-runner` and can be viewed on the **Preset environments** tab in the console. The following example creates a sandbox instance directly from a preset environment:

```Bash
SANDBOX=$(curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{
    "name": "analysis-workspace",
    "environment_id": "env_preset_code-runner",
    "ttl_seconds": 3600
  }')

SANDBOX_ID=$(jq -er '.id' <<<"$SANDBOX")
echo "Sandbox ID: $SANDBOX_ID"
```

The creation process is asynchronous. Poll until `status` is `ready`:

```Bash
curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/$SANDBOX_ID" \
  -H "Authorization: Bearer $ARK_API_KEY"
```

To create the instance with a custom environment:

```Bash
curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{
    "name": "data-pipeline",
    "environment_id": "env-xxxxxxxx",
    "ttl_seconds": 7200,
    "expiration_policy": "pause"
  }'
```

### Configure instance\-level TOS mounts

To share the same set of TOS data across multiple sessions, mount a TOS directory through `config_overrides.mounts` when you create the sandbox instance. The mount belongs to the instance, and all sessions bound to the instance can access it.

`config_overrides.mounts` supports up to 5 mounts. Each mount contains the following parameters:

|Parameter |Required |Description |
|---|---|---|
|`type` |No |Fixed as `tos`. If omitted, it is treated as `tos`. |
|`mount_id` |Yes |Mount ID, used to distinguish multiple mounts in the same instance. It must be 1 to 64 characters long, can contain letters, digits, underscores, and hyphens, and must start with a letter or digit. |
|`mount_path` |Yes |The mount path inside the container. It must be a standard absolute directory path, for example, `/mnt/data`. It must not contain `..`, `//`, or invisible characters such as line breaks, and must not be nested with other mount paths. |
|`bucket` |Yes |TOS bucket name, which must match the instance access region. |
|`prefix` |No |The mount object prefix must be a relative directory. If omitted, the bucket root directory is mounted. If it does not end with `/`, the server automatically appends it. |
|`region` |Yes |TOS region, for example, `ap-southeast-1`. It must match the instance access region. |
|`access` |Yes |`read_only` or `read_write`. Read\-only mounts require the prefix to already exist; read\-write mounts require write permission. |

> **Tip**

* > Customer TOS mounts for an instance can only come from `config_overrides.mounts` at creation. If omitted, the instance has no customer TOS mounts.

* > `mount_id` or `mount_path` cannot be reused within the same instance, and parent\-child nested mount paths cannot be configured.

The following example mounts a read\-only TOS directory when creating an instance:

```Bash
curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{
    "name": "shared-analysis",
    "environment_id": "env_preset_code-runner",
    "ttl_seconds": 7200,
    "config_overrides": {
      "mounts": [
        {
          "mount_id": "dataset",
          "mount_path": "/mnt/data",
          "bucket": "my-bucket",
          "prefix": "datasets/2026/",
          "region": "ap-southeast-1",
          "access": "read_only"
        }
      ]
    }
  }'
```

After creation, you can query the instance details to confirm the mount configuration that actually takes effect. Sessions bound to the instance can read from or write TOS objects in the directory specified by `mount_path`, depending on `access`.

TOS has three different uses in Managed Agents. Choose one based on your use case:

|Capability |Configuration location |Purpose |
|---|---|---|
|Artifact storage |Environment `config.tos` |When agent artifacts are registered with the Files API, they are written to the user's own TOS bucket. |
|Session TOS resource |Session `resources[type=tos]` |A session that is not bound to a standalone sandbox instance mounts a TOS directory at `/mnt/session/storage/`. |
|Instance\-level TOS mount |Instance `config_overrides.mounts` |A standalone sandbox instance mounts a TOS directory, which can be accessed by all sessions bound to the instance. |

For the differences between artifact storage and TOS mounts, see [Configure artifact storage](configure-cloud-environment.md#configure-output-storage).

## Bind to a session

```Bash
curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sessions" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "agent": "agent-xxxxxxxx",
    "sandbox": {"sandbox_id": "sbi-xxxxxxxx"}
  }'
```

> **Note**

> When binding a standalone sandbox instance, `sandbox` is mutually exclusive with `environment` and `environment_id`; passing them together returns 400 `InvalidParameter`.

> `resources` cannot contain the TOS type. When you need to access TOS in the instance, configure it through `config_overrides.mounts` when creating the instance. Resources of type `file` and `memory_store` can still be passed in the same way as for a regular session.

> **Tip**

> When upgrading an existing session, `sandbox` cannot be passed together with `resources`; constraints on the upgrade API differ from those on the create API. The upgrade API is authoritative.

## Sandbox instance lifecycle

After you create a sandbox instance, its status goes through several stages. Understanding these statuses helps you determine whether the instance is currently available and whether intervention is required.

**Logical status** (`status`) describes the stage of the instance in its lifecycle:

* `restoring`: The instance is being restored from a snapshot.

* `creating`: A new instance is being created.

* `ready`: The instance is ready and can execute commands.

* `error`: Creation or restoration failed.

* `deleting`: The instance is being deleted.

* `deleted`: The instance has been deleted and cannot be recovered.

**Physical runtime status** (`runtime_status`) describes the real\-time runtime state of the instance:

* `initializing`: The instance is starting.

* `running`: The instance is running normally.

* `pausing`: The instance is being paused.

* `paused`: The instance is paused. Only disk files are retained. Memory and processes are not retained, so started programs and network connections do not automatically reconnect after the instance is resumed.

* `resuming`: The instance is being resumed. The same instance ID and disk files are restored, and runtime services are restarted.

* `failed`: A runtime exception occurred.

* `deleting`: The instance is being deleted.

* `deleted`

**Expiration control** is determined by two configurable parameters:

* **`ttl_seconds`**: The maximum idle time allowed after a sandbox instance has no active sessions, in seconds. The default value is 86400 (24 hours). After the timeout, the instance is handled according to `expiration_policy`.

* **`expiration_policy`**: What to do after expiration. `pause` (default) pauses the sandbox instance and retains the disk; `delete` deletes the instance and its files.

> **Tip**

> Shared sandbox instances created with `template_id` support only the `pause` expiration policy; if you need to delete the instance after it expires, create the instance with `environment_id`.

`ttl_seconds` and `expires_at` are mutually exclusive. Set either a relative idle duration or an absolute expiration time, but not both. Deleting a sandbox instance is irreversible. Create a snapshot first if you need to retain the state.

## Manage sandbox instances

### Pause and resume

During gaps between phased tasks, you can pause the sandbox instance to release runtime resources while retaining disk files.

Pause:

```Bash
curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/$SANDBOX_ID/pause" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{}'
```

Resume:

```Bash
curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/$SANDBOX_ID/resume" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"ttl_seconds": 3600}'
```

When resuming, pass `ttl_seconds` to reset the idle duration. If you do not pass it, the value from before the pause is used.

Pause retains only disk files. Started programs and network connections do not automatically reconnect after the instance is resumed, so you need to re\-establish them.

### Adjust the runtime period

Modify `ttl_seconds` (idle timeout in seconds) or `expiration_policy` (`pause` to pause / `delete` to delete) to control when the sandbox instance expires and what happens after expiration.

```Bash
curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/$SANDBOX_ID" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "ttl_seconds": 7200,
    "expiration_policy": "pause"
  }'
```

### Query resource metrics

When a task slows down or you suspect insufficient resources, check the resource usage of the sandbox instance.

Queryable parameters: `cpu_used_pct` (CPU utilization percentage), `cpu_count` (number of CPU cores), `mem_used` / `mem_total` / `mem_cache` (memory used/total/cache), `disk_used` / `disk_total` (disk used/total), and `timestamp` / `timestamp_unix` (sampling time).

Query the latest samples for multiple instances in batches (up to 100 per request):

```Bash
curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/metrics?ids=sbi-aaaa&ids=sbi-bbbb" \
  -H "Authorization: Bearer $ARK_API_KEY"
```

> **Tip**

> `ids` must be passed as repeated parameters (for example, `?ids=a&ids=b`); comma\-separated values are treated as a single ID.

Query the time series of a single instance to observe trends:

```Bash
curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/$SANDBOX_ID/metrics?start=1763596800&end=1763683200" \
  -H "Authorization: Bearer $ARK_API_KEY"
```

### Delete a sandbox instance

```Bash
curl -sS -X DELETE "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/$SANDBOX_ID" \
  -H "Authorization: Bearer $ARK_API_KEY"
```

If the instance is still being released, the API returns 202 and the instance object; if it has already been released, the API returns 204 with no response body. Deletion cannot be undone.

## Snapshots

After you spend time setting up dependencies and the environment, you may want to save that state for direct reuse later. Snapshots are designed for this. A snapshot saves the disk contents of a sandbox instance. Later, you can create a new sandbox instance from the snapshot without repeating the configuration.

> **Note**: Snapshots are retained for 180 days by default. Snapshots do not copy external TOS content. They only freeze the mount declarations, and authorization is performed again during restore. Programs and network connections running at the time of pause are not saved to the snapshot. A snapshot saves only disk files.

Create a snapshot:

```Bash
SNAPSHOT=$(curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_snapshots" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{
    "name": "analysis-baseline",
    "sandbox_instance_id": "'"$SANDBOX_ID"'"
  }')

SNAPSHOT_ID=$(jq -er '.id' <<<"$SNAPSHOT")
```

Restoring from a snapshot creates a new sandbox instance and does not modify the original instance:

```Bash
curl -sS "https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_snapshots/$SNAPSHOT_ID/restore" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{
    "name": "analysis-restored",
    "ttl_seconds": 3600
  }'
```

## FAQs

**Can a session's built\-in sandbox be converted into an independent sandbox instance?**  It cannot be converted directly. If you want to use a sandbox instance based on an existing session, first create a sandbox instance, then bind the new session to it.

**What happens if a sandbox instance is not bound to a session?**  It automatically pauses after there are no active sessions according to `ttl_seconds`; when `expiration_policy` is `delete`, it is deleted when it expires.

**Can metrics be queried for a paused sandbox instance?**  After an instance is paused, it no longer generates new resource sampling data. The batch query results may not include data for that instance; this is not an error.

**After binding an instance, can I still mount TOS through session resources?**  No. After you bind an independent sandbox instance, `resources` cannot include the TOS type. You must configure it through `config_overrides.mounts` when creating the instance. `file` and `memory_store` types can still be used.

**When multiple sessions share an instance, are skills and vaults shared?**  No. Skills are installed according to the agent configuration used by each session, and vaults are bound according to each session's `vault_ids`. What is shared is the instance file system and instance\-level TOS mounts.

## Next step

* **Call with the E2B SDK**: If you use the E2B SDK, see [E2B SDK compatibility](e2b-compatibility.md).

* **Upload and mount files**: See [Upload and mount files](upload-and-mount-files.md).

* **Configure skills**: See [Skills](skills.md).

* **Use vaults to manage credentials**: See [Use Vaults authentication](use-vaults-authentication.md).

* **Configure the environment**: See [Configure the cloud environment](configure-cloud-environment.md).

* **API parameters**: See [Create an independent sandbox instance](create-sandbox-instance-api.md), [Update a sandbox instance](update-sandbox-instance-api.md), [Query sandbox metrics](list-sandbox-metrics-api.md), and [Create a sandbox snapshot](create-sandbox-snapshot-api.md).
