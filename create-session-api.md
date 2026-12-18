# Create session

`POST https://ark.ap-southeast.bytepluses.com/api/v3/sessions`

Create a session and bind it to the specified agent and environment. When creating a session, you can reference existing resources, override part of the configuration for this session, or create a new agent and environment inline. After the session is created, you can use the returned session ID to send events, query the status, upgrade the configuration, archive the session, or delete the session. Archived agents and environments cannot be used to create new sessions.

You can reference an existing agent and environment, or create a new agent and environment inline in the request. To mount files, memory stores, or credentials, you still need to create the corresponding resources first and obtain their IDs. To submit the first batch of tasks while creating a session, pass `initial_events`; the server delivers the events in order after the session is created and starts the agent loop.

When choosing how to provide resources:

* **Reference existing agents and environments**: If you have reusable agents or environments, pass their IDs directly. This is suitable for standard creation.

* **Reference and override existing agents and environments**: For scenarios where you have one\-off tasks that require a different model, system prompt, tools, or environment configuration but you do not want to modify the original resources, pass the `agent_with_overrides` or `environment` override object.

* **Create agents and environments inline**: If your account does not yet have reusable agents and environments, or if you need to create agents and environments that can be reused long term together with the session, pass the creation configuration for `agent` and `environment` when creating the session.

Choose an API based on your goal:

* Use this API when you need a new session or need to change the bound agent or environment.

* **To modify only the title or tags**, use [Update session title and tags](update-session-api.md).

* **To keep the same session and refresh the configuration**, use [Upgrade session](upgrade-session-api.md).

By default, a single agent can have up to 10,000 active sessions at the same time (active means a status other than `archived` or `terminated`). When the quota is reached, the create session API returns HTTP 429 `SessionQuotaExceeded`. The actual quota may vary depending on the account configuration.

> **Tip**

* > In `resources`, you can mount files uploaded through the Files API by using `file_id`; files whose `purpose` is `agent` or `user_data` can be used. Whether a file can be directly included in the model context depends on subsequent `user.message` content blocks and model capabilities.

* > Passing an `agent_with_overrides` object lets you temporarily adjust the referenced agent's model, system prompt, tools, MCP services, skills, or multi\-agent collaboration configuration for this session. The override does not create a new agent version.

* > Passing an `environment` override object lets you temporarily adjust the referenced environment's certain runtime configuration for this session. The override does not modify the original environment and does not affect other sessions.

* > If you directly set `name` and `model` in `agent`, and set `name` and `config` in `environment`, the server first creates a new agent and environment, and then uses these resources to create the session. The response returns the new resource IDs in `created_resources`.

* > If you pass a non\-empty `initial_events`, events are delivered immediately after the session is created and the agent loop starts. The create response may be `running`; if you omit `initial_events` or pass an empty array, the session is created as `idle`.

> **Tip**

> Inline creation and failure handling:

* > Inline creation first validates parameters, permissions, quotas, and `initial_events`, and then creates the agent, environment, and session. If validation fails, no resources are created.

* > If a failure occurs during creation, the server cleans up the resources created for this request and does not return them as successfully created resources.

* > After a non\-empty `initial_events` is accepted and the agent loop starts, any subsequent runtime failure does not delete the created agent, environment, and session.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Body parameters

**sandbox** `object`  |  Standalone sandbox binding

Bind this session to an existing standalone sandbox instance. Subsequent requests validate only the same `sandbox_id`. When you specify `sandbox`, you cannot also pass `environment` or `environment_id`. If you pass them together, the server returns 400 `InvalidParameter`.,.

After the instance is bound, `resources` can still include resources of the `file` and `memory_store` types. You cannot pass TOS\-type resources; TOS mounts are configured through `config_overrides.mounts` when creating the sandbox instance.

The session does not own the sandbox instance's private mounts or lifecycle. The bound standalone sandbox instance will not be paused or deleted when the session is archived.

**sandbox_id** `string` `Required`  |  Sandbox instance ID

`sandbox.sandbox_id`

The standalone sandbox instance ID, which is a string that starts with `sbi-`.

**agent** `string / object` `Required`  |  Agent identifier

Specify the agent used by the session. Choose a parameter passing method based on the resource source:

* **Reference an existing agent**: Pass the agent ID directly. If you need to pin a version, pass an agent reference object and set `id` and `version`. This is suitable for standard creation when you already have a reusable agent.

* **Reference and override an existing agent**: Pass the `agent_with_overrides` object to temporarily adjust the model, system prompt, tools, MCP services, or skills for this session. This is suitable for scenarios where a one\-off task requires a different configuration but you do not want to modify the base agent. The override is written only to the session's agent snapshot and does not modify the base agent.

* **Create an agent inline**: Pass a creation object that contains `name` and `model`. This applies when the account does not yet have a reusable agent, or when you need to create a standard agent with the session for long\-term reuse.

The inline creation object must not contain `id`, `version`, `agent_id`, `agent_version`, or any `type` parameter. If they are mixed, the request fails, and the specific error code depends on the server response. An agent created inline has the same capabilities as an agent created independently. You can find it in the agent list and use it to create other sessions; deleting this session does not delete the agent.

Agent ID `string`

Directly pass in an agent ID. The latest version of the agent is used when the session starts.

Agent reference `object`

Agent reference object. Specify the agent through `id` and the agent version used by the session through `version`; when `version` is omitted, the latest version is used.

**id** `string` `Required`  |  Agent ID

`agent.id`

Agent ID to use for creating the session.

**type** `string` `Required`  |  Reference type

`agent.type`

Reference type, fixed as `agent`.

**version** `integer`  |  Version number

`agent.version`

