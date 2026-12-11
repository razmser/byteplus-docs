# Fork session

`POST https://ark.ap-southeast.bytepluses.com/api/v3/sessions/{session_id}/fork`

Create a new session from a completed main\-thread turn of an existing session. The source session remains unchanged. You can specify the turn up to which history is inherited and use a different title, tags, or environment in the new session.

Choose an API based on your goal:

* If you need to derive a new session from an existing session, use this API.

* **To create a new session and replace bound resources**, use [Create session](create-session-api.md).

* **To keep the same session and refresh the configuration**, use [Upgrade session](upgrade-session-api.md).

> **Tip**

* > Sessions bound to a standalone sandbox can be forked only on the source sandbox instance: `sandbox.sandbox_id` must be equal to the instance ID bound to the source session. Specifying another instance returns 400 `InvalidParameter`.

* > Forking inherits only the message history; standalone sandbox sessions reuse the source instance's current disk, environment, and mounts, and do not copy the instance, files, or processes.

* > Standalone instance sessions cannot specify `environment` or `environment_id`; regular sessions cannot specify `sandbox`.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Path parameters

**session_id** `string` `Required`  |  Source session ID

The source session ID in the form `sesn-...`.

### Body parameters

**after_turn_id** `string`  |  Fork position turn (inclusive)

Fork position. The child session inherits history through the end of this turn (inclusive).

> **Tip**

> Mutually exclusive with `before_turn_id`. If both are omitted, the latest completed turn of the source session is used.

**agent** `object`  |  Agent configuration override

The agent configuration override for the new session. Only model runtime parameters can be overridden. If omitted, the effective agent snapshot from the source session is used.

When this parameter is passed, `id` must be the source session's agent; `version` must be omitted or equal to the version of the source session's agent snapshot. Passing any override parameter other than `model` returns 400 `InvalidParameter`.

> **Tip**

> Only model configuration can be overridden. Passing `system`, `tools`, `mcp_servers`, `skills`, or `multiagent` returns 400 `InvalidParameter`.

**id** `string` `Required`  |  Agent ID

`agent.id`

The agent ID of the source session. If missing or empty, 400 `MissingParameter` is returned.

**type** `string` `Required`  |  Override type

`agent.type`

Override type. Fixed to `agent_with_overrides`.

**model** `object`  |  Model runtime parameter overrides

`agent.model`

Model configuration that takes effect only for the forked session. If subparameters are omitted, the corresponding configuration from the source session is used.

**id** `string`  |  Model ID override

`agent.model.id`

Model ID used for the forked session. If omitted, the model from the source session is used; if specified, it affects only the forked session and does not modify the source session or the base agent.

The model must be activated in the current project and support agentic use. If the model ID is invalid or does not support agentic use, HTTP 400 is returned; if the model is not activated, HTTP 403 `ModelNotOpen` is returned.

**reasoning_effort** `string`  |  Reasoning effort level

`agent.model.reasoning_effort`

Reasoning effort level. If omitted, the configuration of the source session is used; if an empty string is passed, the default configuration of the current model is used.

If an unsupported value is passed, 400 `InvalidParameter` is returned. For the supported values and defaults of each model, see [the list of parameters supported by models](model-parameter-support.md).

Valid values:

* `none`: No reasoning effort is applied.

* `minimal`, `low`, `medium`, `high`, `xhigh`, and `max`: Reasoning effort increases from low to high in this order. Different models support different tiers.

**service_tier** `string`  |  Inference service tier

`agent.model.service_tier`

Inference service tier. If omitted, the configuration of the source session is used; if an empty string is passed, the default configuration of the current model is used.

If an unsupported value is passed, 400 `InvalidParameter` is returned. For the supported values and defaults of each model, see [the list of parameters supported by models](model-parameter-support.md).

Valid values:

* `auto`: The server selects the tier based on the model configuration.

* `default`: Uses the model's default tier.

* `fast`: Requests the fast tier. Only some models support this tier, and it does not change the model's capability boundaries.

**speed** `string`  |  Inference speed

`agent.model.speed`

Model inference speed tier. If omitted, the configuration of the source session is used; if an empty string is passed, the default configuration of the model service is used.

Not all models support `fast`; if an unsupported value is passed, 400 `InvalidParameter` is returned.

Valid values:

* `standard`: standard speed.

* `fast`: fast mode.

**thinking** `string`  |  Thinking mode

