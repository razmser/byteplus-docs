# Agent

ModelArk Managed Agents is a fully managed agent service launched by ModelArk, providing an out\-of\-the\-box agent experience. An agent, the basic component of ModelArk Managed Agents, is a configuration template that includes basic information, system prompt, and extended capabilities such as skills, tools, and MCP. It can be reused by any session and supports version management.

For the complete parameter definitions of an agent, including name, model, system prompt, skills, tools, MCP, multi\-agent collaboration, context compression, metadata, and more, see [Create agent](create-agent-api.md).

## Prerequisites

1. Get the API keyThe API key is authentication information for calling ModelArk models and services.

   Go to the [API keys page](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) and create your API key.

2. Install `curl` and `jq`, and configure environment variables. The API key is sensitive information. If it is accidentally leaked, it may cause financial loss or security risks. Therefore, do not write the API key in plaintext in your code. Configure it in environment variables instead.

   Replace `your_api_key_here` in the following command with your API key, and run the command in the terminal to configure the API key in an environment variable. For details, see [Environment variable configuration guide](environment-variable-configuration-guide.md).

   **macOS**

```Bash
   export ARK_API_KEY="your_api_key_here"
   ```

   **Linux**

```Bash
   export ARK_API_KEY="your_api_key_here"
   ```

   **Windows_CMD**

```CMD
   setx ARK_API_KEY "your_api_key_here"
   ```

   **Windows_PowerShell**

```PowerShell
   $env:ARK_API_KEY = "your_api_key_here"
   ```