Agent version number. If omitted, the latest version is used.

Create agent inline `object`

A new agent is created when the session is created. Inline creation uses the parameter structure for creating an agent. The currently exposed parameters are `name`, `model`, `system`, `description`, `display_name`, `metadata`, `tags`, `tools`, `mcp_servers`, `skills`, `base_agent`, `context_management`, `multiagent`, and `scene`; `name` and `model` are required. For more parameters, see the Create agent API.

**model** `object` `Required`  |  Model configuration

`agent.model`

The model used by the new agent.

**id** `string` `Required`  |  Model ID

`agent.model.id`

The model ID or inference endpoint ID used by the new agent.

**name** `string` `Required`  |  Agent name

`agent.name`

The name of the new agent, used to identify and manage the resource.

**base_agent** `string` `Default ark_agent_preview`  |  Agent type

`agent.base_agent`

The agent type of the new agent.

* `ark_agent_preview`: Create a general agent.

* `codex`: an agent executed by Codex.

* `deepseek-harness`: an agent executed by DeepSeek Harness.

This parameter cannot be modified after creation.

**context_management** `object[]`  |  Context management

`agent.context_management`

Configures the new agent's custom context management policy. You can pass at most one item.

If omitted, set to `null`, or set to `[]`, no custom policy is saved. The runtime uses the default behavior, and this does not mean automatic compression is disabled.

**type** `string` `Required`  |  Policy type

`agent.context_management.type`

Policy type, fixed as `compaction`.

**compact_threshold** `integer`  |  Compaction threshold

`agent.context_management.compact_threshold`

The user\-configured trigger threshold for automatic compaction, measured in tokens. If omitted or set to `null`, no custom threshold is saved and the runtime uses the default behavior.

**Min**: `50000`

**instructions** `string`  |  Summary instructions

`agent.context_management.instructions`

Custom instructions used when generating compaction summaries. If omitted, set to `null`, or set to an empty string, no custom instructions are saved; a non\-empty value cannot contain only whitespace characters.

**description** `string`  |  Agent description

`agent.description`

The description of the new agent, used to describe its purpose and capabilities.

**display_name** `string`  |  Display name

`agent.display_name`

The display name of the new agent. The maximum length is 256 characters.

**mcp_servers** `object[]`  |  MCP service configuration

`agent.mcp_servers`

The list of MCP services used by the new agent. Up to 20 items are supported.

**type** `string` `Required`  |  Access method

`agent.mcp_servers.type`

The access method for the MCP service.

Value is fixed to `url`.

**url** `string` `Required`  |  Service address

`agent.mcp_servers.url`

The access address of the MCP service. Duplicate addresses cannot be configured within the same agent.

> **Tip**

> The address must be a complete `https://` URL (for example, `https://mcp.example.com/mcp`), must be no more than 512 bytes long, must not contain whitespace or invisible characters such as spaces or line breaks, must not contain a username or password, must not contain `#` or any fragment after it, and must not be localhost, 127.0.0.1, an internal network address, `0.0.0.0`, or any other local or reserved address.

**name** `string`  |  MCP service name.

`agent.mcp_servers.name`

MCP service name, up to 255 characters long. It is used to identify the service in the current agent. When configuring an MCP toolset, `tools[].mcp_server_name` must be set to this name.

* If the name is omitted or does not comply with the naming rules, the server generates a name based on `url`.

* The server converts names that comply with the naming rules to lowercase.

* If multiple names conflict, the server adds numeric suffixes to subsequent names.

**metadata** `object`  |  Custom metadata

`agent.metadata`

Custom metadata for the new agent in key\-value pairs. Up to 16 keys are supported. The key length cannot exceed 64 characters, and the value length cannot exceed 512 characters.

**multiagent** `object`  |  Multi Agent configuration

`agent.multiagent`

Multi\-agent collaboration configuration for the new agent. Up to 20 sub\-agents are supported.

**type** `string` `Required`  |  Collaboration mode

`agent.multiagent.type`

Multi\-agent collaboration mode:

* `multiagent_20261001`: Uses `subagents` to configure predefined agents, self (`type` is `self`), and inline agents.

* `coordinator`: Uses `agents` to configure predefined agents. Predefined agents are treated as leaf agents.

**agents** `object[]`  |  Sub\-agent list

`agent.multiagent.agents`

`coordinator` uses this parameter to configure the sub\-agent list. It supports predefined agents only (whose `type` is `agent`), with up to 20 items.`multiagent_20261001` does not use this parameter. In this case, omit it or pass an empty array.

**id** `string` `Required`  |  Agent ID

`agent.multiagent.agents.id`

The ID of the referenced agent.

**type** `string` `Required`  |  Sub\-agent source

`agent.multiagent.agents.type`

The source of the sub\-agent.`agent` references an existing agent.

**version** `integer`  |  Agent version

`agent.multiagent.agents.version`

The version number of the referenced agent.

**subagents** `object`  |  Sub\-agent configuration

`agent.multiagent.subagents`

When `type` is `multiagent_20261001`, use this parameter to configure subagents. Omit this parameter when `type` is `coordinator`.

**type** `string` `Required`  |  Subagent toggle

`agent.multiagent.subagents.type`

Whether the current agent is allowed to create subagents.`enabled` indicates allow, and `disabled` indicates disallow.

**inline_agents** `object`  |  Inline agent configuration

`agent.multiagent.subagents.inline_agents`

Runtime inline agent configuration. If omitted, the server uses the current default policy.

**type** `string` `Required`  |  Inline agent toggle

`agent.multiagent.subagents.inline_agents.type`

Whether inline agents can be created at runtime with a name and system instructions.