`agent.model.thinking`

Thinking mode. If omitted, the configuration of the source session is used; if an empty string is passed, the default configuration of the current model is used.

If an unsupported value is passed, 400 `InvalidParameter` is returned. For the supported values and defaults of each model, see [the list of parameters supported by models](model-parameter-support.md).

Valid values:

* `enabled`: Forces reasoning to be enabled.

* `disabled`: Disables reasoning.

* `auto`: The model decides whether to enable reasoning.

**version** `integer`  |  Version number

`agent.version`

The version number of the source session's agent snapshot. If omitted, the version that takes effect for the source session is used; if any other version is passed, 400 `InvalidParameter` is returned.

**before_turn_id** `string`  |  End turn (exclusive)

Fork position. The child session inherits history up to, but not including, this turn.

> **Tip**

> Mutually exclusive with `after_turn_id`. If both are omitted, the latest completed turn of the source session is used.

**environment** `object`  |  Environment overrides

Environment configuration overrides used by the new session. Standalone instance sessions cannot use this parameter.

Environment configuration override `object`

Based on the environment specified by `id`, only the environment configuration used for this session is adjusted.

**id** `string` `Required`  |  Environment ID

`environment.id`

The environment ID to use as the basis for this configuration override.

**type** `string` `Required`  |  Object type

`environment.type`

The environment input method. It is fixed as `environment_with_overrides`, which indicates that the runtime configuration for this session is overridden based on an existing environment.

**config** `object`  |  Runtime configuration override

`environment.config`

Runtime configuration overrides for the environment used in this session; if omitted, the original environment configuration is used.

**type** `string` `Required`  |  Environment type

`environment.config.type`

Runtime environment type: `cloud` indicates a ModelArk\-managed cloud runtime environment, and `self_hosted` indicates a user self\-hosted environment. When overridden, it must remain consistent with the base environment.

**build_script** `string`  |  Build script

`environment.config.build_script`

Build script used for this session, executed after dependency packages are installed; if omitted, the original configuration is used, and an empty string can be passed to clear it.

**env** `object`  |  Environment variable

`environment.config.env`

Environment variables used by this session, passed as string key\-value pairs consisting of variable names and variable values.

> **Tip**

* > If *env* is omitted, the environment variables of the base environment are used; if an object is passed, it replaces them as a whole; if an empty object `{}` is passed, all environment variables are cleared.

* > It can contain up to 64 key\-value pairs. All keys and values combined cannot exceed 32 KiB. Keys cannot be empty and cannot contain `=` or NUL characters. Values cannot contain NUL characters.

**packages** `object`  |  Dependency package configuration

`environment.config.packages`

Dependency packages preinstalled when this session starts.

> **Tip**

* > If *packages* is omitted, the dependency package configuration of the base environment is used; if an object is passed, it replaces the configuration as a whole; if an empty object `{}` is passed, all dependency package configurations are cleared.

* > After leading and trailing whitespace is removed, each dependency package name cannot be empty, cannot contain NUL characters, and cannot start with a hyphen.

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

**spec** `string`  |  Runtime specification

`environment.config.spec`

Runtime spec used for this session; if omitted, the base environment's specification is used.

Valid values:

* `1x`, `2x`, `4x`, and `8x`: correspond to 2, 4, 8, and 16 vCPUs, respectively. Each vCPU is paired with 2 GiB of memory.

**template_id** `string`  |  Template ID

`environment.config.template_id`

Logical template ID used for this session.`base` is suitable for regular command\-line and code execution tasks, and `browser` is suitable for web access, page parsing, and browser automation tasks. If omitted, the template ID of the base environment is used.

> **Tip**

> The environment template, runtime specification, and build script are build\-time configurations. Overrides take effect only in the environment snapshot for this session and do not modify the base environment.

**tos** `object`  |  Artifact storage overrides

`environment.config.tos`

Session\-level artifact storage overrides. The `tos` object takes effect as a whole.

If `tos` is omitted, the configuration of the base environment is retained; if `{}` is passed, the configuration is cleared and default storage is used; if a non\-empty object is passed, both `bucket` and `prefix` must be provided.

**bucket** `string`  |  TOS bucket

`environment.config.tos.bucket`

User TOS bucket name. The bucket must be in the same region as the current ModelArk API access region; otherwise, the request will be rejected.

**prefix** `string`  |  Object prefix

`environment.config.tos.prefix`

