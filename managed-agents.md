# Managed Agents

ARK Managed Agents: the lifecycle of Agent / Skill / Env / Session / File / Memory Store / Vault, plus the shortcut workflows around a session.

* The `agent` domain covers these resource types: the CLI routes control\-plane operations (Agent/Skill/Env definitions) through the control\-plane API; the data plane (session runtime, files) connects directly;

* The shortcut workflows split by lifecycle stage: `+new-agent` / `+iterate` create and modify, `+new` starts a session, `+tail` / `+debug` / `+export` observe and export;

* Typical chain: `agent create` → `env create` → `session create` → `session events send/stream`.

## +debug

Diagnose a managed agent session (events, errors, and execution state by session\-id)

```Bash
arkcli +debug <session-id>
```

|Flag |Type |Description |
|---|---|---|
|`--limit` |int |Maximum recent events to inspect |
|`--session-thread-id` |string |Filter events by session thread id |

## +export

Export managed agent session diagnostics to a local archive

```Bash
arkcli +export <session-id>
```

|Flag |Type |Description |
|---|---|---|
|`--output` |string |Output .tar.gz path |
|`--limit` |int |Maximum events to export |
|`--session-thread-id` |string |Filter events by session thread id |

## +iterate

Update a managed agent, create a fresh session, then optionally chat

```Bash
arkcli +iterate <agent-id>
```

|Flag |Type |Description |
|---|---|---|
|`--env-id` |string |Environment id for the new session; defaults to the latest environment (alias of \-\-environment\-id) |
|`--environment-id` |string |Environment id for the new session; defaults to the latest environment |
|`--sandbox-instance-id` |string |Bind an existing ready Codex shared sandbox instance; mutually exclusive with \-\-env\-id, \-\-environment\-id, \-\-environment\-overrides, \-\-tos\-path, and payload Environment/EnvironmentId; Resources may contain files only |
|`--title` |string |New session title |
|`--resource` |string |Resources array for the new session |
|`--tos-path` |string |TOS directory to mount, e.g. tos://bucket/prefix/ |
|`--vault-id` |string_slice |Vault id for the new session; comma\-separated or repeated |
|`--vault-ids` |string_slice |Vault IDs for the new session; comma\-separated or repeated |
|`--tags` |string |Session tags map or tag array |
|`--agent-overrides` |string |AgentWithOverrides object; inline JSON/YAML or @file |
|`--environment-overrides` |string |EnvironmentWithOverrides object; inline JSON/YAML or @file |
|`--message` |string |Send one message after creating the session, then exit when the session becomes idle |
|`--session-thread-id` |string |Target session thread id for the first message / REPL |
|`--no-event-deltas` |bool |Do not request streaming delta frames (event_start/event_delta); use complete events only |
|`--raw` |bool |Print raw NDJSON stream events when chatting |
|`--no-chat` |bool |Only update agent and create session; do not enter chat/REPL |
|`--diff` |bool |Preview update/session/chat requests without changing remote state |
|`--file` |string |Path to a JSON/YAML UpdateAgentRequest payload. Use \- or omit \-\-file to read stdin |
|`--version` |int |Optional current agent version. If omitted or 0, the CLI reads GetAgent automatically; a positive value pins the concurrency check |
|`--name` |string |Agent name |
|`--display-name` |string |Agent display name |
|`--base-agent-runtime` |string |Native Codex / DeepSeek Harness runtime configuration object (JSON/YAML or @file); requires base agent type codex or deepseek\-harness; {} clears, while null retains the existing value on update |
|`--model` |string |Model ID or object with id/provider/speed/thinking/reasoning_effort/service_tier |
|`--speed` |string |Legacy\-compatible model speed |
|`--thinking` |string |Model thinking mode |
|`--reasoning-effort` |string |Model reasoning effort |
|`--service-tier` |string |Model service tier |
|`--description` |string |Agent description |
|`--system` |string |System prompt, or @file to read from disk |
|`--tool` |string_slice |Replace the tool list; repeat the flag or pass an array; use [] to clear the list |
|`--mcp-server` |string_slice |Replace the MCP server list; repeat the flag or pass an array; use [] to clear the list |
|`--skill` |string_slice |Replace the skill list; repeat the flag or pass an array; use [] to clear the list |
|`--multiagent` |string |Multiagent config object |
|`--context-management` |string |Automatic context compaction policy as a JSON/YAML array, null, or @file; null leaves the policy unset, while [] clears custom settings without disabling compaction |
|`--metadata` |string |Metadata patch map object; null value deletes a key |

## +new

ARK Managed Agent runtime commands: start a new agent session (`+new session`), create a new agent definition (`+new-agent`), and iterate on an existing agent (`+iterate`).

* Task\-oriented entry points covering the define → session → iterate chain;

* Underlying resources are managed by the `agent` domain; these commands are the shortest path to getting an agent running.

### +new session

Create a fresh managed\-agent session, then chat

```Bash
arkcli +new session [agent-id]
```

|Flag |Type |Description |
|---|---|---|
|`--model-header-env` |string_slice |Request\-only model header mapping HeaderName=ENV_NAME; repeatable; the environment variable supplies the complete header value |
|`--agent-id` |string |Agent id for creating a fresh chat session |
|`--agent-version` |int |Agent version for the fresh chat session |
|`--env-id` |string |Environment id for the fresh chat session (alias of \-\-environment\-id) |
|`--environment-id` |string |Environment id for the fresh chat session |
|`--sandbox-instance-id` |string |Bind an existing ready Codex shared sandbox instance; mutually exclusive with \-\-env\-id, \-\-environment\-id, \-\-environment\-overrides, \-\-tos\-path, and payload Environment/EnvironmentId; Resources may contain files only |
|`--title` |string |Fresh session title |
|`--resource` |string |Resources array for the fresh session |
|`--tos-path` |string |TOS directory to mount, e.g. tos://bucket/prefix/ |
|`--vault-id` |string_slice |Vault id for the fresh session; comma\-separated or repeated |
|`--vault-ids` |string_slice |Vault IDs for the fresh session; comma\-separated or repeated |
|`--tags` |string |Fresh session tags map or tag array |
|`--agent-overrides` |string |AgentWithOverrides object; inline JSON/YAML or @file |
|`--environment-overrides` |string |EnvironmentWithOverrides object; inline JSON/YAML or @file |
|`--message` |string |Send one message, then exit when the session returns to idle |
|`--session-thread-id` |string |Target session thread id |
|`--no-event-deltas` |bool |Do not request streaming delta frames (event_start/event_delta); use complete events only |
|`--max-event-chars` |int |Maximum characters shown for rendered event text; default 2000, 0 means unlimited |
|`--raw` |bool |Print raw NDJSON stream events |

## +new\-agent

Create a managed agent from structured fields, optionally forking an existing agent

```Bash
arkcli +new-agent
```