Valid values:

* `enabled`

* `disabled`

**predefined_agents** `object[]`  |  Predefined members

`agent.multiagent.subagents.predefined_agents`

List of predefined agent and self members, up to 20 items. Omitting this parameter or passing an empty array means no predefined members are configured.

**type** `string` `Required`  |  Sub\-agent source

`agent.multiagent.subagents.predefined_agents.type`

The source of the sub\-agent.`agent` references an existing agent. `self` reuses the agent configuration that owns the current member list, but does not inherit its member list. The self value can be used only in `multiagent_20261001.predefined_agents`; when using the self value, do not specify `id` or `version`.

**id** `string`  |  Agent ID

`agent.multiagent.subagents.predefined_agents.id`

The ID of the referenced agent.

**version** `integer`  |  Agent version

`agent.multiagent.subagents.predefined_agents.version`

The version number of the referenced agent.

**scene** `string` `Default default`  |  Scene tag

`agent.scene`

The business scene of the new agent.

* `default`: Default scene.

* `dreams`: A scene for memory organization tasks.

If omitted, it is treated as `default`; other values are rejected.

**skills** `object[]`  |  Skill configuration

`agent.skills`

List of skills attached to the new agent. Up to 50 skills are supported. If no skill version is specified, the latest version of the skill is used.

**skill_id** `string` `Required`  |  Skill ID

`agent.skills.skill_id`

The ID of the skill to attach to the agent.

**type** `string` `Required`  |  Source of the skill

`agent.skills.type`

Source of the skill.

* `ark`: ModelArk preset skill.

* `custom`: a custom skill created by the current account through the Skills API.

**version** `string`  |  Skill version

`agent.skills.version`

The version number of the skill to be attached. If omitted, the latest version of the skill is used.

**system** `string`  |  System prompt

`agent.system`

The system prompt used by the new agent.

**tags** `object[]`  |  Tag list

`agent.tags`

The tag list for the new agent. Up to 50 items are supported. Tag keys in the same request must be unique.

**key** `string` `Required`  |  Tag key

`agent.tags.key`

Tag key, used for classification and retrieval. Required, up to 128 characters. It supports letters, digits, spaces, and `_.: / = + - @`.

**value** `string`  |  Tag value

`agent.tags.value`

Used to record the specific content for this tag category.

**tools** `object[]`  |  Tool configuration

`agent.tools`

The list of tools used by the new agent. Up to 128 tools are supported.

> **Tip**

> If `tools` is omitted, the server enables the default tool set `agent_toolset_20260701` for the new agent. If `[]` is passed, no tools are enabled.

**type** `string` `Required`  |  Tool type

`agent.tools.type`

Tool type.

Valid values:

* `agent_toolset_20260916`: Use ModelArk's built\-in tools, including `bash`, `edit`, `read`, `write`, `glob`, `grep`, `web_fetch`, and `web_search`.

* `mcp_toolset`: Use tools provided by the specified MCP service.

* `custom`: Use a custom tool executed by the client.

**configs** `object[]`  |  Tool configuration list

`agent.tools.configs`

Set the enabled status and permission policy for tools by tool name.

**name** `string` `Required`  |  Tool name

`agent.tools.configs.name`

The tool name corresponding to the tool configuration.

**enabled** `boolean`  |  Whether enabled

`agent.tools.configs.enabled`

Whether to enable this tool.

**permission_policy** `object`  |  Permission policy

`agent.tools.configs.permission_policy`

The permission policy used by this tool.

**type** `string` `Required`  |  Policy type

`agent.tools.configs.permission_policy.type`

Tool call permission policy.

* `always_allow`: always allows calls.

* `always_ask`: Confirmation is required before each use.

**default_config** `object`  |  Default tool configuration

`agent.tools.default_config`

The default enabled status and permission policy used for tools that are not individually configured in `configs`.

**enabled** `boolean`  |  Whether enabled

`agent.tools.default_config.enabled`

Whether to enable by default tools that are not separately configured in `configs`.

* `true`: enabled by default.

* `false`: disabled by default.

**permission_policy** `object`  |  Permission policy

`agent.tools.default_config.permission_policy`

The default permission policy used by tools that are not separately configured in `configs`.

**type** `string` `Required`  |  Policy type

`agent.tools.default_config.permission_policy.type`

Tool call permission policy.

* `always_allow`: always allows calls.

* `always_ask`: Confirmation is required before each use.

**description** `string`  |  Custom tool description

`agent.tools.description`

Describes the function and use cases of the custom tool, so the model can determine when to call the tool.

> **Tip**

> This parameter is required when `type` is `custom` and must be 1–10000 characters in length.

**input_schema** `object`  |  Input parameter definition

`agent.tools.input_schema`

Defines the input parameters and constraints for the custom tool.

> **Tip**

* > When creating an agent, the server verifies that `input_schema.type` is `object` and that `input_schema.properties` is a JSON object, but does not check each property definition.

* > When running a session, the server checks whether the complete `input_schema` is a valid JSON Schema. Successfully creating an agent does not necessarily mean that the schema can run normally.

* > The tool call parameters generated by the model are only validated to check whether they are valid JSON. Before running a custom tool, your application should validate the parameters again according to `input_schema`.

**properties** `object`  |  Parameter property definition

`agent.tools.input_schema.properties`

The JSON Schema `properties` object for custom tool input parameters. The key is the parameter name, and the value is the JSON Schema subobject for the corresponding parameter.

**required** `string[]`  |  List of required parameter names

`agent.tools.input_schema.required`

List of required parameter names in custom tool input. Each name in the list must match a parameter name defined in `properties`.

**type** `string` `Default object`  |  Schema type

