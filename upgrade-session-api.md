# Upgrade session

`POST https://ark.ap-southeast.bytepluses.com/api/v3/sessions/{session_id}/upgrades`

Keep the same session and refresh the agent, environment, or vault configuration it currently uses. An upgrade preserves the original session ID and existing session content. It cannot rebind the session to another agent, environment, or vault.

A session must meet the following conditions before it can be upgraded:

* The current status is `idle`.

* The previous turn ended with `end_turn`.

* All threads have finished their current work, and no threads are in the `running` or `rescheduling` status.

* There are no pending cross\-thread tasks, result callbacks, tool authorizations, or tool results.

* There are no other upgrade requests in progress.

* The session and the agent and environment to refresh are not archived.

The `context_management` setting recorded in the session cannot be modified through this API. When other agent configurations are upgraded, the original policy is still retained. If you need to use a new context management policy, update the agent and then create a new session.

When refreshing the environment configuration, this API does not modify the environment template, resource specifications, or prebuild scripts. To change these configurations, first update or create an environment, and then create a new session.

After the request is accepted, the session status changes to `upgrading`. Poll by following the instructions of [Query session details](get-session-api.md), wait until the status returns to `idle`, and then continue sending events. For multi\-agent sessions, you can also use [List threads](list-threads-api.md) to check the status of each thread.

Choose an API based on your goal:

* To keep the same session and refresh the current agent, environment, or vault configuration, use this API.

* **To modify only the title or tags**, use [Update session title and tags](update-session-api.md).

* **If you need a new session or need to change bound resources**, use [Create session](create-session-api.md).

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Path parameters

**session_id** `string` `Required`  |  Session ID

The ID of the session to upgrade, in the format `sesn-...`.

### Body parameters

**agent** `object`  |  Agent configuration

The agent configuration used after the session upgrade.`id` must be the same as the agent ID of the current session, in the format `agent-...`.

**id** `string` `Required`  |  Agent ID

`agent.id`

Agent ID, in the form `agent-...`. It must match the agent ID of the current session.

**type** `string` `Required`  |  Object type

`agent.type`

Fixed as `agent_with_upgrades`.

**base_agent_runtime** `object`  |  Runtime configuration

`agent.base_agent_runtime`

Applies only to the `codex` and `deepseek-harness` runtimes, and its structure is determined by the value of `base_agent`:

* `codex`: The JSON structure for Codex configuration. Keys and values follow the [Codex configuration rules](https://github.com/openai/codex/blob/rust-v0.162.1/docs/config.md). Unsupported keys return a 400 error.

* `deepseek-harness`: The configuration structure for DeepSeek Harness, used to select presets and adjust orchestration and tool switches. For the meaning of each configuration item, see the [DeepSeek Harness reference documentation](https://deepseek-harness.github.io/deepseek-harness/reference/).

> **Tip**

> When `base_agent=codex`, the entire `base_agent_runtime` must be no larger than 16 KiB after serialization.

Codex runtime configuration `object`

This is the configuration structure used when `base_agent` is `codex`. It is the JSON structure of the Codex `config.toml`.

The following table lists the platform extension keys and commonly used configuration items. Other native Codex keys take effect according to the Codex 0.162.1 configuration rules. For the full list, see [Codex configuration documentation](https://github.com/openai/codex/blob/rust-v0.162.1/docs/config.md).

**approval_policy** `string / object`  |  Approval policy

`agent.base_agent_runtime.approval_policy`

This is the approval policy for tool execution. The default is `never`. Options: `never` / `on-request`.

String policy `string`

`never` (default): Codex built\-in tools are always allowed to run.

`on-request`: Pauses and waits for user confirmation when a dangerous command is run, a prompt rule is matched, or additional permissions are required.

Fine\-grained policy `object`

Fine\-grained control over elicitation types, in the form `{"granular": {...}}`.

**granular** `object` `Required`  |  Fine\-grained approval

`agent.base_agent_runtime.approval_policy.granular`

Fine\-grained approval switches.

**mcp_elicitations** `boolean` `Required`  |  MCP elicitation

`agent.base_agent_runtime.approval_policy.granular.mcp_elicitations`

Whether to allow MCP elicitation prompts.

**rules** `boolean` `Required`  |  Rule approval

`agent.base_agent_runtime.approval_policy.granular.rules`

Whether to allow approval requests triggered by matched command rules.

**sandbox_approval** `boolean` `Required`  |  Sandbox approval

`agent.base_agent_runtime.approval_policy.granular.sandbox_approval`

Whether to allow sandbox command approval requests.

**request_permissions** `boolean` `Default false`  |  Permission request approval

`agent.base_agent_runtime.approval_policy.granular.request_permissions`

Whether to allow approval requests triggered by the permission request tool. Defaults to `false`.

**skill_approval** `boolean` `Default false`  |  Skill approval

`agent.base_agent_runtime.approval_policy.granular.skill_approval`

Whether to allow approval requests triggered by skill script execution. Defaults to `false`.

**compact_prompt** `string`  |  Compaction prompt

`agent.base_agent_runtime.compact_prompt`

This is the native Codex compaction prompt. It replaces the built\-in summary prompt in full.

**features** `object`  |  Feature switches

`agent.base_agent_runtime.features`

These are native Codex feature switches. Only the three subkeys `memories`, `sleep_tool`, and `multi_agent_v2` are supported.

**memories** `boolean`  |  Memory switch

`agent.base_agent_runtime.features.memories`

Codex\-native memory switch. Defaults to `true`.

**multi_agent_v2** `boolean / object`  |  Native subagent

`agent.base_agent_runtime.features.multi_agent_v2`

Codex\-native subagent switch and configuration.

Boolean switch `boolean`

`true` enables Codex\-native subagents; `false` disables them.

Configuration table `object`

Configuration table form. The following subkeys are commonly used; other Codex\-native subkeys take effect according to Codex configuration rules.

**enabled** `boolean`  |  Switch

`agent.base_agent_runtime.features.multi_agent_v2.enabled`

Whether to enable Codex\-native subagents.

**max_concurrent_threads_per_session** `integer`  |  Maximum concurrent threads

`agent.base_agent_runtime.features.multi_agent_v2.max_concurrent_threads_per_session`

Maximum number of concurrent threads per session, including the main thread. Valid values: 2–8.

**Range**: `[2, 8]`

**multi_agent_mode_hint_text** `string`  |  Usage hint

`agent.base_agent_runtime.features.multi_agent_v2.multi_agent_mode_hint_text`

Usage hint injected into the model for subagents. Must not exceed 4096 bytes.

**sleep_tool** `boolean / object`  |  Sleep tool

`agent.base_agent_runtime.features.sleep_tool`

Sleep tool switch.

Boolean switch `boolean`

`true` enables the sleep tool; `false` disables it.

Configuration table `object`

Configuration table form.

**enabled** `boolean`  |  Switch

`agent.base_agent_runtime.features.sleep_tool.enabled`

Whether to enable the sleep tool.

**mode** `string`  |  Selection method

`agent.base_agent_runtime.features.sleep_tool.mode`

Selection method for the sleep tool: `model_driven` (uses the default behavior from the model and legacy clock configuration) or `always_on` (enabled regardless of the model and legacy clock configuration).

**mcp_servers** `object`  |  In\-session MCP services

`agent.base_agent_runtime.mcp_servers`

This is an MCP service table keyed by service name, used for MCP (including stdio) in the Codex process. Remote MCP should be configured in the agent's top\-level `mcp_servers`. The parameters are consistent with the native Codex configuration. Specific constraints are subject to the Codex configuration rules.

**args** `array`  |  Launch arguments

`agent.base_agent_runtime.mcp_servers.args`

The launch arguments for the stdio MCP service.

**command** `string`  |  Launch command

`agent.base_agent_runtime.mcp_servers.command`

The launch command for the stdio MCP service.

**default_tools_approval_mode** `string`  |  Default approval mode

`agent.base_agent_runtime.mcp_servers.default_tools_approval_mode`

The default tool approval mode. When `approval_policy` is not `never`, the approval mode for stdio MCP tools can only be `approve`. Options: `auto` / `prompt` / `writes` / `approve`.

**disabled_tools** `array`  |  Disabled tools

`agent.base_agent_runtime.mcp_servers.disabled_tools`

List of tool names that are not allowed.

**enabled_tools** `array`  |  Enabled tools

`agent.base_agent_runtime.mcp_servers.enabled_tools`

List of allowed tool names.

**env** `object`  |  Environment variable

`agent.base_agent_runtime.mcp_servers.env`

The environment variables for the stdio MCP service.

**url** `string`  |  Service address

`agent.base_agent_runtime.mcp_servers.url`

The access address of the HTTP MCP service.

**memories** `object`  |  Memory configuration

`agent.base_agent_runtime.memories`

This is the native Codex memory configuration. Only the `generate_memories` subkey is supported. `features.memories` can disable memory entirely.

**generate_memories** `boolean`  |  Memory auto\-extraction

`agent.base_agent_runtime.memories.generate_memories`

Memory auto\-extraction switch. Defaults to `false`; defaults to `true` for shared sandbox instances.

**model_alias** `object`  |  Model alias mapping

`agent.base_agent_runtime.model_alias`

This maps model names to Codex built\-in model identifiers (slugs), with up to 16 entries. Keys are the actual model names being called (1–128 bytes, excluding whitespace and control characters); values are slugs in the Codex built\-in model catalog, consisting of lowercase letters, digits, periods, hyphens, and underscores, for example `{"es1_grape_g60": "gpt-6-astra"}`. After configuration, the model can reuse the metadata of the corresponding built\-in model (system prompt, `apply_patch`, context truncation, and so on).

**model_auto_compact_token_limit** `integer`  |  Auto\-compaction threshold

`agent.base_agent_runtime.model_auto_compact_token_limit`

This is the native Codex auto\-compaction threshold, in tokens. The value must be 1–10,000,000 and no greater than `model_context_window`. When configured together with the agent common parameter `context_management[].compact_threshold`, the values must be equal.

**Range**: `[1, 10000000]`

**model_context_window** `integer`  |  Model context window

`agent.base_agent_runtime.model_context_window`

This declares the model context window, in tokens. The value must be 1–10,000,000.

**Range**: `[1, 10000000]`

**model_image_compaction** `object`  |  Model image compression configuration

`agent.base_agent_runtime.model_image_compaction`

This maps actual model names to image compression parameters. When a match is found, it takes precedence over the platform's default list and compresses image input according to the model's capabilities. The key rules are the same as `model_alias`.

**threshold** `integer` `Required`  |  Image compression threshold

`agent.base_agent_runtime.model_image_compaction.threshold`

This is the image compression trigger threshold. It must be a positive integer and no greater than `upstream_max_images`.

**upstream_max_images** `integer`  |  Maximum model images

`agent.base_agent_runtime.model_image_compaction.upstream_max_images`

Maximum number of model images. Defaults to 50 if omitted.

**Min**: `1`

**model_vendor** `object`  |  Model vendor mapping

`agent.base_agent_runtime.model_vendor`

This maps model names to model vendors, with up to 16 entries, so that the gateway can rewrite the request body in the vendor\-specific format. The value can be `openai` (GPT series, forwards requests unchanged), `google` (Gemini series, adjusts continuation and history entry handling), or `other` (other models such as DeepSeek; also used to prevent models whose names look like GPT/Gemini from being misclassified by prefix). The key rules are the same as `model_alias`.

**skills** `object`  |  In\-session skills configuration

`agent.base_agent_runtime.skills`

This is the native Codex skills configuration. Use `skills.config` to enable or disable skills. Platform skills are still mounted through the agent's `skills` parameter. The two serve different purposes.

**config** `object[]`  |  Skill configuration

`agent.base_agent_runtime.skills.config`

List of skill enablement configurations.

**enabled** `boolean` `Required`  |  Whether enabled

`agent.base_agent_runtime.skills.config.enabled`

Whether to enable this skill.

**name** `string`  |  Skill name

`agent.base_agent_runtime.skills.config.name`

Matches by skill name, including system skills built into Codex. Mutually exclusive with `path`.

**path** `string`  |  Skill path

`agent.base_agent_runtime.skills.config.path`

The absolute path of `SKILL.md` in the sandbox. Mutually exclusive with `name`.

**system_prompt_placement** `string` `Default developer`  |  System prompt injection level

`agent.base_agent_runtime.system_prompt_placement`

Controls the level at which the agent's `system` prompt is injected into Codex instructions.

* `developer` (default): Placed in the developer instruction layer and concatenated with the built\-in Codex system prompt. After you modify `system`, you must create a new thread for the change to take full effect.

* `base`: Used in full as the base instructions, replacing the built\-in Codex system prompt. After you modify `system`, it takes effect in the existing thread and preserves the context.

**tool_output_token_limit** `integer`  |  Tool result limit

`agent.base_agent_runtime.tool_output_token_limit`

This is the limit for a single tool result, in tokens. The value must be 1–10,000,000.

**Range**: `[1, 10000000]`

**tools** `object`  |  Tool switches

`agent.base_agent_runtime.tools`

These are native Codex tool switches. Only the two subkeys `experimental_request_user_input` and `update_plan` are supported.

**experimental_request_user_input** `object`  |  Ask\-user tool

`agent.base_agent_runtime.tools.experimental_request_user_input`

Codex built\-in tool for asking the user questions.

**enabled** `boolean`  |  Switch

`agent.base_agent_runtime.tools.experimental_request_user_input.enabled`

Whether to enable the ask\-user tool.

**update_plan** `object`  |  To\-do list tool

`agent.base_agent_runtime.tools.update_plan`

To\-do list tool. Enabled by default.

**enabled** `boolean`  |  Switch

`agent.base_agent_runtime.tools.update_plan.enabled`

Whether to enable the to\-do list tool. Defaults to `true`.

DeepSeek Harness runtime configuration `object`

This is the configuration structure used when `base_agent` is `deepseek-harness`. It is the strongly typed configuration for DeepSeek Harness. Only the configuration items listed below are supported.

**allow_runtime_plugin_manager** `boolean` `Default false`  |  Allow runtime plugin management

`agent.base_agent_runtime.allow_runtime_plugin_manager`

Specifies whether the agent is allowed to dynamically install, enable, disable, and reload plugins while a session is running. The `minimal` preset does not support runtime plugin management.

**approval_policy** `string` `Default never`  |  Approval policy

`agent.base_agent_runtime.approval_policy`

Fixed as `never` (this is also the default): The session sandbox is the isolation boundary, and tool calls are not approved individually.

**orchestration** `object`  |  Orchestration configuration

`agent.base_agent_runtime.orchestration`

This configures orchestration capability switches and parameters.

**agent_team** `object`  |  Multi\-role collaboration team

`agent.base_agent_runtime.orchestration.agent_team`

Multi\-role collaboration team. Currently not supported (only `enabled=false` is accepted).

**enabled** `boolean` `Default false`  |  Switch

`agent.base_agent_runtime.orchestration.agent_team.enabled`

Only `false` is accepted.

**goal** `object`  |  Goal

`agent.base_agent_runtime.orchestration.goal`

Goal settings.

**defaultMaxGoalRounds** `integer`  |  Default maximum continuation rounds

`agent.base_agent_runtime.orchestration.goal.defaultMaxGoalRounds`

Maximum number of continuation rounds for goals when `max_goal_rounds` is not specified. Uses the DSH default if omitted.

**Min**: `1`

**enabled** `boolean` `Default true`  |  Switch

`agent.base_agent_runtime.orchestration.goal.enabled`

Whether to enable goals. Defaults to `true`.

**plan** `object`  |  Plan mode

`agent.base_agent_runtime.orchestration.plan`

Plan mode settings.

**enabled** `boolean` `Default true`  |  Switch

`agent.base_agent_runtime.orchestration.plan.enabled`

Whether to enable plan mode. Defaults to `true`.

**ralph** `object`  |  Ralph loop

`agent.base_agent_runtime.orchestration.ralph`

Settings for the Ralph loop.

**enabled** `boolean` `Default false`  |  Switch

`agent.base_agent_runtime.orchestration.ralph.enabled`

Whether to enable the Ralph loop. Defaults to `false`.

**maxRounds** `integer` `Default 64`  |  Maximum turns

`agent.base_agent_runtime.orchestration.ralph.maxRounds`

Maximum number of loop turns. Defaults to `64`.

**Min**: `1`

**subagent** `object`  |  Sub\-agent

`agent.base_agent_runtime.orchestration.subagent`

Settings for DSH built\-in subagents.

**enabled** `boolean` `Default true`  |  Switch

`agent.base_agent_runtime.orchestration.subagent.enabled`

Whether to provide the model with subagent capabilities. Defaults to `true`.

**maxActiveSubagents** `integer` `Default 8`  |  Maximum active subagents

`agent.base_agent_runtime.orchestration.subagent.maxActiveSubagents`

Maximum number of subagents running at the same time. Defaults to `8`.

**Min**: `1`

**maxDepth** `integer` `Default 1`  |  Maximum spawn depth

`agent.base_agent_runtime.orchestration.subagent.maxDepth`

Maximum spawn depth. `0` means subagents cannot spawn further subagents. Defaults to `1`.

**Min**: `0`

**modelSelection** `boolean` `Default true`  |  Model routing selection

`agent.base_agent_runtime.orchestration.subagent.modelSelection`

Whether to allow the model to choose model routing for subagents. Defaults to `true`.

**workflow** `object`  |  Workflow orchestration

`agent.base_agent_runtime.orchestration.workflow`

Workflow orchestration. Currently not supported (only `enabled=false` is accepted).

**enabled** `boolean` `Default false`  |  Switch

`agent.base_agent_runtime.orchestration.workflow.enabled`

Only `false` is accepted.

**permission_mode** `string` `Default danger-full-access`  |  Permission mode

`agent.base_agent_runtime.permission_mode`

Fixed as `danger-full-access` (this is also the default): The session sandbox is the isolation boundary, and tool calls are not approved individually.

**plugins** `object[]`  |  Plugin list

`agent.base_agent_runtime.plugins`

These are user\-defined DSH plugins that are installed in order. Each item can be installed from an npm registry by package name, or by specifying the http(s) URL of an npm package tarball.

**package** `string` `Required`  |  npm package name

`agent.base_agent_runtime.plugins.package`

npm package installation syntax. A version can be included (for example, `@my-org/dsh-plugin-audit@1.2.0`); when `url` is provided, only the bare package name can be specified.

**config** `object`  |  Plugin configuration

`agent.base_agent_runtime.plugins.config`

The configuration passed to the plugin can be any JSON object; if left empty, it is saved as `{}`.

**disabled** `boolean` `Default false`  |  Whether to disable

`agent.base_agent_runtime.plugins.disabled`

When set to `true`, it is installed but not enabled. Defaults to `false`.

**id** `string`  |  Plugin instance ID

`agent.base_agent_runtime.plugins.id`

The plugin ID in the DSH configuration tree. Defaults to `user-<package_name>`; must be unique within the same configuration.

**url** `string`  |  Package URL

`agent.base_agent_runtime.plugins.url`

The HTTP(S) address of the npm package tarball. Maximum length: 4096 characters. Must not include user information or fragments.

**preset** `string` `Default standard`  |  Runtime preset

`agent.base_agent_runtime.preset`

This is the runtime preset, which determines the set of tools available to the model. The default is `standard`. Value:

* `standard` (standard mode): Handles code, files, and reference materials, and is suitable for most tasks. The agent uses tools such as retrieval, editing, and terminal as needed.

* `ptc` (PTC mode): Includes all capabilities of standard mode. The model sees only `run_code` and calls other tools in the program. Suitable for batch tool calls and for filtering, organizing, deduplicating, counting, or summarizing the results.

* `minimal` (minimal mode): The agent uses terminal and image\-reading tools and supports context compaction. Suitable for testing and comparing baseline performance. It does not support sub\-agents, goals, plan mode, asking users questions, or runtime plugin management.

* `cordis` (creative mode): Extends standard mode and lets you customize DSH through conversation by writing plugins, adding new features or interfaces, and combining tools and prompts to create your own modes.

**tools** `object`  |  Tool configuration

`agent.base_agent_runtime.tools`

This configures tool switches and parameters.

**apply_patch** `boolean` `Default false`  |  apply_patch

`agent.base_agent_runtime.tools.apply_patch`

Whether the file tool includes `apply_patch`. Defaults to `false`.

**ask_user** `object`  |  Ask the user

`agent.base_agent_runtime.tools.ask_user`

Tool for asking the user questions.

**enabled** `boolean` `Default true`  |  Switch

`agent.base_agent_runtime.tools.ask_user.enabled`

Whether to enable asking the user questions. Defaults to `true`.

**mode** `string`  |  Question mode

`agent.base_agent_runtime.tools.ask_user.mode`

Fixed as `legacy`: Asking a question pauses execution and waits for the user's answer.

**timeout** `integer`  |  Timeout

`agent.base_agent_runtime.tools.ask_user.timeout`

Question timeout, in seconds. Minimum: 1. Uses the DSH default if omitted.

**Min**: `1`

**get_plan** `object`  |  `get_plan` tool

`agent.base_agent_runtime.tools.get_plan`

Read\-only `get_plan` tool.

**enabled** `boolean` `Default true`  |  Switch

`agent.base_agent_runtime.tools.get_plan.enabled`

Whether to enable the `get_plan` tool. Defaults to `true`; it does not take effect in minimal mode (`preset=minimal`).

**jobs** `object`  |  Background jobs

`agent.base_agent_runtime.tools.jobs`

Background jobs.

**completionDelivery** `string` `Default wakeup`  |  Completion notification method

`agent.base_agent_runtime.tools.jobs.completionDelivery`

Notification method for background job completion: `wakeup` (wakes up a new round when the main agent is idle; default) or `quiet`.

**maxConcurrentJobsPerOwner** `integer`  |  Concurrent job limit

`agent.base_agent_runtime.tools.jobs.maxConcurrentJobsPerOwner`

Maximum number of background jobs that can run concurrently per agent. Minimum: 1. Uses the DSH default if omitted.

**Min**: `1`

**maxConsecutiveWakes** `integer`  |  Consecutive wake\-up limit

`agent.base_agent_runtime.tools.jobs.maxConsecutiveWakes`

Maximum number of consecutive wake\-up rounds. Minimum: 1. Unlimited if omitted.

**Min**: `1`

**lsp** `object`  |  LSP

`agent.base_agent_runtime.tools.lsp`

LSP language server.

**servers** `object`  |  Language server list

`agent.base_agent_runtime.tools.lsp.servers`

Table of LSP language servers keyed by service ID. At least one is required.

**command** `string` `Required`  |  Launch command

`agent.base_agent_runtime.tools.lsp.servers.command`

Command for launching the LSP language server.

**extensionToLanguage** `object` `Required`  |  Extension\-to\-language mapping

`agent.base_agent_runtime.tools.lsp.servers.extensionToLanguage`

Mapping from file extensions to language IDs, for example `{".ts": "typescript"}`.

**web** `object`  |  Web tools

`agent.base_agent_runtime.tools.web`

Switches for DSH built\-in web search and fetch.

**fetch** `boolean` `Default true`  |  Web fetching

`agent.base_agent_runtime.tools.web.fetch`

Whether to enable web fetching. Defaults to `true`.

**search** `boolean` `Default true`  |  Web search

`agent.base_agent_runtime.tools.web.search`

Whether to enable web search. Defaults to `true`.

**type** `string`  |  Configuration type

`agent.base_agent_runtime.type`

This is fixed as `deepseek-harness`.

**display_name** `string`  |  Display name

`agent.display_name`

Agent display name used after the upgrade. If omitted, the current value is retained.

**mcp_servers** `object[]`  |  MCP service list

`agent.mcp_servers`

MCP server list used after the upgrade. If omitted, the current configuration is retained; passing `[]` clears it; passing a non\-empty array replaces it as a whole.

**name** `string` `Required`  |  MCP service name.

`agent.mcp_servers.name`

MCP service name referenced by `tools[].mcp_server_name`.

**type** `string` `Required`  |  MCP access method

`agent.mcp_servers.type`

MCP service access method. Fixed to `url`.

**url** `string` `Required`  |  MCP service URL

`agent.mcp_servers.url`

The access address of the MCP service. Duplicate addresses cannot be configured within the same agent.

> **Tip**

> The address must be a complete `https://` URL (for example, `https://mcp.example.com/mcp`), must be no more than 512 bytes long, must not contain whitespace or invisible characters such as spaces or line breaks, must not contain a username or password, must not contain `#` or any fragment after it, and must not be localhost, 127.0.0.1, an internal network address, `0.0.0.0`, or any other local or reserved address.

**model** `object`  |  Model configuration

`agent.model`

Model configuration used after the session upgrade. Supports switching the model or inference endpoint, and adjusting runtime parameters and custom model service configuration. If a subparameter is omitted, the current value is retained.

**id** `string`  |  Model or endpoint ID

`agent.model.id`

Target model ID or inference endpoint ID, such as `seed-2-0-pro-260328` or `ep-20260907123456-abcd1`.

The target model or inference endpoint must belong to the current project and support agentic use. A 400 error is returned in the following cases:

* The ID is empty.

* The resource is unavailable, metadata is missing, or it does not belong to the current project.

* The target model does not support agentic use.

A 403 `ModelNotOpen` error code is returned if the target model has not been activated.

When `id` changes, the server revalidates the model parameters. Unspecified parameters continue to use their values before the upgrade.

**reasoning_effort** `string`  |  Reasoning effort level

`agent.model.reasoning_effort`

The reasoning effort tier used by the model after the upgrade. Different models support different tiers.

Valid values:

* `none`: No reasoning effort is applied.

* `minimal`, `low`, `medium`, `high`, `xhigh`, and `max`: Reasoning effort increases from low to high in this order. Different models support different tiers.

**service_tier** `string`  |  Service tier

`agent.model.service_tier`

The inference service tier used for model calls after the upgrade. Different models support different tiers.

Valid values:

* `auto`: The server selects the tier based on the model configuration.

* `default`: Uses the model's default tier.

* `fast`: Requests the fast tier. Only some models support this tier, and it does not change the model's capability boundaries.

**speed** `string`  |  Inference speed

`agent.model.speed`

Model inference speed tier. If omitted, the current value is retained.

Valid values:

* `standard`: standard speed.

* `fast`: fast mode.

**thinking** `string`  |  Thinking configuration

`agent.model.thinking`

Thinking mode configuration used by the model after the upgrade. Supported values may vary by model.

Valid values:

* `enabled`: Forces reasoning to be enabled.

* `disabled`: Disables reasoning.

* `auto`: The model decides whether to enable reasoning.

**multiagent** `object`  |  Multi\-agent configuration

`agent.multiagent`

Multi\-agent configuration used after the upgrade:

* Omitted: retains the current configuration.

* Pass `null`: clears the configuration and switches to a single agent.

* Pass an object: updates the current configuration. A session that already uses `multiagent_20261001` can update this configuration. A session that uses a single agent or `coordinator` can switch to `multiagent_20261001`; switching from `multiagent_20261001` back to `coordinator` is not allowed.

**type** `string` `Required`  |  Collaboration mode

`agent.multiagent.type`

Multi\-agent collaboration mode:

* `multiagent_20261001`: uses `subagents`.

* `coordinator`: uses `agents`.

If the current session already uses `multiagent_20261001`, it cannot be switched back to `coordinator`.

**agents** `object[]`  |  Sub\-agent list

`agent.multiagent.agents`

`coordinator` uses this parameter to configure the member agent list. It supports predefined agents only (whose `type` is `agent`), with up to 20 items; passing `[]` clears the list.`multiagent_20261001` does not use this parameter.

**id** `string` `Required`  |  Agent ID

`agent.multiagent.agents.id`

Member agent ID. Required.

**type** `string` `Required`  |  Member source

`agent.multiagent.agents.type`

Member source.`agent` indicates referencing an existing agent in the current account and project.

**version** `integer`  |  Agent version

`agent.multiagent.agents.version`

The member agent version number. It takes effect only when `type` is `agent`. If omitted, the latest version is used.

**subagents** `object`  |  Sub\-agent configuration

`agent.multiagent.subagents`

When `type` is `multiagent_20261001`, use this parameter to configure subagents; omit it when `type` is `coordinator`.

**type** `string` `Required`  |  Subagent toggle

`agent.multiagent.subagents.type`

Whether the current agent is allowed to create subagents.

Valid values:

* `enabled`

* `disabled`

**inline_agents** `object`  |  Inline agent configuration

`agent.multiagent.subagents.inline_agents`

Inline agent configuration. If omitted, the current value is retained. When it is switched to `multiagent_20261001`, this is enabled by default.

**type** `string` `Required`  |  Inline agent toggle

`agent.multiagent.subagents.inline_agents.type`

Whether inline agents can be created at runtime with a name and system instructions.

Valid values:

* `enabled`

* `disabled`

**predefined_agents** `object[]`  |  Predefined members

`agent.multiagent.subagents.predefined_agents`

List of predefined agent and self members, up to 20 items. If omitted, the current list is retained; if `[]` is passed, the list is cleared.

* When a referenced agent uses `multiagent_20261001`, its child members can continue to be recorded within the session depth limit.

* When a referenced agent uses `coordinator`, it is treated as a leaf member.

**type** `string` `Required`  |  Member source

`agent.multiagent.subagents.predefined_agents.type`

Member source.`agent` indicates an existing agent in the current account and project; `self` indicates reusing the current primary agent. The self value can be used only in `multiagent_20261001.predefined_agents`; when using the self value, do not specify `id` or `version`.

**id** `string`  |  Agent ID

`agent.multiagent.subagents.predefined_agents.id`

Member agent ID. This parameter is required when `type` is `agent`; omit it when `type` is `self`.

**version** `integer`  |  Agent version

`agent.multiagent.subagents.predefined_agents.version`

The member agent version number. It takes effect only when `type` is `agent`. If omitted, the latest version is used.

**skills** `object[]`  |  Skill list

`agent.skills`

Skill list used after the upgrade. If omitted, the current configuration is retained; passing `[]` clears it; passing a non\-empty array replaces it as a whole.

**type** `string` `Required`  |  Skill source

`agent.skills.type`

Skill source.

* `ark`: a preset skill from ModelArk.

* `custom`: a custom skill created by the current account through the Skills API.

**skill_id** `string`  |  Skill ID

`agent.skills.skill_id`

The skill ID to bind.

**version** `string`  |  Skill version

`agent.skills.version`

The skill version number to bind. If omitted, the latest version of the skill is used.

**system** `string`  |  System prompt

`agent.system`

System prompt used after the upgrade. If omitted, the current value is retained.

**tools** `object[]`  |  Tool list

`agent.tools`

Tool list used after the upgrade. If omitted, the current configuration is retained; passing `[]` clears it; passing a non\-empty array replaces it as a whole.

**type** `string` `Required`  |  Tool type

`agent.tools.type`

Tool type.

Valid values:

* `agent_toolset_20260916`: Use ModelArk's built\-in basic toolset.

* `mcp_toolset`: Use tools provided by the specified MCP service.

* `custom`: Use a custom tool executed by the client.

**configs** `object[]`  |  Tool configuration list

`agent.tools.configs`

Sets the tool enabled status, permission policy, and tool model by tool name.

**name** `string` `Required`  |  Tool name

`agent.tools.configs.name`

The tool name corresponding to the tool configuration.

**enabled** `boolean`  |  Whether enabled

`agent.tools.configs.enabled`

Whether to enable this tool.

**permission_policy** `object`  |  Permission policy

`agent.tools.configs.permission_policy`

The invocation permission policy used by the tool.

**type** `string` `Required`  |  Policy type

`agent.tools.configs.permission_policy.type`

Policy type. `always_allow` means direct calls are allowed, and `always_ask` means user confirmation is required before each call.

**default_config** `object`  |  Default tool configuration

`agent.tools.default_config`

The default enabled status and permission policy used for tools that are not individually configured in `configs`.

**enabled** `boolean`  |  Whether enabled

`agent.tools.default_config.enabled`

Whether tools that are not configured separately are enabled by default.

**permission_policy** `object`  |  Permission policy

`agent.tools.default_config.permission_policy`

The invocation permission policy used by tools that are not configured separately.

**type** `string` `Required`  |  Policy type

`agent.tools.default_config.permission_policy.type`

Policy type. `always_allow` means direct calls are allowed, and `always_ask` means user confirmation is required before each call.

**description** `string`  |  Custom tool description

`agent.tools.description`

Describes the function and use cases of the custom tool, so the model can determine when to call the tool.

**input_schema** `object`  |  Input parameter definition

`agent.tools.input_schema`

Defines the input parameters and constraints for the custom tool.

**properties** `object`  |  Parameter property definition

`agent.tools.input_schema.properties`

The JSON Schema `properties` object for custom tool input parameters. The key is the parameter name, and the value is the JSON Schema subobject for the corresponding parameter.

**required** `string[]`  |  List of required parameter names

`agent.tools.input_schema.required`

List of required parameter names in custom tool input. Each name must match a parameter name defined in `properties`.

**type** `string` `Default object`  |  Schema type

`agent.tools.input_schema.type`

The top\-level type of the JSON Schema. It is fixed as `object`.

**mcp_server_name** `string`  |  MCP service name.

`agent.tools.mcp_server_name`

The MCP service name referenced by the `mcp_toolset` tool. It must match `mcp_servers[].name`.

**name** `string`  |  Custom tool name

`agent.tools.name`

The name of the custom tool.

> **Tip**

> This parameter is required when `type` is `custom`. It can contain only letters, digits, underscores, and hyphens, and must be unique within the same agent.

**version** `integer`  |  Version number

`agent.version`

Target agent version number. Unlike when creating a session, omitting this or passing `0` means continuing to use the agent configuration of the current session, and it does not automatically switch to the latest version.

* To switch, explicitly provide a positive integer version number.

* When a version is specified, the configuration saved for that version is used first, and then parameters with the same names provided in this request are applied.

**environment** `object`  |  Environment configuration

A reference to the environment used by the current session, used to refresh the latest configuration of that environment.`id` is used to confirm the environment to refresh and must be the same as the environment ID currently bound to the session.

**id** `string` `Required`  |  Environment ID

`environment.id`

Environment ID, in the form `env-...`. It must match the environment ID of the current session.

**type** `string` `Required`  |  Object type

`environment.type`

Fixed as `environment_with_upgrades`.

**config** `object`  |  Environment configuration changes

`environment.config`

Configuration changes for the session runtime environment. Cloud environments support replacing egress policies, appending dependency packages, and merging environment variables; self\-hosted environments do not accept these runtime parameters.

**env** `object`  |  Environment variable

`environment.config.env`

Environment variables to add or update, passed as string key\-value pairs. The server merges them with the current configuration, and variables with the same name use the value in this request.

**networking** `object`  |  Outbound network policy

`environment.config.networking`

Container egress policy to use after this upgrade. If omitted, the current policy is retained; if provided, it replaces the entire policy. When an upgrade request changes only the outbound network policy, some existing sessions may return 403 OperationDenied.SandboxNetworkingUpgradeNotSupported, indicating that the session's sandbox does not support updating network rules in place. In this case, create a new session to use the new outbound network policy.

**type** `string` `Required`  |  Outbound network policy type

`environment.config.networking.type`

The type of container outbound network policy used by the environment.

Valid values:

* `unrestricted`: It means that the targets to visit are not restricted, but the platform's general security blocking policies still apply.

* `limited`: Allows access only to explicitly configured domain names and network rules required for platform operation.

> **Tip**

* > `unrestricted` means outbound destinations are not restricted, but the platform's general security blocking policies still apply.

* > `limited` means access is allowed only to destinations covered by the DNS/IP rules required by the platform, domain names in `allowed_hosts`, and additional package repository domains added when `allow_package_managers` is enabled.

* > `limited` is a fail\-closed policy: if no allowed domains are configured, the sandbox can still start normally, but all external network access is blocked.

**allow_package_managers** `boolean`  |  Package manager access

`environment.config.networking.allow_package_managers`

Whether access to package manager repositories is allowed in limited outbound mode.

> **Tip**

> When enabled, package managers such as `apt`, `cargo`, `gem`, `go`, `npm`, and `pip` can access package repositories to install dependencies; when this setting is disabled or omitted, external package repositories are not automatically allowed for dependencies declared in `packages`.

**allowed_hosts** `string[]`  |  Allowed hosts

`environment.config.networking.allowed_hosts`

The list of external domain names that the sandbox is allowed to directly access in limited outbound mode.

> **Tip**

* > Only bare domain names or leftmost wildcard domain names are supported, such as `example.com` and `*.example.com`.

* > URLs, ports, paths, query parameters, IP addresses, and `localhost` are not supported. Middle wildcards and multi\-level wildcards are also not supported.

* > Up to 64 domains are allowed. When omitted or passed as an empty array, no additional external domain names are allowed.

**packages** `object`  |  Dependency packages

`environment.config.packages`

Dependency packages to add or update. The server merges them with the current configuration by package name: packages with the same name use the version in this request, and new packages are appended to the existing list.

**apt** `string[]`  |  APT packages

`environment.config.packages.apt`

apt dependencies.

**cargo** `string[]`  |  Cargo packages

`environment.config.packages.cargo`

cargo dependencies.

**gem** `string[]`  |  Ruby Gem packages

`environment.config.packages.gem`

gem dependencies.

**go** `string[]`  |  Go modules

`environment.config.packages.go`

Go module dependencies.

**npm** `string[]`  |  npm packages

`environment.config.packages.npm`

npm dependencies.

**pip** `string[]`  |  Python packages

`environment.config.packages.pip`

pip dependencies.

**type** `string`  |  Configuration type

`environment.config.packages.type`

Fixed as `packages`.

**type** `string`  |  Runtime environment type

`environment.config.type`

Runtime environment type. If omitted, the current session's environment type is used. If you need to specify it explicitly, you can only specify the current environment type: use `cloud` for a cloud environment and `self_hosted` for a self\-hosted environment. Upgrades do not support switching environment types. If you specify a value that does not match the current environment, 403 `OperationDenied.EnvironmentTypeMismatch` is returned.

Valid values:

* `cloud`: Cloud\-hosted environment.

* `self_hosted`: Self\-hosted environment.

**sandbox** `object`  |  Standalone sandbox binding

For a session bound to a standalone sandbox, you must pass the currently bound `sandbox_id` when upgrading it to verify the binding. When you specify `sandbox`, you cannot also pass `environment`, `environment_id`, or `resources`. If you pass them together, the server returns 400 `InvalidParameter`.

For a session that is not bound to a standalone sandbox, you do not need to pass this parameter.

**sandbox_id** `string` `Required`  |  Sandbox instance ID

`sandbox.sandbox_id`

The standalone sandbox instance ID, which is a string that starts with `sbi-`.

**vault_ids** `string[]`  |  Vault ID list

The list of vault IDs bound to the upgraded session.

> **Tip**

> The passed list fully replaces the current bindings. It supports adding, removing, replacing, and clearing bindings. If this parameter is omitted, the existing bindings remain unchanged. Passing `[]` clears all vault bindings. System\-bound model authorization vaults are not affected.

## Response parameters

**agent** `object`  |  Agent configuration

The agent configuration after the session upgrade. If the request includes `agent`, the refreshed configuration is returned. If the request does not include `agent`, the configuration used before the upgrade is returned.

**created_at** `string`  |  Creation time

`agent.created_at`

The time when the agent creation was completed, in RFC 3339 format.

**id** `string`  |  Agent ID

`agent.id`

Agent ID currently used by the session.

**name** `string`  |  Agent name

`agent.name`

Agent name currently used by the session.

**type** `string`  |  Object type

`agent.type`

Object type. Fixed to `agent`.

**updated_at** `string`  |  Update time

`agent.updated_at`

The time when the agent configuration was last updated, in RFC 3339 format.

**version** `integer`  |  Version number

`agent.version`

Agent version number currently used by the session.

**base_agent** `string`  |  Agent type

`agent.base_agent`

The agent type used by the current configuration.

* `ark_agent_preview`: a general agent.

* `codex`: an agent executed by Codex.

* `deepseek-harness`: an agent executed by DeepSeek Harness.

**base_agent_runtime** `object`  |  Runtime configuration

`agent.base_agent_runtime`

Applies only to the `codex` and `deepseek-harness` runtimes, and its structure is determined by the value of `base_agent`:

* `codex`: The JSON structure for Codex configuration. Keys and values follow the [Codex configuration rules](https://github.com/openai/codex/blob/rust-v0.162.1/docs/config.md). Unsupported keys return a 400 error.

* `deepseek-harness`: The configuration structure for DeepSeek Harness, used to select presets and adjust orchestration and tool switches. For the meaning of each configuration item, see the [DeepSeek Harness reference documentation](https://deepseek-harness.github.io/deepseek-harness/reference/).

> **Tip**

> When `base_agent=codex`, the entire `base_agent_runtime` must be no larger than 16 KiB after serialization.

Codex runtime configuration `object`

This is the configuration structure used when `base_agent` is `codex`. It is the JSON structure of the Codex `config.toml`.

The following table lists the platform extension keys and commonly used configuration items. Other native Codex keys take effect according to the Codex 0.162.1 configuration rules. For the full list, see [Codex configuration documentation](https://github.com/openai/codex/blob/rust-v0.162.1/docs/config.md).

**approval_policy** `string / object`  |  Approval policy

`agent.base_agent_runtime.approval_policy`

This is the approval policy for tool execution. The default is `never`. Options: `never` / `on-request`.

String policy `string`

`never` (default): Codex built\-in tools are always allowed to run.

`on-request`: Pauses and waits for user confirmation when a dangerous command is run, a prompt rule is matched, or additional permissions are required.

Fine\-grained policy `object`

Fine\-grained control over elicitation types, in the form `{"granular": {...}}`.

**granular** `object`  |  Fine\-grained approval

`agent.base_agent_runtime.approval_policy.granular`

Fine\-grained approval switches.

**mcp_elicitations** `boolean`  |  MCP elicitation

`agent.base_agent_runtime.approval_policy.granular.mcp_elicitations`

Whether to allow MCP elicitation prompts.

**rules** `boolean`  |  Rule approval

`agent.base_agent_runtime.approval_policy.granular.rules`

Whether to allow approval requests triggered by matched command rules.

**sandbox_approval** `boolean`  |  Sandbox approval

`agent.base_agent_runtime.approval_policy.granular.sandbox_approval`

Whether to allow sandbox command approval requests.

**request_permissions** `boolean`  |  Permission request approval

`agent.base_agent_runtime.approval_policy.granular.request_permissions`

Whether to allow approval requests triggered by the permission request tool. Defaults to `false`.

**skill_approval** `boolean`  |  Skill approval

`agent.base_agent_runtime.approval_policy.granular.skill_approval`

Whether to allow approval requests triggered by skill script execution. Defaults to `false`.

**compact_prompt** `string`  |  Compaction prompt

`agent.base_agent_runtime.compact_prompt`

This is the native Codex compaction prompt. It replaces the built\-in summary prompt in full.

**features** `object`  |  Feature switches

`agent.base_agent_runtime.features`

These are native Codex feature switches. Only the three subkeys `memories`, `sleep_tool`, and `multi_agent_v2` are supported.

**memories** `boolean`  |  Memory switch

`agent.base_agent_runtime.features.memories`

Codex\-native memory switch. Defaults to `true`.

**multi_agent_v2** `boolean / object`  |  Native subagent

`agent.base_agent_runtime.features.multi_agent_v2`

Codex\-native subagent switch and configuration.

Boolean switch `boolean`

`true` enables Codex\-native subagents; `false` disables them.

Configuration table `object`

Configuration table form. The following subkeys are commonly used; other Codex\-native subkeys take effect according to Codex configuration rules.

**enabled** `boolean`  |  Switch

`agent.base_agent_runtime.features.multi_agent_v2.enabled`

Whether to enable Codex\-native subagents.

**max_concurrent_threads_per_session** `integer`  |  Maximum concurrent threads

`agent.base_agent_runtime.features.multi_agent_v2.max_concurrent_threads_per_session`

Maximum number of concurrent threads per session, including the main thread. Valid values: 2–8.

**Range**: `[2, 8]`

**multi_agent_mode_hint_text** `string`  |  Usage hint

`agent.base_agent_runtime.features.multi_agent_v2.multi_agent_mode_hint_text`

Usage hint injected into the model for subagents. Must not exceed 4096 bytes.

**sleep_tool** `boolean / object`  |  Sleep tool

`agent.base_agent_runtime.features.sleep_tool`

Sleep tool switch.

Boolean switch `boolean`

`true` enables the sleep tool; `false` disables it.

Configuration table `object`

Configuration table form.

**enabled** `boolean`  |  Switch

`agent.base_agent_runtime.features.sleep_tool.enabled`

Whether to enable the sleep tool.

**mode** `string`  |  Selection method

`agent.base_agent_runtime.features.sleep_tool.mode`

Selection method for the sleep tool: `model_driven` (uses the default behavior from the model and legacy clock configuration) or `always_on` (enabled regardless of the model and legacy clock configuration).

**mcp_servers** `object`  |  In\-session MCP services

`agent.base_agent_runtime.mcp_servers`

This is an MCP service table keyed by service name, used for MCP (including stdio) in the Codex process. Remote MCP should be configured in the agent's top\-level `mcp_servers`. The parameters are consistent with the native Codex configuration. Specific constraints are subject to the Codex configuration rules.

**args** `array`  |  Launch arguments

`agent.base_agent_runtime.mcp_servers.args`

The launch arguments for the stdio MCP service.

**command** `string`  |  Launch command

`agent.base_agent_runtime.mcp_servers.command`

The launch command for the stdio MCP service.

**default_tools_approval_mode** `string`  |  Default approval mode

`agent.base_agent_runtime.mcp_servers.default_tools_approval_mode`

The default tool approval mode. When `approval_policy` is not `never`, the approval mode for stdio MCP tools can only be `approve`. Options: `auto` / `prompt` / `writes` / `approve`.

**disabled_tools** `array`  |  Disabled tools

`agent.base_agent_runtime.mcp_servers.disabled_tools`

List of tool names that are not allowed.

**enabled_tools** `array`  |  Enabled tools

`agent.base_agent_runtime.mcp_servers.enabled_tools`

List of allowed tool names.

**env** `object`  |  Environment variable

`agent.base_agent_runtime.mcp_servers.env`

The environment variables for the stdio MCP service.

**url** `string`  |  Service address

`agent.base_agent_runtime.mcp_servers.url`

The access address of the HTTP MCP service.

**memories** `object`  |  Memory configuration

`agent.base_agent_runtime.memories`

This is the native Codex memory configuration. Only the `generate_memories` subkey is supported. `features.memories` can disable memory entirely.

**generate_memories** `boolean`  |  Memory auto\-extraction

`agent.base_agent_runtime.memories.generate_memories`

Memory auto\-extraction switch. Defaults to `false`; defaults to `true` for shared sandbox instances.

**model_alias** `object`  |  Model alias mapping

`agent.base_agent_runtime.model_alias`

This maps model names to Codex built\-in model identifiers (slugs), with up to 16 entries. Keys are the actual model names being called (1–128 bytes, excluding whitespace and control characters); values are slugs in the Codex built\-in model catalog, consisting of lowercase letters, digits, periods, hyphens, and underscores, for example `{"es1_grape_g60": "gpt-6-astra"}`. After configuration, the model can reuse the metadata of the corresponding built\-in model (system prompt, `apply_patch`, context truncation, and so on).

**model_auto_compact_token_limit** `integer`  |  Auto\-compaction threshold

`agent.base_agent_runtime.model_auto_compact_token_limit`

This is the native Codex auto\-compaction threshold, in tokens. The value must be 1–10,000,000 and no greater than `model_context_window`. When configured together with the agent common parameter `context_management[].compact_threshold`, the values must be equal.

**Range**: `[1, 10000000]`

**model_context_window** `integer`  |  Model context window

`agent.base_agent_runtime.model_context_window`

This declares the model context window, in tokens. The value must be 1–10,000,000.

**Range**: `[1, 10000000]`

**model_image_compaction** `object`  |  Model image compression configuration

`agent.base_agent_runtime.model_image_compaction`

This maps actual model names to image compression parameters. When a match is found, it takes precedence over the platform's default list and compresses image input according to the model's capabilities. The key rules are the same as `model_alias`.

**threshold** `integer`  |  Image compression threshold

`agent.base_agent_runtime.model_image_compaction.threshold`

This is the image compression trigger threshold. It must be a positive integer and no greater than `upstream_max_images`.

**upstream_max_images** `integer`  |  Maximum model images

`agent.base_agent_runtime.model_image_compaction.upstream_max_images`

Maximum number of model images. Defaults to 50 if omitted.

**Min**: `1`

**model_vendor** `object`  |  Model vendor mapping

`agent.base_agent_runtime.model_vendor`

This maps model names to model vendors, with up to 16 entries, so that the gateway can rewrite the request body in the vendor\-specific format. The value can be `openai` (GPT series, forwards requests unchanged), `google` (Gemini series, adjusts continuation and history entry handling), or `other` (other models such as DeepSeek; also used to prevent models whose names look like GPT/Gemini from being misclassified by prefix). The key rules are the same as `model_alias`.

**skills** `object`  |  In\-session skills configuration

`agent.base_agent_runtime.skills`

This is the native Codex skills configuration. Use `skills.config` to enable or disable skills. Platform skills are still mounted through the agent's `skills` parameter. The two serve different purposes.

**config** `object[]`  |  Skill configuration

`agent.base_agent_runtime.skills.config`

List of skill enablement configurations.

**enabled** `boolean`  |  Whether enabled

`agent.base_agent_runtime.skills.config.enabled`

Whether to enable this skill.

**name** `string`  |  Skill name

`agent.base_agent_runtime.skills.config.name`

Matches by skill name, including system skills built into Codex. Mutually exclusive with `path`.

**path** `string`  |  Skill path

`agent.base_agent_runtime.skills.config.path`

The absolute path of `SKILL.md` in the sandbox. Mutually exclusive with `name`.

**system_prompt_placement** `string` `Default developer`  |  System prompt injection level

`agent.base_agent_runtime.system_prompt_placement`

Controls the level at which the agent's `system` prompt is injected into Codex instructions.

* `developer` (default): Placed in the developer instruction layer and concatenated with the built\-in Codex system prompt. After you modify `system`, you must create a new thread for the change to take full effect.

* `base`: Used in full as the base instructions, replacing the built\-in Codex system prompt. After you modify `system`, it takes effect in the existing thread and preserves the context.

**tool_output_token_limit** `integer`  |  Tool result limit

`agent.base_agent_runtime.tool_output_token_limit`

This is the limit for a single tool result, in tokens. The value must be 1–10,000,000.

**Range**: `[1, 10000000]`

**tools** `object`  |  Tool switches

`agent.base_agent_runtime.tools`

These are native Codex tool switches. Only the two subkeys `experimental_request_user_input` and `update_plan` are supported.

**experimental_request_user_input** `object`  |  Ask\-user tool

`agent.base_agent_runtime.tools.experimental_request_user_input`

Codex built\-in tool for asking the user questions.

**enabled** `boolean`  |  Switch

`agent.base_agent_runtime.tools.experimental_request_user_input.enabled`

Whether to enable the ask\-user tool.

**update_plan** `object`  |  To\-do list tool

`agent.base_agent_runtime.tools.update_plan`

To\-do list tool. Enabled by default.

**enabled** `boolean`  |  Switch

`agent.base_agent_runtime.tools.update_plan.enabled`

Whether to enable the to\-do list tool. Defaults to `true`.

DeepSeek Harness runtime configuration `object`

This is the configuration structure used when `base_agent` is `deepseek-harness`. It is the strongly typed configuration for DeepSeek Harness. Only the configuration items listed below are supported.

**allow_runtime_plugin_manager** `boolean`  |  Allow runtime plugin management

`agent.base_agent_runtime.allow_runtime_plugin_manager`

Specifies whether the agent is allowed to dynamically install, enable, disable, and reload plugins while a session is running. The `minimal` preset does not support runtime plugin management.

**approval_policy** `string` `Default never`  |  Approval policy

`agent.base_agent_runtime.approval_policy`

Fixed as `never` (this is also the default): The session sandbox is the isolation boundary, and tool calls are not approved individually.

**orchestration** `object`  |  Orchestration configuration

`agent.base_agent_runtime.orchestration`

This configures orchestration capability switches and parameters.

**agent_team** `object`  |  Multi\-role collaboration team

`agent.base_agent_runtime.orchestration.agent_team`

Multi\-role collaboration team. Currently not supported (only `enabled=false` is accepted).

**enabled** `boolean`  |  Switch

`agent.base_agent_runtime.orchestration.agent_team.enabled`

Only `false` is accepted.

**goal** `object`  |  Goal

`agent.base_agent_runtime.orchestration.goal`

Goal settings.

**defaultMaxGoalRounds** `integer`  |  Default maximum continuation rounds

`agent.base_agent_runtime.orchestration.goal.defaultMaxGoalRounds`

Maximum number of continuation rounds for goals when `max_goal_rounds` is not specified. Uses the DSH default if omitted.

**Min**: `1`

**enabled** `boolean`  |  Switch

`agent.base_agent_runtime.orchestration.goal.enabled`

Whether to enable goals. Defaults to `true`.

**plan** `object`  |  Plan mode

`agent.base_agent_runtime.orchestration.plan`

Plan mode settings.

**enabled** `boolean`  |  Switch

`agent.base_agent_runtime.orchestration.plan.enabled`

Whether to enable plan mode. Defaults to `true`.

**ralph** `object`  |  Ralph loop

`agent.base_agent_runtime.orchestration.ralph`

Settings for the Ralph loop.

**enabled** `boolean`  |  Switch

`agent.base_agent_runtime.orchestration.ralph.enabled`

Whether to enable the Ralph loop. Defaults to `false`.

**maxRounds** `integer`  |  Maximum turns

`agent.base_agent_runtime.orchestration.ralph.maxRounds`

Maximum number of loop turns. Defaults to `64`.

**Min**: `1`

**subagent** `object`  |  Sub\-agent

`agent.base_agent_runtime.orchestration.subagent`

Settings for DSH built\-in subagents.

**enabled** `boolean`  |  Switch

`agent.base_agent_runtime.orchestration.subagent.enabled`

Whether to provide the model with subagent capabilities. Defaults to `true`.

**maxActiveSubagents** `integer`  |  Maximum active subagents

`agent.base_agent_runtime.orchestration.subagent.maxActiveSubagents`

Maximum number of subagents running at the same time. Defaults to `8`.

**Min**: `1`

**maxDepth** `integer`  |  Maximum spawn depth

`agent.base_agent_runtime.orchestration.subagent.maxDepth`

Maximum spawn depth. `0` means subagents cannot spawn further subagents. Defaults to `1`.

**Min**: `0`

**modelSelection** `boolean`  |  Model routing selection

`agent.base_agent_runtime.orchestration.subagent.modelSelection`

Whether to allow the model to choose model routing for subagents. Defaults to `true`.

**workflow** `object`  |  Workflow orchestration

`agent.base_agent_runtime.orchestration.workflow`

Workflow orchestration. Currently not supported (only `enabled=false` is accepted).

**enabled** `boolean`  |  Switch

`agent.base_agent_runtime.orchestration.workflow.enabled`

Only `false` is accepted.

**permission_mode** `string` `Default danger-full-access`  |  Permission mode

`agent.base_agent_runtime.permission_mode`

Fixed as `danger-full-access` (this is also the default): The session sandbox is the isolation boundary, and tool calls are not approved individually.

**plugins** `object[]`  |  Plugin list

`agent.base_agent_runtime.plugins`

These are user\-defined DSH plugins that are installed in order. Each item can be installed from an npm registry by package name, or by specifying the http(s) URL of an npm package tarball.

**package** `string`  |  npm package name

`agent.base_agent_runtime.plugins.package`

npm package installation syntax. A version can be included (for example, `@my-org/dsh-plugin-audit@1.2.0`); when `url` is provided, only the bare package name can be specified.

**config** `object`  |  Plugin configuration

`agent.base_agent_runtime.plugins.config`

The configuration passed to the plugin can be any JSON object; if left empty, it is saved as `{}`.

**disabled** `boolean`  |  Whether to disable

`agent.base_agent_runtime.plugins.disabled`

When set to `true`, it is installed but not enabled. Defaults to `false`.

**id** `string`  |  Plugin instance ID

`agent.base_agent_runtime.plugins.id`

The plugin ID in the DSH configuration tree. Defaults to `user-<package_name>`; must be unique within the same configuration.

**url** `string`  |  Package URL

`agent.base_agent_runtime.plugins.url`

The HTTP(S) address of the npm package tarball. Maximum length: 4096 characters. Must not include user information or fragments.

**preset** `string` `Default standard`  |  Runtime preset

`agent.base_agent_runtime.preset`

This is the runtime preset, which determines the set of tools available to the model. The default is `standard`. Value:

* `standard` (standard mode): Handles code, files, and reference materials, and is suitable for most tasks. The agent uses tools such as retrieval, editing, and terminal as needed.

* `ptc` (PTC mode): Includes all capabilities of standard mode. The model sees only `run_code` and calls other tools in the program. Suitable for batch tool calls and for filtering, organizing, deduplicating, counting, or summarizing the results.

* `minimal` (minimal mode): The agent uses terminal and image\-reading tools and supports context compaction. Suitable for testing and comparing baseline performance. It does not support sub\-agents, goals, plan mode, asking users questions, or runtime plugin management.

* `cordis` (creative mode): Extends standard mode and lets you customize DSH through conversation by writing plugins, adding new features or interfaces, and combining tools and prompts to create your own modes.

**tools** `object`  |  Tool configuration

`agent.base_agent_runtime.tools`

This configures tool switches and parameters.

**apply_patch** `boolean`  |  apply_patch

`agent.base_agent_runtime.tools.apply_patch`

Whether the file tool includes `apply_patch`. Defaults to `false`.

**ask_user** `object`  |  Ask the user

`agent.base_agent_runtime.tools.ask_user`

Tool for asking the user questions.

**enabled** `boolean`  |  Switch

`agent.base_agent_runtime.tools.ask_user.enabled`

Whether to enable asking the user questions. Defaults to `true`.

**mode** `string`  |  Question mode

`agent.base_agent_runtime.tools.ask_user.mode`

Fixed as `legacy`: Asking a question pauses execution and waits for the user's answer.

**timeout** `integer`  |  Timeout

`agent.base_agent_runtime.tools.ask_user.timeout`

Question timeout, in seconds. Minimum: 1. Uses the DSH default if omitted.

**Min**: `1`

**get_plan** `object`  |  `get_plan` tool

`agent.base_agent_runtime.tools.get_plan`

Read\-only `get_plan` tool.

**enabled** `boolean`  |  Switch

`agent.base_agent_runtime.tools.get_plan.enabled`

Whether to enable the `get_plan` tool. Defaults to `true`; it does not take effect in minimal mode (`preset=minimal`).

**jobs** `object`  |  Background jobs

`agent.base_agent_runtime.tools.jobs`

Background jobs.

**completionDelivery** `string` `Default wakeup`  |  Completion notification method

`agent.base_agent_runtime.tools.jobs.completionDelivery`

Notification method for background job completion: `wakeup` (wakes up a new round when the main agent is idle; default) or `quiet`.

**maxConcurrentJobsPerOwner** `integer`  |  Concurrent job limit

`agent.base_agent_runtime.tools.jobs.maxConcurrentJobsPerOwner`

Maximum number of background jobs that can run concurrently per agent. Minimum: 1. Uses the DSH default if omitted.

**Min**: `1`

**maxConsecutiveWakes** `integer`  |  Consecutive wake\-up limit

`agent.base_agent_runtime.tools.jobs.maxConsecutiveWakes`

Maximum number of consecutive wake\-up rounds. Minimum: 1. Unlimited if omitted.

**Min**: `1`

**lsp** `object`  |  LSP

`agent.base_agent_runtime.tools.lsp`

LSP language server.

**servers** `object`  |  Language server list

`agent.base_agent_runtime.tools.lsp.servers`

Table of LSP language servers keyed by service ID. At least one is required.

**command** `string`  |  Launch command

`agent.base_agent_runtime.tools.lsp.servers.command`

Command for launching the LSP language server.

**extensionToLanguage** `object`  |  Extension\-to\-language mapping

`agent.base_agent_runtime.tools.lsp.servers.extensionToLanguage`

Mapping from file extensions to language IDs, for example `{".ts": "typescript"}`.

**web** `object`  |  Web tools

`agent.base_agent_runtime.tools.web`

Switches for DSH built\-in web search and fetch.

**fetch** `boolean`  |  Web fetching

`agent.base_agent_runtime.tools.web.fetch`

Whether to enable web fetching. Defaults to `true`.

**search** `boolean`  |  Web search

`agent.base_agent_runtime.tools.web.search`

Whether to enable web search. Defaults to `true`.

**type** `string`  |  Configuration type

`agent.base_agent_runtime.type`

This is fixed as `deepseek-harness`.

**context_management** `object[]`  |  Context management

`agent.context_management`

The context management policy recorded when the session is created. This parameter cannot be modified when the session is upgraded. If no custom policy has been saved in the snapshot or the saved policy does not include `compact_threshold`, the response shows the platform's current default compression policy or default threshold. The current default threshold is `192000` tokens.

Default display values in the response are not written back to the session snapshot. An explicitly saved `compact_threshold` takes precedence in the response.

**type** `string`  |  Policy type

`agent.context_management.type`

Policy type, fixed as `compaction`.

**compact_threshold** `integer`  |  Compaction threshold

`agent.context_management.compact_threshold`

The automatic compaction trigger threshold displayed in the query response, measured in tokens. If no value is explicitly saved, the public API response fills in the platform's current default value, which is `192000`; this displayed value is not written back to the agent version or session snapshot.

**instructions** `string`  |  Summary instructions

`agent.context_management.instructions`

User\-configured compaction summary instructions.

**description** `string`  |  Agent description

`agent.description`

Agent description currently used by the session.

**display_name** `string`  |  Display name

`agent.display_name`

Agent display name currently used by the session.

**mcp_servers** `object[]`  |  MCP service list

`agent.mcp_servers`

MCP server configuration list used by the current session.

**name** `string`  |  MCP service name.

`agent.mcp_servers.name`

MCP service name referenced by `tools[].mcp_server_name`.

**type** `string`  |  MCP access method

`agent.mcp_servers.type`

MCP service access method. Fixed to `url`.

**url** `string`  |  MCP service URL

`agent.mcp_servers.url`

MCP service access URL snapshot created when the session is created.

**metadata** `object`  |  Custom metadata

`agent.metadata`

Custom key\-value pairs set when the agent was created. The server does not define fixed subparameters.

**model** `object`  |  Model configuration

`agent.model`

Model configuration actually used by the current session.

**id** `string`  |  Model or endpoint ID

`agent.model.id`

Model ID or inference endpoint ID currently used by the session.

**reasoning_effort** `string`  |  Reasoning effort level

`agent.model.reasoning_effort`

The reasoning effort level currently used by the session. Different models support different tiers.

Valid values:

* `none`: No reasoning effort is applied.

* `minimal`, `low`, `medium`, `high`, `xhigh`, and `max`: Reasoning effort increases from low to high in this order. Different models support different tiers.

**service_tier** `string`  |  Inference service tier

`agent.model.service_tier`

The reasoning service tier currently used by the session. Different models support different tiers.

Valid values:

* `auto`: The server selects the tier based on the model configuration.

* `default`: Uses the model's default tier.

* `fast`: Requests the fast tier. Only some models support this tier, and it does not change the model's capability boundaries.

**speed** `string`  |  Inference speed

`agent.model.speed`

Model inference speed tier.

Valid values:

* `standard`: standard speed.

* `fast`: fast mode.

**thinking** `string`  |  Thinking mode

`agent.model.thinking`

Thinking mode currently used by the session. Supported values may vary by model.

Valid values:

* `enabled`: Forces reasoning to be enabled.

* `disabled`: Disables reasoning.

* `auto`: The model decides whether to enable reasoning.

**multiagent** `object`  |  Multi Agent configuration

`agent.multiagent`

Multi\-agent configuration used by the current session.

**type** `string`  |  Collaboration mode

`agent.multiagent.type`

Multi\-agent collaboration mode.`multiagent_20261001` uses `subagents`; `coordinator` uses `agents`.

**agents** `object[]`  |  Sub\-agent list

`agent.multiagent.agents`

When `type` is `coordinator`, the list of member agents recorded when the session was created is returned.

**type** `string`  |  Reference type

`agent.multiagent.agents.type`

The source of the sub\-agent.`agent` references an existing agent.

**base_agent_runtime** `object`  |  Runtime configuration

`agent.multiagent.agents.base_agent_runtime`

Applies only to the `codex` and `deepseek-harness` runtimes, and its structure is determined by the value of `base_agent`:

* `codex`: The JSON structure for Codex configuration. Keys and values follow the [Codex configuration rules](https://github.com/openai/codex/blob/rust-v0.162.1/docs/config.md). Unsupported keys return a 400 error.

* `deepseek-harness`: The configuration structure for DeepSeek Harness, used to select presets and adjust orchestration and tool switches. For the meaning of each configuration item, see the [DeepSeek Harness reference documentation](https://deepseek-harness.github.io/deepseek-harness/reference/).

> **Tip**

> When `base_agent=codex`, the entire `base_agent_runtime` must be no larger than 16 KiB after serialization.

Codex runtime configuration `object`

This is the configuration structure used when `base_agent` is `codex`. It is the JSON structure of the Codex `config.toml`.

The following table lists the platform extension keys and commonly used configuration items. Other native Codex keys take effect according to the Codex 0.162.1 configuration rules. For the full list, see [Codex configuration documentation](https://github.com/openai/codex/blob/rust-v0.162.1/docs/config.md).

**approval_policy** `string / object`  |  Approval policy

`agent.multiagent.agents.base_agent_runtime.approval_policy`

This is the approval policy for tool execution. The default is `never`. Options: `never` / `on-request`.

String policy `string`

`never` (default): Codex built\-in tools are always allowed to run.

`on-request`: Pauses and waits for user confirmation when a dangerous command is run, a prompt rule is matched, or additional permissions are required.

Fine\-grained policy `object`

Fine\-grained control over elicitation types, in the form `{"granular": {...}}`.

**granular** `object`  |  Fine\-grained approval

`agent.multiagent.agents.base_agent_runtime.approval_policy.granular`

Fine\-grained approval switches.

**mcp_elicitations** `boolean`  |  MCP elicitation

`agent.multiagent.agents.base_agent_runtime.approval_policy.granular.mcp_elicitations`

Whether to allow MCP elicitation prompts.

**rules** `boolean`  |  Rule approval

`agent.multiagent.agents.base_agent_runtime.approval_policy.granular.rules`

Whether to allow approval requests triggered by matched command rules.

**sandbox_approval** `boolean`  |  Sandbox approval

`agent.multiagent.agents.base_agent_runtime.approval_policy.granular.sandbox_approval`

Whether to allow sandbox command approval requests.

**request_permissions** `boolean`  |  Permission request approval

`agent.multiagent.agents.base_agent_runtime.approval_policy.granular.request_permissions`

Whether to allow approval requests triggered by the permission request tool. Defaults to `false`.

**skill_approval** `boolean`  |  Skill approval

`agent.multiagent.agents.base_agent_runtime.approval_policy.granular.skill_approval`

Whether to allow approval requests triggered by skill script execution. Defaults to `false`.

**compact_prompt** `string`  |  Compaction prompt

`agent.multiagent.agents.base_agent_runtime.compact_prompt`

This is the native Codex compaction prompt. It replaces the built\-in summary prompt in full.

**features** `object`  |  Feature switches

`agent.multiagent.agents.base_agent_runtime.features`

These are native Codex feature switches. Only the three subkeys `memories`, `sleep_tool`, and `multi_agent_v2` are supported.

**memories** `boolean`  |  Memory switch

`agent.multiagent.agents.base_agent_runtime.features.memories`

Codex\-native memory switch. Defaults to `true`.

**multi_agent_v2** `boolean / object`  |  Native subagent

`agent.multiagent.agents.base_agent_runtime.features.multi_agent_v2`

Codex\-native subagent switch and configuration.

Boolean switch `boolean`

`true` enables Codex\-native subagents; `false` disables them.

Configuration table `object`

Configuration table form. The following subkeys are commonly used; other Codex\-native subkeys take effect according to Codex configuration rules.

**enabled** `boolean`  |  Switch

`agent.multiagent.agents.base_agent_runtime.features.multi_agent_v2.enabled`

Whether to enable Codex\-native subagents.

**max_concurrent_threads_per_session** `integer`  |  Maximum concurrent threads

`agent.multiagent.agents.base_agent_runtime.features.multi_agent_v2.max_concurrent_threads_per_session`

Maximum number of concurrent threads per session, including the main thread. Valid values: 2–8.

**Range**: `[2, 8]`

**multi_agent_mode_hint_text** `string`  |  Usage hint

`agent.multiagent.agents.base_agent_runtime.features.multi_agent_v2.multi_agent_mode_hint_text`

Usage hint injected into the model for subagents. Must not exceed 4096 bytes.

**sleep_tool** `boolean / object`  |  Sleep tool

`agent.multiagent.agents.base_agent_runtime.features.sleep_tool`

Sleep tool switch.

Boolean switch `boolean`

`true` enables the sleep tool; `false` disables it.

Configuration table `object`

Configuration table form.

**enabled** `boolean`  |  Switch

`agent.multiagent.agents.base_agent_runtime.features.sleep_tool.enabled`

Whether to enable the sleep tool.

**mode** `string`  |  Selection method

`agent.multiagent.agents.base_agent_runtime.features.sleep_tool.mode`

Selection method for the sleep tool: `model_driven` (uses the default behavior from the model and legacy clock configuration) or `always_on` (enabled regardless of the model and legacy clock configuration).

**mcp_servers** `object`  |  In\-session MCP services

`agent.multiagent.agents.base_agent_runtime.mcp_servers`

This is an MCP service table keyed by service name, used for MCP (including stdio) in the Codex process. Remote MCP should be configured in the agent's top\-level `mcp_servers`. The parameters are consistent with the native Codex configuration. Specific constraints are subject to the Codex configuration rules.

**args** `array`  |  Launch arguments

`agent.multiagent.agents.base_agent_runtime.mcp_servers.args`

The launch arguments for the stdio MCP service.

**command** `string`  |  Launch command

`agent.multiagent.agents.base_agent_runtime.mcp_servers.command`

The launch command for the stdio MCP service.

**default_tools_approval_mode** `string`  |  Default approval mode

`agent.multiagent.agents.base_agent_runtime.mcp_servers.default_tools_approval_mode`

The default tool approval mode. When `approval_policy` is not `never`, the approval mode for stdio MCP tools can only be `approve`. Options: `auto` / `prompt` / `writes` / `approve`.

**disabled_tools** `array`  |  Disabled tools

`agent.multiagent.agents.base_agent_runtime.mcp_servers.disabled_tools`

List of tool names that are not allowed.

**enabled_tools** `array`  |  Enabled tools

`agent.multiagent.agents.base_agent_runtime.mcp_servers.enabled_tools`

List of allowed tool names.

**env** `object`  |  Environment variable

`agent.multiagent.agents.base_agent_runtime.mcp_servers.env`

The environment variables for the stdio MCP service.

**url** `string`  |  Service address

`agent.multiagent.agents.base_agent_runtime.mcp_servers.url`

The access address of the HTTP MCP service.

**memories** `object`  |  Memory configuration

`agent.multiagent.agents.base_agent_runtime.memories`

This is the native Codex memory configuration. Only the `generate_memories` subkey is supported. `features.memories` can disable memory entirely.

**generate_memories** `boolean`  |  Memory auto\-extraction

`agent.multiagent.agents.base_agent_runtime.memories.generate_memories`

Memory auto\-extraction switch. Defaults to `false`; defaults to `true` for shared sandbox instances.

**model_alias** `object`  |  Model alias mapping

`agent.multiagent.agents.base_agent_runtime.model_alias`

This maps model names to Codex built\-in model identifiers (slugs), with up to 16 entries. Keys are the actual model names being called (1–128 bytes, excluding whitespace and control characters); values are slugs in the Codex built\-in model catalog, consisting of lowercase letters, digits, periods, hyphens, and underscores, for example `{"es1_grape_g60": "gpt-6-astra"}`. After configuration, the model can reuse the metadata of the corresponding built\-in model (system prompt, `apply_patch`, context truncation, and so on).

**model_auto_compact_token_limit** `integer`  |  Auto\-compaction threshold

`agent.multiagent.agents.base_agent_runtime.model_auto_compact_token_limit`

This is the native Codex auto\-compaction threshold, in tokens. The value must be 1–10,000,000 and no greater than `model_context_window`. When configured together with the agent common parameter `context_management[].compact_threshold`, the values must be equal.

**Range**: `[1, 10000000]`

**model_context_window** `integer`  |  Model context window

`agent.multiagent.agents.base_agent_runtime.model_context_window`

This declares the model context window, in tokens. The value must be 1–10,000,000.

**Range**: `[1, 10000000]`

**model_image_compaction** `object`  |  Model image compression configuration

`agent.multiagent.agents.base_agent_runtime.model_image_compaction`

This maps actual model names to image compression parameters. When a match is found, it takes precedence over the platform's default list and compresses image input according to the model's capabilities. The key rules are the same as `model_alias`.

**threshold** `integer`  |  Image compression threshold

`agent.multiagent.agents.base_agent_runtime.model_image_compaction.threshold`

This is the image compression trigger threshold. It must be a positive integer and no greater than `upstream_max_images`.

**upstream_max_images** `integer`  |  Maximum model images

`agent.multiagent.agents.base_agent_runtime.model_image_compaction.upstream_max_images`

Maximum number of model images. Defaults to 50 if omitted.

**Min**: `1`

**model_vendor** `object`  |  Model vendor mapping

`agent.multiagent.agents.base_agent_runtime.model_vendor`

This maps model names to model vendors, with up to 16 entries, so that the gateway can rewrite the request body in the vendor\-specific format. The value can be `openai` (GPT series, forwards requests unchanged), `google` (Gemini series, adjusts continuation and history entry handling), or `other` (other models such as DeepSeek; also used to prevent models whose names look like GPT/Gemini from being misclassified by prefix). The key rules are the same as `model_alias`.

**skills** `object`  |  In\-session skills configuration

`agent.multiagent.agents.base_agent_runtime.skills`

This is the native Codex skills configuration. Use `skills.config` to enable or disable skills. Platform skills are still mounted through the agent's `skills` parameter. The two serve different purposes.

**config** `object[]`  |  Skill configuration

`agent.multiagent.agents.base_agent_runtime.skills.config`

List of skill enablement configurations.

**enabled** `boolean`  |  Whether enabled

`agent.multiagent.agents.base_agent_runtime.skills.config.enabled`

Whether to enable this skill.

**name** `string`  |  Skill name

`agent.multiagent.agents.base_agent_runtime.skills.config.name`

Matches by skill name, including system skills built into Codex. Mutually exclusive with `path`.

**path** `string`  |  Skill path

`agent.multiagent.agents.base_agent_runtime.skills.config.path`

The absolute path of `SKILL.md` in the sandbox. Mutually exclusive with `name`.

**system_prompt_placement** `string` `Default developer`  |  System prompt injection level

`agent.multiagent.agents.base_agent_runtime.system_prompt_placement`

Controls the level at which the agent's `system` prompt is injected into Codex instructions.

* `developer` (default): Placed in the developer instruction layer and concatenated with the built\-in Codex system prompt. After you modify `system`, you must create a new thread for the change to take full effect.

* `base`: Used in full as the base instructions, replacing the built\-in Codex system prompt. After you modify `system`, it takes effect in the existing thread and preserves the context.

**tool_output_token_limit** `integer`  |  Tool result limit

`agent.multiagent.agents.base_agent_runtime.tool_output_token_limit`

This is the limit for a single tool result, in tokens. The value must be 1–10,000,000.

**Range**: `[1, 10000000]`

**tools** `object`  |  Tool switches

`agent.multiagent.agents.base_agent_runtime.tools`

These are native Codex tool switches. Only the two subkeys `experimental_request_user_input` and `update_plan` are supported.

**experimental_request_user_input** `object`  |  Ask\-user tool

`agent.multiagent.agents.base_agent_runtime.tools.experimental_request_user_input`

Codex built\-in tool for asking the user questions.

**enabled** `boolean`  |  Switch

`agent.multiagent.agents.base_agent_runtime.tools.experimental_request_user_input.enabled`

Whether to enable the ask\-user tool.

**update_plan** `object`  |  To\-do list tool

`agent.multiagent.agents.base_agent_runtime.tools.update_plan`

To\-do list tool. Enabled by default.

**enabled** `boolean`  |  Switch

`agent.multiagent.agents.base_agent_runtime.tools.update_plan.enabled`

Whether to enable the to\-do list tool. Defaults to `true`.

DeepSeek Harness runtime configuration `object`

This is the configuration structure used when `base_agent` is `deepseek-harness`. It is the strongly typed configuration for DeepSeek Harness. Only the configuration items listed below are supported.

**allow_runtime_plugin_manager** `boolean`  |  Allow runtime plugin management

`agent.multiagent.agents.base_agent_runtime.allow_runtime_plugin_manager`

Specifies whether the agent is allowed to dynamically install, enable, disable, and reload plugins while a session is running. The `minimal` preset does not support runtime plugin management.

**approval_policy** `string` `Default never`  |  Approval policy

`agent.multiagent.agents.base_agent_runtime.approval_policy`

Fixed as `never` (this is also the default): The session sandbox is the isolation boundary, and tool calls are not approved individually.

**orchestration** `object`  |  Orchestration configuration

`agent.multiagent.agents.base_agent_runtime.orchestration`

This configures orchestration capability switches and parameters.

**agent_team** `object`  |  Multi\-role collaboration team

`agent.multiagent.agents.base_agent_runtime.orchestration.agent_team`

Multi\-role collaboration team. Currently not supported (only `enabled=false` is accepted).

**enabled** `boolean`  |  Switch

`agent.multiagent.agents.base_agent_runtime.orchestration.agent_team.enabled`

Only `false` is accepted.

**goal** `object`  |  Goal

`agent.multiagent.agents.base_agent_runtime.orchestration.goal`

Goal settings.

**defaultMaxGoalRounds** `integer`  |  Default maximum continuation rounds

`agent.multiagent.agents.base_agent_runtime.orchestration.goal.defaultMaxGoalRounds`

Maximum number of continuation rounds for goals when `max_goal_rounds` is not specified. Uses the DSH default if omitted.

**Min**: `1`

**enabled** `boolean`  |  Switch

`agent.multiagent.agents.base_agent_runtime.orchestration.goal.enabled`

Whether to enable goals. Defaults to `true`.

**plan** `object`  |  Plan mode

`agent.multiagent.agents.base_agent_runtime.orchestration.plan`

Plan mode settings.

**enabled** `boolean`  |  Switch

`agent.multiagent.agents.base_agent_runtime.orchestration.plan.enabled`

Whether to enable plan mode. Defaults to `true`.

**ralph** `object`  |  Ralph loop

`agent.multiagent.agents.base_agent_runtime.orchestration.ralph`

Settings for the Ralph loop.

**enabled** `boolean`  |  Switch

`agent.multiagent.agents.base_agent_runtime.orchestration.ralph.enabled`

Whether to enable the Ralph loop. Defaults to `false`.

**maxRounds** `integer`  |  Maximum turns

`agent.multiagent.agents.base_agent_runtime.orchestration.ralph.maxRounds`

Maximum number of loop turns. Defaults to `64`.

**Min**: `1`

**subagent** `object`  |  Sub\-agent

`agent.multiagent.agents.base_agent_runtime.orchestration.subagent`

Settings for DSH built\-in subagents.

**enabled** `boolean`  |  Switch

`agent.multiagent.agents.base_agent_runtime.orchestration.subagent.enabled`

Whether to provide the model with subagent capabilities. Defaults to `true`.

**maxActiveSubagents** `integer`  |  Maximum active subagents

`agent.multiagent.agents.base_agent_runtime.orchestration.subagent.maxActiveSubagents`

Maximum number of subagents running at the same time. Defaults to `8`.

**Min**: `1`

**maxDepth** `integer`  |  Maximum spawn depth

`agent.multiagent.agents.base_agent_runtime.orchestration.subagent.maxDepth`

Maximum spawn depth. `0` means subagents cannot spawn further subagents. Defaults to `1`.

**Min**: `0`

**modelSelection** `boolean`  |  Model routing selection

`agent.multiagent.agents.base_agent_runtime.orchestration.subagent.modelSelection`

Whether to allow the model to choose model routing for subagents. Defaults to `true`.

**workflow** `object`  |  Workflow orchestration

`agent.multiagent.agents.base_agent_runtime.orchestration.workflow`

Workflow orchestration. Currently not supported (only `enabled=false` is accepted).

**enabled** `boolean`  |  Switch

`agent.multiagent.agents.base_agent_runtime.orchestration.workflow.enabled`

Only `false` is accepted.

**permission_mode** `string` `Default danger-full-access`  |  Permission mode

`agent.multiagent.agents.base_agent_runtime.permission_mode`

Fixed as `danger-full-access` (this is also the default): The session sandbox is the isolation boundary, and tool calls are not approved individually.

**plugins** `object[]`  |  Plugin list

`agent.multiagent.agents.base_agent_runtime.plugins`

These are user\-defined DSH plugins that are installed in order. Each item can be installed from an npm registry by package name, or by specifying the http(s) URL of an npm package tarball.

**package** `string`  |  npm package name

`agent.multiagent.agents.base_agent_runtime.plugins.package`

npm package installation syntax. A version can be included (for example, `@my-org/dsh-plugin-audit@1.2.0`); when `url` is provided, only the bare package name can be specified.

**config** `object`  |  Plugin configuration

`agent.multiagent.agents.base_agent_runtime.plugins.config`

The configuration passed to the plugin can be any JSON object; if left empty, it is saved as `{}`.

**disabled** `boolean`  |  Whether to disable

`agent.multiagent.agents.base_agent_runtime.plugins.disabled`

When set to `true`, it is installed but not enabled. Defaults to `false`.

**id** `string`  |  Plugin instance ID

`agent.multiagent.agents.base_agent_runtime.plugins.id`

The plugin ID in the DSH configuration tree. Defaults to `user-<package_name>`; must be unique within the same configuration.

**url** `string`  |  Package URL

`agent.multiagent.agents.base_agent_runtime.plugins.url`

The HTTP(S) address of the npm package tarball. Maximum length: 4096 characters. Must not include user information or fragments.

**preset** `string` `Default standard`  |  Runtime preset

`agent.multiagent.agents.base_agent_runtime.preset`

This is the runtime preset, which determines the set of tools available to the model. The default is `standard`. Value:

* `standard` (standard mode): Handles code, files, and reference materials, and is suitable for most tasks. The agent uses tools such as retrieval, editing, and terminal as needed.

* `ptc` (PTC mode): Includes all capabilities of standard mode. The model sees only `run_code` and calls other tools in the program. Suitable for batch tool calls and for filtering, organizing, deduplicating, counting, or summarizing the results.

* `minimal` (minimal mode): The agent uses terminal and image\-reading tools and supports context compaction. Suitable for testing and comparing baseline performance. It does not support sub\-agents, goals, plan mode, asking users questions, or runtime plugin management.

* `cordis` (creative mode): Extends standard mode and lets you customize DSH through conversation by writing plugins, adding new features or interfaces, and combining tools and prompts to create your own modes.

**tools** `object`  |  Tool configuration

`agent.multiagent.agents.base_agent_runtime.tools`

This configures tool switches and parameters.

**apply_patch** `boolean`  |  apply_patch

`agent.multiagent.agents.base_agent_runtime.tools.apply_patch`

Whether the file tool includes `apply_patch`. Defaults to `false`.

**ask_user** `object`  |  Ask the user

`agent.multiagent.agents.base_agent_runtime.tools.ask_user`

Tool for asking the user questions.

**enabled** `boolean`  |  Switch

`agent.multiagent.agents.base_agent_runtime.tools.ask_user.enabled`

Whether to enable asking the user questions. Defaults to `true`.

**mode** `string`  |  Question mode

`agent.multiagent.agents.base_agent_runtime.tools.ask_user.mode`

Fixed as `legacy`: Asking a question pauses execution and waits for the user's answer.

**timeout** `integer`  |  Timeout

`agent.multiagent.agents.base_agent_runtime.tools.ask_user.timeout`

Question timeout, in seconds. Minimum: 1. Uses the DSH default if omitted.

**Min**: `1`

**get_plan** `object`  |  `get_plan` tool

`agent.multiagent.agents.base_agent_runtime.tools.get_plan`

Read\-only `get_plan` tool.

**enabled** `boolean`  |  Switch

`agent.multiagent.agents.base_agent_runtime.tools.get_plan.enabled`

Whether to enable the `get_plan` tool. Defaults to `true`; it does not take effect in minimal mode (`preset=minimal`).

**jobs** `object`  |  Background jobs

`agent.multiagent.agents.base_agent_runtime.tools.jobs`

Background jobs.

**completionDelivery** `string` `Default wakeup`  |  Completion notification method

`agent.multiagent.agents.base_agent_runtime.tools.jobs.completionDelivery`

Notification method for background job completion: `wakeup` (wakes up a new round when the main agent is idle; default) or `quiet`.

**maxConcurrentJobsPerOwner** `integer`  |  Concurrent job limit

`agent.multiagent.agents.base_agent_runtime.tools.jobs.maxConcurrentJobsPerOwner`

Maximum number of background jobs that can run concurrently per agent. Minimum: 1. Uses the DSH default if omitted.

**Min**: `1`

**maxConsecutiveWakes** `integer`  |  Consecutive wake\-up limit

`agent.multiagent.agents.base_agent_runtime.tools.jobs.maxConsecutiveWakes`

Maximum number of consecutive wake\-up rounds. Minimum: 1. Unlimited if omitted.

**Min**: `1`

**lsp** `object`  |  LSP

`agent.multiagent.agents.base_agent_runtime.tools.lsp`

LSP language server.

**servers** `object`  |  Language server list

`agent.multiagent.agents.base_agent_runtime.tools.lsp.servers`

Table of LSP language servers keyed by service ID. At least one is required.

**command** `string`  |  Launch command

`agent.multiagent.agents.base_agent_runtime.tools.lsp.servers.command`

Command for launching the LSP language server.

**extensionToLanguage** `object`  |  Extension\-to\-language mapping

`agent.multiagent.agents.base_agent_runtime.tools.lsp.servers.extensionToLanguage`

Mapping from file extensions to language IDs, for example `{".ts": "typescript"}`.

**web** `object`  |  Web tools

`agent.multiagent.agents.base_agent_runtime.tools.web`

Switches for DSH built\-in web search and fetch.

**fetch** `boolean`  |  Web fetching

`agent.multiagent.agents.base_agent_runtime.tools.web.fetch`

Whether to enable web fetching. Defaults to `true`.

**search** `boolean`  |  Web search

`agent.multiagent.agents.base_agent_runtime.tools.web.search`

Whether to enable web search. Defaults to `true`.

**type** `string`  |  Configuration type

`agent.multiagent.agents.base_agent_runtime.type`

This is fixed as `deepseek-harness`.

**context_management** `object[]`  |  Context management

`agent.multiagent.agents.context_management`

The member agent context management policy recorded when the session is created. This parameter cannot be modified when the session is upgraded. If no custom policy has been saved in the member snapshot or the saved policy does not include `compact_threshold`, the response shows the platform's current default compression policy or default threshold. The current default threshold is `192000` tokens.

Default display values in the response are not written back to the session snapshot. An explicitly saved `compact_threshold` takes precedence in the response.

**type** `string`  |  Policy type

`agent.multiagent.agents.context_management.type`

Policy type, fixed as `compaction`.

**compact_threshold** `integer`  |  Compaction threshold

`agent.multiagent.agents.context_management.compact_threshold`

The automatic compaction trigger threshold displayed in the query response, measured in tokens. If no value is explicitly saved, the public API response fills in the platform's current default value, which is `192000`; this displayed value is not written back to the agent version or session snapshot.

**instructions** `string`  |  Summary instructions

`agent.multiagent.agents.context_management.instructions`

User\-configured compaction summary instructions.

**description** `string`  |  Agent description

`agent.multiagent.agents.description`

The member agent description snapshot created when the session was created.

**display_name** `string`  |  Display name

`agent.multiagent.agents.display_name`

The member agent display name snapshot created when the session was created.

**id** `string`  |  Agent ID

`agent.multiagent.agents.id`

Member agent ID.

**mcp_servers** `object[]`  |  MCP service list

`agent.multiagent.agents.mcp_servers`

The member agent MCP service configuration list snapshot created when the session was created.

**name** `string`  |  MCP service name.

`agent.multiagent.agents.mcp_servers.name`

MCP service name referenced by `tools[].mcp_server_name`.

**type** `string`  |  MCP access method

`agent.multiagent.agents.mcp_servers.type`

MCP service access method. Fixed to `url`.

**url** `string`  |  MCP service URL

`agent.multiagent.agents.mcp_servers.url`

MCP service access URL snapshot created when the session is created.

**model** `object`  |  Model configuration

`agent.multiagent.agents.model`

The member agent model configuration snapshot created when the session was created.

**id** `string`  |  Model or endpoint ID

`agent.multiagent.agents.model.id`

The model ID or inference endpoint ID used by the member agent.

**reasoning_effort** `string`  |  Reasoning effort level

`agent.multiagent.agents.model.reasoning_effort`

The reasoning effort level currently used by the member agent. Different models support different tiers.

Valid values:

* `none`: No reasoning effort is applied.

* `minimal`, `low`, `medium`, `high`, `xhigh`, and `max`: Reasoning effort increases from low to high in this order. Different models support different tiers.

**service_tier** `string`  |  Inference service tier

`agent.multiagent.agents.model.service_tier`

The inference service tier currently used by the member agent. Different models support different tiers.

Valid values:

* `auto`: The server selects the tier based on the model configuration.

* `default`: Uses the model's default tier.

* `fast`: Requests the fast tier. Only some models support this tier, and it does not change the model's capability boundaries.

**speed** `string`  |  Inference speed

`agent.multiagent.agents.model.speed`

The model inference speed tier used by the member agent.

Valid values:

* `standard`: standard speed.

* `fast`: fast mode.

**thinking** `string`  |  Thinking mode

`agent.multiagent.agents.model.thinking`

The thinking mode currently used by the member agent. Supported values may vary by model.

Valid values:

* `enabled`: Forces reasoning to be enabled.

* `disabled`: Disables reasoning.

* `auto`: The model decides whether to enable reasoning.

**name** `string`  |  Agent name

`agent.multiagent.agents.name`

The member agent name snapshot created when the session was created.

**skills** `object[]`  |  Skill list

`agent.multiagent.agents.skills`

The member agent skill configuration list snapshot created when the session was created.

**type** `string`  |  Skill type

`agent.multiagent.agents.skills.type`

Skill source type:

* `ark`: a preset skill from the ModelArk platform.

* `custom`: a custom skill created by the current account.

**display_name** `string`  |  Skill name

`agent.multiagent.agents.skills.display_name`

The skill display name recorded when the session was created.

**skill_id** `string`  |  Skill ID

`agent.multiagent.agents.skills.skill_id`

The skill ID used by the session.

**use_latest** `boolean`  |  Use the latest version

`agent.multiagent.agents.skills.use_latest`

Whether to select the latest version of this skill when creating the session.`true` indicates that the latest version at that time is selected, and `false` indicates that the version specified by `version` is used.

**version** `string`  |  Skill version

`agent.multiagent.agents.skills.version`

The skill version number snapshot created when the session was created.

**system** `string`  |  System prompt

`agent.multiagent.agents.system`

The member agent system prompt snapshot created when the session was created.

**tools** `object[]`  |  Tool list

`agent.multiagent.agents.tools`

The member agent tool configuration list snapshot created when the session was created.

**type** `string`  |  Tool type

`agent.multiagent.agents.tools.type`

Tool type:

Valid values:

* `agent_toolset_20260916`: the current version of the ModelArk built\-in toolset.

* `mcp_toolset`: A toolset provided by the specified MCP service.

* `custom`: A custom tool executed by the client.

**configs** `object[]`  |  Tool configuration

`agent.multiagent.agents.tools.configs`

Per\-tool configuration snapshot created when the session is created.

**name** `string`  |  Tool name

`agent.multiagent.agents.tools.configs.name`

The tool name recorded in the session snapshot.

**enabled** `boolean`  |  Whether enabled

`agent.multiagent.agents.tools.configs.enabled`

Whether the tool is enabled.

**permission_policy** `object`  |  Permission policy

`agent.multiagent.agents.tools.configs.permission_policy`

The invocation permission policy used by the tool.

**type** `string`  |  Policy type

`agent.multiagent.agents.tools.configs.permission_policy.type`

Policy type. `always_allow` means direct calls are allowed, and `always_ask` means user confirmation is required before each call.

**default_config** `object`  |  Default tool configuration

`agent.multiagent.agents.tools.default_config`

The default configuration used by tools that are not separately listed in `configs`.

**enabled** `boolean`  |  Whether enabled

`agent.multiagent.agents.tools.default_config.enabled`

Whether tools that are not configured separately are enabled by default.

**permission_policy** `object`  |  Permission policy

`agent.multiagent.agents.tools.default_config.permission_policy`

The invocation permission policy used by tools that are not configured separately.

**type** `string`  |  Policy type

`agent.multiagent.agents.tools.default_config.permission_policy.type`

Policy type. `always_allow` means direct calls are allowed, and `always_ask` means user confirmation is required before each call.

**description** `string`  |  Custom tool description

`agent.multiagent.agents.tools.description`

Custom tool description snapshot created when the session is created, used to record the tool's capabilities and applicable scenarios.

**input_schema** `object`  |  Input parameter definition

`agent.multiagent.agents.tools.input_schema`

Returns the custom tool input parameter JSON Schema recorded in the agent snapshot of the returned session.

**properties** `object`  |  Parameter property definition

`agent.multiagent.agents.tools.input_schema.properties`

Returns the JSON Schema property mapping recorded in the session's agent snapshot. Each key is a parameter name, and each value is the JSON Schema child object for the corresponding parameter.

**required** `string[]`  |  List of required parameter names

`agent.multiagent.agents.tools.input_schema.required`

List of parameter names that must be provided when returning the called custom tool.

**type** `string`  |  Schema type

`agent.multiagent.agents.tools.input_schema.type`

The returned top\-level type of the JSON Schema. It is fixed as `object`.

**mcp_server_name** `string`  |  MCP service name.

`agent.multiagent.agents.tools.mcp_server_name`

The MCP service name referenced by `mcp_toolset` in the session.

**name** `string`  |  Custom tool name

`agent.multiagent.agents.tools.name`

Custom tool name snapshot created when the session is created.

**version** `integer`  |  Version number

`agent.multiagent.agents.version`

The member agent version number snapshot created when the session was created.

**subagents** `object`  |  Sub\-agent configuration

`agent.multiagent.subagents`

When `type` is `multiagent_20261001`, the subagent configuration recorded when the session was created is returned.

**type** `string`  |  Subagent toggle

`agent.multiagent.subagents.type`

Whether the current agent is allowed to create subagents.

Valid values:

* `enabled`

* `disabled`

**inline_agents** `object`  |  Inline agent configuration

`agent.multiagent.subagents.inline_agents`

Runtime inline agent configuration.

**type** `string`  |  Inline agent toggle

`agent.multiagent.subagents.inline_agents.type`

Whether inline agents can be created at runtime with a name and system instructions.

Valid values:

* `enabled`

* `disabled`

**predefined_agents** `object[]`  |  Predefined members

`agent.multiagent.subagents.predefined_agents`

The list of predefined agents and self references recorded for `multiagent_20261001` when the session was created.

* When a referenced agent uses `multiagent_20261001`, its child members can continue to be recorded within the session depth limit.

* When a referenced agent uses `coordinator`, it is treated as a leaf member.

**type** `string`  |  Reference type

`agent.multiagent.subagents.predefined_agents.type`

Member reference type:

* `agent`: References another agent configuration that was recorded when the session was created.

* `self`: Uses the effective configuration of the current agent when the session was created.

**base_agent_runtime** `object`  |  Runtime configuration

`agent.multiagent.subagents.predefined_agents.base_agent_runtime`

Applies only to the `codex` and `deepseek-harness` runtimes, and its structure is determined by the value of `base_agent`:

* `codex`: The JSON structure for Codex configuration. Keys and values follow the [Codex configuration rules](https://github.com/openai/codex/blob/rust-v0.162.1/docs/config.md). Unsupported keys return a 400 error.

* `deepseek-harness`: The configuration structure for DeepSeek Harness, used to select presets and adjust orchestration and tool switches. For the meaning of each configuration item, see the [DeepSeek Harness reference documentation](https://deepseek-harness.github.io/deepseek-harness/reference/).

> **Tip**

> When `base_agent=codex`, the entire `base_agent_runtime` must be no larger than 16 KiB after serialization.

Codex runtime configuration `object`

This is the configuration structure used when `base_agent` is `codex`. It is the JSON structure of the Codex `config.toml`.

The following table lists the platform extension keys and commonly used configuration items. Other native Codex keys take effect according to the Codex 0.162.1 configuration rules. For the full list, see [Codex configuration documentation](https://github.com/openai/codex/blob/rust-v0.162.1/docs/config.md).

**approval_policy** `string / object`  |  Approval policy

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.approval_policy`

This is the approval policy for tool execution. The default is `never`. Options: `never` / `on-request`.

String policy `string`

`never` (default): Codex built\-in tools are always allowed to run.

`on-request`: Pauses and waits for user confirmation when a dangerous command is run, a prompt rule is matched, or additional permissions are required.

Fine\-grained policy `object`

Fine\-grained control over elicitation types, in the form `{"granular": {...}}`.

**granular** `object`  |  Fine\-grained approval

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.approval_policy.granular`

Fine\-grained approval switches.

**mcp_elicitations** `boolean`  |  MCP elicitation

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.approval_policy.granular.mcp_elicitations`

Whether to allow MCP elicitation prompts.

**rules** `boolean`  |  Rule approval

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.approval_policy.granular.rules`

Whether to allow approval requests triggered by matched command rules.

**sandbox_approval** `boolean`  |  Sandbox approval

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.approval_policy.granular.sandbox_approval`

Whether to allow sandbox command approval requests.

**request_permissions** `boolean`  |  Permission request approval

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.approval_policy.granular.request_permissions`

Whether to allow approval requests triggered by the permission request tool. Defaults to `false`.

**skill_approval** `boolean`  |  Skill approval

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.approval_policy.granular.skill_approval`

Whether to allow approval requests triggered by skill script execution. Defaults to `false`.

**compact_prompt** `string`  |  Compaction prompt

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.compact_prompt`

This is the native Codex compaction prompt. It replaces the built\-in summary prompt in full.

**features** `object`  |  Feature switches

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.features`

These are native Codex feature switches. Only the three subkeys `memories`, `sleep_tool`, and `multi_agent_v2` are supported.

**memories** `boolean`  |  Memory switch

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.features.memories`

Codex\-native memory switch. Defaults to `true`.

**multi_agent_v2** `boolean / object`  |  Native subagent

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.features.multi_agent_v2`

Codex\-native subagent switch and configuration.

Boolean switch `boolean`

`true` enables Codex\-native subagents; `false` disables them.

Configuration table `object`

Configuration table form. The following subkeys are commonly used; other Codex\-native subkeys take effect according to Codex configuration rules.

**enabled** `boolean`  |  Switch

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.features.multi_agent_v2.enabled`

Whether to enable Codex\-native subagents.

**max_concurrent_threads_per_session** `integer`  |  Maximum concurrent threads

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.features.multi_agent_v2.max_concurrent_threads_per_session`

Maximum number of concurrent threads per session, including the main thread. Valid values: 2–8.

**Range**: `[2, 8]`

**multi_agent_mode_hint_text** `string`  |  Usage hint

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.features.multi_agent_v2.multi_agent_mode_hint_text`

Usage hint injected into the model for subagents. Must not exceed 4096 bytes.

**sleep_tool** `boolean / object`  |  Sleep tool

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.features.sleep_tool`

Sleep tool switch.

Boolean switch `boolean`

`true` enables the sleep tool; `false` disables it.

Configuration table `object`

Configuration table form.

**enabled** `boolean`  |  Switch

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.features.sleep_tool.enabled`

Whether to enable the sleep tool.

**mode** `string`  |  Selection method

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.features.sleep_tool.mode`

Selection method for the sleep tool: `model_driven` (uses the default behavior from the model and legacy clock configuration) or `always_on` (enabled regardless of the model and legacy clock configuration).

**mcp_servers** `object`  |  In\-session MCP services

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.mcp_servers`

This is an MCP service table keyed by service name, used for MCP (including stdio) in the Codex process. Remote MCP should be configured in the agent's top\-level `mcp_servers`. The parameters are consistent with the native Codex configuration. Specific constraints are subject to the Codex configuration rules.

**args** `array`  |  Launch arguments

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.mcp_servers.args`

The launch arguments for the stdio MCP service.

**command** `string`  |  Launch command

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.mcp_servers.command`

The launch command for the stdio MCP service.

**default_tools_approval_mode** `string`  |  Default approval mode

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.mcp_servers.default_tools_approval_mode`

The default tool approval mode. When `approval_policy` is not `never`, the approval mode for stdio MCP tools can only be `approve`. Options: `auto` / `prompt` / `writes` / `approve`.

**disabled_tools** `array`  |  Disabled tools

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.mcp_servers.disabled_tools`

List of tool names that are not allowed.

**enabled_tools** `array`  |  Enabled tools

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.mcp_servers.enabled_tools`

List of allowed tool names.

**env** `object`  |  Environment variable

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.mcp_servers.env`

The environment variables for the stdio MCP service.

**url** `string`  |  Service address

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.mcp_servers.url`

The access address of the HTTP MCP service.

**memories** `object`  |  Memory configuration

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.memories`

This is the native Codex memory configuration. Only the `generate_memories` subkey is supported. `features.memories` can disable memory entirely.

**generate_memories** `boolean`  |  Memory auto\-extraction

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.memories.generate_memories`

Memory auto\-extraction switch. Defaults to `false`; defaults to `true` for shared sandbox instances.

**model_alias** `object`  |  Model alias mapping

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.model_alias`

This maps model names to Codex built\-in model identifiers (slugs), with up to 16 entries. Keys are the actual model names being called (1–128 bytes, excluding whitespace and control characters); values are slugs in the Codex built\-in model catalog, consisting of lowercase letters, digits, periods, hyphens, and underscores, for example `{"es1_grape_g60": "gpt-6-astra"}`. After configuration, the model can reuse the metadata of the corresponding built\-in model (system prompt, `apply_patch`, context truncation, and so on).

**model_auto_compact_token_limit** `integer`  |  Auto\-compaction threshold

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.model_auto_compact_token_limit`

This is the native Codex auto\-compaction threshold, in tokens. The value must be 1–10,000,000 and no greater than `model_context_window`. When configured together with the agent common parameter `context_management[].compact_threshold`, the values must be equal.

**Range**: `[1, 10000000]`

**model_context_window** `integer`  |  Model context window

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.model_context_window`

This declares the model context window, in tokens. The value must be 1–10,000,000.

**Range**: `[1, 10000000]`

**model_image_compaction** `object`  |  Model image compression configuration

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.model_image_compaction`

This maps actual model names to image compression parameters. When a match is found, it takes precedence over the platform's default list and compresses image input according to the model's capabilities. The key rules are the same as `model_alias`.

**threshold** `integer`  |  Image compression threshold

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.model_image_compaction.threshold`

This is the image compression trigger threshold. It must be a positive integer and no greater than `upstream_max_images`.

**upstream_max_images** `integer`  |  Maximum model images

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.model_image_compaction.upstream_max_images`

Maximum number of model images. Defaults to 50 if omitted.

**Min**: `1`

**model_vendor** `object`  |  Model vendor mapping

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.model_vendor`

This maps model names to model vendors, with up to 16 entries, so that the gateway can rewrite the request body in the vendor\-specific format. The value can be `openai` (GPT series, forwards requests unchanged), `google` (Gemini series, adjusts continuation and history entry handling), or `other` (other models such as DeepSeek; also used to prevent models whose names look like GPT/Gemini from being misclassified by prefix). The key rules are the same as `model_alias`.

**skills** `object`  |  In\-session skills configuration

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.skills`

This is the native Codex skills configuration. Use `skills.config` to enable or disable skills. Platform skills are still mounted through the agent's `skills` parameter. The two serve different purposes.

**config** `object[]`  |  Skill configuration

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.skills.config`

List of skill enablement configurations.

**enabled** `boolean`  |  Whether enabled

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.skills.config.enabled`

Whether to enable this skill.

**name** `string`  |  Skill name

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.skills.config.name`

Matches by skill name, including system skills built into Codex. Mutually exclusive with `path`.

**path** `string`  |  Skill path

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.skills.config.path`

The absolute path of `SKILL.md` in the sandbox. Mutually exclusive with `name`.

**system_prompt_placement** `string` `Default developer`  |  System prompt injection level

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.system_prompt_placement`

Controls the level at which the agent's `system` prompt is injected into Codex instructions.

* `developer` (default): Placed in the developer instruction layer and concatenated with the built\-in Codex system prompt. After you modify `system`, you must create a new thread for the change to take full effect.

* `base`: Used in full as the base instructions, replacing the built\-in Codex system prompt. After you modify `system`, it takes effect in the existing thread and preserves the context.

**tool_output_token_limit** `integer`  |  Tool result limit

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.tool_output_token_limit`

This is the limit for a single tool result, in tokens. The value must be 1–10,000,000.

**Range**: `[1, 10000000]`

**tools** `object`  |  Tool switches

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.tools`

These are native Codex tool switches. Only the two subkeys `experimental_request_user_input` and `update_plan` are supported.

**experimental_request_user_input** `object`  |  Ask\-user tool

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.tools.experimental_request_user_input`

Codex built\-in tool for asking the user questions.

**enabled** `boolean`  |  Switch

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.tools.experimental_request_user_input.enabled`

Whether to enable the ask\-user tool.

**update_plan** `object`  |  To\-do list tool

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.tools.update_plan`

To\-do list tool. Enabled by default.

**enabled** `boolean`  |  Switch

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.tools.update_plan.enabled`

Whether to enable the to\-do list tool. Defaults to `true`.

DeepSeek Harness runtime configuration `object`

This is the configuration structure used when `base_agent` is `deepseek-harness`. It is the strongly typed configuration for DeepSeek Harness. Only the configuration items listed below are supported.

**allow_runtime_plugin_manager** `boolean`  |  Allow runtime plugin management

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.allow_runtime_plugin_manager`

Specifies whether the agent is allowed to dynamically install, enable, disable, and reload plugins while a session is running. The `minimal` preset does not support runtime plugin management.

**approval_policy** `string` `Default never`  |  Approval policy

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.approval_policy`

Fixed as `never` (this is also the default): The session sandbox is the isolation boundary, and tool calls are not approved individually.

**orchestration** `object`  |  Orchestration configuration

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.orchestration`

This configures orchestration capability switches and parameters.

**agent_team** `object`  |  Multi\-role collaboration team

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.orchestration.agent_team`

Multi\-role collaboration team. Currently not supported (only `enabled=false` is accepted).

**enabled** `boolean`  |  Switch

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.orchestration.agent_team.enabled`

Only `false` is accepted.

**goal** `object`  |  Goal

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.orchestration.goal`

Goal settings.

**defaultMaxGoalRounds** `integer`  |  Default maximum continuation rounds

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.orchestration.goal.defaultMaxGoalRounds`

Maximum number of continuation rounds for goals when `max_goal_rounds` is not specified. Uses the DSH default if omitted.

**Min**: `1`

**enabled** `boolean`  |  Switch

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.orchestration.goal.enabled`

Whether to enable goals. Defaults to `true`.

**plan** `object`  |  Plan mode

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.orchestration.plan`

Plan mode settings.

**enabled** `boolean`  |  Switch

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.orchestration.plan.enabled`

Whether to enable plan mode. Defaults to `true`.

**ralph** `object`  |  Ralph loop

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.orchestration.ralph`

Settings for the Ralph loop.

**enabled** `boolean`  |  Switch

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.orchestration.ralph.enabled`

Whether to enable the Ralph loop. Defaults to `false`.

**maxRounds** `integer`  |  Maximum turns

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.orchestration.ralph.maxRounds`

Maximum number of loop turns. Defaults to `64`.

**Min**: `1`

**subagent** `object`  |  Sub\-agent

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.orchestration.subagent`

Settings for DSH built\-in subagents.

**enabled** `boolean`  |  Switch

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.orchestration.subagent.enabled`

Whether to provide the model with subagent capabilities. Defaults to `true`.

**maxActiveSubagents** `integer`  |  Maximum active subagents

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.orchestration.subagent.maxActiveSubagents`

Maximum number of subagents running at the same time. Defaults to `8`.

**Min**: `1`

**maxDepth** `integer`  |  Maximum spawn depth

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.orchestration.subagent.maxDepth`

Maximum spawn depth. `0` means subagents cannot spawn further subagents. Defaults to `1`.

**Min**: `0`

**modelSelection** `boolean`  |  Model routing selection

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.orchestration.subagent.modelSelection`

Whether to allow the model to choose model routing for subagents. Defaults to `true`.

**workflow** `object`  |  Workflow orchestration

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.orchestration.workflow`

Workflow orchestration. Currently not supported (only `enabled=false` is accepted).

**enabled** `boolean`  |  Switch

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.orchestration.workflow.enabled`

Only `false` is accepted.

**permission_mode** `string` `Default danger-full-access`  |  Permission mode

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.permission_mode`

Fixed as `danger-full-access` (this is also the default): The session sandbox is the isolation boundary, and tool calls are not approved individually.

**plugins** `object[]`  |  Plugin list

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.plugins`

These are user\-defined DSH plugins that are installed in order. Each item can be installed from an npm registry by package name, or by specifying the http(s) URL of an npm package tarball.

**package** `string`  |  npm package name

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.plugins.package`

npm package installation syntax. A version can be included (for example, `@my-org/dsh-plugin-audit@1.2.0`); when `url` is provided, only the bare package name can be specified.

**config** `object`  |  Plugin configuration

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.plugins.config`

The configuration passed to the plugin can be any JSON object; if left empty, it is saved as `{}`.

**disabled** `boolean`  |  Whether to disable

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.plugins.disabled`

When set to `true`, it is installed but not enabled. Defaults to `false`.

**id** `string`  |  Plugin instance ID

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.plugins.id`

The plugin ID in the DSH configuration tree. Defaults to `user-<package_name>`; must be unique within the same configuration.

**url** `string`  |  Package URL

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.plugins.url`

The HTTP(S) address of the npm package tarball. Maximum length: 4096 characters. Must not include user information or fragments.

**preset** `string` `Default standard`  |  Runtime preset

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.preset`

This is the runtime preset, which determines the set of tools available to the model. The default is `standard`. Value:

* `standard` (standard mode): Handles code, files, and reference materials, and is suitable for most tasks. The agent uses tools such as retrieval, editing, and terminal as needed.

* `ptc` (PTC mode): Includes all capabilities of standard mode. The model sees only `run_code` and calls other tools in the program. Suitable for batch tool calls and for filtering, organizing, deduplicating, counting, or summarizing the results.

* `minimal` (minimal mode): The agent uses terminal and image\-reading tools and supports context compaction. Suitable for testing and comparing baseline performance. It does not support sub\-agents, goals, plan mode, asking users questions, or runtime plugin management.

* `cordis` (creative mode): Extends standard mode and lets you customize DSH through conversation by writing plugins, adding new features or interfaces, and combining tools and prompts to create your own modes.

**tools** `object`  |  Tool configuration

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.tools`

This configures tool switches and parameters.

**apply_patch** `boolean`  |  apply_patch

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.tools.apply_patch`

Whether the file tool includes `apply_patch`. Defaults to `false`.

**ask_user** `object`  |  Ask the user

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.tools.ask_user`

Tool for asking the user questions.

**enabled** `boolean`  |  Switch

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.tools.ask_user.enabled`

Whether to enable asking the user questions. Defaults to `true`.

**mode** `string`  |  Question mode

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.tools.ask_user.mode`

Fixed as `legacy`: Asking a question pauses execution and waits for the user's answer.

**timeout** `integer`  |  Timeout

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.tools.ask_user.timeout`

Question timeout, in seconds. Minimum: 1. Uses the DSH default if omitted.

**Min**: `1`

**get_plan** `object`  |  `get_plan` tool

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.tools.get_plan`

Read\-only `get_plan` tool.

**enabled** `boolean`  |  Switch

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.tools.get_plan.enabled`

Whether to enable the `get_plan` tool. Defaults to `true`; it does not take effect in minimal mode (`preset=minimal`).

**jobs** `object`  |  Background jobs

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.tools.jobs`

Background jobs.

**completionDelivery** `string` `Default wakeup`  |  Completion notification method

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.tools.jobs.completionDelivery`

Notification method for background job completion: `wakeup` (wakes up a new round when the main agent is idle; default) or `quiet`.

**maxConcurrentJobsPerOwner** `integer`  |  Concurrent job limit

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.tools.jobs.maxConcurrentJobsPerOwner`

Maximum number of background jobs that can run concurrently per agent. Minimum: 1. Uses the DSH default if omitted.

**Min**: `1`

**maxConsecutiveWakes** `integer`  |  Consecutive wake\-up limit

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.tools.jobs.maxConsecutiveWakes`

Maximum number of consecutive wake\-up rounds. Minimum: 1. Unlimited if omitted.

**Min**: `1`

**lsp** `object`  |  LSP

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.tools.lsp`

LSP language server.

**servers** `object`  |  Language server list

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.tools.lsp.servers`

Table of LSP language servers keyed by service ID. At least one is required.

**command** `string`  |  Launch command

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.tools.lsp.servers.command`

Command for launching the LSP language server.

**extensionToLanguage** `object`  |  Extension\-to\-language mapping

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.tools.lsp.servers.extensionToLanguage`

Mapping from file extensions to language IDs, for example `{".ts": "typescript"}`.

**web** `object`  |  Web tools

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.tools.web`

Switches for DSH built\-in web search and fetch.

**fetch** `boolean`  |  Web fetching

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.tools.web.fetch`

Whether to enable web fetching. Defaults to `true`.

**search** `boolean`  |  Web search

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.tools.web.search`

Whether to enable web search. Defaults to `true`.

**type** `string`  |  Configuration type

`agent.multiagent.subagents.predefined_agents.base_agent_runtime.type`

This is fixed as `deepseek-harness`.

**context_management** `object[]`  |  Context management

`agent.multiagent.subagents.predefined_agents.context_management`

The member agent context management policy recorded when the session is created. This parameter cannot be modified when the session is upgraded. If no custom policy has been saved in the member snapshot or the saved policy does not include `compact_threshold`, the response shows the platform's current default compression policy or default threshold. The current default threshold is `192000` tokens.

Default display values in the response are not written back to the session snapshot. An explicitly saved `compact_threshold` takes precedence in the response.

**type** `string`  |  Policy type

`agent.multiagent.subagents.predefined_agents.context_management.type`

Policy type, fixed as `compaction`.

**compact_threshold** `integer`  |  Compaction threshold

`agent.multiagent.subagents.predefined_agents.context_management.compact_threshold`

The automatic compaction trigger threshold displayed in the query response, measured in tokens. If no value is explicitly saved, the public API response fills in the platform's current default value, which is `192000`; this displayed value is not written back to the agent version or session snapshot.

**instructions** `string`  |  Summary instructions

`agent.multiagent.subagents.predefined_agents.context_management.instructions`

User\-configured compaction summary instructions.

**description** `string`  |  Agent description

`agent.multiagent.subagents.predefined_agents.description`

The member agent description snapshot created when the session was created.

**display_name** `string`  |  Display name

`agent.multiagent.subagents.predefined_agents.display_name`

The member agent display name snapshot created when the session was created.

**id** `string`  |  Agent ID

`agent.multiagent.subagents.predefined_agents.id`

The ID of the member agent; when `type` is `self`, the ID of the current agent is returned.

**mcp_servers** `object[]`  |  MCP service list

`agent.multiagent.subagents.predefined_agents.mcp_servers`

The member agent MCP service configuration list snapshot created when the session was created.

**name** `string`  |  MCP service name.

`agent.multiagent.subagents.predefined_agents.mcp_servers.name`

MCP service name referenced by `tools[].mcp_server_name`.

**type** `string`  |  MCP access method

`agent.multiagent.subagents.predefined_agents.mcp_servers.type`

MCP service access method. Fixed to `url`.

**url** `string`  |  MCP service URL

`agent.multiagent.subagents.predefined_agents.mcp_servers.url`

MCP service access URL snapshot created when the session is created.

**model** `object`  |  Model configuration

`agent.multiagent.subagents.predefined_agents.model`

The member agent model configuration snapshot created when the session was created.

**id** `string`  |  Model or endpoint ID

`agent.multiagent.subagents.predefined_agents.model.id`

The model ID or inference endpoint ID used by the member agent.

**reasoning_effort** `string`  |  Reasoning effort level

`agent.multiagent.subagents.predefined_agents.model.reasoning_effort`

The reasoning effort level currently used by the member agent. Different models support different tiers.

Valid values:

* `none`: No reasoning effort is applied.

* `minimal`, `low`, `medium`, `high`, `xhigh`, and `max`: Reasoning effort increases from low to high in this order. Different models support different tiers.

**service_tier** `string`  |  Inference service tier

`agent.multiagent.subagents.predefined_agents.model.service_tier`

The inference service tier currently used by the member agent. Different models support different tiers.

Valid values:

* `auto`: The server selects the tier based on the model configuration.

* `default`: Uses the model's default tier.

* `fast`: Requests the fast tier. Only some models support this tier, and it does not change the model's capability boundaries.

**speed** `string`  |  Inference speed

`agent.multiagent.subagents.predefined_agents.model.speed`

The model inference speed tier used by the member agent.

Valid values:

* `standard`: standard speed.

* `fast`: fast mode.

**thinking** `string`  |  Thinking mode

`agent.multiagent.subagents.predefined_agents.model.thinking`

The thinking mode currently used by the member agent. Supported values may vary by model.

Valid values:

* `enabled`: Forces reasoning to be enabled.

* `disabled`: Disables reasoning.

* `auto`: The model decides whether to enable reasoning.

**name** `string`  |  Agent name

`agent.multiagent.subagents.predefined_agents.name`

The member agent name snapshot created when the session was created.

**skills** `object[]`  |  Skill list

`agent.multiagent.subagents.predefined_agents.skills`

The member agent skill configuration list snapshot created when the session was created.

**type** `string`  |  Skill type

`agent.multiagent.subagents.predefined_agents.skills.type`

Skill source type:

* `ark`: a preset skill from the ModelArk platform.

* `custom`: a custom skill created by the current account.

**display_name** `string`  |  Skill name

`agent.multiagent.subagents.predefined_agents.skills.display_name`

The skill display name recorded when the session was created.

**skill_id** `string`  |  Skill ID

`agent.multiagent.subagents.predefined_agents.skills.skill_id`

The skill ID used by the session.

**use_latest** `boolean`  |  Use the latest version

`agent.multiagent.subagents.predefined_agents.skills.use_latest`

Whether to select the latest version of this skill when creating the session.`true` indicates that the latest version at that time is selected, and `false` indicates that the version specified by `version` is used.

**version** `string`  |  Skill version

`agent.multiagent.subagents.predefined_agents.skills.version`

The skill version number snapshot created when the session was created.

**system** `string`  |  System prompt

`agent.multiagent.subagents.predefined_agents.system`

The member agent system prompt snapshot created when the session was created.

**tools** `object[]`  |  Tool list

`agent.multiagent.subagents.predefined_agents.tools`

The member agent tool configuration list snapshot created when the session was created.

**type** `string`  |  Tool type

`agent.multiagent.subagents.predefined_agents.tools.type`

Tool type:

Valid values:

* `agent_toolset_20260916`: the current version of the ModelArk built\-in toolset.

* `mcp_toolset`: A toolset provided by the specified MCP service.

* `custom`: A custom tool executed by the client.

**configs** `object[]`  |  Tool configuration

`agent.multiagent.subagents.predefined_agents.tools.configs`

Per\-tool configuration snapshot created when the session is created.

**name** `string`  |  Tool name

`agent.multiagent.subagents.predefined_agents.tools.configs.name`

The tool name recorded in the session snapshot.

**enabled** `boolean`  |  Whether enabled

`agent.multiagent.subagents.predefined_agents.tools.configs.enabled`

Whether the tool is enabled.

**permission_policy** `object`  |  Permission policy

`agent.multiagent.subagents.predefined_agents.tools.configs.permission_policy`

The invocation permission policy used by the tool.

**type** `string`  |  Policy type

`agent.multiagent.subagents.predefined_agents.tools.configs.permission_policy.type`

Policy type. `always_allow` means direct calls are allowed, and `always_ask` means user confirmation is required before each call.

**default_config** `object`  |  Default tool configuration

`agent.multiagent.subagents.predefined_agents.tools.default_config`

The default configuration used by tools that are not separately listed in `configs`.

**enabled** `boolean`  |  Whether enabled

`agent.multiagent.subagents.predefined_agents.tools.default_config.enabled`

Whether tools that are not configured separately are enabled by default.

**permission_policy** `object`  |  Permission policy

`agent.multiagent.subagents.predefined_agents.tools.default_config.permission_policy`

The invocation permission policy used by tools that are not configured separately.

**type** `string`  |  Policy type

`agent.multiagent.subagents.predefined_agents.tools.default_config.permission_policy.type`

Policy type. `always_allow` means direct calls are allowed, and `always_ask` means user confirmation is required before each call.

**description** `string`  |  Custom tool description

`agent.multiagent.subagents.predefined_agents.tools.description`

Custom tool description snapshot created when the session is created, used to record the tool's capabilities and applicable scenarios.

**input_schema** `object`  |  Input parameter definition

`agent.multiagent.subagents.predefined_agents.tools.input_schema`

Returns the custom tool input parameter JSON Schema recorded in the agent snapshot of the returned session.

**properties** `object`  |  Parameter property definition

`agent.multiagent.subagents.predefined_agents.tools.input_schema.properties`

Returns the JSON Schema property mapping recorded in the session's agent snapshot. Each key is a parameter name, and each value is the JSON Schema child object for the corresponding parameter.

**required** `string[]`  |  List of required parameter names

`agent.multiagent.subagents.predefined_agents.tools.input_schema.required`

List of parameter names that must be provided when returning the called custom tool.

**type** `string`  |  Schema type

`agent.multiagent.subagents.predefined_agents.tools.input_schema.type`

The returned top\-level type of the JSON Schema. It is fixed as `object`.

**mcp_server_name** `string`  |  MCP service name.

`agent.multiagent.subagents.predefined_agents.tools.mcp_server_name`

The MCP service name referenced by `mcp_toolset` in the session.

**name** `string`  |  Custom tool name

`agent.multiagent.subagents.predefined_agents.tools.name`

Custom tool name snapshot created when the session is created.

**version** `integer`  |  Version number

`agent.multiagent.subagents.predefined_agents.version`

The member agent version number snapshot created when the session was created.

**scene** `string`  |  Scene tag

`agent.scene`

Business scene of the session agent snapshot.

* `default`: Default scene.

* `dreams`: A scene for memory organization tasks.

**skills** `object[]`  |  Skill list

`agent.skills`

Skill configuration list used by the current session.

**type** `string`  |  Skill type

`agent.skills.type`

Skill source type:

* `ark`: a preset skill from the ModelArk platform.

* `custom`: a custom skill created by the current account.

**display_name** `string`  |  Skill name

`agent.skills.display_name`

The skill display name recorded when the session was created.

**skill_id** `string`  |  Skill ID

`agent.skills.skill_id`

The skill ID used by the session.

**use_latest** `boolean`  |  Use the latest version

`agent.skills.use_latest`

Whether to select the latest version of this skill when creating the session.`true` indicates that the latest version at that time is selected, and `false` indicates that the version specified by `version` is used.

**version** `string`  |  Skill version

`agent.skills.version`

The skill version number snapshot created when the session was created.

**system** `string`  |  System prompt

`agent.system`

System prompt currently used by the session.

**tools** `object[]`  |  Tool list

`agent.tools`

List of tool configurations used by the current session; the parameter structure is the same as `tools` in the agent object.

**type** `string`  |  Tool type

`agent.tools.type`

Tool type:

Valid values:

* `agent_toolset_20260916`: the current version of the ModelArk built\-in toolset.

* `mcp_toolset`: A toolset provided by the specified MCP service.

* `custom`: A custom tool executed by the client.

**configs** `object[]`  |  Tool configuration

`agent.tools.configs`

Per\-tool configuration snapshot created when the session is created.

**name** `string`  |  Tool name

`agent.tools.configs.name`

The tool name recorded in the session snapshot.

**enabled** `boolean`  |  Whether enabled

`agent.tools.configs.enabled`

Whether the tool is enabled.

**permission_policy** `object`  |  Permission policy

`agent.tools.configs.permission_policy`

The invocation permission policy used by the tool.

**type** `string`  |  Policy type

`agent.tools.configs.permission_policy.type`

Policy type. `always_allow` means direct calls are allowed, and `always_ask` means user confirmation is required before each call.

**default_config** `object`  |  Default tool configuration

`agent.tools.default_config`

The default configuration used by tools that are not separately listed in `configs`.

**enabled** `boolean`  |  Whether enabled

`agent.tools.default_config.enabled`

Whether tools that are not configured separately are enabled by default.

**permission_policy** `object`  |  Permission policy

`agent.tools.default_config.permission_policy`

The invocation permission policy used by tools that are not configured separately.

**type** `string`  |  Policy type

`agent.tools.default_config.permission_policy.type`

Policy type. `always_allow` means direct calls are allowed, and `always_ask` means user confirmation is required before each call.

**description** `string`  |  Custom tool description

`agent.tools.description`

Custom tool description snapshot created when the session is created, used to record the tool's capabilities and applicable scenarios.

**input_schema** `object`  |  Input parameter definition

`agent.tools.input_schema`

Returns the custom tool input parameter JSON Schema recorded in the agent snapshot of the returned session.

**properties** `object`  |  Parameter property definition

`agent.tools.input_schema.properties`

Returns the JSON Schema property mapping recorded in the session's agent snapshot. Each key is a parameter name, and each value is the JSON Schema child object for the corresponding parameter.

**required** `string[]`  |  List of required parameter names

`agent.tools.input_schema.required`

List of parameter names that must be provided when returning the called custom tool.

**type** `string`  |  Schema type

`agent.tools.input_schema.type`

The returned top\-level type of the JSON Schema. It is fixed as `object`.

**mcp_server_name** `string`  |  MCP service name.

`agent.tools.mcp_server_name`

The MCP service name referenced by `mcp_toolset` in the session.

**name** `string`  |  Custom tool name

`agent.tools.name`

Custom tool name snapshot created when the session is created.

**created_at** `string`  |  Creation time

The session creation time in RFC 3339 format.

**id** `string`  |  Session ID

The session ID, in the format `sesn-...`, which is the same as `session_id` in the request.

**stats** `object`  |  Duration statistics

The session's cumulative running time and total lifecycle duration.

**active_seconds** `number`  |  Cumulative running time

`stats.active_seconds`

The cumulative number of seconds that the session was running. This is the same as `usage.active_seconds`.

Only completed running intervals are counted; the current unfinished `running` interval is not included for now.

**duration_seconds** `number`  |  Total session duration

`stats.duration_seconds`

The total duration from session creation to the current query time, in seconds. After the session is terminated, the returned value is the duration from creation to termination.

**status** `string`  |  Session status

The running status of the session. After the request is accepted, `upgrading` is returned. Wait until the status returns to `idle` before continuing to send events.

Valid values:

* `idle`: The session is waiting for input.

* `running`: The session is executing tasks.

* `terminated`: The session has been terminated and no longer accepts new events.

* `rescheduling`: The session is being rescheduled after a temporary error.

* `initializing`: The session is initializing the runtime environment or restoring resources.

* `failed`: The session failed to initialize or run.

* `upgrading`: The session is upgrading the agent or environment runtime configuration.

**type** `string`  |  Object type

Fixed as `session`.

**updated_at** `string`  |  Update time

The time when the session information was last updated, in RFC 3339 format.

**archived_at** `string`  |  Archive time

The time when the session was first archived, as a UTC timestamp in RFC 3339 format. When the archive API is called, the server changes `idle` sessions to `terminated`.

> **Tip**

> For historical sessions that were terminated before the archive feature was launched, the server cannot restore the original termination time, so it may not return this parameter.

**deployment_id** `string`  |  Deployment ID

The ID of the deployment that created this session. Returned when the session is created through a deployment. This parameter is not returned when the session is created directly through the Sessions API.

**environment** `object`  |  Environment configuration

The environment configuration actually used by the current session. Subsequent changes to the original environment do not automatically change this session.

**created_at** `string`  |  Creation time

`environment.created_at`

The time when the environment creation was completed, in RFC 3339 format.

**id** `string`  |  Environment ID

`environment.id`

The environment ID used by the current session.

**name** `string`  |  Environment name

`environment.name`

Environment name used by the current session.

**type** `string`  |  Object type

`environment.type`

Session environment snapshot type.`environment` indicates direct use of the base environment; `environment_with_overrides` indicates that the current session uses environment configuration overrides.

**updated_at** `string`  |  Update time

`environment.updated_at`

The time when the environment configuration was last updated, in RFC 3339 format.

**config** `object`  |  Environment configuration

`environment.config`

The environment configuration used by the current session.

**type** `string`  |  Environment type

`environment.config.type`

Runtime environment type.

Valid values:

* `cloud`: Cloud\-hosted environment.

* `self_hosted`: Self\-hosted environment.

**build_script** `string`  |  Build script

`environment.config.build_script`

The build script executed after dependency packages are installed; an empty value means no build script is configured.

**env** `object`  |  Environment variable

`environment.config.env`

Environment variable key\-value pairs in the session runtime environment.

**networking** `object`  |  Outbound network policy

`environment.config.networking`

Container outbound network policy.

**type** `string`  |  Outbound network policy type

`environment.config.networking.type`

The outbound network policy currently used by the session.

Valid values:

* `unrestricted`: It means that the targets to visit are not restricted, but the platform's general security blocking policies still apply.

* `limited`: Allows access only to explicitly configured domain names and network rules required for platform operation.

**allow_package_managers** `boolean`  |  Allow package managers

`environment.config.networking.allow_package_managers`

Whether access to package manager repositories is allowed in limited outbound mode.

**allowed_hosts** `string[]`  |  Allowed hosts

`environment.config.networking.allowed_hosts`

The list of external domain names that the sandbox is allowed to directly access in limited outbound mode.

**packages** `object`  |  Dependency package configuration

`environment.config.packages`

Dependency packages preinstalled at startup.

**apt** `string[]`  |  apt package

`environment.config.packages.apt`

List of system packages preinstalled through apt when the session environment starts.

**cargo** `string[]`  |  Cargo packages

`environment.config.packages.cargo`

List of Rust crates preinstalled through Cargo when the session environment starts.

**gem** `string[]`  |  gem packages

`environment.config.packages.gem`

List of Ruby packages preinstalled through RubyGems when the session environment starts.

**go** `string[]`  |  Go modules

`environment.config.packages.go`

List of module dependencies preinstalled through the Go toolchain when the session environment starts.

**npm** `string[]`  |  npm packages

`environment.config.packages.npm`

List of Node.js packages preinstalled through npm when the session environment starts.

**pip** `string[]`  |  pip package

`environment.config.packages.pip`

List of Python packages preinstalled through pip when the session environment starts.

**type** `string`  |  Configuration type

`environment.config.packages.type`

Dependency package configuration type, fixed as `packages`.

**spec** `string` `Default 1x`  |  Runtime specification

`environment.config.spec`

The runtime specification used by the session, which controls the sandbox CPU and memory configuration.

Valid values:

* `1x`, `2x`, `4x`, and `8x`: correspond to 2, 4, 8, and 16 vCPUs, respectively. Each vCPU is paired with 2 GiB of memory.

**template_id** `string`  |  Template ID

`environment.config.template_id`

The logical template ID currently used by the session environment.`base` indicates a regular execution template, and `browser` indicates a browser task template.

**tos** `object`  |  Artifact storage configuration

`environment.config.tos`

TOS storage configuration for environment outputs.

**bucket** `string`  |  TOS bucket

`environment.config.tos.bucket`

User TOS bucket name saved in the session environment snapshot.

**prefix** `string`  |  Object prefix

`environment.config.tos.prefix`

Object storage directory prefix saved in the session environment snapshot.

**description** `string`  |  Environment description

`environment.description`

Environment description used by the current session.

**metadata** `object`  |  Custom metadata

`environment.metadata`

User\-defined metadata.

**overridden_fields** `string[]`  |  Overridden parameters

`environment.overridden_fields`

The list of `config` subparameter names actually overridden by the current session relative to the base environment. Returned only when *type* is `environment_with_overrides` and overridden parameters exist.

**scene** `string`  |  Scene tag

`environment.scene`

The business scene associated with the environment snapshot.

* `default`: Default scene.

* `dreams`: A scene for memory organization tasks.

**tag** `string`  |  Resource source

`environment.tag`

The source type of the session environment snapshot.`template` indicates that the session uses a platform preset template, and `environment` indicates that it uses an environment created under the account.

**template_version** `string`  |  Template version

`environment.template_version`

The template version number corresponding to the session environment snapshot; returned when a preset template is used, and not returned when a regular environment is used.

**environment_id** `string`  |  Environment ID

The environment ID actually used by the upgraded session. This parameter is not returned in standalone sandbox mode.

**forked_from** `object`  |  Fork source

The fork source of this session, including the source session ID and fork position. This parameter is returned only for sessions created by forking.

**after_turn_id** `string`  |  The turn before the fork point

`forked_from.after_turn_id`

The last turn ID before the fork point. Mutually exclusive with `before_turn_id`.

**before_turn_id** `string`  |  The turn after the fork point

`forked_from.before_turn_id`

The first turn ID after the fork point. Mutually exclusive with `after_turn_id`.

**session_id** `string`  |  Source session ID

`forked_from.session_id`

The session ID of the fork source.

**resources** `object[]`  |  Resource list

The list of resources currently mounted to the upgraded session's runtime environment.

File resource `object`

A file uploaded through the Files API and mounted to the session.

**created_at** `string`  |  Mount time

`resources.created_at`

The time when the resource was mounted to the session, in RFC 3339 format.

**id** `string`  |  Resource ID

`resources.id`

Session resource ID.

**type** `string`  |  Resource type.

`resources.type`

Resource type, fixed as `file`.

**updated_at** `string`  |  Update time

`resources.updated_at`

The time when the session resource information was last updated, in RFC 3339 format.

**access** `string`  |  Access permissions

`resources.access`

File access permissions, fixed as `read_only`.

**file_id** `string`  |  File ID

`resources.file_id`

The currently available file ID.

**mount_path** `string`  |  Mount path

`resources.mount_path`

The full mount path of the file in the session runtime environment.

Memory store resource `object`

A memory store mounted to the session.

**created_at** `string`  |  Mount time

`resources.created_at`

The time when the resource was mounted to the session, in RFC 3339 format.

**id** `string`  |  Resource ID

`resources.id`

Session resource ID.

**type** `string`  |  Resource type.

`resources.type`

Resource type, fixed as `memory_store`.

**updated_at** `string`  |  Update time

`resources.updated_at`

The time when the session resource information was last updated, in RFC 3339 format.

**access** `string`  |  Access permissions

`resources.access`

The session's access permissions for the memory store.

* `read_only`: The agent can only read the memory store.

* `read_write`: The agent can read from and modify the memory store.

**instructions** `string`  |  Instructions

`resources.instructions`

Instructions currently used by the session for this memory store.

**memory_store_id** `string`  |  Memory store ID

`resources.memory_store_id`

The ID of the memory store mounted to the session.

TOS resource `object`

A TOS object directory mounted to the session.

**created_at** `string`  |  Mount time

`resources.created_at`

The time when the resource was mounted to the session, in RFC 3339 format.

**id** `string`  |  Resource ID

`resources.id`

Session resource ID.

**type** `string`  |  Resource type.

`resources.type`

Resource type, fixed as `tos`.

**updated_at** `string`  |  Update time

`resources.updated_at`

The time when the session resource information was last updated, in RFC 3339 format.

**access** `string`  |  Access permissions

`resources.access`

The session's access permissions for the TOS directory.

Valid values:

* `read_only`: Read\-only.

* `read_write`: Read/write.

**mount_path** `string`  |  Mount path

`resources.mount_path`

The mount path of the TOS directory in the session runtime environment. If no mount path was specified when the session was created, this parameter is not returned.

**tos_bucket** `string`  |  TOS bucket

`resources.tos_bucket`

The bucket name where the TOS mount source is located.

**tos_key** `string`  |  TOS directory prefix

`resources.tos_key`

The object prefix of the mounted directory in TOS.

**tos_region** `string`  |  TOS region

`resources.tos_region`

The ID of the region where the TOS mount source is located.

**sandbox** `object`  |  Standalone sandbox binding

Information about the standalone sandbox instance bound to the session. Returned only when the session is bound to a standalone sandbox.

**sandbox_id** `string`  |  Sandbox instance ID

`sandbox.sandbox_id`

The standalone sandbox instance ID, which is a string that starts with `sbi-`.

**scene** `string`  |  Session scene

Session scene marker.

* `default`: regular session.

* `dreams`: a session used for Dream memory organization tasks.

**tags** `object[]`  |  Tag list

Session tags, used for business\-side retrieval and grouping.

**key** `string`  |  Tag key

`tags.key`

Tag key, used for classification and retrieval.

**value** `string`  |  Tag value

`tags.value`

Used to record the specific content for this tag category.

**title** `string`  |  Session title

The upgraded session title, used to identify and retrieve the session.

**vault_ids** `string[] / null`  |  Vault ID list

The list of vault IDs accessible to the upgraded session. The agent can use the credentials in them during runtime.