|Flag |Type |Description |
|---|---|---|
|`--fork` |string |Existing agent id to copy before applying overrides |
|`--from` |string |Alias of \-\-fork |
|`--no-echo` |bool |Skip the final GetAgent echo and print CreateAgent response only |
|`--file` |string |Path to a JSON/YAML CreateAgentRequest payload. Use \- or omit \-\-file to read stdin |
|`--name` |string |Agent name |
|`--display-name` |string |Agent display name |
|`--base-agent` |string |Base runtime type: codex \| deepseek\-harness; not an agent resource ID |
|`--base-agent-runtime` |string |Native Codex / DeepSeek Harness runtime configuration object (JSON/YAML or @file); requires base agent type codex or deepseek\-harness; {} clears, while null retains the existing value on update |
|`--model` |string |Model ID or object with id/provider/speed/thinking/reasoning_effort/service_tier |
|`--speed` |string |Legacy\-compatible model speed |
|`--thinking` |string |Model thinking mode |
|`--reasoning-effort` |string |Model reasoning effort |
|`--service-tier` |string |Model service tier |
|`--description` |string |Agent description |
|`--system` |string |System prompt, or @file to read from disk |
|`--tool` |string_slice |Full Tools array replacement. For non\-native runtimes, if omitted, arkcli sends the default agent_toolset_20260701. Native runtimes such as codex and deepseek\-harness do not receive a default toolset; pass [] to disable defaults |
|`--mcp-server` |string_slice |MCP server object; repeatable or pass an array |
|`--skill` |string_slice |Custom/Ark skill object; repeatable or pass an array. Bare skill\-xxx IDs omit Version to use the latest custom skill. SkillHub/market skills are not supported; use custom skill\-\* IDs or \-\-skill\-zip |
|`--skill-zip` |string_slice |Local skill zip package to upload via CreateSkill and attach as a custom skill; repeatable |
|`--multiagent` |string |Multiagent config object |
|`--context-management` |string |Automatic context compaction policy as a JSON/YAML array, null, or @file; null leaves the policy unset, while [] clears custom settings without disabling compaction |
|`--metadata` |string |Metadata map object |
|`--tags` |string |Tags map or tag array |
|`--show-system` |bool |Show the full System prompt in table output |
|`--yes` |bool |In an interactive terminal, skip the [y/N] model\-activation prompt. Non\-interactive mode refuses activation unless ARKCLI_ALLOW_HEADLESS_ACTIVATION=1 is set. |

## +tail

Tail managed agent session events

```Bash
arkcli +tail <session-id>
```

|Flag |Type |Description |
|---|---|---|
|`--after` |string |Pagination cursor: return events after this event ID |
|`--before` |string |Pagination cursor: return events before this event ID |
|`--since` |string |Pagination cursor or event\-time lower bound |
|`--created-after` |string |Event created_at lower bound (RFC3339) |
|`--created-before` |string |Event created_at upper bound (RFC3339) |
|`--type` |string_slice |Event type filter; repeatable or comma\-separated |
|`--session-thread-id` |string |Filter by session thread id |
|`--no-event-deltas` |bool |Do not request streaming delta frames (event_start/event_delta); use complete events only |
|`--max-event-chars` |int |Maximum characters shown for rendered event text; default 2000, 0 means unlimited |
|`--order` |string |Sort order: asc \| desc |
|`--raw` |bool |Print raw NDJSON events instead of the human\-readable tail view |

## agent

Lifecycle management for ARK Managed Agents: Agent, Skill, Environment (Env), Session, File, Memory Store, and Vault (credentials / MCP OAuth).

* For control\-plane operations (Agent/Skill/Env definitions), the CLI uses the control\-plane API; the data plane (session runtime, file upload/download) connects directly. The CLI routes operations automatically;

* Typical chain: `agent create` → `env create` → `session create` → drive execution via `session events send/stream`;

* `session compact/upgrade` and `env work stats` handle long\-session compaction, hot upgrades, and self\-hosted environment queue statistics;

* `vault credentials` and `vault oauth-flow` manage secrets without exposing them in shell history.

### agent +mcp\-login

Create a vault MCP OAuth flow, open the authorization URL, and wait for callback

```Bash
arkcli agent +mcp-login
```

|Flag |Type |Description |
|---|---|---|
|`--vault-id` |string (required) |Vault id |
|`--display-name` |string |Credential display name |
|`--name` |string |Alias of \-\-display\-name |
|`--mcp-server-url` |string (required) |MCP server URL |
|`--callback-host` |string |Local callback listen host (default: 127.0.0.1) |
|`--callback-port` |int |Local callback listen port; 0 means auto\-pick |
|`--callback-path` |string |Local callback HTTP path (default: /callback) |
|`--timeout` |string |Maximum time to wait for callback, e.g. 5m or 300s (default: 5m0s) |
|`--source` |string |Flow source marker (default: arkcli\-mcp\-login) |
|`--client-id` |string |OAuth client id for custom MCP/provider override mode |
|`--client-secret` |string |OAuth client secret, or @file to read from disk |
|`--no-open` |bool |Do not open browser automatically; print authorization URL instead |

### agent agent create

Create a managed agent definition (name, model, system prompt, skills, tools)