`agent.tools.input_schema.type`

Specifies the top\-level type of the JSON Schema. It is fixed as `object`.

**mcp_server_name** `string`  |  MCP service name.

`agent.tools.mcp_server_name`

The MCP service name to which the MCP tool belongs.

**name** `string`  |  Custom tool name

`agent.tools.name`

The name of the custom tool.

> **Tip**

> This parameter is required when `type` is `custom`. It must be 1–128 characters in length and can contain only letters, digits, underscores, and hyphens, and custom tool names within the same agent must be unique.

Agent configuration override `object`

Agent override objectBased on the agent version specified by `id`, the overrides affect only this session and do not create a new version or modify the base agent.

* If a parameter is omitted, the corresponding configuration of the base agent is used.

* Passing `system` replaces the system prompt in this session.

* Passing `model` overrides only the provided subparameters; omitted model subparameters use the configuration of the base agent.

* Passing `[]` for `tools`, `mcp_servers`, or `skills` clears the corresponding list; passing a non\-empty array replaces the entire list and does not merge it with the base configuration.

* Passing `multiagent` replaces the entire multi\-agent collaboration configuration; passing `[]` for `agents` clears the sub\-agent list.

**id** `string` `Required`  |  Agent ID

`agent.id`

Base agent ID. If missing or empty, HTTP 400 `MissingParameter` is returned.

**type** `string` `Required`  |  Override type

`agent.type`

Override type. Fixed to `agent_with_overrides`.

**context_management** `object[]`  |  Context management override

`agent.context_management`

Custom context management policy saved only for this session. Pass at most one item.

* **If omitted or ** **`null`** ** is passed**, the configuration of the base agent version is used.

* **Passing **  **`[]`** : clears the custom policy and uses the default runtime behavior instead. This does not mean automatic compression is disabled.

* **Passing one item** replaces the configuration of the base agent version as a whole.

**type** `string` `Required`  |  Policy type

`agent.context_management.type`

Policy type, fixed as `compaction`.

**compact_threshold** `integer`  |  Compaction threshold

`agent.context_management.compact_threshold`

The user\-configured trigger threshold for automatic compaction, measured in tokens. If omitted or set to `null`, no custom threshold is saved and the runtime uses the default behavior.

**Min**: `50000`

**instructions** `string`  |  Summary instructions

`agent.context_management.instructions`

Custom instructions used when generating compaction summaries. If omitted, set to `null`, or set to an empty string, no custom instructions are saved; a non\-empty value cannot contain only whitespace characters.

**mcp_servers** `object[]`  |  MCP service list

`agent.mcp_servers`

List of MCP services used for this session. If omitted, the original configuration is retained; passing `[]` clears it; passing a non\-empty array replaces it as a whole.

**type** `string` `Required`  |  Access method

`agent.mcp_servers.type`

The access method for the MCP service.

Value is fixed to `url`.

**url** `string` `Required`  |  Service address

`agent.mcp_servers.url`

The access address of the MCP service. Duplicate addresses cannot be configured within the same agent.

> **Tip**

> The address must be a complete `https://` URL (for example, `https://mcp.example.com/mcp`), must be no more than 512 bytes long, must not contain whitespace or invisible characters such as spaces or line breaks, must not contain a username or password, must not contain `#` or any fragment after it, and must not be localhost, 127.0.0.1, an internal network address, `0.0.0.0`, or any other local or reserved address.

**name** `string`  |  MCP service name.

`agent.mcp_servers.name`

MCP service name, up to 255 characters long. It is used to identify the service in the current agent. When configuring an MCP toolset, `tools[].mcp_server_name` must be set to this name.

* If the name is omitted or does not comply with the naming rules, the server generates a name based on `url`.

* The server converts names that comply with the naming rules to lowercase.

* If multiple names conflict, the server adds numeric suffixes to subsequent names.

**model** `object`  |  Model runtime parameter overrides

`agent.model`

Model configuration that takes effect only for this session. You can set `id`, `speed`, `service_tier`, `thinking`, and `reasoning_effort`; omitted subparameters inherit the corresponding configuration from the base agent.

**id** `string`  |  Model ID override

`agent.model.id`

Model ID used for this session. If omitted, the base agent's model is used; if specified, it affects only this session and does not modify the base agent.

The model must be activated in the current project and support agentic use. If the model ID is invalid or does not support agentic use, HTTP 400 is returned; if the model is not activated, HTTP 403 `ModelNotOpen` is returned.

**reasoning_effort** `string`  |  Reasoning effort level

`agent.model.reasoning_effort`

Reasoning effort level. If omitted, the base agent's configuration is used; if an empty string is passed, the current model's default configuration is used.

If an unsupported value is passed, HTTP 400 `InvalidParameter` is returned. For the supported values and defaults of each model, see [the list of parameters supported by models](model-parameter-support.md).

Valid values:

* `none`: No reasoning effort is applied.

* `minimal`, `low`, `medium`, `high`, `xhigh`, and `max`: Reasoning effort increases from low to high in this order. Different models support different tiers.

**service_tier** `string`  |  Inference service tier

`agent.model.service_tier`

Inference service tier. If omitted, the base agent's configuration is used; if an empty string is passed, the current model's default configuration is used.

If an unsupported value is passed, HTTP 400 `InvalidParameter` is returned. For the supported values and defaults of each model, see [the list of parameters supported by models](model-parameter-support.md).

Valid values:

* `auto`: The server selects the tier based on the model configuration.

* `default`: Uses the model's default tier.

* `fast`: Requests the fast tier. Only some models support this tier, and it does not change the model's capability boundaries.

**speed** `string`  |  Inference speed

