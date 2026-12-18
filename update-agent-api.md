# Update agent

`POST https://ark.ap-southeast.bytepluses.com/api/v3/agents/{agent_id}`

Updates the configuration information of the specified agent. The `version` in the request must match the current version of the agent. If it does not, the server rejects the update and returns 400 `InvalidParameter`.

Except for `version`, if any optional request parameter is omitted or set to `null`, the original value is retained; see request parameters for the rules for clearing each parameter and replacing it as a whole.

* Updating only `display_name` does not create a new version, and the `version` in the response remains unchanged; updating other configurations generates a new version.

* After an agent is created, subsequently created sessions automatically use the updated version, but sessions created earlier continue to use the agent version from when they were created.

* Archived agents cannot be updated. To continue using one, create a new agent.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Path parameters

**agent_id** `string` `Required`  |  Agent ID

The ID of the agent to update. You can obtain it from the response of the create agent API `POST /agents` or from the agent list page in the console.

### Body parameters

**version** `integer` `Required`  |  Version number

Current version number of the agent. Before updating, you can call the query agent details API to obtain the latest version number.

The server checks whether this value matches the current version. If it does not, the server rejects the update.

* **If omitted or not greater than ** **`0`**: returns 400 `MissingParameter`.

* **If it does not match the current version of the agent**: returns 400 `InvalidParameter`, with the error message `version: conflict`.

**base_agent_runtime** `object`  |  Runtime configuration

Applies only to the `codex` and `deepseek-harness` runtimes, and its structure is determined by the value of `base_agent`:

* `codex`: The JSON structure for Codex configuration. Keys and values follow the [Codex configuration rules](https://github.com/openai/codex/blob/rust-v0.162.1/docs/config.md). Unsupported keys return a 400 error.

* `deepseek-harness`: The configuration structure for DeepSeek Harness, used to select presets and adjust orchestration and tool switches. For the meaning of each configuration item, see the [DeepSeek Harness reference documentation](https://deepseek-harness.github.io/deepseek-harness/reference/).

> **Tip**

> When `base_agent=codex`, the entire `base_agent_runtime` must be no larger than 16 KiB after serialization.

Codex runtime configuration `object`

This is the configuration structure used when `base_agent` is `codex`. It is the JSON structure of the Codex `config.toml`.

The following table lists the platform extension keys and commonly used configuration items. Other native Codex keys take effect according to the Codex 0.162.1 configuration rules. For the full list, see [Codex configuration documentation](https://github.com/openai/codex/blob/rust-v0.162.1/docs/config.md).

**approval_policy** `string / object`  |  Approval policy

`base_agent_runtime.approval_policy`

This is the approval policy for tool execution. The default is `never`. Options: `never` / `on-request`.

String policy `string`

`never` (default): Codex built\-in tools are always allowed to run.

`on-request`: Pauses and waits for user confirmation when a dangerous command is run, a prompt rule is matched, or additional permissions are required.

Fine\-grained policy `object`

Fine\-grained control over elicitation types, in the form `{"granular": {...}}`.

**granular** `object` `Required`  |  Fine\-grained approval

`base_agent_runtime.approval_policy.granular`

Fine\-grained approval switches.

**mcp_elicitations** `boolean` `Required`  |  MCP elicitation

`base_agent_runtime.approval_policy.granular.mcp_elicitations`

Whether to allow MCP elicitation prompts.

**rules** `boolean` `Required`  |  Rule approval

`base_agent_runtime.approval_policy.granular.rules`

Whether to allow approval requests triggered by matched command rules.

**sandbox_approval** `boolean` `Required`  |  Sandbox approval

`base_agent_runtime.approval_policy.granular.sandbox_approval`

Whether to allow sandbox command approval requests.

**request_permissions** `boolean` `Default false`  |  Permission request approval

`base_agent_runtime.approval_policy.granular.request_permissions`

Whether to allow approval requests triggered by the permission request tool. Defaults to `false`.

**skill_approval** `boolean` `Default false`  |  Skill approval

`base_agent_runtime.approval_policy.granular.skill_approval`

Whether to allow approval requests triggered by skill script execution. Defaults to `false`.

**compact_prompt** `string`  |  Compaction prompt

`base_agent_runtime.compact_prompt`

This is the native Codex compaction prompt. It replaces the built\-in summary prompt in full.

**features** `object`  |  Feature switches

`base_agent_runtime.features`

These are native Codex feature switches. Only the three subkeys `memories`, `sleep_tool`, and `multi_agent_v2` are supported.

**memories** `boolean`  |  Memory switch

`base_agent_runtime.features.memories`

Codex\-native memory switch. Defaults to `true`.

**multi_agent_v2** `boolean / object`  |  Native subagent

`base_agent_runtime.features.multi_agent_v2`

Codex\-native subagent switch and configuration.

Boolean switch `boolean`

`true` enables Codex\-native subagents; `false` disables them.

Configuration table `object`

Configuration table form. The following subkeys are commonly used; other Codex\-native subkeys take effect according to Codex configuration rules.

**enabled** `boolean`  |  Switch

`base_agent_runtime.features.multi_agent_v2.enabled`

Whether to enable Codex\-native subagents.

**max_concurrent_threads_per_session** `integer`  |  Maximum concurrent threads

`base_agent_runtime.features.multi_agent_v2.max_concurrent_threads_per_session`

Maximum number of concurrent threads per session, including the main thread. Valid values: 2–8.

**Range**: `[2, 8]`

**multi_agent_mode_hint_text** `string`  |  Usage hint

`base_agent_runtime.features.multi_agent_v2.multi_agent_mode_hint_text`

Usage hint injected into the model for subagents. Must not exceed 4096 bytes.

**sleep_tool** `boolean / object`  |  Sleep tool

`base_agent_runtime.features.sleep_tool`

Sleep tool switch.

Boolean switch `boolean`

`true` enables the sleep tool; `false` disables it.

Configuration table `object`

Configuration table form.

**enabled** `boolean`  |  Switch

`base_agent_runtime.features.sleep_tool.enabled`

Whether to enable the sleep tool.

**mode** `string`  |  Selection method

`base_agent_runtime.features.sleep_tool.mode`

Selection method for the sleep tool: `model_driven` (uses the default behavior from the model and legacy clock configuration) or `always_on` (enabled regardless of the model and legacy clock configuration).

**mcp_servers** `object`  |  In\-session MCP services

`base_agent_runtime.mcp_servers`

This is an MCP service table keyed by service name, used for MCP (including stdio) in the Codex process. Remote MCP should be configured in the agent's top\-level `mcp_servers`. The parameters are consistent with the native Codex configuration. Specific constraints are subject to the Codex configuration rules.

**args** `array`  |  Launch arguments

`base_agent_runtime.mcp_servers.args`

The launch arguments for the stdio MCP service.

**command** `string`  |  Launch command

`base_agent_runtime.mcp_servers.command`

The launch command for the stdio MCP service.

**default_tools_approval_mode** `string`  |  Default approval mode

`base_agent_runtime.mcp_servers.default_tools_approval_mode`

The default tool approval mode. When `approval_policy` is not `never`, the approval mode for stdio MCP tools can only be `approve`. Options: `auto` / `prompt` / `writes` / `approve`.

**disabled_tools** `array`  |  Disabled tools

`base_agent_runtime.mcp_servers.disabled_tools`

List of tool names that are not allowed.

**enabled_tools** `array`  |  Enabled tools

`base_agent_runtime.mcp_servers.enabled_tools`

List of allowed tool names.

**env** `object`  |  Environment variable

`base_agent_runtime.mcp_servers.env`

The environment variables for the stdio MCP service.

**url** `string`  |  Service address

`base_agent_runtime.mcp_servers.url`

The access address of the HTTP MCP service.

**memories** `object`  |  Memory configuration

`base_agent_runtime.memories`

This is the native Codex memory configuration. Only the `generate_memories` subkey is supported. `features.memories` can disable memory entirely.

**generate_memories** `boolean`  |  Memory auto\-extraction

`base_agent_runtime.memories.generate_memories`

Memory auto\-extraction switch. Defaults to `false`; defaults to `true` for shared sandbox instances.

**model_alias** `object`  |  Model alias mapping

`base_agent_runtime.model_alias`

This maps model names to Codex built\-in model identifiers (slugs), with up to 16 entries. Keys are the actual model names being called (1–128 bytes, excluding whitespace and control characters); values are slugs in the Codex built\-in model catalog, consisting of lowercase letters, digits, periods, hyphens, and underscores, for example `{"es1_grape_g60": "gpt-6-astra"}`. After configuration, the model can reuse the metadata of the corresponding built\-in model (system prompt, `apply_patch`, context truncation, and so on).

**model_auto_compact_token_limit** `integer`  |  Auto\-compaction threshold

`base_agent_runtime.model_auto_compact_token_limit`

This is the native Codex auto\-compaction threshold, in tokens. The value must be 1–10,000,000 and no greater than `model_context_window`. When configured together with the agent common parameter `context_management[].compact_threshold`, the values must be equal.

**Range**: `[1, 10000000]`

**model_context_window** `integer`  |  Model context window

`base_agent_runtime.model_context_window`

This declares the model context window, in tokens. The value must be 1–10,000,000.

**Range**: `[1, 10000000]`

**model_image_compaction** `object`  |  Model image compression configuration

`base_agent_runtime.model_image_compaction`

This maps actual model names to image compression parameters. When a match is found, it takes precedence over the platform's default list and compresses image input according to the model's capabilities. The key rules are the same as `model_alias`.

**threshold** `integer` `Required`  |  Image compression threshold

`base_agent_runtime.model_image_compaction.threshold`

This is the image compression trigger threshold. It must be a positive integer and no greater than `upstream_max_images`.

**upstream_max_images** `integer`  |  Maximum model images

`base_agent_runtime.model_image_compaction.upstream_max_images`

Maximum number of model images. Defaults to 50 if omitted.

**Min**: `1`

**model_vendor** `object`  |  Model vendor mapping

`base_agent_runtime.model_vendor`

This maps model names to model vendors, with up to 16 entries, so that the gateway can rewrite the request body in the vendor\-specific format. The value can be `openai` (GPT series, forwards requests unchanged), `google` (Gemini series, adjusts continuation and history entry handling), or `other` (other models such as DeepSeek; also used to prevent models whose names look like GPT/Gemini from being misclassified by prefix). The key rules are the same as `model_alias`.

**skills** `object`  |  In\-session skills configuration

`base_agent_runtime.skills`

This is the native Codex skills configuration. Use `skills.config` to enable or disable skills. Platform skills are still mounted through the agent's `skills` parameter. The two serve different purposes.

**config** `object[]`  |  Skill configuration

`base_agent_runtime.skills.config`

List of skill enablement configurations.

**enabled** `boolean` `Required`  |  Whether enabled

`base_agent_runtime.skills.config.enabled`

Whether to enable this skill.

**name** `string`  |  Skill name

`base_agent_runtime.skills.config.name`

Matches by skill name, including system skills built into Codex. Mutually exclusive with `path`.

**path** `string`  |  Skill path

`base_agent_runtime.skills.config.path`

The absolute path of `SKILL.md` in the sandbox. Mutually exclusive with `name`.

**system_prompt_placement** `string` `Default developer`  |  System prompt injection level

`base_agent_runtime.system_prompt_placement`

Controls the level at which the agent's `system` prompt is injected into Codex instructions.

* `developer` (default): Placed in the developer instruction layer and concatenated with the built\-in Codex system prompt. After you modify `system`, you must create a new thread for the change to take full effect.

* `base`: Used in full as the base instructions, replacing the built\-in Codex system prompt. After you modify `system`, it takes effect in the existing thread and preserves the context.

**tool_output_token_limit** `integer`  |  Tool result limit

`base_agent_runtime.tool_output_token_limit`

This is the limit for a single tool result, in tokens. The value must be 1–10,000,000.

**Range**: `[1, 10000000]`

**tools** `object`  |  Tool switches

`base_agent_runtime.tools`

These are native Codex tool switches. Only the two subkeys `experimental_request_user_input` and `update_plan` are supported.

**experimental_request_user_input** `object`  |  Ask\-user tool

`base_agent_runtime.tools.experimental_request_user_input`

Codex built\-in tool for asking the user questions.

**enabled** `boolean`  |  Switch

`base_agent_runtime.tools.experimental_request_user_input.enabled`

Whether to enable the ask\-user tool.

**update_plan** `object`  |  To\-do list tool

`base_agent_runtime.tools.update_plan`

To\-do list tool. Enabled by default.

**enabled** `boolean`  |  Switch

`base_agent_runtime.tools.update_plan.enabled`

Whether to enable the to\-do list tool. Defaults to `true`.

DeepSeek Harness runtime configuration `object`

This is the configuration structure used when `base_agent` is `deepseek-harness`. It is the strongly typed configuration for DeepSeek Harness. Only the configuration items listed below are supported.

**allow_runtime_plugin_manager** `boolean` `Default false`  |  Allow runtime plugin management

`base_agent_runtime.allow_runtime_plugin_manager`

Specifies whether the agent is allowed to dynamically install, enable, disable, and reload plugins while a session is running. The `minimal` preset does not support runtime plugin management.

**approval_policy** `string` `Default never`  |  Approval policy

`base_agent_runtime.approval_policy`

Fixed as `never` (this is also the default): The session sandbox is the isolation boundary, and tool calls are not approved individually.

**orchestration** `object`  |  Orchestration configuration

`base_agent_runtime.orchestration`

This configures orchestration capability switches and parameters.

**agent_team** `object`  |  Multi\-role collaboration team

`base_agent_runtime.orchestration.agent_team`

Multi\-role collaboration team. Currently not supported (only `enabled=false` is accepted).

**enabled** `boolean` `Default false`  |  Switch

`base_agent_runtime.orchestration.agent_team.enabled`

Only `false` is accepted.

**goal** `object`  |  Goal

`base_agent_runtime.orchestration.goal`

Goal settings.

**defaultMaxGoalRounds** `integer`  |  Default maximum continuation rounds

`base_agent_runtime.orchestration.goal.defaultMaxGoalRounds`

Maximum number of continuation rounds for goals when `max_goal_rounds` is not specified. Uses the DSH default if omitted.

**Min**: `1`

**enabled** `boolean` `Default true`  |  Switch

`base_agent_runtime.orchestration.goal.enabled`

Whether to enable goals. Defaults to `true`.

**plan** `object`  |  Plan mode

`base_agent_runtime.orchestration.plan`

Plan mode settings.

**enabled** `boolean` `Default true`  |  Switch

`base_agent_runtime.orchestration.plan.enabled`

Whether to enable plan mode. Defaults to `true`.

**ralph** `object`  |  Ralph loop

`base_agent_runtime.orchestration.ralph`

Settings for the Ralph loop.

**enabled** `boolean` `Default false`  |  Switch

`base_agent_runtime.orchestration.ralph.enabled`

Whether to enable the Ralph loop. Defaults to `false`.

**maxRounds** `integer` `Default 64`  |  Maximum turns

`base_agent_runtime.orchestration.ralph.maxRounds`

Maximum number of loop turns. Defaults to `64`.

**Min**: `1`

**subagent** `object`  |  Sub\-agent

`base_agent_runtime.orchestration.subagent`

Settings for DSH built\-in subagents.

**enabled** `boolean` `Default true`  |  Switch

`base_agent_runtime.orchestration.subagent.enabled`

Whether to provide the model with subagent capabilities. Defaults to `true`.

**maxActiveSubagents** `integer` `Default 8`  |  Maximum active subagents

`base_agent_runtime.orchestration.subagent.maxActiveSubagents`

Maximum number of subagents running at the same time. Defaults to `8`.

**Min**: `1`

**maxDepth** `integer` `Default 1`  |  Maximum spawn depth

`base_agent_runtime.orchestration.subagent.maxDepth`

Maximum spawn depth. `0` means subagents cannot spawn further subagents. Defaults to `1`.

**Min**: `0`

**modelSelection** `boolean` `Default true`  |  Model routing selection

`base_agent_runtime.orchestration.subagent.modelSelection`

Whether to allow the model to choose model routing for subagents. Defaults to `true`.

**workflow** `object`  |  Workflow orchestration

`base_agent_runtime.orchestration.workflow`

Workflow orchestration. Currently not supported (only `enabled=false` is accepted).

**enabled** `boolean` `Default false`  |  Switch

`base_agent_runtime.orchestration.workflow.enabled`

Only `false` is accepted.

**permission_mode** `string` `Default danger-full-access`  |  Permission mode

`base_agent_runtime.permission_mode`

Fixed as `danger-full-access` (this is also the default): The session sandbox is the isolation boundary, and tool calls are not approved individually.

**plugins** `object[]`  |  Plugin list

`base_agent_runtime.plugins`

These are user\-defined DSH plugins that are installed in order. Each item can be installed from an npm registry by package name, or by specifying the http(s) URL of an npm package tarball.

**package** `string` `Required`  |  npm package name

`base_agent_runtime.plugins.package`

npm package installation syntax. A version can be included (for example, `@my-org/dsh-plugin-audit@1.2.0`); when `url` is provided, only the bare package name can be specified.

**config** `object`  |  Plugin configuration

`base_agent_runtime.plugins.config`

The configuration passed to the plugin can be any JSON object; if left empty, it is saved as `{}`.

**disabled** `boolean` `Default false`  |  Whether to disable

`base_agent_runtime.plugins.disabled`

When set to `true`, it is installed but not enabled. Defaults to `false`.

**id** `string`  |  Plugin instance ID

`base_agent_runtime.plugins.id`

The plugin ID in the DSH configuration tree. Defaults to `user-<package_name>`; must be unique within the same configuration.

**url** `string`  |  Package URL

`base_agent_runtime.plugins.url`

The HTTP(S) address of the npm package tarball. Maximum length: 4096 characters. Must not include user information or fragments.

**preset** `string` `Default standard`  |  Runtime preset

`base_agent_runtime.preset`

This is the runtime preset, which determines the set of tools available to the model. The default is `standard`. Value:

* `standard` (standard mode): Handles code, files, and reference materials, and is suitable for most tasks. The agent uses tools such as retrieval, editing, and terminal as needed.

* `ptc` (PTC mode): Includes all capabilities of standard mode. The model sees only `run_code` and calls other tools in the program. Suitable for batch tool calls and for filtering, organizing, deduplicating, counting, or summarizing the results.

* `minimal` (minimal mode): The agent uses terminal and image\-reading tools and supports context compaction. Suitable for testing and comparing baseline performance. It does not support sub\-agents, goals, plan mode, asking users questions, or runtime plugin management.

* `cordis` (creative mode): Extends standard mode and lets you customize DSH through conversation by writing plugins, adding new features or interfaces, and combining tools and prompts to create your own modes.

**tools** `object`  |  Tool configuration

`base_agent_runtime.tools`

This configures tool switches and parameters.

**apply_patch** `boolean` `Default false`  |  apply_patch

`base_agent_runtime.tools.apply_patch`

Whether the file tool includes `apply_patch`. Defaults to `false`.

**ask_user** `object`  |  Ask the user

`base_agent_runtime.tools.ask_user`

Tool for asking the user questions.

**enabled** `boolean` `Default true`  |  Switch

`base_agent_runtime.tools.ask_user.enabled`

Whether to enable asking the user questions. Defaults to `true`.

**mode** `string`  |  Question mode

`base_agent_runtime.tools.ask_user.mode`

Fixed as `legacy`: Asking a question pauses execution and waits for the user's answer.

**timeout** `integer`  |  Timeout

`base_agent_runtime.tools.ask_user.timeout`

Question timeout, in seconds. Minimum: 1. Uses the DSH default if omitted.

**Min**: `1`

**get_plan** `object`  |  `get_plan` tool

`base_agent_runtime.tools.get_plan`

Read\-only `get_plan` tool.

**enabled** `boolean` `Default true`  |  Switch

`base_agent_runtime.tools.get_plan.enabled`

Whether to enable the `get_plan` tool. Defaults to `true`; it does not take effect in minimal mode (`preset=minimal`).

**jobs** `object`  |  Background jobs

`base_agent_runtime.tools.jobs`

Background jobs.

**completionDelivery** `string` `Default wakeup`  |  Completion notification method

`base_agent_runtime.tools.jobs.completionDelivery`

Notification method for background job completion: `wakeup` (wakes up a new round when the main agent is idle; default) or `quiet`.

**maxConcurrentJobsPerOwner** `integer`  |  Concurrent job limit

`base_agent_runtime.tools.jobs.maxConcurrentJobsPerOwner`

Maximum number of background jobs that can run concurrently per agent. Minimum: 1. Uses the DSH default if omitted.

**Min**: `1`

**maxConsecutiveWakes** `integer`  |  Consecutive wake\-up limit

`base_agent_runtime.tools.jobs.maxConsecutiveWakes`

Maximum number of consecutive wake\-up rounds. Minimum: 1. Unlimited if omitted.

**Min**: `1`

**lsp** `object`  |  LSP

`base_agent_runtime.tools.lsp`

LSP language server.

**servers** `object`  |  Language server list

`base_agent_runtime.tools.lsp.servers`

Table of LSP language servers keyed by service ID. At least one is required.

**command** `string` `Required`  |  Launch command

`base_agent_runtime.tools.lsp.servers.command`

Command for launching the LSP language server.

**extensionToLanguage** `object` `Required`  |  Extension\-to\-language mapping

`base_agent_runtime.tools.lsp.servers.extensionToLanguage`

Mapping from file extensions to language IDs, for example `{".ts": "typescript"}`.

**web** `object`  |  Web tools

`base_agent_runtime.tools.web`

Switches for DSH built\-in web search and fetch.

**fetch** `boolean` `Default true`  |  Web fetching

`base_agent_runtime.tools.web.fetch`

Whether to enable web fetching. Defaults to `true`.

**search** `boolean` `Default true`  |  Web search

`base_agent_runtime.tools.web.search`

Whether to enable web search. Defaults to `true`.

**type** `string`  |  Configuration type

`base_agent_runtime.type`

This is fixed as `deepseek-harness`.

**context_management** `object[]`  |  Context management

Updates the agent's custom context management policy. You can pass at most one item.

* **If omitted or set to ** **`null`**: retains the original configuration.

* **Passing **  **`[]`** : clears the custom policy and uses the default runtime behavior instead. This does not mean automatic compression is disabled.

* **If one item is passed**: replaces the original configuration as a whole.

**type** `string` `Required`  |  Policy type

`context_management.type`

Policy type, fixed as `compaction`.

**compact_threshold** `integer`  |  Compaction threshold

`context_management.compact_threshold`

Automatic compaction trigger threshold, measured in tokens.

> **Tip**

> If omitted or passed as `null`, the platform default policy is used. An explicit threshold must not exceed 80% of the model context window. If it exceeds the upper limit, the request returns 400 `InvalidParameter`.

**Min**: `50000`

**instructions** `string`  |  Summary instructions

`context_management.instructions`

Custom instructions used when generating compaction summaries.

> **Tip**

> If omitted, passed as `null`, or passed as an empty string, no custom instructions are saved. A non\-empty value must not consist only of whitespace characters and can contain up to 100K characters. If it exceeds this limit, 400 `InvalidParameter` is returned.

**description** `string`  |  Agent description

Agent description, used to describe the agent's purpose, capabilities, and use cases. Up to 2,048 characters are allowed. If omitted or set to `null`, the original value is retained. If set to the empty string `""`, the value is cleared.

**display_name** `string`  |  Display name

Agent display name, up to 256 characters. If omitted or set to `null`, the original value is retained. If set to the empty string `""`, the value is cleared.

**mcp_servers** `object[]`  |  MCP service configuration

MCP service configuration list, up to 20 items.

* **If omitted or set to ** **`null`**: retains the original value.

* **If set to an empty array **  **`[]`** : clears the value.

* **If set to a non\-empty array**: replaces the entire value.

**type** `string` `Required`  |  Access method

`mcp_servers.type`

The access method for the MCP service.

Value is fixed to `url`.

**url** `string` `Required`  |  Service address

`mcp_servers.url`

The access address of the MCP service. Duplicate addresses cannot be configured within the same agent.

> **Tip**

> The address must be a complete `https://` URL (for example, `https://mcp.example.com/mcp`), must be no more than 512 bytes long, must not contain whitespace or invisible characters such as spaces or line breaks, must not contain a username or password, must not contain `#` or any fragment after it, and must not be localhost, 127.0.0.1, an internal network address, `0.0.0.0`, or any other local or reserved address.

**name** `string`  |  MCP service name.

`mcp_servers.name`

MCP service name, up to 255 characters long. It is used to identify the service in the current agent. When configuring an MCP toolset, `tools[].mcp_server_name` must be set to this name.

* If the name is omitted or does not comply with the naming rules, the server generates a name based on `url`.

* The server converts names that comply with the naming rules to lowercase.

* If multiple names conflict, the server adds numeric suffixes to subsequent names.

**metadata** `object`  |  Custom metadata

User\-defined key\-value metadata, up to 16 pairs. Keys can contain up to 64 characters, and values can contain up to 512 characters.

* **If omitted or set to ** **`null`**: retains the original value.

* **If a non\-empty object is passed**: replaces the entire value. To retain existing keys, query them first, merge them, and then pass the merged result.

* **If an empty object **  **`{}`**  ** is passed**: clears the value.

**model** `object`  |  Model configuration

The model configuration used by the agent, including the model ID or inference endpoint ID and runtime parameters.

* The supported range and default behavior of each runtime parameter depend on the selected model.

* If a value not supported by the model is passed, 400 `InvalidParameter` will be returned by the server.

* **If omitted or set to ** **`null`**: retains the original configuration.

* Clearing the model configuration is not supported.

* **Model parameter support**: For details, see [List of supported model parameters](model-parameter-support.md).

> **Tip**

> Select the model corresponding to the specified model ID or inference endpoint ID from the models available in the Managed Agents console, or see [Parameters supported by models](model-parameter-support.md). When you use an inference endpoint ID, the endpoint must belong to the current project. Otherwise, the server returns 400 `InvalidParameter`.

**id** `string` `Required`  |  Model or endpoint ID

`model.id`

The model ID or inference endpoint ID called by the agent. For example, model ID `dola-seed-2-1-turbo-260628`, or inference endpoint ID `ep-20260907123456-abcd1`.

**reasoning_effort** `string`  |  Reasoning effort level

`model.reasoning_effort`

The reasoning effort tier used by the model during deep reasoning.

Valid values:

* `none`: No reasoning effort is applied.

* `minimal`, `low`, `medium`, `high`, `xhigh`, and `max`: Reasoning effort increases from low to high in this order. Different models support different tiers.

**service_tier** `string`  |  Inference service tier

`model.service_tier`

The inference service tier used for model calls.

Valid values:

* `auto`: The server selects the tier based on the model configuration.

* `default`: Uses the model's default tier.

* `fast`: Requests the fast tier. Only some models support this tier, and it does not change the model's capability boundaries.

**speed** `string`  |  Inference speed tier

`model.speed`

The inference speed tier used by the model.

Valid values:

* `standard`: standard speed.

* `fast`: fast mode.

**thinking** `string`  |  Deep reasoning

`model.thinking`

The model's deep reasoning mode.

Valid values:

* `enabled`: Forces reasoning to be enabled.

* `disabled`: Disables reasoning.

* `auto`: The model decides whether to enable deep reasoning.

**multiagent** `object`  |  Multi Agent configuration

Multi\-agent collaboration configuration. Up to 20 sub\-agents are supported.

If omitted, the original configuration is retained. If set to `null`, the multi\-agent configuration is removed. If an object is passed, the configuration is updated based on the parameters in the object.

**type** `string` `Required`  |  Collaboration mode

`multiagent.type`

Multi\-agent collaboration mode:

* `multiagent_20261001`: Uses `subagents` to configure predefined agents, self, and inline agents.

* `coordinator`: Uses `agents` to configure predefined agents. Predefined agents are treated as leaf agents.

**agents** `object[]`  |  Sub\-agent list

`multiagent.agents`

`coordinator` uses this parameter to configure the sub\-agent list. It supports predefined agents only (whose `type` is `agent`), with up to 20 items.`multiagent_20261001` does not use this parameter. In this case, omit it or pass an empty array.

**id** `string` `Required`  |  Agent ID

`multiagent.agents.id`

The ID of the referenced agent. Used to specify an existing agent that participates in collaboration. This parameter is required.

**type** `string` `Required`  |  Sub\-agent source

`multiagent.agents.type`

The source of the sub\-agent.`agent` indicates referencing an existing agent.

**version** `integer`  |  Agent version

`multiagent.agents.version`

The version number of the referenced agent. If omitted, the latest version is used.

> **Tip**

> If omitted, the sub\-agent version from the time of creation is used and remains fixed; later upgrades to the sub\-agent do not take effect automatically.

**subagents** `object`  |  Sub\-agent configuration

`multiagent.subagents`

When `type` is `multiagent_20261001`, use this parameter to configure subagents. Omit this parameter when `type` is `coordinator`.

**type** `string` `Required`  |  Subagent toggle

`multiagent.subagents.type`

Whether the current agent is allowed to create subagents.`enabled` indicates allow, and `disabled` indicates disallow.

**inline_agents** `object`  |  Inline agent configuration

`multiagent.subagents.inline_agents`

Runtime inline agent configuration. If omitted, the current value is retained. When switching to `multiagent_20261001`, the server uses the default policy.

**type** `string` `Required`  |  Inline agent toggle

`multiagent.subagents.inline_agents.type`

Whether inline agents can be created at runtime with a name and system instructions.

Valid values:

* `enabled`

* `disabled`

**predefined_agents** `object[]`  |  Predefined members

`multiagent.subagents.predefined_agents`

List of predefined agent and self members, up to 20 items. Passing an empty array clears predefined members.

**type** `string` `Required`  |  Sub\-agent source

`multiagent.subagents.predefined_agents.type`

Sub\-agent source:

* `agent`: References an existing agent.

   * When used in `multiagent_20261001.predefined_agents`, the referenced agent must also use `multiagent_20261001` so that its member configuration can continue to be expanded within the session depth limit.

   * When a referenced agent uses `coordinator`, it is treated as a leaf member.

* `self`: Reuses the agent configuration that owns the current member list, but does not inherit its member list. Can be used only for `multiagent_20261001.predefined_agents`.

**id** `string`  |  Agent ID

`multiagent.subagents.predefined_agents.id`

The ID of the referenced agent. When `type` is `agent`, this parameter is used to specify an existing agent that participates in collaboration and is required. When `type` is `self`, the current agent participates in collaboration using its own configuration, and this parameter is not specified.

**version** `integer`  |  Agent version

`multiagent.subagents.predefined_agents.version`

The version number of the referenced agent.

> **Tip**

> If omitted, the sub\-agent version from the time of creation is used and remains fixed; later upgrades to the sub\-agent do not take effect automatically.

**name** `string`  |  Agent name

Agent name, 1 to 256 characters in length. If omitted or set to `null`, the original value is retained. Clearing the value is not supported.

**skills** `object[]`  |  Skill configuration

Skill configuration list. Up to 50 skills are supported. If no skill version is specified, the latest version of the skill is used.

* **If omitted or set to ** **`null`**: retains the original value.

* **If set to an empty array **  **`[]`** : clears the value.

* **If set to a non\-empty array**: replaces the entire value.

**skill_id** `string` `Required`  |  Skill ID

`skills.skill_id`

The ID of the skill to attach to the agent.

**type** `string` `Required`  |  Source of the skill

`skills.type`

Source of the skill.

* `ark`: ModelArk preset skill.

* `custom`: a custom skill created by the current account through the Skills API.

**version** `string`  |  Skill version

`skills.version`

The version number of the skill to be attached. If omitted, the latest version of the skill is used.

**system** `string`  |  System prompt

System prompt that defines the agent's role and behavior rules, up to 100,000 characters. If omitted or set to `null`, the original value is retained. If set to the empty string `""`, the value is cleared.

**tags** `object[]`  |  Tag list

List of custom tags. Up to 50 tags can be specified. Within the same request, tag keys must not be duplicated.

* **If omitted or set to ** **`null`**: retains the original value.

* **If set to an empty array **  **`[]`** : clears the value.

* **If set to a non\-empty array**: replaces the entire value.

**key** `string` `Required`  |  Tag key

`tags.key`

Tag key, used for classification and retrieval. It must be 1 to 128 characters long and cannot start with `volc:` or `maas:`.

**value** `string`  |  Tag value

`tags.value`

The value corresponding to the tag. It can be up to 256 characters long.

**tools** `object[]`  |  Tool configuration

Tool configuration list. Up to 128 tools are supported.

* The enabled status and permission policy of built\-in toolsets and MCP tools can be set through `configs` and `default_config`.

* MCP tools are associated with `mcp_servers[].name` through `mcp_server_name`.

* For custom tools, you must provide the name, function description, and input parameter definitions.

* **If omitted or set to ** **`null`**: retains the original value.

* **If set to an empty array **  **`[]`** : clears the value.

* **If set to a non\-empty array**: replaces the entire value.

**type** `string` `Required`  |  Tool type

`tools.type`

Tool type.

Valid values:

* `agent_toolset_20260916`: Use ModelArk's built\-in tools, including `bash`, `edit`, `read`, `write`, `glob`, `grep`, `web_fetch`, and `web_search`.

* `mcp_toolset`: Use tools provided by the specified MCP service.

* `custom`: Use a custom tool executed by the client.

**configs** `object[]`  |  Tool configuration list

`tools.configs`

Set the enabled status and permission policy for tools by tool name.

**name** `string` `Required`  |  Tool name

`tools.configs.name`

The tool name corresponding to the tool configuration.

**enabled** `boolean`  |  Whether enabled

`tools.configs.enabled`

Whether to enable this tool.

**permission_policy** `object`  |  Permission policy

`tools.configs.permission_policy`

Permission policy used when this tool is called.

**type** `string` `Required`  |  Policy type

`tools.configs.permission_policy.type`

Tool call permission policy.

* `always_allow`: always allows calls.

* `always_ask`: Confirmation is required before each use.

**default_config** `object`  |  Default tool configuration

`tools.default_config`

The default enabled status and permission policy used for tools that are not individually configured in `configs`.

**enabled** `boolean` `Default true`  |  Whether enabled

`tools.default_config.enabled`

Whether to enable by default tools that are not separately configured in `configs`.

* `true`: enabled by default.

* `false`: disabled by default.

**permission_policy** `object`  |  Permission policy

`tools.default_config.permission_policy`

Default permission policy used by tools that are not separately configured.

**type** `string` `Required`  |  Policy type

`tools.default_config.permission_policy.type`

Tool call permission policy.

* `always_allow`: always allows calls.

* `always_ask`: Confirmation is required before each use.

**description** `string`  |  Custom tool description

`tools.description`

Describes the function and use cases of the custom tool, so the model can determine when to call the tool.

> **Tip**

> This parameter is required when `type` is `custom` and must be 1–10000 characters in length.

**input_schema** `object`  |  Input parameter definition

`tools.input_schema`

Defines the input parameters and constraints for the custom tool.

> **Tip**

* > When updating an agent, the server verifies that `input_schema.type` is `object` and that `input_schema.properties` is a JSON object, but does not check each property definition.

* > When running a session, the server checks whether the complete `input_schema` is a valid JSON Schema. Successfully updating an agent does not necessarily mean that the schema can run normally.

* > The tool call parameters generated by the model are only validated to check whether they are valid JSON. Before running a custom tool, your application should validate the parameters again according to `input_schema`.

**properties** `object`  |  Parameter property definition

`tools.input_schema.properties`

JSON Schema property mapping for custom tool input parameters. The key is the parameter name, and the value is the JSON Schema subobject for the corresponding parameter. Ensure that each property definition conforms to JSON Schema.

Common keywords include:

* `type`: the parameter type, such as `string`, `number`, `integer`, `boolean`, `array`, or `object`.

* `description`: a description of the parameter's purpose, for the model to understand and generate parameters.

* `enum`: the values allowed for the parameter.

* `items`: the JSON Schema for array elements.

* **Object structure keywords**: used to declare an object's child parameters and required parameters, including `properties` and `required`.

* **Numeric range keywords**: used to declare the value range of numeric parameters, including `minimum` and `maximum`.

Example:

```JSON
{ "city": { "type": "string", "description": "City name" }, "hours": { "type": "integer", "description": "Forecast duration, in hours", "minimum": 1, "maximum": 72 } }
```

**required** `string[]`  |  List of required parameter names

`tools.input_schema.required`

List of required parameter names in custom tool input. Each name in the list must match a parameter name defined in `properties`.

**type** `string` `Default object`  |  Schema type

`tools.input_schema.type`

Specifies the top\-level type of the JSON Schema. It is fixed as `object`.

**mcp_server_name** `string`  |  MCP service name.

`tools.mcp_server_name`

The MCP service name to which the MCP tool belongs.

**name** `string`  |  Custom tool name

`tools.name`

The name of the custom tool.

> **Tip**

> This parameter is required when `type` is `custom`. It must be 1–128 characters in length and can contain only letters, digits, underscores, and hyphens, and custom tool names within the same agent must be unique.

## Response parameters

**created_at** `string`  |  Creation time

The time when the agent was created, in RFC 3339 UTC format.

**id** `string`  |  Agent ID

Unique identifier of the agent, starting with `agent-`. This value is required when querying, updating, or deleting the agent, and when creating a session.

**name** `string`  |  Agent name

Name used to identify and manage the agent.

**type** `string`  |  Object type

Type of the returned object, indicating that the object is an agent.

Value is fixed to `agent`.

**updated_at** `string`  |  Update time

The time when the agent was last updated, in RFC 3339 UTC format.

**version** `integer`  |  Version number

Version number of the updated agent configuration.

**archived_at** `string`  |  Archive time

Time when the agent was first archived, in UTC in RFC 3339 format. This parameter is not returned when the agent is not archived.

**base_agent** `string`  |  Agent type

The agent type specified when creating an agent. This parameter cannot be modified through the update API.

Valid values:

* `ark_agent_preview`: a general agent.

* `codex`: an agent executed by Codex.

* `deepseek-harness`: an agent executed by DeepSeek Harness.

**base_agent_runtime** `object`  |  Runtime configuration

Applies only to the `codex` and `deepseek-harness` runtimes, and its structure is determined by the value of `base_agent`:

* `codex`: The JSON structure for Codex configuration. Keys and values follow the [Codex configuration rules](https://github.com/openai/codex/blob/rust-v0.162.1/docs/config.md). Unsupported keys return a 400 error.

* `deepseek-harness`: The configuration structure for DeepSeek Harness, used to select presets and adjust orchestration and tool switches. For the meaning of each configuration item, see the [DeepSeek Harness reference documentation](https://deepseek-harness.github.io/deepseek-harness/reference/).

> **Tip**

> When `base_agent=codex`, the entire `base_agent_runtime` must be no larger than 16 KiB after serialization.

Codex runtime configuration `object`

This is the configuration structure used when `base_agent` is `codex`. It is the JSON structure of the Codex `config.toml`.

The following table lists the platform extension keys and commonly used configuration items. Other native Codex keys take effect according to the Codex 0.162.1 configuration rules. For the full list, see [Codex configuration documentation](https://github.com/openai/codex/blob/rust-v0.162.1/docs/config.md).

**approval_policy** `string / object`  |  Approval policy

`base_agent_runtime.approval_policy`

This is the approval policy for tool execution. The default is `never`. Options: `never` / `on-request`.

String policy `string`

`never` (default): Codex built\-in tools are always allowed to run.

`on-request`: Pauses and waits for user confirmation when a dangerous command is run, a prompt rule is matched, or additional permissions are required.

Fine\-grained policy `object`

Fine\-grained control over elicitation types, in the form `{"granular": {...}}`.

**granular** `object`  |  Fine\-grained approval

`base_agent_runtime.approval_policy.granular`

Fine\-grained approval switches.

**mcp_elicitations** `boolean`  |  MCP elicitation

`base_agent_runtime.approval_policy.granular.mcp_elicitations`

Whether to allow MCP elicitation prompts.

**rules** `boolean`  |  Rule approval

`base_agent_runtime.approval_policy.granular.rules`

Whether to allow approval requests triggered by matched command rules.

**sandbox_approval** `boolean`  |  Sandbox approval

`base_agent_runtime.approval_policy.granular.sandbox_approval`

Whether to allow sandbox command approval requests.

**request_permissions** `boolean`  |  Permission request approval

`base_agent_runtime.approval_policy.granular.request_permissions`

Whether to allow approval requests triggered by the permission request tool. Defaults to `false`.

**skill_approval** `boolean`  |  Skill approval

`base_agent_runtime.approval_policy.granular.skill_approval`

Whether to allow approval requests triggered by skill script execution. Defaults to `false`.

**compact_prompt** `string`  |  Compaction prompt

`base_agent_runtime.compact_prompt`

This is the native Codex compaction prompt. It replaces the built\-in summary prompt in full.

**features** `object`  |  Feature switches

`base_agent_runtime.features`

These are native Codex feature switches. Only the three subkeys `memories`, `sleep_tool`, and `multi_agent_v2` are supported.

**memories** `boolean`  |  Memory switch

`base_agent_runtime.features.memories`

Codex\-native memory switch. Defaults to `true`.

**multi_agent_v2** `boolean / object`  |  Native subagent

`base_agent_runtime.features.multi_agent_v2`

Codex\-native subagent switch and configuration.

Boolean switch `boolean`

`true` enables Codex\-native subagents; `false` disables them.

Configuration table `object`

Configuration table form. The following subkeys are commonly used; other Codex\-native subkeys take effect according to Codex configuration rules.

**enabled** `boolean`  |  Switch

`base_agent_runtime.features.multi_agent_v2.enabled`

Whether to enable Codex\-native subagents.

**max_concurrent_threads_per_session** `integer`  |  Maximum concurrent threads

`base_agent_runtime.features.multi_agent_v2.max_concurrent_threads_per_session`

Maximum number of concurrent threads per session, including the main thread. Valid values: 2–8.

**Range**: `[2, 8]`

**multi_agent_mode_hint_text** `string`  |  Usage hint

`base_agent_runtime.features.multi_agent_v2.multi_agent_mode_hint_text`

Usage hint injected into the model for subagents. Must not exceed 4096 bytes.

**sleep_tool** `boolean / object`  |  Sleep tool

`base_agent_runtime.features.sleep_tool`

Sleep tool switch.

Boolean switch `boolean`

`true` enables the sleep tool; `false` disables it.

Configuration table `object`

Configuration table form.

**enabled** `boolean`  |  Switch

`base_agent_runtime.features.sleep_tool.enabled`

Whether to enable the sleep tool.

**mode** `string`  |  Selection method

`base_agent_runtime.features.sleep_tool.mode`

Selection method for the sleep tool: `model_driven` (uses the default behavior from the model and legacy clock configuration) or `always_on` (enabled regardless of the model and legacy clock configuration).

**mcp_servers** `object`  |  In\-session MCP services

`base_agent_runtime.mcp_servers`

This is an MCP service table keyed by service name, used for MCP (including stdio) in the Codex process. Remote MCP should be configured in the agent's top\-level `mcp_servers`. The parameters are consistent with the native Codex configuration. Specific constraints are subject to the Codex configuration rules.

**args** `array`  |  Launch arguments

`base_agent_runtime.mcp_servers.args`

The launch arguments for the stdio MCP service.

**command** `string`  |  Launch command

`base_agent_runtime.mcp_servers.command`

The launch command for the stdio MCP service.

**default_tools_approval_mode** `string`  |  Default approval mode

`base_agent_runtime.mcp_servers.default_tools_approval_mode`

The default tool approval mode. When `approval_policy` is not `never`, the approval mode for stdio MCP tools can only be `approve`. Options: `auto` / `prompt` / `writes` / `approve`.

**disabled_tools** `array`  |  Disabled tools

`base_agent_runtime.mcp_servers.disabled_tools`

List of tool names that are not allowed.

**enabled_tools** `array`  |  Enabled tools

`base_agent_runtime.mcp_servers.enabled_tools`

List of allowed tool names.

**env** `object`  |  Environment variable

`base_agent_runtime.mcp_servers.env`

The environment variables for the stdio MCP service.

**url** `string`  |  Service address

`base_agent_runtime.mcp_servers.url`

The access address of the HTTP MCP service.

**memories** `object`  |  Memory configuration

`base_agent_runtime.memories`

This is the native Codex memory configuration. Only the `generate_memories` subkey is supported. `features.memories` can disable memory entirely.

**generate_memories** `boolean`  |  Memory auto\-extraction

`base_agent_runtime.memories.generate_memories`

Memory auto\-extraction switch. Defaults to `false`; defaults to `true` for shared sandbox instances.

**model_alias** `object`  |  Model alias mapping

`base_agent_runtime.model_alias`

This maps model names to Codex built\-in model identifiers (slugs), with up to 16 entries. Keys are the actual model names being called (1–128 bytes, excluding whitespace and control characters); values are slugs in the Codex built\-in model catalog, consisting of lowercase letters, digits, periods, hyphens, and underscores, for example `{"es1_grape_g60": "gpt-6-astra"}`. After configuration, the model can reuse the metadata of the corresponding built\-in model (system prompt, `apply_patch`, context truncation, and so on).

**model_auto_compact_token_limit** `integer`  |  Auto\-compaction threshold

`base_agent_runtime.model_auto_compact_token_limit`

This is the native Codex auto\-compaction threshold, in tokens. The value must be 1–10,000,000 and no greater than `model_context_window`. When configured together with the agent common parameter `context_management[].compact_threshold`, the values must be equal.

**Range**: `[1, 10000000]`

**model_context_window** `integer`  |  Model context window

`base_agent_runtime.model_context_window`

This declares the model context window, in tokens. The value must be 1–10,000,000.

**Range**: `[1, 10000000]`

**model_image_compaction** `object`  |  Model image compression configuration

`base_agent_runtime.model_image_compaction`

This maps actual model names to image compression parameters. When a match is found, it takes precedence over the platform's default list and compresses image input according to the model's capabilities. The key rules are the same as `model_alias`.

**threshold** `integer`  |  Image compression threshold

`base_agent_runtime.model_image_compaction.threshold`

This is the image compression trigger threshold. It must be a positive integer and no greater than `upstream_max_images`.

**upstream_max_images** `integer`  |  Maximum model images

`base_agent_runtime.model_image_compaction.upstream_max_images`

Maximum number of model images. Defaults to 50 if omitted.

**Min**: `1`

**model_vendor** `object`  |  Model vendor mapping

`base_agent_runtime.model_vendor`

This maps model names to model vendors, with up to 16 entries, so that the gateway can rewrite the request body in the vendor\-specific format. The value can be `openai` (GPT series, forwards requests unchanged), `google` (Gemini series, adjusts continuation and history entry handling), or `other` (other models such as DeepSeek; also used to prevent models whose names look like GPT/Gemini from being misclassified by prefix). The key rules are the same as `model_alias`.

**skills** `object`  |  In\-session skills configuration

`base_agent_runtime.skills`

This is the native Codex skills configuration. Use `skills.config` to enable or disable skills. Platform skills are still mounted through the agent's `skills` parameter. The two serve different purposes.

**config** `object[]`  |  Skill configuration

`base_agent_runtime.skills.config`

List of skill enablement configurations.

**enabled** `boolean`  |  Whether enabled

`base_agent_runtime.skills.config.enabled`

Whether to enable this skill.

**name** `string`  |  Skill name

`base_agent_runtime.skills.config.name`

Matches by skill name, including system skills built into Codex. Mutually exclusive with `path`.

**path** `string`  |  Skill path

`base_agent_runtime.skills.config.path`

The absolute path of `SKILL.md` in the sandbox. Mutually exclusive with `name`.

**system_prompt_placement** `string` `Default developer`  |  System prompt injection level

`base_agent_runtime.system_prompt_placement`

Controls the level at which the agent's `system` prompt is injected into Codex instructions.

* `developer` (default): Placed in the developer instruction layer and concatenated with the built\-in Codex system prompt. After you modify `system`, you must create a new thread for the change to take full effect.

* `base`: Used in full as the base instructions, replacing the built\-in Codex system prompt. After you modify `system`, it takes effect in the existing thread and preserves the context.

**tool_output_token_limit** `integer`  |  Tool result limit

`base_agent_runtime.tool_output_token_limit`

This is the limit for a single tool result, in tokens. The value must be 1–10,000,000.

**Range**: `[1, 10000000]`

**tools** `object`  |  Tool switches

`base_agent_runtime.tools`

These are native Codex tool switches. Only the two subkeys `experimental_request_user_input` and `update_plan` are supported.

**experimental_request_user_input** `object`  |  Ask\-user tool

`base_agent_runtime.tools.experimental_request_user_input`

Codex built\-in tool for asking the user questions.

**enabled** `boolean`  |  Switch

`base_agent_runtime.tools.experimental_request_user_input.enabled`

Whether to enable the ask\-user tool.

**update_plan** `object`  |  To\-do list tool

`base_agent_runtime.tools.update_plan`

To\-do list tool. Enabled by default.

**enabled** `boolean`  |  Switch

`base_agent_runtime.tools.update_plan.enabled`

Whether to enable the to\-do list tool. Defaults to `true`.

DeepSeek Harness runtime configuration `object`

This is the configuration structure used when `base_agent` is `deepseek-harness`. It is the strongly typed configuration for DeepSeek Harness. Only the configuration items listed below are supported.

**allow_runtime_plugin_manager** `boolean`  |  Allow runtime plugin management

`base_agent_runtime.allow_runtime_plugin_manager`

Specifies whether the agent is allowed to dynamically install, enable, disable, and reload plugins while a session is running. The `minimal` preset does not support runtime plugin management.

**approval_policy** `string` `Default never`  |  Approval policy

`base_agent_runtime.approval_policy`

Fixed as `never` (this is also the default): The session sandbox is the isolation boundary, and tool calls are not approved individually.

**orchestration** `object`  |  Orchestration configuration

`base_agent_runtime.orchestration`

This configures orchestration capability switches and parameters.

**agent_team** `object`  |  Multi\-role collaboration team

`base_agent_runtime.orchestration.agent_team`

Multi\-role collaboration team. Currently not supported (only `enabled=false` is accepted).

**enabled** `boolean`  |  Switch

`base_agent_runtime.orchestration.agent_team.enabled`

Only `false` is accepted.

**goal** `object`  |  Goal

`base_agent_runtime.orchestration.goal`

Goal settings.

**defaultMaxGoalRounds** `integer`  |  Default maximum continuation rounds

`base_agent_runtime.orchestration.goal.defaultMaxGoalRounds`

Maximum number of continuation rounds for goals when `max_goal_rounds` is not specified. Uses the DSH default if omitted.

**Min**: `1`

**enabled** `boolean`  |  Switch

`base_agent_runtime.orchestration.goal.enabled`

Whether to enable goals. Defaults to `true`.

**plan** `object`  |  Plan mode

`base_agent_runtime.orchestration.plan`

Plan mode settings.

**enabled** `boolean`  |  Switch

`base_agent_runtime.orchestration.plan.enabled`

Whether to enable plan mode. Defaults to `true`.

**ralph** `object`  |  Ralph loop

`base_agent_runtime.orchestration.ralph`

Settings for the Ralph loop.

**enabled** `boolean`  |  Switch

`base_agent_runtime.orchestration.ralph.enabled`

Whether to enable the Ralph loop. Defaults to `false`.

**maxRounds** `integer`  |  Maximum turns

`base_agent_runtime.orchestration.ralph.maxRounds`

Maximum number of loop turns. Defaults to `64`.

**Min**: `1`

**subagent** `object`  |  Sub\-agent

`base_agent_runtime.orchestration.subagent`

Settings for DSH built\-in subagents.

**enabled** `boolean`  |  Switch

`base_agent_runtime.orchestration.subagent.enabled`

Whether to provide the model with subagent capabilities. Defaults to `true`.

**maxActiveSubagents** `integer`  |  Maximum active subagents

`base_agent_runtime.orchestration.subagent.maxActiveSubagents`

Maximum number of subagents running at the same time. Defaults to `8`.

**Min**: `1`

**maxDepth** `integer`  |  Maximum spawn depth

`base_agent_runtime.orchestration.subagent.maxDepth`

Maximum spawn depth. `0` means subagents cannot spawn further subagents. Defaults to `1`.

**Min**: `0`

**modelSelection** `boolean`  |  Model routing selection

`base_agent_runtime.orchestration.subagent.modelSelection`

Whether to allow the model to choose model routing for subagents. Defaults to `true`.

**workflow** `object`  |  Workflow orchestration

`base_agent_runtime.orchestration.workflow`

Workflow orchestration. Currently not supported (only `enabled=false` is accepted).

**enabled** `boolean`  |  Switch

`base_agent_runtime.orchestration.workflow.enabled`

Only `false` is accepted.

**permission_mode** `string` `Default danger-full-access`  |  Permission mode

`base_agent_runtime.permission_mode`

Fixed as `danger-full-access` (this is also the default): The session sandbox is the isolation boundary, and tool calls are not approved individually.

**plugins** `object[]`  |  Plugin list

`base_agent_runtime.plugins`

These are user\-defined DSH plugins that are installed in order. Each item can be installed from an npm registry by package name, or by specifying the http(s) URL of an npm package tarball.

**package** `string`  |  npm package name

`base_agent_runtime.plugins.package`

npm package installation syntax. A version can be included (for example, `@my-org/dsh-plugin-audit@1.2.0`); when `url` is provided, only the bare package name can be specified.

**config** `object`  |  Plugin configuration

`base_agent_runtime.plugins.config`

The configuration passed to the plugin can be any JSON object; if left empty, it is saved as `{}`.

**disabled** `boolean`  |  Whether to disable

`base_agent_runtime.plugins.disabled`

When set to `true`, it is installed but not enabled. Defaults to `false`.

**id** `string`  |  Plugin instance ID

`base_agent_runtime.plugins.id`

The plugin ID in the DSH configuration tree. Defaults to `user-<package_name>`; must be unique within the same configuration.

**url** `string`  |  Package URL

`base_agent_runtime.plugins.url`

The HTTP(S) address of the npm package tarball. Maximum length: 4096 characters. Must not include user information or fragments.

**preset** `string` `Default standard`  |  Runtime preset

`base_agent_runtime.preset`

This is the runtime preset, which determines the set of tools available to the model. The default is `standard`. Value:

* `standard` (standard mode): Handles code, files, and reference materials, and is suitable for most tasks. The agent uses tools such as retrieval, editing, and terminal as needed.

* `ptc` (PTC mode): Includes all capabilities of standard mode. The model sees only `run_code` and calls other tools in the program. Suitable for batch tool calls and for filtering, organizing, deduplicating, counting, or summarizing the results.

* `minimal` (minimal mode): The agent uses terminal and image\-reading tools and supports context compaction. Suitable for testing and comparing baseline performance. It does not support sub\-agents, goals, plan mode, asking users questions, or runtime plugin management.

* `cordis` (creative mode): Extends standard mode and lets you customize DSH through conversation by writing plugins, adding new features or interfaces, and combining tools and prompts to create your own modes.

**tools** `object`  |  Tool configuration

`base_agent_runtime.tools`

This configures tool switches and parameters.

**apply_patch** `boolean`  |  apply_patch

`base_agent_runtime.tools.apply_patch`

Whether the file tool includes `apply_patch`. Defaults to `false`.

**ask_user** `object`  |  Ask the user

`base_agent_runtime.tools.ask_user`

Tool for asking the user questions.

**enabled** `boolean`  |  Switch

`base_agent_runtime.tools.ask_user.enabled`

Whether to enable asking the user questions. Defaults to `true`.

**mode** `string`  |  Question mode

`base_agent_runtime.tools.ask_user.mode`

Fixed as `legacy`: Asking a question pauses execution and waits for the user's answer.

**timeout** `integer`  |  Timeout

`base_agent_runtime.tools.ask_user.timeout`

Question timeout, in seconds. Minimum: 1. Uses the DSH default if omitted.

**Min**: `1`

**get_plan** `object`  |  `get_plan` tool

`base_agent_runtime.tools.get_plan`

Read\-only `get_plan` tool.

**enabled** `boolean`  |  Switch

`base_agent_runtime.tools.get_plan.enabled`

Whether to enable the `get_plan` tool. Defaults to `true`; it does not take effect in minimal mode (`preset=minimal`).

**jobs** `object`  |  Background jobs

`base_agent_runtime.tools.jobs`

Background jobs.

**completionDelivery** `string` `Default wakeup`  |  Completion notification method

`base_agent_runtime.tools.jobs.completionDelivery`

Notification method for background job completion: `wakeup` (wakes up a new round when the main agent is idle; default) or `quiet`.

**maxConcurrentJobsPerOwner** `integer`  |  Concurrent job limit

`base_agent_runtime.tools.jobs.maxConcurrentJobsPerOwner`

Maximum number of background jobs that can run concurrently per agent. Minimum: 1. Uses the DSH default if omitted.

**Min**: `1`

**maxConsecutiveWakes** `integer`  |  Consecutive wake\-up limit

`base_agent_runtime.tools.jobs.maxConsecutiveWakes`

Maximum number of consecutive wake\-up rounds. Minimum: 1. Unlimited if omitted.

**Min**: `1`

**lsp** `object`  |  LSP

`base_agent_runtime.tools.lsp`

LSP language server.

**servers** `object`  |  Language server list

`base_agent_runtime.tools.lsp.servers`

Table of LSP language servers keyed by service ID. At least one is required.

**command** `string`  |  Launch command

`base_agent_runtime.tools.lsp.servers.command`

Command for launching the LSP language server.

**extensionToLanguage** `object`  |  Extension\-to\-language mapping

`base_agent_runtime.tools.lsp.servers.extensionToLanguage`

Mapping from file extensions to language IDs, for example `{".ts": "typescript"}`.

**web** `object`  |  Web tools

`base_agent_runtime.tools.web`

Switches for DSH built\-in web search and fetch.

**fetch** `boolean`  |  Web fetching

`base_agent_runtime.tools.web.fetch`

Whether to enable web fetching. Defaults to `true`.

**search** `boolean`  |  Web search

`base_agent_runtime.tools.web.search`

Whether to enable web search. Defaults to `true`.

**type** `string`  |  Configuration type

`base_agent_runtime.type`

This is fixed as `deepseek-harness`.

**context_management** `object[]`  |  Context management

Context management policy for the agent version. When you create, update, or query an agent, if no custom policy has been saved or the saved policy does not include `compact_threshold`, the response shows the platform's current default compression policy or default threshold. The current default threshold is `192000` tokens.

The default display value in the response is not written back to the agent version. An explicitly saved `compact_threshold` takes precedence in the response.

**type** `string`  |  Policy type

`context_management.type`

Policy type, fixed as `compaction`.

**compact_threshold** `integer`  |  Compaction threshold

`context_management.compact_threshold`

The automatic compaction trigger threshold displayed in the query response, measured in tokens. If no value is explicitly saved, the public API response fills in the platform's current default value, which is `192000`; this displayed value is not written back to the agent version or session snapshot.

**instructions** `string`  |  Summary instructions

`context_management.instructions`

User\-configured compaction summary instructions.

**description** `string`  |  Agent description

The agent's purpose, capability scope, and use cases.

**display_name** `string`  |  Display name

The display name of the agent.

**mcp_servers** `object[]`  |  MCP service list

List of MCP services configured for the agent.

**name** `string`  |  MCP service name.

`mcp_servers.name`

The name used to identify the MCP service.

**type** `string`  |  Access method

`mcp_servers.type`

The access method for the MCP service.

Value is fixed to `url`.

**url** `string`  |  Service address

`mcp_servers.url`

The access address of the MCP service.

**metadata** `object`  |  Custom metadata

Custom key\-value metadata of the agent.

**model** `object`  |  Model configuration

Model configuration used by the agent.

**id** `string`  |  Model or endpoint ID

`model.id`

The model ID or inference endpoint ID called by the agent. For example, model ID `dola-seed-2-1-turbo-260628`, or inference endpoint ID `ep-20260907123456-abcd1`.

**reasoning_effort** `string`  |  Reasoning effort level

`model.reasoning_effort`

The reasoning effort tier used by the model during deep reasoning.

Valid values:

* `none`: No reasoning effort is applied.

* `minimal`, `low`, `medium`, `high`, `xhigh`, and `max`: Reasoning effort increases from low to high in this order. Different models support different tiers.

**service_tier** `string`  |  Inference service tier

`model.service_tier`

The inference service tier used for model calls.

Valid values:

* `auto`: The server selects the tier based on the model configuration.

* `default`: Uses the model's default tier.

* `fast`: Requests the fast tier. Only some models support this tier, and it does not change the model's capability boundaries.

**speed** `string`  |  Inference speed tier

`model.speed`

The inference speed tier used by the model.

Valid values:

* `standard`: standard speed.

* `fast`: fast mode.

**thinking** `string`  |  Deep reasoning

`model.thinking`

The model's deep reasoning mode.

Valid values:

* `enabled`: Forces reasoning to be enabled.

* `disabled`: Disables reasoning.

* `auto`: The model decides whether to enable deep reasoning.

**multiagent** `object`  |  Multi Agent configuration

Collaboration configuration between the agent and sub\-agents.

**type** `string`  |  Collaboration mode

`multiagent.type`

Multi\-agent collaboration mode:

* `multiagent_20261001`: Uses `subagents` to configure predefined agents, self, and inline agents.

* `coordinator`: Uses `agents` to configure predefined agents.

**agents** `object[]`  |  Sub\-agent list

`multiagent.agents`

When `type` is `coordinator`, the subagent list is returned. When `type` is `multiagent_20261001`, an empty array is returned or this parameter is omitted.

**type** `string`  |  Sub\-agent source

`multiagent.agents.type`

The source of the sub\-agent.`agent` references an existing agent.

**display_name** `string`  |  Member agent display name

`multiagent.agents.display_name`

The display name of the member agent. This parameter is not returned if the referenced agent does not exist.

**id** `string`  |  Agent ID

`multiagent.agents.id`

The ID of the referenced agent.

**version** `integer`  |  Agent version

`multiagent.agents.version`

The version number of the referenced agent.

**subagents** `object`  |  Sub\-agent configuration

`multiagent.subagents`

When `type` is `multiagent_20261001`, the subagent configuration is returned.

**type** `string`  |  Subagent toggle

`multiagent.subagents.type`

Whether the current agent is allowed to create subagents.

Valid values:

* `enabled`

* `disabled`

**inline_agents** `object`  |  Inline agent configuration

`multiagent.subagents.inline_agents`

Runtime inline agent configuration.

**type** `string`  |  Inline agent toggle

`multiagent.subagents.inline_agents.type`

Whether inline agents can be created at runtime with a name and system instructions.

Valid values:

* `enabled`

* `disabled`

**predefined_agents** `object[]`  |  Predefined members

`multiagent.subagents.predefined_agents`

List of predefined agents and self.

**type** `string`  |  Sub\-agent source

`multiagent.subagents.predefined_agents.type`

The source of the sub\-agent.`agent` references an existing agent. `self` reuses the agent configuration that owns the current member list, but does not inherit its member list. The self value can be used only in `multiagent_20261001.predefined_agents`; when using the self value, do not specify `id` or `version`.

**display_name** `string`  |  Member agent display name

`multiagent.subagents.predefined_agents.display_name`

The display name of the member agent. This parameter is not returned if the referenced agent does not exist.

**id** `string`  |  Agent ID

`multiagent.subagents.predefined_agents.id`

The ID of the referenced agent.

**version** `integer`  |  Agent version

`multiagent.subagents.predefined_agents.version`

The version number of the referenced agent.

**scene** `string`  |  Scene tag

The business scene of the agent.

* `default`: Default scene.

* `dreams`: A scene for memory organization tasks.

**skills** `object[]`  |  Skill list

List of skills attached to the agent.

**type** `string`  |  Source of the skill

`skills.type`

Source of the skill.

* `ark`: ModelArk preset skill.

* `custom`: a custom skill created by the current account through the Skills API.

**display_name** `string`  |  Display name of the skill

`skills.display_name`

Display name of the skill version currently used by the agent. Not returned if the corresponding version does not have a display name.

**skill_id** `string`  |  Skill ID

`skills.skill_id`

ID of the skill attached to the agent.

**version** `string`  |  Skill version

`skills.version`

Version number of the skill attached to the agent.

**system** `string`  |  System prompt

The system prompt you configured and saved for the agent, used to define the agent's role and behavioral requirements.

**tags** `object[]`  |  Tag list

List of tags attached to the agent.

**key** `string`  |  Tag key

`tags.key`

Tag key, used for classification and retrieval.

**value** `string`  |  Tag value

`tags.value`

The value of the tag.

**tools** `object[]`  |  Tool list

The tool list you configured for the agent.

**type** `string`  |  Tool type

`tools.type`

Tool type.

Valid values:

* `agent_toolset_20260916`: Use ModelArk's built\-in tools, including `bash`, `edit`, `read`, `write`, `glob`, `grep`, `web_fetch`, and `web_search`.

* `mcp_toolset`: Use tools provided by the specified MCP service.

* `custom`: Use a custom tool executed by the client.

**configs** `object[]`  |  Tool configuration list

`tools.configs`

Set the enabled status and permission policy for tools by tool name.

**name** `string`  |  Tool name

`tools.configs.name`

The tool name corresponding to the tool configuration.

**enabled** `boolean`  |  Whether enabled

`tools.configs.enabled`

Whether to enable this tool.

**permission_policy** `object`  |  Permission policy

`tools.configs.permission_policy`

Permission policy used when this tool is called.

**type** `string`  |  Policy type

`tools.configs.permission_policy.type`

Tool call permission policy.

* `always_allow`: always allows calls.

* `always_ask`: Confirmation is required before each use.

**default_config** `object`  |  Default tool configuration

`tools.default_config`

The default enabled status and permission policy used for tools that are not individually configured in `configs`.

**enabled** `boolean`  |  Whether enabled

`tools.default_config.enabled`

Whether to enable by default tools that are not separately configured in `configs`.

* `true`: enabled by default.

* `false`: disabled by default.

**permission_policy** `object`  |  Permission policy

`tools.default_config.permission_policy`

Default permission policy used by tools that are not separately configured.

**type** `string`  |  Policy type

`tools.default_config.permission_policy.type`

Tool call permission policy.

* `always_allow`: always allows calls.

* `always_ask`: Confirmation is required before each use.

**description** `string`  |  Custom tool description

`tools.description`

Describes the function and use cases of the custom tool, so the model can determine when to call the tool.

**input_schema** `object`  |  Input parameter definition

`tools.input_schema`

Returns the custom tool input parameter JSON Schema saved in the agent.

**properties** `object`  |  Parameter property definition

`tools.input_schema.properties`

Returns the JSON Schema property mapping saved in the agent. Each key is a parameter name, and each value is the JSON Schema child object for the corresponding parameter.

**required** `string[]`  |  List of required parameter names

`tools.input_schema.required`

List of parameter names that must be provided when returning the called custom tool.

**type** `string`  |  Schema type

`tools.input_schema.type`

The returned top\-level type of the JSON Schema. It is fixed as `object`.

**mcp_server_name** `string`  |  MCP service name.

`tools.mcp_server_name`

The MCP service name to which the MCP tool belongs.

**name** `string`  |  Custom tool name

`tools.name`

The name of the custom tool.