```Bash
arkcli agent agent create
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML CreateAgentRequest payload. Use \- or omit \-\-file to read stdin |
|`--name` |string |Agent name |
|`--display-name` |string |Agent display name |
|`--base-agent` |string |Base runtime type: codex \| deepseek\-harness; not an agent resource ID |
|`--base-agent-runtime` |string |Native Codex / DeepSeek Harness runtime configuration object (JSON/YAML or @file); requires base agent type codex or deepseek\-harness; {} clears, while null retains the existing value on update |
|`--model` |string |Model ID or object with id/provider/speed/thinking/reasoning_effort/service_tier |
|`--speed` |string |Legacy\-compatible model speed |
|`--thinking` |string |Model thinking mode |
|`--reasoning-effort` |string |Model reasoning effort |
|`--service-tier` |string |Model service tier |
|`--description` |string |Agent description |
|`--system` |string |System prompt, or @file to read from disk |
|`--tool` |string_slice |Full Tools array replacement. For non\-native runtimes, if omitted, arkcli sends the default agent_toolset_20260701. Native runtimes such as codex and deepseek\-harness do not receive a default toolset; pass [] to disable defaults |
|`--mcp-server` |string_slice |MCP server object; repeatable or pass an array |
|`--skill` |string_slice |Custom/Ark skill object; repeatable or pass an array. Bare skill\-xxx IDs omit Version to use the latest custom skill. SkillHub/market skills are not supported; use custom skill\-\* IDs or \-\-skill\-zip |
|`--skill-zip` |string_slice |Local skill zip package to upload via CreateSkill and attach as a custom skill; repeatable |
|`--multiagent` |string |Multiagent config object |
|`--context-management` |string |Automatic context compaction policy as a JSON/YAML array, null, or @file; null leaves the policy unset, while [] clears custom settings without disabling compaction |
|`--metadata` |string |Metadata map object |
|`--tags` |string |Tags map or tag array |
|`--show-system` |bool |Show the full System prompt in table output |
|`--yes` |bool |In an interactive terminal, skip the [y/N] model\-activation prompt. Non\-interactive mode refuses activation unless ARKCLI_ALLOW_HEADLESS_ACTIVATION=1 is set. |

### agent agent delete

Delete a managed agent together with all of its sessions (requires confirmation, or pass \-\-yes)

```Bash
arkcli agent agent delete <agent-id>
```

|Flag |Type |Description |
|---|---|---|
|`--yes` |bool |Skip interactive confirmation for hard delete and cascading session deletion |

### agent agent get

Show a managed agent definition (config, version, bound skills; \-\-show\-system reveals the full system prompt)

```Bash
arkcli agent agent get <agent-id>
```

|Flag |Type |Description |
|---|---|---|
|`--version` |int |Agent version |
|`--show-system` |bool |Show the full System prompt in table output |

### agent agent list

List managed agents with filters (name, id, time range) and pagination

```Bash
arkcli agent agent list
```

|Flag |Type |Description |
|---|---|---|
|`--created-at-gte` |string |Filter by creation time lower bound (RFC3339) |
|`--created-at-lte` |string |Filter by creation time upper bound (RFC3339) |
|`--limit` |int |Page size |
|`--page` |string |Page cursor/page number |
|`--id` |string |Filter by agent id |
|`--ids` |string_slice |Filter by agent IDs, comma\-separated or repeated |
|`--name` |string |Filter by agent name |
|`--display-name` |string |Filter by agent display name |
|`--sort-by` |string |Sort field |
|`--sort-order` |string |Sort order: Asc \| Desc |
|`--show-system` |bool |Show the full System prompt in table output |

### agent agent update

Update a managed agent definition (name, model, skills; \-\-file accepts a JSON/YAML payload)

```Bash
arkcli agent agent update <agent-id>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML UpdateAgentRequest payload. Use \- or omit \-\-file to read stdin |
|`--version` |int |Optional current agent version. If omitted or 0, the CLI reads GetAgent automatically; a positive value pins the concurrency check |
|`--name` |string |Agent name |
|`--display-name` |string |Agent display name |
|`--base-agent-runtime` |string |Native Codex / DeepSeek Harness runtime configuration object (JSON/YAML or @file); requires base agent type codex or deepseek\-harness; {} clears, while null retains the existing value on update |
|`--model` |string |Model ID or object with id/provider/speed/thinking/reasoning_effort/service_tier |
|`--speed` |string |Legacy\-compatible model speed |
|`--thinking` |string |Model thinking mode |
|`--reasoning-effort` |string |Model reasoning effort |
|`--service-tier` |string |Model service tier |
|`--description` |string |Agent description |
|`--system` |string |System prompt, or @file to read from disk |
|`--tool` |string_slice |Replace the tool list; repeat the flag or pass an array; use [] to clear the list |
|`--mcp-server` |string_slice |Replace the MCP server list; repeat the flag or pass an array; use [] to clear the list |
|`--skill` |string_slice |Replace the skill list; repeat the flag or pass an array; use [] to clear the list |
|`--multiagent` |string |Multiagent config object |
|`--context-management` |string |Automatic context compaction policy as a JSON/YAML array, null, or @file; null leaves the policy unset, while [] clears custom settings without disabling compaction |
|`--metadata` |string |Metadata patch map object; null value deletes a key |

### agent agent versions

List version history of a managed agent

```Bash
arkcli agent agent versions <agent-id>
```

|Flag |Type |Description |
|---|---|---|
|`--limit` |int |Page size |
|`--page` |string |Page cursor/page number |

### agent sandbox\-instance

Manage Codex shared sandbox instances. Bind one to a session with `--sandbox-instance-id`; shared sessions require a ready instance and a Codex agent. The binding is mutually exclusive with `--env-id`, `--environment-id`, `--environment-overrides`, `--tos-path`, and payload `Environment`/`EnvironmentId`; Resources may contain files only.

|Subcommand |Description |
|---|---|
|`sandbox-instance create` |Create an instance: \-\-name and \-\-idempotency\-key are required; \-\-environment\-id selects the source Environment template (required); optional \-\-runtime (loop\|codex\|dsh), \-\-expiration\-policy (pause\|delete), \-\-ttl\-seconds (300–86400), \-\-description, \-\-metadata, \-\-wait, and \-\-timeout (default 300 seconds). After an uncertain result, reuse the same idempotency key and request body; a wait timeout does not cancel creation |
|`sandbox-instance get <sandbox-instance-id>` |Get the instance and its asynchronous status; \-\-wait waits for ready and \-\-timeout bounds the local wait |
|`sandbox-instance list` |List instances: \-\-status / \-\-limit / \-\-page (opaque next_page cursor); supports global \-\-page\-all |
|`sandbox-instance update <sandbox-instance-id>` |Change at least one of \-\-description, \-\-metadata, or \-\-expires\-at (RFC3339); an empty description clears it, and expires\-at does not promise automatic deletion |
|`sandbox-instance delete <sandbox-instance-id>` |Delete the instance while preserving session history; \-\-yes is required and \-\-force permits deletion with running or queued tasks |

### agent opentelemetry

Manage an agent's external OpenTelemetry OTLP Traces and Metrics export configuration.

|Subcommand |Description |
|---|---|
|`opentelemetry create <agent-id>` |Create a destination: \-\-state (enabled\|disabled), \-\-traces\-enabled, \-\-traces\-endpoint\-url, and \-\-traces\-headers are required ({} explicitly clears headers); when Metrics is configured, \-\-metrics\-enabled, \-\-metrics\-endpoint\-url, and \-\-metrics\-headers are also required |
|`opentelemetry get <agent-id>` |Get the current destination and response etag; each signal returns only header_names, never credential values |
|`opentelemetry update <agent-id>` |Change at least one field; \-\-if\-matchis required. Changing a signal's endpoint URL requires explicitly submitting that signal's headers |
|`opentelemetry delete <agent-id>` |Delete the destination: \-\-yes is required and \-\-if\-match is optional |
|`opentelemetry test <agent-id>` |Send a real synthetic probe Span to the saved Trace receiver; returns result, counts_known, accepted, rejected, and retryable |

create/update also support \-\-file, \-\-display\-name, \-\-traces\-content\-mode, \-\-traces\-max\-content\-bytes, and \-\-metrics\-time (1, 2, 4, 12, or 24 hours; default 24). Top\-level shared headers are forbidden; set traces.headers and metrics.headers separately. \-\-traces\-headers and \-\-metrics\-headers accept a JSON/YAML string map or @file. \-\-dry\-run previews for create/update/delete/test redact every signal's headers to header_names.

### agent env create

Create a managed agent environment