3. Activate the Managed Agents service.

   Go to the [Managed Agents activation page](https://ai.byteplus.com/ark/region:ap-southeast-1/openManagement?advancedActiveKey=manageAgent) to activate the service.

4. Activate the model service.

   Go to the [Model activation page](https://ai.byteplus.com/ark/region:ap-southeast-1/openManagement) to activate the model service.

## Choose an agent type

An agent uses the `base_agent` parameter to select the agent type. Different agent types are executed by different runtime engines. The same set of common agent parameters, such as model, system prompt, skills, tools, and MCP, can be configured for different agent types.

Values of `base_agent` and their use cases:

|`base_agent` |Agent type |Runtime engine |Supported use cases |
|---|---|---|---|
|`ark_agent_preview` |General\-purpose agent |Built\-in platform engine |Suitable for general\-purpose tasks such as code execution, content retrieval, and document processing. |
|`codex` |Codex Agent |Codex |It fully replicates Codex's native agent loop and built\-in tools, providing an out\-of\-the\-box native experience for coding, terminal debugging, and multi\-step engineering fixes. |
|`deepseek-harness` |DeepSeek Harness Agent |DeepSeek Harness |It fully replicates the native architecture of the open\-source DeepSeek Harness, retaining its plugin mechanism and tool\-calling logic. It is suitable for complex development and custom orchestration tasks. |

Here, `ark_agent_preview` is run by the platform's built\-in engine; `codex` and `deepseek-harness` are run by Codex and DeepSeek Harness, respectively. The mapping is shown in the following diagram:

![图片](https://arkdocs-en.tos-ap-southeast-1.volces.com/flowcharts/managed-agent/runtime-architecture-v3.svg)

`base_agent` is frozen when the agent is created and cannot be modified after creation. When you need to switch the agent type, you must create a new agent.

### Capability differences

General\-purpose agents, Codex Agent, and DeepSeek Harness Agent all support remote MCP and custom tools. For other capabilities and configuration requirements, see the following table.

|Capability or configuration |General\-purpose agent |Codex Agent |DeepSeek Harness Agent |
|---|---|---|---|
|Multimodal tools |Supported |Supported |Supported |
|Subagent orchestration |Supported (platform multi\-agent) |Supported (mapped to native Codex subagents; delegated members must be Codex Agent instances) |Supported (mapped to DSH subagent presets) |
|Context compression |Supports a compression threshold and custom compression prompts |Supports a compression threshold and custom compression prompts |Supports a compression threshold; compression prompts use the built\-in version. |
|Self\-hosted environment |Supported |Not supported |Not supported |
|Platform memory store resources |Supported |Not supported |Not supported |
|Dream assets and outputs |Supported |Not supported |Not supported |
|Independent sandbox instance |Supported; set `runtime` to `loop` |Supported; set `runtime` to `codex` |Supported; set `runtime` to `dsh` |

Platform memory store refers to memory store resources mounted to a session through `resources`. Codex's own native memory (such as `features.memories`) is stored by Codex itself and does not read from or write to the platform memory store; the two use different mechanisms.

The dedicated configurations for `codex` and `deepseek-harness` are stored in `base_agent_runtime` (the former is the JSON structure of Codex `config.toml`, and the latter is a strongly typed configuration structure). For parameter types, enums, default values, and configuration descriptions, see the `base_agent_runtime` section in [Create agent](create-agent-api.md).

## Create an agent

After you create an agent, the API returns a permanent agent ID and the initial version number `1`. When you create a session later, you can directly reference this agent ID.

The following example uses a general\-purpose agent to create a trending news agent with built\-in toolsets and a custom skill, explicitly configures the enabled status and permission policy of the built\-in tools, and saves the agent ID and current version from the response to environment variables:

> **Tip**

> You must first obtain the `skill_id` for the custom skill like the one mounted in the example. If you have not uploaded a custom skill, first see [Skills guide](skills.md) to upload one, and then write the returned `skill_id` to the agent's `skills` array.

```Bash
AGENT_RESPONSE=$(curl -sS --fail-with-body https://ark.ap-southeast.bytepluses.com/api/v3/agents \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "NewsAgent01",
    "model": {
      "id": "dola-seed-2-1-turbo-260628",
      "speed": "standard"
    },
    "description": "A helper that summarizes trending news into images.",
    "system": "You are a trending news search and summary assistant. You can summarize the top 10 trending news items each day as a summary image.",
    "skills": [
      {
        "type": "custom",
        "skill_id": "<SKILL_ID>"
      }
    ],
    "tools": [
      {
        "type": "agent_toolset_20260916",
        "default_config": {
          "enabled": true,
          "permission_policy": {
            "type": "always_allow"
          }
        }
      }
    ]
  }') || exit 1

jq . <<<"$AGENT_RESPONSE" || exit 1
AGENT_ID=$(jq -er '.id' <<<"$AGENT_RESPONSE") || exit 1
AGENT_VERSION=$(jq -er '.version' <<<"$AGENT_RESPONSE") || exit 1
export AGENT_ID AGENT_VERSION
printf 'Agent ID: %s\nAgent version: %s\n' "$AGENT_ID" "$AGENT_VERSION"
```

Here, `skill-yyyyMMddHHmmss-a1b2****e5` indicates the `skill_id` obtained after you upload a custom skill.

Example response:

```Plain Text
{
  "id": "agent-yyyyMMddHHmmss-a1b2****e5",
  "type": "agent",
  "name": "NewsAgent01",
  "description": "A helper that summarizes trending news into images.",
  "version": 1,
  "model": {
    "id": "dola-seed-2-1-turbo-260628",
    "speed": "standard"
  },
  "system": "You are a trending news search and summary assistant. You can summarize the top 10 trending news items each day as a summary image.",
  "tools": [
    {
      "type": "agent_toolset_20260916",
      "default_config": {
        "enabled": true,
        "permission_policy": {
          "type": "always_allow"
        }
      }
    }
  ],
  "skills": [
    {
      "type": "custom",
      "skill_id": "skill-yyyyMMddHHmmss-a1b2****e5"
    }
  ],
  "created_at": "2026-08-12T08:14:35Z",
  "updated_at": "2026-08-12T08:14:35Z"
}
```

## Update an agent and its versions

An agent is a versioned resource. Each time you update the configuration, you must explicitly pass the current version number. If the version number does not match, the update fails. After the update succeeds, the system generates a new version.

The following example first queries the current version of the agent, and then submits an update. After you run the creation example on this page, you can directly reuse `AGENT_ID`. When updating another agent, first write its ID to this environment variable.

```Bash
: "${AGENT_ID:?Run the create example first or set AGENT_ID}"

CURRENT_AGENT=$(curl -sS --fail-with-body \
  "https://ark.ap-southeast.bytepluses.com/api/v3/agents/$AGENT_ID" \
  -H "Authorization: Bearer $ARK_API_KEY") || exit 1
AGENT_VERSION=$(jq -er '.version' <<<"$CURRENT_AGENT") || exit 1

UPDATE_RESPONSE=$(curl -sS --fail-with-body -X POST \
  "https://ark.ap-southeast.bytepluses.com/api/v3/agents/$AGENT_ID" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -d @- <<EOF
{
    "version": $AGENT_VERSION,
    "system": "You are a trending news search and summary assistant. You can summarize the top 10 trending news items each day as a summary image and audio.",
    "skills": [
      {
        "type": "custom",
        "skill_id": "<SKILL_ID_1>"
      },
      {
        "type": "custom",
        "skill_id": "<SKILL_ID_2>"
      }
    ]
}
EOF
) || exit 1

jq . <<<"$UPDATE_RESPONSE" || exit 1
AGENT_VERSION=$(jq -er '.version' <<<"$UPDATE_RESPONSE") || exit 1
export AGENT_VERSION
printf 'Updated Agent version: %s\n' "$AGENT_VERSION"
```

Example response:

```Plain Text
{
  "id": "agent-yyyyMMddHHmmss-a1b2****e5",
  "type": "agent",
  "name": "NewsAgent01",
  "description": "A helper that summarizes trending news into images.",
  "version": 2,
  "model": {
    "id": "dola-seed-2-1-turbo-260628",
    "speed": "standard"
  },
  "system": "You are a trending news search and summary assistant. You can summarize the top 10 trending news items each day as a summary image and audio.",
  "tools": [
    {
      "type": "agent_toolset_20260916",
      "default_config": {
        "enabled": true,
        "permission_policy": {
          "type": "always_allow"
        }
      }
    }
  ],
  "skills": [
    {
      "type": "custom",
      "skill_id": "skill-yyyyMMddHHmmss-a1b2****e5"
    },
    {
      "type": "custom",
      "skill_id": "skill-yyyyMMddHHmmss-a1b2****e5"
    }
  ],
  "created_at": "2026-08-12T08:14:35Z",
  "updated_at": "2026-08-12T08:25:21Z"
}
```

When updating an agent, we recommend that you follow these rules:

* The update request must include the current `version`.

* A new agent version is generated after the configuration is modified.

* When the update API returns HTTP 400 `InvalidParameter` and the error message contains `version: conflict`, it means another request has already updated the agent. Query the agent again, merge the latest configuration, and then submit the request. Do not only increment the local version number.

* If some parameters remain unchanged, you can pass only the parameters that need to be modified. For example, when you update only `system`, you do not need to pass `tools` again.

* `mcp_servers`, `tools`, and `skills` are all treated as a whole when replaced. Once one of these arrays is passed in the request body, the server overwrites the corresponding current configuration with the entire array and does not append it to the existing configuration.

* If you only want to add or adjust one item, first query the latest configuration of the agent, locally merge the entries that need to be retained, and then write back the complete array together with the current `version`.

|Value |How **mcp_servers**, **tools**, and **skills** are handled |Supported use cases |
|---|---|---|
|Omitted or `null` |Retains the current configuration of the corresponding parameter. |Only updates other parameters. |
|Empty array `[]` |Clears the saved configuration of the corresponding parameter. |Explicitly removes all MCP servers, tools, or skills. |
|Non\-empty array |Replaces the current configuration with the entire array in the request. |Read and merge all entries that need to be retained first. |

> **Tip**

> To limit the built\-in tool scope of the main agent, explicitly configure the built\-in toolset and disable the default scope. Do not do this by clearing `tools`. For details, see [Check default tool scope](tools.md#tool-defaults-and-boundaries).

## Archive or delete an agent

When you no longer want new sessions to use an agent but still need to retain its configuration and historical versions, call [Archive agent](archive-agent-api.md):

```Bash
curl -sS --fail-with-body \
  "https://ark.ap-southeast.bytepluses.com/api/v3/agents/<AGENT_ID>/archive" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

After the agent is archived successfully, it can no longer be updated or used to create new sessions, but its configuration and historical versions can still be queried. Existing sessions are not affected and continue to use the agent configuration snapshot saved when they were created.

If you are sure you no longer need to retain the agent and its historical versions, call [Delete agent](delete-agent-api.md). Agents whose `archived_at` already has a value can still be deleted, but deletion cannot be undone; if an associated session whose `status` is `running` exists, wait for the task to finish or handle the interruption first.

## Design tips

* Put stable capabilities in the agent, and put one\-time tasks in session events.

* `system` should define only roles, constraints, and long\-term rules. Do not write the current task directly into `system`.

* When you need external system capabilities, use MCP first.

* When you need to reuse domain knowledge or execution specifications, mount skills first instead of putting long operation manuals directly into `system`.
