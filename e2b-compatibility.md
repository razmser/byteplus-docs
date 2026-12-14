# Call an independent sandbox with the E2B SDK

ModelArk independent sandboxes are compatible with the E2B protocol. If you are already using the [E2B SDK](https://docs.e2b.dev), replace the API key and domain name. For most code, you only need to change the authentication and domain configuration. Before migrating, read the behavior differences and support scope below.

## Recommended version

Use E2B SDK 2.51.0 or later. Python 3.11 or later is required. The following examples have been verified with 2.63.0.

```bash
pip install "e2b==2.63.0"
npm install e2b@2.63.0
```

## Authentication and access

You only need to configure two environment variables. `E2B_DOMAIN` is the domain name of the ModelArk E2B\-compatible endpoint, and `E2B_API_KEY` is the API key obtained from the ModelArk console.

```bash
export E2B_API_KEY="<ModelArk_API_key>"
export E2B_DOMAIN="e2b.ark.ap-southeast-1.volces.com"
```

## Step 1: Create or connect to an instance

The `template` parameter accepts a ModelArk environment ID. It can be a custom environment (starting with `env-`) or a preset environment (starting with `env_preset_`, which you can view on the **Preset environments** tab in the console).

For how to obtain an environment, see [Template](https://docs.byteplus.com/en/docs/178/128334#template).

**Python**

```python
from e2b import Sandbox

# Create a new instance. Timeout is measured in seconds and specifies how long the instance can remain idle before it is processed according to the expiration policy (destroyed by default, consistent with native E2B behavior).
sandbox = Sandbox.create(
    template="env-xxxxxxxx",
    timeout=3600,            # Process according to the expiration policy after 1 hour of inactivity.
)

print(sandbox.sandbox_id)

# Connect to an existing instance (if it is paused, it is automatically resumed and billing starts; resuming is a cold start, and existing processes are not automatically reattached).
sandbox = Sandbox.connect("sbi-xxxxxxxx")
```

**Node.js**

```javascript
import { Sandbox } from 'e2b'

// The timeout parameter for Node.js is timeoutMs, in milliseconds.
const sandbox = await Sandbox.create('env-xxxxxxxx', { timeoutMs: 3_600_000 })
console.log(sandbox.sandboxId)

// Connect to an existing instance.
const existing = await Sandbox.connect('sbi-xxxxxxxx')
```

For the timing rules and expiration policy of `timeout`, see [Behavior differences](https://docs.byteplus.com/en/docs/178/128334#behavior-differences).

## Step 2: Run commands and read and write files

After the sandbox instance is ready, use the E2B SDK to run commands and read and write files in the instance, just as you would in a local environment.

**Python**

```python
# Run a command and get the output.
result = sandbox.commands.run("python3 --version")
print(result.stdout)

# Write a file.
sandbox.files.write("/workspace/hello.txt", "hello from ark sandbox")

# Read the file content.
content = sandbox.files.read("/workspace/hello.txt")
print(content)
```

**Node.js**

```javascript
// Run a command
const result = await sandbox.commands.run('python3 --version')
console.log(result.stdout)

// Write a file
await sandbox.files.write('/workspace/hello.txt', 'hello from ark sandbox')

// Read a file
const content = await sandbox.files.read('/workspace/hello.txt')
console.log(content)
```

## Step 3: Manage the instance lifecycle

After you create an instance, you can pause, resume, reset the expiration time, or delete the instance.

**Python**

```python
sandbox_id = sandbox.sandbox_id

# Reset the expiration time (unit: seconds).
sandbox.set_timeout(600)

# Pause (only the disk is retained; memory and processes are not retained).
sandbox.pause()

# Reconnect (if it is paused, it is automatically resumed and billing starts; resuming is a cold start, and existing processes are not automatically reattached).
sandbox = Sandbox.connect(sandbox_id)

# Release it when it is no longer needed.
sandbox.kill()
```

**Node.js**

```javascript
const sandboxId = sandbox.sandboxId

// Reset the expiration time (unit: milliseconds).
await sandbox.setTimeout(600_000)

// Pause (only the disk is retained; memory and processes are not retained).
await sandbox.pause()

// Reconnect (if paused, it automatically resumes and starts billing; resumption is a cold start, and existing processes do not resume automatically).
const resumed = await Sandbox.connect(sandboxId)

// Release
await resumed.kill()
```

## Compatible APIs

The ModelArk E2B\-compatible endpoint supports only the following capabilities. Calls to other E2B capabilities return 501. For common unsupported capabilities, see [Not yet compatible](https://docs.byteplus.com/en/docs/178/128334#unsupported-capabilities).

### Sandbox

|Python |Node.js |Feature |
|---|---|---|
|`Sandbox.create()` |`Sandbox.create()` |Create an instance and wait synchronously until it is ready |
|`Sandbox.connect(id)` |`Sandbox.connect(id)` |Connect to an existing instance; if it is paused, it automatically resumes and billing starts; resumption is a cold start. |
|`Sandbox.list()` |`Sandbox.list()` |List instances with pagination |
|`Sandbox.kill(id)` |`Sandbox.kill(id)` |Terminate and delete an instance |
|`sandbox.get_info()` |`sandbox.getInfo()` |Query instance details |
|`sandbox.set_timeout(s)` |`sandbox.setTimeout(ms)` |Reset the idle timeout. Python uses seconds, and Node.js uses milliseconds. |
|`sandbox.pause(mode)` |`sandbox.pause({mode})` |Pause. Regardless of whether you pass `mode`, only the disk is retained. Memory, processes, and network connections are not retained and must be restarted after resumption. |
|`sandbox.kill()` |`sandbox.kill()` |Terminate the current instance |
|`sandbox.get_host(port)` |`sandbox.getHost(port)` |Get the access address for an application port. ModelArk supports only port `49983`; other application ports are not yet supported and return 404. |
|`sandbox.get_metrics()` |`sandbox.getMetrics()` |Query metrics for a single instance |
|`Sandbox.update_network(id, config)` |`Sandbox.updateNetwork(id, config)` |Update instance network configuration |

### Snapshots

|Python |Node.js |Feature |
|---|---|---|
|`Sandbox.create_snapshot(id)` |`Sandbox.createSnapshot(id)` |Create a snapshot |
|`Sandbox.list_snapshots()` |`Sandbox.listSnapshots()` |Snapshot list |
|`Sandbox.delete_snapshot(id)` |`Sandbox.deleteSnapshot(id)` |Delete a snapshot |

Snapshots are retained for 180 days by default and do not copy external TOS content. To restore an instance from a snapshot, pass the snapshot ID as `template` to `Sandbox.create()`:

```python
sandbox = Sandbox.create(template="sbs-xxxxxxxx")
```

### Commands

|Python |Node.js |Feature |
|---|---|---|
|`sandbox.commands.run()` |`sandbox.commands.run()` |Run commands |
|`sandbox.commands.list()` |`sandbox.commands.list()` |Process list |
|`sandbox.commands.kill(pid)` |`sandbox.commands.kill(pid)` |Terminate a process |
|`sandbox.commands.send_stdin()` |`sandbox.commands.sendStdin()` |Send input to a process |
|`sandbox.commands.connect(pid)` |`sandbox.commands.connect(pid)` |Connect to an existing process |

### Filesystem

|Python |Node.js |Feature |
|---|---|---|
|`sandbox.files.list()` |`sandbox.files.list()` |List directories |
|`sandbox.files.exists()` |`sandbox.files.exists()` |Check whether a file exists |
|`sandbox.files.get_info()` |`sandbox.files.getInfo()` |File metadata |
|`sandbox.files.read()` |`sandbox.files.read()` |Read files |
|`sandbox.files.write()` |`sandbox.files.write()` |Write files |
|`sandbox.files.remove()` |`sandbox.files.remove()` |Delete files |
|`sandbox.files.rename()` |`sandbox.files.rename()` |Move/rename |
|`sandbox.files.make_dir()` |`sandbox.files.makeDir()` |Create a directory |
|`sandbox.files.watch_dir()` |`sandbox.files.watchDir()` |Watch directory changes |

### Git

All `sandbox.git` methods are supported (Git must be installed in the sandbox image):

|Python |Node.js |Feature |
|---|---|---|
|`sandbox.git.clone()` |`sandbox.git.clone()` |Clone a repository |
|`sandbox.git.status()` |`sandbox.git.status()` |Repository status |
|`sandbox.git.add()` |`sandbox.git.add()` |Stage files |
|`sandbox.git.commit()` |`sandbox.git.commit()` |Commit changes |

### Template

The `template` parameter accepts an environment ID or snapshot ID:

* **Environment ID**: A custom environment (starting with `env-`) or a preset environment (starting with `env_preset_`). Only environments with `type` set to `cloud` can be used to create sandbox instances.

* **Snapshot ID** (starting with `sbs-`): Get it from the snapshot list and use it to restore a new instance from a snapshot.

### Not currently supported

The following E2B capabilities are not currently supported. Calls return 501:

* Code Interpreter (`e2b-code-interpreter` package): Use `sandbox.commands.run("python3 ...")` to run code instead.

* PTY interactive terminal: Use the [Get sandbox terminal](get-sandbox-terminal-api.md) endpoint in the MA API.

* Template Build SDK: template building

* Desktop SDK: desktop control

* Persistent volume storage

* Sandbox forking

* Secret / Webhook

* MCP (`mcp=` parameter, `get_mcp_url`)

* `volume_mounts=`, `iam=`, and `secure=` parameters

* Named snapshots (`createSnapshot(name=...)`) and strict pause (`strict=true`)

> **Note**

> Memory pause and warm resume are not supported. When `autoPauseMemory=true`, `memory=true`, or `mode="full"` is passed, memory and processes are not retained. Execution is handled as file\-system pause, file\-system snapshot, or cold\-start resume.

## Behavior differences from native E2B

|Item |Native E2B |ModelArk standalone sandbox |
|---|---|---|
|Timeout range |— |60 to 604800 seconds (7 days); defaults to 300 seconds if omitted when resuming from a paused state. |
|Timeout timing rule |Lifetime calculated from now |Service idle threshold (`ttl_seconds`), with the timer starting after there are no active sessions |
|Timeout expiration behavior |Destroy |Destroyed by default (consistent with native behavior); can be configured to pause via `lifecycle={"on_timeout": "pause"}`. |
|Pause and resume |Supports memory pause and warm resume |Only the disk is retained, and resume is a cold start; memory, processes, and network connections are not retained. |
|Paused\-state query |Returns the pause mode |In the paused state, `GET /sandboxes/{id}` returns `pauseMode="filesystem"`, indicating that only the disk is retained. |
|Snapshots |Supports memory snapshots and file\-system snapshots |Always creates file\-system snapshots |
|Instance ID |— |Only standalone sandbox instance IDs (starting with `sbi-`) are supported; session IDs are not supported (returns 404). |
|Default working directory |`/home/user` |`/root` (`/workspace` also exists and is writable) |

Pass `lifecycle` when creating the instance to configure the timeout expiration policy:

```python
sandbox = Sandbox.create(
    template="env-xxxxxxxx",
    timeout=300,
    lifecycle={"on_timeout": "pause"},   # Pause after timeout, retaining only the disk.
)
```

If `timeout` is not specified, the default is 300 seconds. When pausing manually, omitting `mode` or passing `mode="full"` is handled as `filesystem`, retaining only the disk.

## FAQs

### Common error codes

HTTP error codes and handling methods for the E2B\-compatible entry point:

|status code |Common cause |Solution |
|---|---|---|
|400 |Invalid parameters or unsupported parameters used, such as `memory` or `autoPauseMemory` not being a Boolean, `autoResume.enabled=true`, `mcp`, `iam`, `volumeMounts`, `timeout` outside the range of 60 to 604800 seconds, or `templateID` not being `env_preset_*`, `env-*`, or `sbs-*`. |Check whether the request parameters are within the scope of [compatible APIs](https://docs.byteplus.com/en/docs/178/128334#compatible-apis); pause, resume, and snapshot operations do not require explicitly passing `mode` or `on_resume`. |
|401 |Missing or invalid API key, or conflicting credentials. |Confirm that `E2B_API_KEY` is a valid API key created in the ModelArk console. |
|403 |No access permission for the corresponding project or resource for the current account or API key, or use of an unsupported JWT credential. |Switch to a ModelArk API key and check the account's or IAM access permissions for the target project. |
|404 |The instance does not exist, has been destroyed, does not belong to the current project, is not a standalone sandbox instance (such as a session ID), or the request accesses an endpoint path or application port that has not been allowed (not 49983). |Check whether `sandboxId` is correct, whether the instance has been deleted, and whether the endpoint is in the compatibility list; custom application ports are not currently open. |
|409 |The instance's current state does not allow the operation, such as calling the data plane on a paused or expired instance, renewing it, changing its timeout or network, or pausing it repeatedly; the cause may also be inconsistent idempotency key parameters or a concurrent operation conflict. |For a paused instance, call `connect` first to resume it; when using the same `Idempotency-Key`, ensure the parameters are consistent, and retry after the previous operation is complete. |
|429 |Concurrency or quota limit exceeded |Reduce the request rate, or contact ModelArk technical support to adjust the quota. |
|501 |An unsupported capability was called, such as template management or building, sandbox event query, IP/CIDR outbound rules, `cpuCount` override, `strict=true` pause, named snapshots, or overriding environment variables, runtime, or specifications when creating from a snapshot. |Use the capabilities listed in [compatible APIs](https://docs.byteplus.com/en/docs/178/128334#compatible-apis). For unsupported capabilities, see [Not currently supported](https://docs.byteplus.com/en/docs/178/128334#unsupported-capabilities). |
|504 |Timed out waiting for the final state during creation, resume, pause, or deletion. |Try again later, or check that the initialization configuration and network of the corresponding environment are working properly. |

### Nonexistent methods

Use the methods listed in [compatible APIs](https://docs.byteplus.com/en/docs/178/128334#compatible-apis). Calling methods that are not listed (such as `Sandbox.fork()` and `sandbox.pty.create()`) returns an error.

### How to restore an instance from a snapshot

Pass the snapshot ID as `template` to `Sandbox.create()`:

```python
sandbox = Sandbox.create(template="sbs-xxxxxxxx")
```

Restoring creates a new instance and does not modify the original snapshot or original instance.

## Learn more

* **Configure sandbox instances**: Create and manage instances with the MA API. See [Configure sandbox instances](sandbox-instance-overview.md).

* **Configure the environment**: See [Configure the cloud environment](configure-cloud-environment.md).
