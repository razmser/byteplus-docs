# Fork sessions

Forking copies the complete conversation history of an existing session and creates a new session. The new session runs independently from a specific point in time, and its subsequent progress does not affect the original session.

## When to fork

* **Explore multiple approaches in parallel**: Fork multiple branches from the same session, try a different direction in each branch, and continue with the best solution.

* **Roll back and retry**: If you find that the direction is wrong halfway through, fork from an earlier turn and start over without affecting the current session.

* **Team review and collaboration**: Fork a session for other people so they can review or experiment independently, and keep the valuable branches.

* **Canary comparison**: Run the same history with different models or parameters to compare results.

## Prerequisites

Before you start, you need:

* A preset policy with `ArkAgentDevAccess` or higher permissions. When permissions are isolated by project, you need `ArkGlobalInitAccess` and project\-level `ArkAgentDevAccess`. For details, see [Use IAM to manage permissions](use-iam-to-manage-permissions.md).

* An API key. Configure it as the `ARK_API_KEY` environment variable. For details, see [API key management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey). Sub\-accounts with only the `ArkAgentDevAccess` permission cannot create API keys or view API keys in plaintext. If you use this type of account, contact the account administrator to obtain an available API key.

* An agent. For details, see [Define an agent](define-agent.md).

* An environment. For details, see [Configure cloud environments](configure-cloud-environment.md).

For details about the base URL and authentication method used in the examples in this section, see [Base URL and authentication](base-url-and-authentication.md).

Before starting a fork, prepare:

* The `session_id` of the source session.

* The source session has at least **one completed full turn**. Forking must split from a completed turn.

## Understand forking

The core idea of forking is to split at a specific turn, and the resulting branch inherits the content before the fork point. Understand it in three steps: first, what a turn is; then, how to specify which turn to split at, also known as the fork position; and finally, what the resulting branch inherits.

### Turns and turn IDs

Forking uses turns as the unit of splitting. First, understand turns.

Each time the agent runs independently, it forms a **turn**: from when it receives input (`session.status_running`) to when the current work ends (`session.status_idle`). Sending a `user.message`, or letting Goal automatically continue for one turn, starts a new turn.

The `after_turn_id` / `before_turn_id` used for forking is the `turn_id` parameter in events.

`turn_id` appears only on events generated within a turn, such as `agent.message`, `agent.thinking`, `span.*`, and `session.thread_status_*`. Conversely, session lifecycle events such as `session.status_*` and the `update_goal` echo synthesized outside a turn do not include `turn_id` because they do not belong to any turn.

There are two ways to get `turn_id`:

* **Streaming subscription**: Read events in real time through [stream session events](stream-events-api.md). The JSON for events within a turn contains `turn_id`.

* **Paged query**: Page through historical events through [list session events](list-events-api.md) and get `turn_id` from the event JSON.

Select any event with `turn_id` from the target turn and copy its value as the fork parameter.

> For turn boundaries and event ordering, see [Session event stream](session-event-stream.md). For the structure of the `turn_id` parameter, see [Session event structure reference](sessions-events-reference-v2.md).

### Fork position

Specify where the fork splits by passing either `after_turn_id` or `before_turn_id`:

|Arguments |Meaning |Description |
|---|---|---|
|`after_turn_id` |The last turn ID **before** the fork point |The new session inherits content through the end of this turn (**including** this turn). |
|`before_turn_id` |The first turn ID **after** the fork point |The new session inherits content up to before this turn starts (**excluding** this turn). |

If neither is passed, the server automatically uses the **latest completed full turn in the source session** as the fork point. If the current turn is still running, it falls back to the previous completed turn.

> **Tip**

> A turn at the fork position cannot be used as the fork position if it ends with `requires_action`, such as when it is waiting for tool confirmation. You must handle the pending item first or choose an earlier turn.

### Inherited content

When forking, some content is carried over to the new session and some is not:

* **Content that is inherited**:

   * **Conversation history (through the fork point)** : All events before the fork point are copied to the new session. Only the event IDs are replaced with IDs that are unique within the new session, and `processed_at` keeps the original timestamp. Therefore, the history seen by the first model request in the new session is exactly the same as the source session at the fork point.

   * **Main thread and child thread context**: Thread IDs and turn IDs are all regenerated, but the content remains unchanged.

   * **Agent snapshot of the source session**: Fully inherited if `agent` is not passed. If `agent` is passed, you can override the model.

   * **Environment of the source session**: The new session environment is created from the checkpoint of the source session's current environment. If no environment parameter is passed, the new session's `environment_id` keeps the source value.

* **Content that is not inherited**:

   * **Model usage**: The new session's accumulated usage starts from 0.

   * **Current Goal**: The new session's current goal is empty (`goal = null`). The conversation about the goal in the source session remains, but the new session does not automatically continue running. To continue, set a goal again in the new session.

   * **Plan mode**: After forking, the session returns to the default mode and does not inherit Plan mode from the source session.

   * **Tools and child agents that are running**: These running tasks belong to the source session and are not transferred.

   * **Pending approvals and queued messages**: They stay in the source session and are not transferred.

   * **Files/workspace**: Forking does not copy files. The files in the new session are provided by its environment.

To use Goal or Plan after forking, see [Goal](goal.md) and [Plan](ma-plan-mode.md).

## Fork a session

To start a fork, call `POST /api/v3/sessions/{source_session_id}/fork` in three steps:

1. **Get the turn ID**: Find the `turn_id` of the target turn through [event list](list-events-api.md) or [event stream](stream-events-api.md).

2. **Call the fork API**: Pass `after_turn_id` or `before_turn_id` and optional override parameters to get the `id` of the new session.

3. **Continue in the new session**: Subsequent operations, such as sending events, subscribing to event streams, interrupting, and deleting, all use the new session ID.

**cURL**

```Bash
curl -sS --fail-with-body "https://ark.ap-southeast.bytepluses.com/api/v3/sessions/$SOURCE_SESSION_ID/fork" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "after_turn_id": "turn_01JX...",
    "title": "Login refactor - option B",
    "agent": {
      "type": "agent_with_overrides",
      "id": "agent-...",
      "model": {
        "thinking": "enabled",
        "reasoning_effort": "max"
      }
    }
  }'
```

**Request parameters**:

* **`after_turn_id`** (string, optional): The last turn ID before the fork point, including this turn. Mutually exclusive with `before_turn_id`.

* **`before_turn_id`** (string, optional): The first turn ID after the fork point, excluding this turn. Mutually exclusive with `after_turn_id`.

* **`title`** (string, optional): The title of the new session. If omitted, the source session title is used with a suffix.

* **`agent`** (object, optional): Agent configuration overrides. Only model\-related parameters can be overridden: `model`, `speed`, `thinking`, `reasoning_effort`, and `service_tier`. Passing non\-model parameters such as `system` or `tools` returns 400.

* **`environment_id`** (string, optional): Directly use an existing environment ID. Mutually exclusive with `environment`.

* **`environment`** (object, optional): Environment override configuration that overrides runtime parameters based on `id`. Mutually exclusive with `environment_id`.

* **`initial_events`** (array, optional): A list of initial events to send immediately after forking. Only `user.message` is supported, with a maximum of 50 events.

* **`tags`** (array, optional): A list of tags. They are merged with the source session tags, and entries with the same key use the values from this request.

The **response** returns a standard session object:

```json
{
  "id": "sesn-...",
  "type": "session",
  "status": "idle",
  "environment_id": "env-...",
  "agent": {
    "id": "agent-...",
    "type": "agent",
    "name": "test_doc-1130",
    "version": 1
  },
  "created_at": "2026-11-30T07:50:26Z",
  "updated_at": "2026-11-30T07:50:26Z"
}
```

Core parameters:

* **`id`**: The new session ID (`sesn-...`). Use this ID for all subsequent operations.

* **`status`**: Defaults to `idle`; may be `running` when `initial_events` is passed.

* **`agent`**: The agent snapshot that applies to the session.

* **`forked_from`**: Indicates the source of the fork, including the source session ID and fork position. This is an internal parameter and is not returned in public responses.