`agent.model.speed`

Model inference speed tier. If omitted, the configuration of the base agent is used; if an empty string is passed, the default configuration of the model service is used.

Not all models support `fast`; if an unsupported value is passed, HTTP 400 `InvalidParameter` is returned.

Valid values:

* `standard`: standard speed.

* `fast`: fast mode.

**thinking** `string`  |  Thinking mode

`agent.model.thinking`

Thinking mode. If omitted, the base agent's configuration is used; if an empty string is passed, the current model's default configuration is used.

If an unsupported value is passed, HTTP 400 `InvalidParameter` is returned. For the supported values and defaults of each model, see [the list of parameters supported by models](model-parameter-support.md).

Valid values:

* `enabled`: Forces reasoning to be enabled.

* `disabled`: Disables reasoning.

* `auto`: The model decides whether to enable reasoning.

**multiagent** `object`  |  Multi Agent configuration

`agent.multiagent`

Multi\-agent collaboration configuration used for this session. If omitted, the base agent configuration is retained; if provided, it replaces the entire configuration, and passing `[]` for `agents` clears the sub\-agent list.

**type** `string` `Required`  |  Collaboration mode

`agent.multiagent.type`

Multi\-agent collaboration mode.`multiagent_20261001` uses `subagents`; `coordinator` uses `agents`.

**agents** `object[]`  |  Sub\-agent list

`agent.multiagent.agents`

When `type` is `coordinator`, use this sub\-agent list to configure predefined agents (whose `type` is `agent`). You can specify up to 20 items. Passing `[]` clears the `agents` member list of the base agent.

**id** `string` `Required`  |  Sub\-agent ID

`agent.multiagent.agents.id`

Sub\-agent ID. Required.

**type** `string` `Required`  |  Sub\-agent source

`agent.multiagent.agents.type`

The source of the sub\-agent.`agent` indicates referencing an existing agent in the current account and project.

**version** `integer`  |  Sub\-agent version

`agent.multiagent.agents.version`

The sub\-agent version number. It takes effect only when `type` is `agent`. If omitted, the latest version of the sub\-agent is used.

**subagents** `object`  |  Sub\-agent configuration

`agent.multiagent.subagents`

When `type` is `multiagent_20261001`, use this parameter to configure subagents.

**type** `string` `Required`  |  Subagent toggle

`agent.multiagent.subagents.type`

Whether subagents can be created.

Valid values:

* `enabled`

* `disabled`

**inline_agents** `object`  |  Inline agent configuration

`agent.multiagent.subagents.inline_agents`

Runtime inline agent configuration.

**type** `string` `Required`  |  Inline agent toggle

`agent.multiagent.subagents.inline_agents.type`

Whether inline agents can be created at runtime with a name and system instructions.

Valid values:

* `enabled`

* `disabled`

**predefined_agents** `object[]`  |  Predefined members

`agent.multiagent.subagents.predefined_agents`

List of predefined agent and self members, up to 20 items.

* When a referenced agent uses `multiagent_20261001`, its child members can continue to be recorded within the session depth limit.

* When a referenced agent uses `coordinator`, it is treated as a leaf member.

**type** `string` `Required`  |  Sub\-agent source

`agent.multiagent.subagents.predefined_agents.type`

The source of the sub\-agent.`agent` indicates an existing agent in the current account and project; `self` indicates reusing the configuration of the current primary agent. Both sources can be used for `multiagent_20261001.predefined_agents`. When using self, do not provide `id` or `version`.

**id** `string`  |  Sub\-agent ID

`agent.multiagent.subagents.predefined_agents.id`

Sub\-agent ID. This parameter is required when `type` is `agent`; omit it when `type` is `self`.

**version** `integer`  |  Sub\-agent version

`agent.multiagent.subagents.predefined_agents.version`

The sub\-agent version number. It takes effect only when `type` is `agent`. If omitted, the latest version of the sub\-agent is used.

**skills** `object[]`  |  Skill list

`agent.skills`

List of skills used for this session. If omitted, the original configuration is retained; passing `[]` clears it; passing a non\-empty array replaces it as a whole.

**skill_id** `string` `Required`  |  Skill ID

`agent.skills.skill_id`

The ID of the skill to attach to the agent.

**type** `string` `Required`  |  Source of the skill

`agent.skills.type`

Source of the skill.

* `ark`: ModelArk preset skill.

* `custom`: a custom skill created by the current account through the Skills API.

**version** `string`  |  Skill version

`agent.skills.version`

The version number of the skill to be attached. If omitted, the latest version of the skill is used.

**system** `string`  |  System prompt override

`agent.system`

System prompt used for this session. If omitted, the configuration of the base agent is used.

**tools** `object[]`  |  Tool list

`agent.tools`

List of tools used for this session. If omitted, the original configuration is retained; passing `[]` clears it; passing a non\-empty array replaces it as a whole.

**type** `string` `Required`  |  Tool type

`agent.tools.type`

Tool type.

Valid values:

* `agent_toolset_20260916`: Use ModelArk's built\-in tools, including `bash`, `edit`, `read`, `write`, `glob`, `grep`, `web_fetch`, and `web_search`.

* `mcp_toolset`: Use tools provided by the specified MCP service.

* `custom`: Use a custom tool executed by the client.

**configs** `object[]`  |  Tool configuration list

`agent.tools.configs`

Set the enabled status and permission policy for tools by tool name.

**name** `string` `Required`  |  Tool name

`agent.tools.configs.name`

The tool name corresponding to the tool configuration.

**enabled** `boolean`  |  Whether enabled

`agent.tools.configs.enabled`

Whether to enable this tool.

**permission_policy** `object`  |  Permission policy