```Bash
arkcli agent env create
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--name` |string |Environment name |
|`--description` |string |Environment description |
|`--config` |string |Env config object |
|`--networking-type` |string |Environment networking type: limited \| unrestricted; on update, omission preserves the current value |
|`--allowed-host` |string_slice |Allowed host for limited networking; repeatable or comma\-separated; defaults the type to limited when unset |
|`--denied-host` |string_slice |Denied host for unrestricted networking; repeatable or comma\-separated; defaults the type to unrestricted when unset |
|`--metadata` |string |Metadata map object |
|`--scope` |string |Environment scope |
|`--runtime-type` |string |Environment runtime: cloud \| self_hosted (Config.Type) |

Allowed hosts are valid only with limited networking; denied hosts are valid only with unrestricted networking.

### agent env delete

Delete a managed agent environment

```Bash
arkcli agent env delete <environment-id>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--yes` |bool |Skip interactive deletion confirmation |

### agent env get

Get a managed agent environment

```Bash
arkcli agent env get <environment-id>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |

### agent env list

List managed agent environments

```Bash
arkcli agent env list
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--limit` |int |Page size |
|`--page` |string |Page cursor/page number |
|`--id` |string |Filter by environment id |
|`--name` |string |Filter by environment name |
|`--sort-by` |string |Sort field |
|`--sort-order` |string |Sort order: Asc \| Desc |

### agent env update

Update a managed agent environment

```Bash
arkcli agent env update <environment-id>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--name` |string |Environment name |
|`--description` |string |Environment description |
|`--config` |string |Env config object |
|`--networking-type` |string |Environment networking type: limited \| unrestricted; on update, omission preserves the current value |
|`--allowed-host` |string_slice |Allowed host for limited networking; repeatable or comma\-separated; defaults the type to limited when unset |
|`--denied-host` |string_slice |Denied host for unrestricted networking; repeatable or comma\-separated; defaults the type to unrestricted when unset |
|`--metadata` |string |Metadata map object |
|`--scope` |string |Environment scope |

On update, explicit flags are merged with the existing `Config.Networking` before validation: allowed hosts require limited networking, while denied hosts require unrestricted networking.

### agent env work get

Get a self\-hosted work item

```Bash
arkcli agent env work get <environment-id> <work-id>
```

### agent env work list

List self\-hosted environment work items

```Bash
arkcli agent env work list <environment-id>
```

|Flag |Type |Description |
|---|---|---|
|`--limit` |int |Page size |
|`--page` |string |Page cursor/page number |

### agent env work stats

Get self\-hosted work queue statistics

```Bash
arkcli agent env work stats <environment-id>
```

### agent env work stop

Request to stop a work item

```Bash
arkcli agent env work stop <environment-id> <work-id>
```

|Flag |Type |Description |
|---|---|---|
|`--force` |bool |Immediately mark the work as stopped; this does not guarantee the remote sandbox has exited |
|`--yes` |bool |Confirm stopping this work item |

### agent file delete

Delete a file from the ARK Files store

```Bash
arkcli agent file delete <file-id> --yes
```

|Flag |Type |Description |
|---|---|---|
|`--yes` |bool (required) |Confirm deletion; the command refuses to run without it in both interactive and non\-interactive modes |

### agent file download

Download a file's content to a new local file via a freshly signed URL; existing files are never overwritten (arkcli v1.0.67)

```Bash
arkcli agent file download <file-id> --output <path>
```

|Flag |Type |Description |
|---|---|---|
|`--output` |string |New output file path (required); the parent directory must already exist |

Data\-plane command. Maximum file size is 1 GiB; the CLI refetches file metadata and a signed download URL before downloading, then verifies the downloaded size and prints a local sha256 checksum. Supports `--dry-run` to preview the plan without any request or write.

### agent file get

Get a file's metadata from the ARK Files store

```Bash
arkcli agent file get <file-id>
```

### agent file list

List files uploaded to the ARK Files store

```Bash
arkcli agent file list
```

|Flag |Type |Description |
|---|---|---|
|`--limit` |int |Page size |
|`--after` |string |Pagination cursor: return files after this file ID |
|`--order` |string |Sort order: asc \| desc |
|`--purpose` |string |File purpose (default: user_data) |
|`--session-id` |string |Filter files by managed\-agent session scope |

### agent file upload

Upload a local file or register a URL with the ARK Files store and return a file_id

```Bash
arkcli agent file upload
```

|Flag |Type |Description |
|---|---|---|
|`--path` |string |Local file path to upload as the multipart field `file` |
|`--url` |string |HTTP/HTTPS URL or tos:// URI to register; mutually exclusive with \-\-path |
|`--purpose` |string |File purpose (default: user_data) |
|`--session-id` |string |Attach Ark\-Agent\-Session\-Id header for managed\-agent session\-scoped files |
|`--tos` |string |TOS storage object, e.g. '{bucket: b, prefix: arkfiles/}' |
|`--preprocess-configs` |string |Preprocess configs object |
|`--expire-at` |int |UTC Unix timestamp in seconds |
|`--wait-active` |bool |Poll file get until status becomes active before returning |
|`--wait-timeout` |int |Maximum seconds to wait with \-\-wait\-active; default 120 |
|`--wait-interval` |int |Polling interval in seconds with \-\-wait\-active; default 2 |

### agent file wait

Wait until a file reaches active status

```Bash
arkcli agent file wait <file-id>
```

|Flag |Type |Description |
|---|---|---|
|`--wait-timeout` |int |Maximum seconds to wait; default 120 |
|`--wait-interval` |int |Polling interval in seconds; default 2 |

### agent memory\-store create

Create a memory store

```Bash
arkcli agent memory-store create
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--name` |string |Memory store name |
|`--description` |string |Memory store description |

### agent memory\-store creators

List memory store creators

```Bash
arkcli agent memory-store creators
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |

### agent memory\-store delete

Delete a memory store

```Bash
arkcli agent memory-store delete <store-id>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--yes` |bool |Skip interactive deletion confirmation |

### agent memory\-store get

Get a memory store