The storage directory prefix for agent artifacts in the user bucket.

**environment_id** `string`  |  Environment ID

The environment ID directly used by the new session. Standalone instance sessions cannot use this parameter.

**initial_events** `object[]`  |  Initial event list

Specifies the list of initial events to send after the forked session is created, up to 50 events. If a non\-empty list is passed, the server delivers the events in the request order immediately after the session is created and starts the agent loop.

Currently, only `user.message` is supported. The event parameters and content block format are the same as in the send event API. For details, see [Session event structure reference](sessions-events-reference-v2.md).

> **Tip**

> If this parameter is omitted or `[]` is passed, the session is created in the `idle` state and the agent loop does not start. The server validates all initial events before creating the session. If any event is invalid, the request fails.

**type** `string` `Required`  |  Event type

`initial_events.type`

Event type. Currently, only `user.message` is supported.

**sandbox** `object`  |  Standalone sandbox binding

The standalone sandbox instance bound to the new session.

> **Tip**

> If omitted, the sandbox instance from the source session is reused; if explicitly passed, it must be the same instance bound to the source session. Passing another instance returns 400 `InvalidParameter`. When `sandbox` is specified, `environment` or `environment_id` cannot be passed at the same time.

**sandbox_id** `string` `Required`  |  Sandbox instance ID

`sandbox.sandbox_id`

The standalone sandbox instance ID, which is a string that starts with `sbi-`.

**tags** `object[]`  |  Tag list

The new session tag list, with up to 20 items. If omitted, the source session tags are inherited.

**key** `string` `Required`  |  Tag key

`tags.key`

The tag key, used to identify the classification dimension.

**value** `string`  |  Tag value

`tags.value`

Used to record the specific content for this tag category.

**title** `string`  |  Session title

The new session title, up to 255 characters. If omitted, the source session title is inherited.

## Response parameters

**agent** `object`  |  Agent information

Agent configuration snapshot used by the new session. It includes the model, system prompt, tools, MCP services, skills, and other configurations actually used by the session.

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

**base_agent** `string`  |  Base agent type

`agent.base_agent`

Base agent type currently used by the session.

* `ark_agent_preview`: a general agent.

**context_management** `object[]`  |  Context management

`agent.context_management`

Context management policy frozen when the session is created. If no custom policy has been saved in the snapshot or the saved policy does not include `compact_threshold`, the response shows the platform's current default compression policy or default threshold. The current default threshold is `192000` tokens.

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

List of MCP service configurations currently used by the session.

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

Model configuration currently used by the session.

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

Multi\-agent configuration currently used by the session.

**type** `string`  |  Collaboration mode

`agent.multiagent.type`

Multi\-agent collaboration mode.`multiagent_20261001` uses `subagents`; `coordinator` uses `agents`.

**agents** `object[]`  |  Member agents

`agent.multiagent.agents`

When `type` is `coordinator`, the list of member agents recorded when the session was created is returned.

**type** `string`  |  Reference type

`agent.multiagent.agents.type`

Member reference type:

* `agent`: References another agent configuration that was recorded when the session was created.

* `self`: Uses the effective configuration of the current agent when the session was created.

**context_management** `object[]`  |  Context management

`agent.multiagent.agents.context_management`

The member agent context management policy that is recorded when the session is created. If no custom policy has been saved in the member snapshot or the saved policy does not include `compact_threshold`, the response shows the platform's current default compression policy or default threshold. The current default threshold is `192000` tokens.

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

The ID of the member agent; when `type` is `self`, the ID of the current agent is returned.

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

**subagents** `object`  |  Subagent configuration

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

**context_management** `object[]`  |  Context management

`agent.multiagent.subagents.predefined_agents.context_management`

The member agent context management policy that is recorded when the session is created. If no custom policy has been saved in the member snapshot or the saved policy does not include `compact_threshold`, the response shows the platform's current default compression policy or default threshold. The current default threshold is `192000` tokens.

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

List of skill configurations currently used by the session.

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

List of tool configurations currently used by the session.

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

**forked_from** `object`  |  Fork source

The fork source and actual history boundary. Identifies the source session ID and fork turn position.

**after_turn_id** `string`  |  The turn before the fork point

`forked_from.after_turn_id`

The last turn ID before the fork point. Mutually exclusive with `before_turn_id`.

**before_turn_id** `string`  |  The turn after the fork point

`forked_from.before_turn_id`