`agent.tools.configs.permission_policy`

The permission policy used by this tool.

**type** `string` `Required`  |  Policy type

`agent.tools.configs.permission_policy.type`

Tool call permission policy.

* `always_allow`: always allows calls.

* `always_ask`: Confirmation is required before each use.

**default_config** `object`  |  Default tool configuration

`agent.tools.default_config`

The default enabled status and permission policy used for tools that are not individually configured in `configs`.

**enabled** `boolean`  |  Whether enabled

`agent.tools.default_config.enabled`

Whether to enable by default tools that are not separately configured in `configs`.

* `true`: enabled by default.

* `false`: disabled by default.

**permission_policy** `object`  |  Permission policy

`agent.tools.default_config.permission_policy`

The default permission policy used by tools that are not separately configured in `configs`.

**type** `string` `Required`  |  Policy type

`agent.tools.default_config.permission_policy.type`

Tool call permission policy.

* `always_allow`: always allows calls.

* `always_ask`: Confirmation is required before each use.

**description** `string`  |  Custom tool description

`agent.tools.description`

Describes the function and use cases of the custom tool, so the model can determine when to call the tool.

> **Tip**

> This parameter is required when `type` is `custom` and must be 1–10000 characters in length.

**input_schema** `object`  |  Input parameter definition

`agent.tools.input_schema`

Defines the input parameters and constraints for the custom tool.

> **Tip**

* > When creating an agent, the server verifies that `input_schema.type` is `object` and that `input_schema.properties` is a JSON object, but does not check each property definition.

* > When running a session, the server checks whether the complete `input_schema` is a valid JSON Schema. Successfully creating an agent does not necessarily mean that the schema can run normally.

* > The tool call parameters generated by the model are only validated to check whether they are valid JSON. Before running a custom tool, your application should validate the parameters again according to `input_schema`.

**properties** `object`  |  Parameter property definition

`agent.tools.input_schema.properties`

The JSON Schema `properties` object for custom tool input parameters. The key is the parameter name, and the value is the JSON Schema subobject for the corresponding parameter.

**required** `string[]`  |  List of required parameter names

`agent.tools.input_schema.required`

List of required parameter names in custom tool input. Each name in the list must match a parameter name defined in `properties`.

**type** `string` `Default object`  |  Schema type

`agent.tools.input_schema.type`

Specifies the top\-level type of the JSON Schema. It is fixed as `object`.

**mcp_server_name** `string`  |  MCP service name.

`agent.tools.mcp_server_name`

The MCP service name to which the MCP tool belongs.

**name** `string`  |  Custom tool name

`agent.tools.name`

The name of the custom tool.

> **Tip**

> This parameter is required when `type` is `custom`. It must be 1–128 characters in length and can contain only letters, digits, underscores, and hyphens, and custom tool names within the same agent must be unique.

**version** `integer`  |  Version number

`agent.version`

Base agent version number. If omitted, the latest version is used; if a version is specified, the overrides for this session are applied based on the configuration saved in that version.

**environment_id** `string`  |  Environment ID

When you run a session directly with an existing custom environment or preset environment, enter the ID from the unified catalog: You can pass a custom environment ID (starting with `env-`) or a preset environment ID (starting with `env_preset_`). When you pass a custom environment ID, the corresponding environment configuration is used. When you pass a preset environment ID, it is resolved as a preset environment, and the actual version and configuration are frozen. To temporarily adjust the available runtime configuration for this session, use `environment` instead.

**environment** `object`  |  Environment overrides

Environment used for this session. Choose a parameter passing method based on the resource source:

* **Reference an existing environment**: Pass an existing custom environment ID or preset environment ID through `environment_id`. This applies to regular creation with an existing reusable environment.

* **Reference and override an existing environment**: Pass an `environment_with_overrides` object to temporarily adjust the runtime configuration for this session. This applies when a one\-off task requires different dependency packages, environment variables, or artifact storage, but you do not want to modify the original environment. Overrides apply only to this session.

* **Create an environment inline**: Pass a creation object that contains `name` and `config`. This applies when the account does not yet have a reusable environment, or when you need to create a standard environment with the session for long\-term reuse.

> **Tip**

> When you specify the base environment by `id`, the configuration applies only to this session and does not modify the original environment. If `environment_id` is also provided, the environment IDs must be the same.

> When creating an environment inline, pass only `name` and `config`. Do not pass the `type` parameter, and do not pass `environment_id` at the same time; otherwise, the request fails, and the specific error code depends on the server response. An environment created inline has the same capabilities as an environment created independently. You can find it in the environment list and use it to create other sessions; deleting this session does not delete the environment.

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

Create an environment inline `object`

Creates a new cloud\-hosted environment when creating the session.

**config** `object` `Required`  |  Environment configuration

`environment.config`

The cloud runtime configuration for the new environment.

**networking** `object` `Required`  |  Outbound network policy

`environment.config.networking`

The outbound network policy of the new environment.

**type** `string` `Required`  |  Outbound network policy type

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

**type** `string` `Required`  |  Environment type

`environment.config.type`

The runtime form of the new environment. It is fixed as `cloud`, which indicates a cloud environment hosted by ModelArk.

**name** `string` `Required`  |  Environment name

`environment.name`

The name of the new environment, used to identify and manage the resource in the current project.

**resources** `object[]`  |  Initial resources

Files, memory stores, or TOS directories mounted to the runtime environment when the session starts. When `sandbox` is specified, only the `file` and `memory_store` types are supported. The TOS type is not supported; TOS mounts are configured through `config_overrides.mounts` when you create a sandbox instance.

> **Tip**