```Bash
arkcli agent memory-store get <store-id>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |

### agent memory\-store list

List memory stores

```Bash
arkcli agent memory-store list
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--limit` |int |Page size |
|`--page` |string |Page cursor/page number |
|`--name` |string |Filter by memory store name |
|`--created-by` |string_slice |User IDs of creators; comma\-separated or repeated |

### agent memory\-store memories batch\-create

Batch create memories

```Bash
arkcli agent memory-store memories batch-create <store-id>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--items` |string |Memory items array |

### agent memory\-store memories create

Create a memory

```Bash
arkcli agent memory-store memories create <store-id>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--path` |string |Memory path |
|`--content` |string |Memory content, or @file to read from disk |

### agent memory\-store memories delete

Delete a memory

```Bash
arkcli agent memory-store memories delete <store-id> [memory-id]
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--yes` |bool |Skip interactive deletion confirmation |
|`--memory-id` |string |Memory id |

### agent memory\-store memories get

Get a memory

```Bash
arkcli agent memory-store memories get <store-id> [memory-id]
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--memory-id` |string |Memory id |
|`--view` |string |Memory view: basic \| full |

### agent memory\-store memories list

List memories in a memory store

```Bash
arkcli agent memory-store memories list <store-id>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--limit` |int |Page size |
|`--page` |string |Page cursor/page number |
|`--path-prefix` |string |Memory path prefix (default: /) |
|`--updated-after` |string |Filter memories updated after this time (RFC3339) |
|`--depth` |int |List depth |

### agent memory\-store memories update

Update a memory

```Bash
arkcli agent memory-store memories update <store-id> [memory-id]
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--memory-id` |string |Memory id |
|`--path` |string |Memory path |
|`--content` |string |Memory content, or @file to read from disk |
|`--content-sha256` |string |Expected current content sha256 for optimistic locking |

### agent memory\-store update

Update a memory store

```Bash
arkcli agent memory-store update <store-id>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--name` |string |Memory store name |
|`--description` |string |Memory store description |

### agent model config

Query supported runtime parameter values and defaults for a foundation model

```Bash
arkcli agent model config <foundation-model-name>
```

|Flag |Type |Description |
|---|---|---|
|`--provider` |string |Model provider used to look up metadata (does not change account or product) (default: ark) |
|`--key` |string_slice |Metadata key; repeat or comma\-separate; if omitted, all keys are queried |

### agent model list

List foundation models available as managed\-agent backbones

```Bash
arkcli agent model list
```

|Flag |Type |Description |
|---|---|---|
|`--usage` |string |Model usage: agent (primary agent model, default) or tool (tool model) |
|`--query` |string |User intent or keyword for enriching/ranking the ArkModels managed\-agent whitelist |
|`--name` |string |Filter by model name substring |
|`--refresh-cache` |bool |Refresh the full\-version ArkModels cache synchronously; do not retry during the failure cooldown; query mode also refreshes search caches |
|`--include-all` |bool |Skip the selected usage's support filter; include all models with capability flags |
|`--primary-only` |bool |Keep only primary versions from the complete model catalog |

### agent session artifacts export

Download all registered session artifacts (purpose=agent) into a new local directory (arkcli v1.0.67)

```Bash
arkcli agent session artifacts export <session-id> --output <dir>
```

|Flag |Type |Description |
|---|---|---|
|`--output` |string |New output directory (required); its parent must exist and the directory itself must not |
|`--limit` |int |Files per page (1–1000; default 100) |

Data\-plane command. Iterates all pages automatically (no `--page-all` needed); if the listing exceeds the `--page-limit` page budget, the command fails before downloading. Each file is saved under a numbered subdirectory with its base name preserved, and a manifest.json (file ID, original filename, relative path, size, SHA256) is written once all downloads finish. The export covers registered purpose=agent files within the page budget — it is not a sandbox or workspace snapshot. Supports `--dry-run` to preview the plan.

### agent session artifacts list

List registered session artifacts (purpose=agent); this is not the sandbox filesystem (arkcli v1.0.67)

```Bash
arkcli agent session artifacts list <session-id>
```

|Flag |Type |Description |
|---|---|---|
|`--limit` |int |Files per page (1–1000; default 100) |
|`--after` |string |Pagination cursor: return artifacts after this Files last_id value from the same session |

Data\-plane command. Returns a single page by default; `--page-all` follows pagination (up to 10 pages by default, adjustable with `--page-limit`). Only a listing that starts from the first page and returns `listing_complete=true` has traversed all current artifacts; a running session may still produce new files afterwards.

### agent session compact

Compact the active context of an idle managed\-agent session

```Bash
arkcli agent session compact <session-id>
```

|Flag |Type |Description |
|---|---|---|
|`--model-header-env` |string_slice |Request\-only model header mapping HeaderName=ENV_NAME; repeatable; the environment variable supplies the complete header value |
|`--instructions` |string |Optional compaction instructions, or @file |
|`--session-thread-id` |string |Target session thread id |
|`--timeout` |int |Completion timeout in seconds; default 120 |
|`--poll` |bool |Poll the event list instead of opening the SSE stream |
|`--raw` |bool |Print raw NDJSON events |

### agent session create

Create a managed agent session

```Bash
arkcli agent session create
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--agent-id` |string |Agent id |
|`--agent-version` |int |Agent version |
|`--agent` |string |Resolved agent object; overrides only \-\-agent\-id when set. An explicit \-\-agent\-version is still sent |
|`--env-id` |string |Environment id (alias of \-\-environment\-id) |
|`--environment-id` |string |Environment id |
|`--sandbox-instance-id` |string |Bind an existing ready Codex shared sandbox instance; mutually exclusive with \-\-env\-id, \-\-environment\-id, \-\-environment\-overrides, \-\-tos\-path, and payload Environment/EnvironmentId; Resources may contain files only |
|`--title` |string |Session title |
|`--resource` |string |Resources array |
|`--tos-path` |string |TOS directory to mount, e.g. tos://bucket/prefix/; appends a type=tos resource |
|`--vault-id` |string_slice |Vault id; comma\-separated or repeated |
|`--vault-ids` |string_slice |Vault IDs, comma\-separated or repeated |
|`--tags` |string |Tags map or tag array |
|`--agent-overrides` |string |AgentWithOverrides object; inline JSON/YAML or @file |
|`--environment-overrides` |string |EnvironmentWithOverrides object; inline JSON/YAML or @file |

### agent session delete

Delete a managed agent session

```Bash
arkcli agent session delete <session-id>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--yes` |bool |Skip interactive deletion confirmation |

### agent session events list

List managed agent session events

```Bash
arkcli agent session events list <session-id>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML request body. Use \- or omit \-\-file to read stdin |
|`--limit` |int |Page size |
|`--page` |string |Page cursor/page number |
|`--after` |string |Pagination cursor: return events after this event ID |
|`--before` |string |Pagination cursor: return events before this event ID |
|`--since` |string |Pagination cursor or event\-time lower bound |
|`--created-after` |string |Event created_at lower bound (RFC3339) |
|`--created-before` |string |Event created_at upper bound (RFC3339) |
|`--type` |string_slice |Event type filter; repeatable or comma\-separated |
|`--session-thread-id` |string |Filter by session thread id |
|`--order` |string |Sort order: asc \| desc |

### agent session events send

Send managed agent session events