The first turn ID after the fork point. Mutually exclusive with `after_turn_id`.

**session_id** `string`  |  Source session ID

`forked_from.session_id`

The session ID of the fork source.

**id** `string`  |  Session ID

Unique identifier of the new session, in the format of a string that starts with `sesn_`.

**stats** `object`  |  Duration statistics

Duration statistics for the session.

**active_seconds** `number`  |  Cumulative running time

`stats.active_seconds`

The cumulative number of seconds that the session was actually running. This is the same as `usage.active_seconds`. The system adds the duration of each run only after the session returns from `running` to `idle` or `terminated`; any time for which the session is still running is not counted yet.

**duration_seconds** `number`  |  Total session duration

`stats.duration_seconds`

The total duration from session creation to the current query time, in seconds. After the session is terminated, this value is fixed as the duration from creation to termination.

**status** `string`  |  Session status

The running status of the session.

* `idle`

* `running`

* `terminated`

* `rescheduling`

* `initializing`

* `failed`

* `upgrading`

**type** `string`  |  Object type

Object type. Fixed to `session`.

**updated_at** `string`  |  Update time

The time when the session information was last updated, in RFC 3339 format.

**archived_at** `string`  |  Archive time

The time when the session was first archived, as a UTC timestamp in RFC 3339 format.

**environment** `object`  |  Environment information

A snapshot of the environment configuration actually used by the new session.

**created_at** `string`  |  Creation time

`environment.created_at`

The time when the environment creation was completed, in RFC 3339 format.

**id** `string`  |  Environment ID

`environment.id`

Unique identifier of the environment.

**name** `string`  |  Environment name

`environment.name`

The environment name, used to distinguish this environment in the environment list and session configuration.

**type** `string`  |  Object type

`environment.type`

Session environment snapshot type.`environment` indicates direct use of the base environment; `environment_with_overrides` indicates that the current session uses environment configuration overrides.

**updated_at** `string`  |  Update time

`environment.updated_at`

The time when the environment configuration was last updated, in RFC 3339 format.

**config** `object`  |  Environment configuration

`environment.config`

Runtime configuration for the environment, including the runtime type, network policy, dependency packages, and environment variables.

**type** `string`  |  Environment type

`environment.config.type`

Session runtime environment type: `cloud` indicates a ModelArk\-managed environment, and `self_hosted` indicates a user self\-hosted environment.

**build_script** `string`  |  Build script

`environment.config.build_script`

The build script executed after dependency packages are installed; an empty value means no build script is configured.

**env** `object`  |  Environment variable

`environment.config.env`

Environment variable key\-value pairs in the session runtime environment

**networking** `object`  |  Outbound network policy

`environment.config.networking`

Container outbound network policy configuration.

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

The list of external domain names that the sandbox is allowed to directly access in limited outbound mode. Up to 64 domains are allowed.

**packages** `object`  |  Dependency package configuration

`environment.config.packages`

Configuration for dependency packages preinstalled at startup.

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

Persistent storage configuration for agent artifacts. Empty means no user bucket is configured, and artifacts are stored in ModelArk managed TOS.

**bucket** `string`  |  TOS bucket

`environment.config.tos.bucket`

User TOS bucket name saved in the session environment snapshot.

**prefix** `string`  |  Object prefix

`environment.config.tos.prefix`

Object storage directory prefix saved in the session environment snapshot.

**description** `string`  |  Environment description

`environment.description`

Environment description, used to describe the environment's purpose, network policy, dependency packages, and other configurations.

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

The environment ID actually used by the new session. This parameter is not returned in standalone sandbox mode.

**resources** `object[]`  |  Resource list

The list of resources mounted to the new session. This parameter is not returned in standalone sandbox mode.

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

Information about the standalone sandbox instance bound to the new session. Returned only when the session is bound to a standalone sandbox.

**sandbox_id** `string`  |  Sandbox instance ID

`sandbox.sandbox_id`

The standalone sandbox instance ID, which is a string that starts with `sbi-`.

**tags** `object[]`  |  Tag list

Tag list of the new session.

**key** `string`  |  Tag key

`tags.key`

The tag key, used to identify the classification dimension.

**value** `string`  |  Tag value

`tags.value`

Used to record the specific content for this tag category.

**title** `string`  |  Session title

New session title

**vault_ids** `string[] / null`  |  Vault ID list

The list of vault IDs accessible to the new session.