> When `config.type` of the environment used by the session is `self_hosted`, `resources` cannot be passed.

File resource `object`

A file uploaded through the Files API and mounted to the session.

**type** `string` `Required`  |  Resource type.

`resources.type`

Resource type, fixed as `file`.

**file_id** `string` `Required`  |  File ID

`resources.file_id`

The ID of the file to mount to the session, obtained after uploading the file through the Files API.

> **Tip**

> In the same request, file resources with the same `file_id` and the same final effective `mount_path` are considered duplicates and cannot be mounted at the same time.

**mount_path** `string`  |  Mount path

`resources.mount_path`

The mount path of the file in the session runtime environment. If omitted or an empty value is passed, the original file name used during file upload is used, and the final path is `/mnt/session/uploads/<filename>`.

> **Tip**

> A leading `/` in the path is automatically removed. The path must not contain `..` or `.` path segments, backslashes, double slashes `//`, or invisible characters such as line breaks, and must not end with `/`.

Memory store resource `object`

A memory store mounted to the session.

**type** `string` `Required`  |  Resource type.

`resources.type`

Resource type, fixed as `memory_store`.

**memory_store_id** `string` `Required`  |  Memory store ID

`resources.memory_store_id`

The ID of the memory store to mount to the session, returned by the create memory store API, in the form `memstore-...`.

> **Tip**

* > In the same request, the same `memory_store_id` can be mounted only once.

* > You can add up to 10 resources of type `memory_store`.

**instructions** `string`  |  Instructions

`resources.instructions`

Instructions followed when the session uses this memory store, up to 4096 characters.

**access** `string` `Default read_write`  |  Access permissions

`resources.access`

The session's access permissions for the memory store:

* `read_only`: The agent can read from the memory store, but cannot write to it.

* `read_write`: The agent can read from and write to the memory store.

TOS resource `object`

A TOS object directory mounted to the session.

**type** `string` `Required`  |  Resource type.

`resources.type`

Resource type, fixed as `tos`.

**tos_bucket** `string` `Required`  |  TOS bucket

`resources.tos_bucket`

The name of the TOS bucket that contains the directory to mount.

**tos_region** `string`  |  TOS region

`resources.tos_region`

The ID of the region where the source bucket is located. If omitted, the current service region is used; if explicitly provided, it must be the same as the current service region.

**tos_key** `string` `Required`  |  TOS directory prefix

`resources.tos_key`

The object prefix of the TOS directory to be mounted.

> **Tip**

* > The prefix must end with `/`; it cannot be `/` or start with `/`, and cannot contain backslashes, double slashes `//`, `.` or `..` path segments, or invisible characters such as line breaks.

* > In the same request, TOS resources with the same combination of `tos_bucket`, `tos_key`, and `tos_region` are considered duplicates and cannot be mounted at the same time.

**access** `string` `Default read_only`  |  Access permissions

`resources.access`

The session's access permissions for the TOS directory:

* `read_only`: The agent can read directory contents, but cannot modify them.

* `read_write`: The agent can read and modify directory contents.

**mount_path** `string`  |  Mount path

`resources.mount_path`

The mount path of the TOS directory in the session runtime environment. Default: `/mnt/session/storage`

**tags** `object[]`  |  Tag list

A list of tags associated with the session, used for classification and retrieval. Up to 20 items. Tag keys in the same request cannot be duplicated.

**key** `string` `Required`  |  Tag key

`tags.key`

Tag key, used for classification and retrieval. Required, up to 128 characters. It supports letters, digits, spaces, and `_.: / = + - @`.

**value** `string`  |  Tag value

`tags.value`

Used to record the specific content for this tag category.

**title** `string`  |  Session title

Session title, used to help users identify and manage the session. Up to 255 characters.

**vault_ids** `string[]`  |  Vault ID list

List of vault IDs bound to the session.

**scene** `string` `Default default`  |  Session scene

Session scene marker.

* `default`: regular session.

* `dreams`: a session used for Dream memory organization tasks.

**initial_events** `object[]`  |  Initial event list

A list of initial events sent when the session is created, up to 50 events. If you pass a non\-empty list, the server delivers the events in request order and starts the agent loop immediately after the session is created, without requiring another call to the send event API.

Currently, only `user.message` is supported. The event parameters and content block format are the same as in the send event API. For details, see [Session event structure reference](sessions-events-reference-v2.md).

> **Tip**

> If this parameter is omitted or `[]` is passed, the session is created in the `idle` state and the agent loop does not start. The create response does not echo `initial_events`; to confirm whether events have been persisted, query with [Get session event list](list-events-api.md).

> The server validates all initial events before creating the session. If any event is invalid, the request fails. No session is created, and no event records are left behind. Creation fails if there are more than 50 events, if `type` is not `user.message`, or if the event content does not meet the validation rules of the send event API.

**type** `string` `Required`  |  Event type

`initial_events.type`

Event type. Currently, only `user.message` is supported.

## Response parameters

**agent** `object`  |  Agent information

A snapshot of the agent configuration saved when the session was created. It includes the model, system prompt, tools, MCP services, skills, and other configurations actually used by the session. Subsequent updates to the agent do not affect the snapshot in this session.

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

The type of the agent currently used by the session.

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

**models** `object[]`  |  Tool model list

`agent.multiagent.agents.tools.configs.models`

The list of model IDs or inference endpoint IDs for image generation or video generation tools recorded in the session snapshot.

**id** `string`  |  Model or endpoint ID

`agent.multiagent.agents.tools.configs.models.id`

The model ID or endpoint ID bound to this tool.

**default** `boolean`  |  Whether this is the default model

`agent.multiagent.agents.tools.configs.models.default`