```Bash
arkcli agent session events send <session-id>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML request body. Use \- or omit \-\-file to read stdin |
|`--events` |string |Events array; more than one event is sent serially in order (non\-atomic) |
|`--model-header-env` |string_slice |Request\-only model header mapping HeaderName=ENV_NAME; repeatable; the environment variable supplies the complete header value |
|`--event` |string |Single event object |
|`--event-id` |string |Stable event ID for retry deduplication; requires exactly one event and must match any ID already present |
|`--type` |string |Single event type, e.g. user.message |
|`--text` |string |Text for user.message |
|`--content` |string |Content string, or @file to read from disk |
|`--image` |string_slice |Image file id or @local path; repeatable or comma\-separated |
|`--document` |string_slice |Document/PDF file id or @local path; repeatable or comma\-separated |
|`--purpose` |string |File purpose for local \-\-image/\-\-document uploads (default: user_data) |
|`--wait-timeout` |int |Seconds for local uploads, initial \-\-stream/\-\-wait stage, or \-\-poll; default 120 |
|`--wait-interval` |int |Polling interval in seconds for local multimodal uploads; default 2 |
|`--session-thread-id` |string |Target session thread id |
|`--no-event-deltas` |bool |Do not request streaming delta frames (event_start/event_delta); use complete events only |
|`--max-event-chars` |int |Maximum characters shown for rendered event text; default 2000, 0 means unlimited |
|`--stream` |bool |After sending, open the SSE event stream and wait until terminal; falls back to event\-list polling on timeout |
|`--wait` |bool |Compatibility alias for \-\-stream; the command may return immediately for large payloads unless \-\-stream is explicitly specified |
|`--wait-fallback-timeout` |int |Seconds to keep polling after the stream timeout; default 120 |
|`--poll` |bool |After sending, poll events list until terminal instead of opening a stream; useful for large or long\-running requests |
|`--poll-interval` |int |Polling interval in seconds with \-\-poll; default 2 |
|`--raw` |bool |With \-\-stream, \-\-wait, or \-\-poll, print raw NDJSON events instead of human\-readable lines |
|`--tool-use-id` |string |Tool use id for user.tool_confirmation |
|`--permission-request-id` |string |Optional permission request id for user.tool_confirmation |
|`--custom-tool-use-id` |string |Custom tool use id for user.custom_tool_result |
|`--result` |string |Result value, e.g. allow \| deny |

Send `span.hook_result` with `--event` or `--events`. It requires `point`, `hook_request_id`, and a `payload` object; `payload.status` must be `ok`, `error`, `timeout`, or `canceled`. When `point=user_input` and `decision` is present, `type=block` requires a non\-empty `reason`, while `type=continue` must not set `reason`.

```Bash
arkcli agent session events send <session-id> --event '{"type":"span.hook_result","point":"user_input","hook_request_id":"hr-1","payload":{"status":"ok","decision":{"type":"continue"}}}'
```

### agent session events stream

Stream managed agent session events

```Bash
arkcli agent session events stream <session-id>
```

|Flag |Type |Description |
|---|---|---|
|`--after` |string |Pagination cursor: return events after this event ID |
|`--before` |string |Pagination cursor: return events before this event ID |
|`--since` |string |Pagination cursor or event\-time lower bound |
|`--created-after` |string |Event created_at lower bound (RFC3339) |
|`--created-before` |string |Event created_at upper bound (RFC3339) |
|`--type` |string_slice |Event type filter; repeatable or comma\-separated |
|`--session-thread-id` |string |Filter by session thread id |
|`--no-event-deltas` |bool |Do not request streaming delta frames (event_start/event_delta); use complete events only |
|`--max-event-chars` |int |Maximum characters shown for rendered event text; default 2000, 0 means unlimited |
|`--order` |string |Sort order: asc \| desc |

### agent session fork

Fork a new session from an existing native\-runtime session; Codex and DeepSeek Harness are supported. Goal and Plan modes are not inherited, and initial events may start running immediately.

```Bash
arkcli agent session fork <session-id>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML fork request |
|`--after-turn-id` |string |Fork after this turn; mutually exclusive with \-\-before\-turn\-id |
|`--before-turn-id` |string |Fork before this turn; mutually exclusive with \-\-after\-turn\-id |
|`--title` |string |New session title |
|`--tags` |string |New session tags array as JSON/YAML or @file |
|`--environment-id` |string |New session Environment ID; mutually exclusive with \-\-environment\-overrides |
|`--environment-overrides` |string |Environment override object as JSON/YAML or @file; written to environment; id is required, and the CLI supplies type=environment_with_overrides when omitted |
|`--agent-overrides` |string |Agent override object as JSON/YAML or @file; written to agent; id is required, only id/version/model are allowed, and the CLI supplies type=agent_with_overrides when omitted |
|`--initial-events` |string |Initial event array as JSON/YAML or @file; up to 50 user.message events or one user.define_outcome event |

Minimal override\-object examples (`type` may be omitted because the CLI supplies it):

```Bash
arkcli agent session fork <session-id> --environment-overrides '{"id":"env-xxx"}'
arkcli agent session fork <session-id> --agent-overrides '{"id":"ag-xxx"}'
```

### agent session trajectory

Read or export ATIF trajectory snapshots.

|Subcommand |Description |
|---|---|
|`session trajectory get <session-id>` |Get an ATIF snapshot: \-\-snapshot\-id selects a fixed snapshot; omission resolves the current snapshot and may generate one. \-\-payload\-path reads a referenced file within the fixed snapshot |
|`session trajectory export <session-id>` |Export one snapshot and its referenced files with SHA256 verification: \-\-snapshot\-id is optional and \-\-output is required and must name a new directory. Partial files remain on failure without a completion manifest; the manifest records source completeness and issues and does not guarantee full history |

### agent session usage

Read Open session usage, including per\-model video tool usage.

```Bash
arkcli agent session usage <session-id>
```

### agent session goal

Manage runtime goals for a confirmed Codex or DeepSeek Harness session. HTTP acceptance of a write does not confirm that it took effect; inspect goal get and session events for runtime receipts.

|Subcommand |Description |
|---|---|
|`session goal set <session-id>` |Set a goal: \-\-objective is required (1–4000 characters); \-\-token\-budget is Codex\-only and \-\-max\-goal\-rounds is DeepSeek\-Harness\-only, and both must be positive integers. Token budget is not a billing cap |
|`session goal clear <session-id>` |Clear the runtime goal |
|`session goal pause <session-id>` / `session goal resume <session-id>` |Pause / resume the goal |
|`session goal get <session-id>` |Read the latest observed goal from paired main\-thread events |
|`session goal wait <session-id>` |Wait across turns for a goal stop state: \-\-timeout defaults to 300 seconds and is capped at 86400; local timeout does not pause the goal |

### agent session plan

Manage Plan mode for a confirmed Codex or DeepSeek Harness session; the DeepSeek Harness preset or orchestration settings may disable this capability.

|Subcommand |Description |
|---|---|
|`session plan enter <session-id>` |Enter Plan mode, optionally passing \-\-objective to start planning |
|`session plan exit <session-id>` |Exit Plan mode; execution starts only when \-\-objective is explicitly provided |
|`session plan confirm <session-id>` |Confirm the latest plan: \-\-plan\-event\-id and \-\-objective are required, and the event ID must match the latest observed plan |
|`session plan get <session-id>` |Read the observed mode, proposed plan, and checklist separately |

### agent session get

Get a managed agent session

```Bash
arkcli agent session get <session-id>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--include-turn-observation` |bool |Include a live logical turn observation snapshot in the GetSession response |

### agent session list

List managed agent sessions