Whether to use it as the default model for this tool.

**name** `string`  |  Model name

`agent.multiagent.agents.tools.configs.models.name`

The model name corresponding to the model ID or inference endpoint ID.

**version** `string`  |  Model version

`agent.multiagent.agents.tools.configs.models.version`

The model version corresponding to the model ID or inference endpoint ID.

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

**models** `object[]`  |  Tool model list

`agent.multiagent.subagents.predefined_agents.tools.configs.models`

The list of model IDs or inference endpoint IDs for image generation or video generation tools recorded in the session snapshot.

**id** `string`  |  Model or endpoint ID

`agent.multiagent.subagents.predefined_agents.tools.configs.models.id`

The model ID or endpoint ID bound to this tool.

**default** `boolean`  |  Whether this is the default model

`agent.multiagent.subagents.predefined_agents.tools.configs.models.default`

Whether to use it as the default model for this tool.

**name** `string`  |  Model name

`agent.multiagent.subagents.predefined_agents.tools.configs.models.name`

The model name corresponding to the model ID or inference endpoint ID.

**version** `string`  |  Model version

`agent.multiagent.subagents.predefined_agents.tools.configs.models.version`

The model version corresponding to the model ID or inference endpoint ID.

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

**models** `object[]`  |  Tool model list

`agent.tools.configs.models`

The list of model IDs or inference endpoint IDs for image generation or video generation tools recorded in the session snapshot.

**id** `string`  |  Model or endpoint ID

`agent.tools.configs.models.id`

The model ID or endpoint ID bound to this tool.

**default** `boolean`  |  Whether this is the default model

`agent.tools.configs.models.default`

Whether to use it as the default model for this tool.

**name** `string`  |  Model name

`agent.tools.configs.models.name`

The model name corresponding to the model ID or inference endpoint ID.

**version** `string`  |  Model version

`agent.tools.configs.models.version`

The model version corresponding to the model ID or inference endpoint ID.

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

Unique identifier of the session, in the format of a string that starts with `sesn_`.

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

The running status of the session. If `initial_events` is not passed or an empty array is passed, the initial status after successful creation is `idle`, and you can continue to send events.

If non\-empty `initial_events` is passed, the server delivers the events and starts the agent loop. The status in the response depends on the status synchronization progress after the events are accepted, and may be `running` or still `idle`.

Valid values:

* `idle`: The session is waiting for input.

* `terminated`: The session has been terminated and no longer accepts new events.

* `rescheduling`: The session is being rescheduled after a temporary error.

* `initializing`: The session is initializing the runtime environment or restoring resources.

* `failed`: The session failed to initialize or run.

* `upgrading`: The session is upgrading the agent or environment runtime configuration.

**type** `string`  |  Object type

Object type. Fixed to `session`.

**updated_at** `string`  |  Update time

The time when the session information was last updated, in RFC 3339 format.

**archived_at** `string`  |  Archive time

The time when the session was first archived, as a UTC timestamp in RFC 3339 format. When the archive API is called, the server changes `idle` sessions to `terminated`.

> **Tip**

> For historical sessions that were terminated before the archive feature was launched, the server cannot restore the original termination time, so it may not return this parameter.

**created_resources** `object`  |  Created resources

Resources created inline when the session is created. Not returned when the request references only existing resources.

> **Tip**

> You can view the returned agent and environment in the agent list, environment list, and console, and use them to create other sessions. Deleting this session does not delete these resources. If the request creates only one of these resources inline, only the child item that was actually created is returned.

**agent** `object`  |  New agent

`created_resources.agent`

The agent created inline when the session is created. Not returned when the request references only an existing agent.

**id** `string`  |  Agent ID

`created_resources.agent.id`

ID of the agent created inline.

**version** `integer`  |  Agent version

`created_resources.agent.version`

Version number of the agent created inline.

**environment** `object`  |  New environment

`created_resources.environment`

The environment created inline when the session is created. Not returned when the request references only an existing environment.

**id** `string`  |  Environment ID

`created_resources.environment.id`

ID of the environment created inline.

**deployment_id** `string`  |  Deployment ID

The ID of the deployment that created this session. Only sessions created by a deployment return this parameter; sessions created in other ways do not return this parameter.

**environment** `object`  |  Environment information

A snapshot of the environment configuration actually used by the session. Subsequent changes to the original environment do not change this snapshot.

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

Runtime environment type: `cloud` indicates a ModelArk\-managed environment, and `self_hosted` indicates a user self\-hosted environment.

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

The environment ID actually used by the session. This parameter is not returned in standalone sandbox mode.

**resources** `object[]`  |  Resource list

The list of resources actually mounted to the runtime environment after the session is created.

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

Information about the standalone sandbox instance bound at creation. Returned only when `sandbox` is specified in the request.

**sandbox_id** `string`  |  Sandbox instance ID

`sandbox.sandbox_id`

The standalone sandbox instance ID, which is a string that starts with `sbi-`.

**scene** `string`  |  Session scene

Session scene marker.

* `default`: regular session.

* `dreams`: a session used for Dream memory organization tasks.

**tags** `object[]`  |  Tag list

List of tags associated with the session, used for classification and retrieval.

**key** `string`  |  Tag key

`tags.key`

Tag key, used for classification and retrieval. Required, up to 128 characters. It supports letters, digits, spaces, and `_.: / = + - @`.

**value** `string`  |  Tag value

`tags.value`

Used to record the specific content for this tag category.

**title** `string`  |  Session title

Session title, used to help users identify the session in the session list.

**vault_ids** `string[] / null`  |  Vault ID list

The list of vault IDs accessible to the session. The agent can use the credentials in them during runtime.