```Bash
arkcli agent session list
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--limit` |int |Page size |
|`--page` |int |Page number |
|`--agent-id` |string |Filter by agent id |
|`--agent-version` |int |Filter by agent version |
|`--environment-id` |string |Filter by environment id |
|`--sandbox-instance-id` |string |Filter by bound shared sandbox instance ID |
|`--memory-store-id` |string |Filter by memory store id |
|`--start` |string |Filter by session start time lower bound (RFC3339) |
|`--end` |string |Filter by session start/update time upper bound (RFC3339) |
|`--order` |string |Sort order: asc \| desc |
|`--status` |string_slice |Filter by session status; repeatable or comma\-separated |
|`--tags` |string |Tags map or tag array filter |

### agent session resources add

Add a resource to a managed agent session

```Bash
arkcli agent session resources add <session-id>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML request body. Use \- or omit \-\-file to read stdin |
|`--path` |string |Local file path. The CLI uploads the file, waits for it to become active, and then mounts it as a file resource |
|`--file-id` |string |Files API file id. Use `arkcli agent file upload` or `arkcli agent file list` to obtain one. |
|`--type` |string |Resource type: file |
|`--mount-path` |string |Path appended to the backend\-managed /mnt/session/uploads/ prefix |
|`--purpose` |string |File upload purpose when \-\-path is used (default: user_data) |
|`--tos` |string |TOS storage object for file upload when \-\-path is used |
|`--preprocess-configs` |string |Preprocess configs object for file upload when \-\-path is used |
|`--expire-at` |int |UTC Unix timestamp in seconds for file upload when \-\-path is used |
|`--wait-timeout` |int |Maximum seconds for local file activation; with \-\-wait, also bounds Agent response wait (default 120) |
|`--wait-interval` |int |Polling interval in seconds; default 2 |

The current online data plane supports only resources list/add. Although update/delete are registered as visible commands, they are unsupported stubs that return errors and are not usable write operations.

### agent session resources get

Show one resource attached to a managed agent session

```Bash
arkcli agent session resources get <session-id> [resource-id]
```

|Flag |Type |Description |
|---|---|---|
|`--resource-id` |string |Session resource id |
|`--file-id` |string |Match a file resource by file_id |
|`--mount-path` |string |Match a file resource by mount_path |

### agent session resources list

List resources mounted to a managed agent session

```Bash
arkcli agent session resources list <session-id>
```

|Flag |Type |Description |
|---|---|---|
|`--limit` |int |Resources per page, from 1 to 1000 |
|`--after` |string |Pagination cursor; pass the previous response's next_page value |

By default, the command returns one page. `--page-all` follows `after=next_page` automatically, subject to the global `--page-limit` page budget.

### agent session threads get

Get a managed agent session thread

```Bash
arkcli agent session threads get <session-id>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML request body. Use \- or omit \-\-file to read stdin |
|`--session-thread-id` |string |Session thread id |

### agent session threads list

List managed agent session threads

```Bash
arkcli agent session threads list <session-id>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML request body. Use \- or omit \-\-file to read stdin |
|`--limit` |int |Page size |
|`--page` |string |Page cursor/page number |

### agent session update

Update a managed agent session

```Bash
arkcli agent session update <session-id>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--title` |string |Session title |
|`--tag` |string |Tags patch map object (merge semantics server\-side) |
|`--tags` |string |Tags map or tag array |
|`--agent` |string |Agent patch object; intended for tools/mcp_servers only |

### agent session upgrade

Upgrade an existing session's runtime configuration (returns acceptance, not completion)

```Bash
arkcli agent session upgrade <session-id>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Upgrade request JSON/YAML file (snake_case); explicit flags override its fields |
|`--agent` |string |Agent upgrade object in snake_case; inline JSON/YAML or @file |
|`--environment` |string |Environment upgrade object in snake_case; inline JSON/YAML or @file |
|`--agent-version` |int |Agent version to load; omitted or 0 preserves the current snapshot |
|`--model` |string |Model ID or model upgrade object (snake_case JSON/YAML or @file) |
|`--speed` |string |Legacy\-compatible model speed |
|`--thinking` |string |Model thinking mode |
|`--reasoning-effort` |string |Model reasoning effort |
|`--service-tier` |string |Model service tier |
|`--vault-ids` |string |Bound vault IDs as a JSON/YAML array or @file; refreshes the bindings only and cannot change the bound vault set |
|`--initial-events` |string |Initial events array (JSON/YAML or @file); optional, [] means no event |
|`--ma-plugin` |string |Self\-hosted worker plugin snapshot as a JSON string or @file; placed in agent.ma_plugin and combined with other Agent upgrade flags in the agent upgrade object |
|`--compact` |bool |Include the upgrade /compact event; false explicitly sets initial_events to [] |

For example, `arkcli agent session upgrade <session-id> --ma-plugin @ma-plugin.json`; an inline JSON string is also accepted.

### agent skill create

Upload a local skill zip package and create a custom managed\-agent skill

```Bash
arkcli agent skill create
```

|Flag |Type |Description |
|---|---|---|
|`--zip` |string (required) |Path to a local skill zip package |
|`--display-title` |string |Display title for the uploaded skill |
|`--protection-enabled` |bool |Enable content protection for the created skill |

### agent skill delete

Delete a custom managed\-agent skill (all skill versions must be deleted first)

```Bash
arkcli agent skill delete <skill-id>
```

|Flag |Type |Description |
|---|---|---|
|`--yes` |bool |Confirm permanent deletion |
|`--version` |string |Delete only this skill version; omit to delete the skill (requires no remaining versions) |

### agent skill download

Download a custom managed\-agent skill version archive

```Bash
arkcli agent skill download <skill-id>
```

|Flag |Type |Description |
|---|---|---|
|`--version` |string |Skill semantic version; defaults to the latest version |
|`--output` |string |Local output zip path; defaults to the .zip filename from the download URL, falling back to\-v.zip when no such filename is available |

### agent skill get

Get a custom or Ark managed\-agent skill

```Bash
arkcli agent skill get <skill-id>
```

### agent skill github import

Scan and import public skills from a GitHub repository

```Bash
arkcli agent skill github import <repository-input>
```

|Flag |Type |Description |
|---|---|---|
|`--path` |string_slice |Repository\-relative skill path; repeatable |
|`--all` |bool |Import every valid candidate |
|`--selected` |string |Selection array from @file with Path and optional ProtectionEnabled |
|`--protection-enabled` |bool |Enable content protection for the created skill |

### agent skill github scan

Scan public skills from a GitHub repository

```Bash
arkcli agent skill github scan <repository-input>
```

### agent skill list

List custom/ark managed agent skills

```Bash
arkcli agent skill list
```

|Flag |Type |Description |
|---|---|---|
|`--source` |string |Skill source: custom \| ark \| all; all returns a combined view of custom and ark |
|`--limit` |int |Page size (alias of \-\-page\-size) |
|`--page` |string |Page number (alias of \-\-page\-number) |
|`--page-number` |int |Page number |
|`--page-size` |int |Page size |
|`--query` |string |Search query |
|`--id` |string |Filter by skill id |
|`--ids` |string_slice |Filter custom skills by IDs; repeatable or comma\-separated |
|`--name` |string |Filter by skill name |
|`--display-title` |string |Filter by skill display title |
|`--sort-by` |string |Custom skill sort field |
|`--sort-order` |string |Custom skill sort order |
|`--create-time-gte` |string |Custom skill creation time lower bound |
|`--create-time-lte` |string |Custom skill creation time upper bound |

### agent skill search

Search custom/Ark skills by user query and emit agent skill refs

```Bash
arkcli agent skill search <query>
```

|Flag |Type |Description |
|---|---|---|
|`--limit` |int |Page size |
|`--page` |string |Page cursor/page number |
|`--source` |string |Skill source: custom \| ark \| all |

### agent skill set\-protection

Enable or disable content protection for a custom managed\-agent skill

```Bash
arkcli agent skill set-protection <skill-id>
```

|Flag |Type |Description |
|---|---|---|
|`--enabled` |bool (required) |Content protection state |

### agent skill update

Upload a new version for an existing custom managed\-agent skill

```Bash
arkcli agent skill update <skill-id>
```

|Flag |Type |Description |
|---|---|---|
|`--zip` |string (required) |Path to the new local skill zip package |
|`--display-title` |string |Display title for the new skill version |

### agent skill versions

List versions of a custom or Ark managed\-agent skill

```Bash
arkcli agent skill versions <skill-id>
```

|Flag |Type |Description |
|---|---|---|
|`--limit` |int |Page size |
|`--page` |string |Page cursor |

### agent vault create

Create a credential vault

```Bash
arkcli agent vault create
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--display-name` |string |Vault display name |
|`--metadata` |string |Metadata map object |

### agent vault credentials create

Create a credential in a vault

```Bash
arkcli agent vault credentials create <vault-id>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--display-name` |string |Credential display name |
|`--auth` |string |Credential auth object |
|`--auth-type` |string |Auth type: environment_variable \| static_bearer \| mcp_oauth |
|`--mcp-server-url` |string |MCP server URL for bearer/OAuth credentials |
|`--token` |string |Bearer token or environment value; use @file for a local file |
|`--access-token` |string |Current OAuth access token; use @file for a local file |
|`--secret-name` |string |Environment variable name for environment_variable auth |
|`--secret-value` |string |Environment variable value; use @file for a local file |
|`--networking-type` |string |Networking type for environment_variable credentials: limited \| unrestricted |
|`--allowed-host` |string_slice |Allowed host for limited environment_variable credential networking; repeatable or comma\-separated |
|`--client-id` |string |OAuth refresh client id |
|`--client-secret` |string |OAuth refresh client secret; use @file |
|`--refresh-token` |string |OAuth refresh token; use @file |
|`--token-endpoint` |string |OAuth token endpoint |
|`--resource` |string |OAuth resource |
|`--scope` |string |OAuth scope |
|`--metadata` |string |Metadata map object |

### agent vault credentials delete

Delete a credential

```Bash
arkcli agent vault credentials delete <vault-id> <credential-id>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--yes` |bool |Skip interactive deletion confirmation |

### agent vault credentials get

Get a credential

```Bash
arkcli agent vault credentials get <vault-id> <credential-id>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |

### agent vault credentials list

List credentials in a vault

```Bash
arkcli agent vault credentials list <vault-id>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--limit` |int |Page size |
|`--page` |string |Page cursor/page number |
|`--id` |string |Filter by credential id |
|`--name` |string |Filter by credential name |

### agent vault credentials update

Update a credential

```Bash
arkcli agent vault credentials update <vault-id> <credential-id>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--display-name` |string |Credential display name |
|`--auth` |string |Credential auth object |
|`--auth-type` |string |Auth type: environment_variable \| static_bearer \| mcp_oauth |
|`--mcp-server-url` |string |MCP server URL for bearer/OAuth credentials |
|`--token` |string |Bearer token or environment value; use @file for a local file |
|`--access-token` |string |Current OAuth access token; use @file for a local file |
|`--secret-name` |string |Environment variable name for environment_variable auth |
|`--secret-value` |string |Environment variable value; use @file for a local file |
|`--networking-type` |string |Networking type for environment_variable credentials: limited \| unrestricted |
|`--allowed-host` |string_slice |Allowed host for limited environment_variable credential networking; repeatable or comma\-separated |
|`--client-id` |string |OAuth refresh client id |
|`--client-secret` |string |OAuth refresh client secret; use @file |
|`--refresh-token` |string |OAuth refresh token; use @file |
|`--token-endpoint` |string |OAuth token endpoint |
|`--resource` |string |OAuth resource |
|`--scope` |string |OAuth scope |
|`--metadata` |string |Metadata map object |

### agent vault credentials validate

Validate an MCP OAuth credential by performing an OAuth refresh and an MCP initialize probe; this is not a local read\-only check.

```Bash
arkcli agent vault credentials validate <vault-id> <credential-id>
```

Data\-plane request: `POST /vaults/{vault_id}/credentials/{credential_id}/mcp_oauth_validate`.

### agent vault delete

Delete a credential vault

```Bash
arkcli agent vault delete <vault-id>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--yes` |bool |Skip interactive deletion confirmation |

### agent vault get

Get a credential vault

```Bash
arkcli agent vault get <vault-id>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |

### agent vault list

List credential vaults

```Bash
arkcli agent vault list
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--limit` |int |Page size |
|`--page` |string |Page cursor/page number |
|`--id` |string |Filter by vault id |
|`--name` |string |Filter by vault name |

### agent vault oauth\-flow create

Create a vault MCP OAuth flow and return the authorization URL

```Bash
arkcli agent vault oauth-flow create --vault-id <vault-id> --display-name <name> --mcp-server-url <url> --redirect-url <url>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--vault-id` |string (required) |Vault id |
|`--display-name` |string (required) |Credential display name |
|`--mcp-server-url` |string (required) |MCP server URL |
|`--redirect-url` |string (required) |URL to redirect to after successful OAuth authorization |
|`--source` |string |Flow source marker, e.g. arkcli\-mcp\-login |
|`--client-id` |string |OAuth client id for custom MCP/provider override mode |
|`--client-secret` |string |OAuth client secret, or @file to read from disk |

### agent vault oauth\-provider list

List registered MCP providers usable for agent MCP servers and vault credentials

```Bash
arkcli agent vault oauth-provider list
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--limit` |int |Page size |
|`--page-token` |string |Next page token |

### agent vault update

Update a credential vault

```Bash
arkcli agent vault update <vault-id>
```

|Flag |Type |Description |
|---|---|---|
|`--file` |string |Path to a JSON/YAML payload. Use \- or omit \-\-file to read stdin |
|`--display-name` |string |Vault display name |
|`--metadata` |string |Metadata map object |
