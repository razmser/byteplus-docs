# Goal

Goal lets an agent keep working toward a clear objective. After each turn ends, it automatically starts the next turn until the objective is complete, blocked, paused, or the budget is exhausted, so you no longer need to repeatedly say "continue."

## When to use Goal

A regular prompt says, "Do this," and the agent stops after one turn. A Goal says, "Keep going until this result is true," and the agent checks the evidence and decides the next step after each turn, until the objective is achieved or it is clear that no progress can be made.

|Regular prompt |Goal |
|---|---|
|Ask → act → result → wait |Act → check → continue or complete |
|Suitable for one\-time changes, explanations, and reviews |Suitable for performance tuning, orchestrated migrations, bug investigation, multi\-step refactoring, benchmark\-driven iteration, and research tasks |
|You need to specify the next step again each turn |The objective is persisted, and the agent decides the next step until it is complete or blocked. |

Tasks that are suitable for Goal usually have three characteristics: a clear objective, verifiable completion criteria, and a path that requires multi\-turn exploration. A typical example is "reduce P95 latency to below 120 ms and ensure all correctness tests pass."

Conversely, a regular prompt is better for these scenarios:

* **One\-time changes**: Fix one line of code or add one parameter, with no need for multi\-turn iteration.

* **Simple Q&A**: Explain a piece of logic or answer a question. One turn is enough.

* **Ambiguous completion criteria**: There is no clear measurement method or test suite, so the agent cannot self\-check whether the task is truly complete.

A simple rule of thumb: **If you do not need to repeatedly say "continue," you do not need Goal**.

## Prerequisites

Before you start, you need:

* A preset policy with `ArkAgentDevAccess` or higher permissions. When permissions are isolated by project, you need `ArkGlobalInitAccess` and project\-level `ArkAgentDevAccess`. For details, see [Use IAM to manage permissions](use-iam-to-manage-permissions.md).

* An API key. Configure it as the `ARK_API_KEY` environment variable. For details, see [API key management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey). Sub\-accounts with only the `ArkAgentDevAccess` permission cannot create API keys or view API keys in plaintext. If you use this type of account, contact the account administrator to obtain an available API key.

* An agent. For details, see [Define an agent](define-agent.md).

* An environment. For details, see [Configure cloud environments](configure-cloud-environment.md).

For details about the base URL and authentication method used in the examples in this section, see [Base URL and authentication](base-url-and-authentication.md).

## Understand Goal

### Three elements

A Goal is a task objective object that contains:

|Element |Description |
|---|---|
|Objective content (`objective`) |A description of the task to complete, 1–4000 characters. |
|Status (`status`) |`active`, `paused`, `blocked`, `budget_limited`, `complete` |
|Budget (`token_budget`) |A positive integer that specifies the token limit for this run. If not set, there is no limit. |

### Three core mechanisms

After you set a Goal, three things change:

1. **The objective remains persistently visible**: The objective belongs to the current thread and remains available after a turn ends. The agent remembers what it needs to achieve in every turn and does not lose it after context compression.

2. **Automatic continuation**: When the objective is `active`, the next turn starts automatically after each turn ends, without requiring the user to send another message.

3. **Evidence\-driven completion**: Before the agent marks the objective as `complete`, it must compare the current evidence, such as files, tests, logs, and artifacts, against each objective requirement. It must not mark the objective as complete just because "the budget is almost exhausted" or "the tests happen to pass."

### Statuses and transitions

|Status |Meaning |Who can set it |Continues automatically? |
|---|---|---|---|
|`active` |In progress |User. Objectives created by the model are also `active`. |Yes |
|`paused` |Paused |User or system (when the user interrupts). |No |
|`blocked` |An unresolved blocker is encountered. |Model or system (after 3 consecutive continuation turns produce no output) |No |
|`complete` |Completed |Model or user |No |
|`budget_limited` |Budget exhausted |System |No |

## How to write a good Goal

A strong Goal is not "a longer prompt." It is a concise completion contract that tells the agent: **what counts as done, what evidence to use for verification, what must not be touched, and how to report back when blocked**.

The following six dimensions help you write a verifiable Goal:

|Dimension |Meaning |Example |
|---|---|---|
|**Final state** |What should be true after completion |"P95 latency is reduced to below 120 ms" |
|**Verification method** |What to use to verify completion, such as tests, benchmarks, or command output. |"Verified by the checkout benchmark" |
|**Constraints** |What must not regress |"All correctness tests must pass" |
|**Operational boundaries** |Which files, tools, and data are allowed |"Use only the checkout service, the benchmark's fixed inputs, and related tests" |
|**Iteration strategy** |How to decide the next step after each turn |"Record in each turn: what changed, benchmark results, and the next best experiment" |
|**Stop when blocked** |When to stop and report |"If the benchmark cannot run or there is no feasible path, stop and list the paths tried, the evidence, and the reason for the blocker" |

**Weak Goal vs. strong Goal comparison**:

> Weak: `Complete the login compatibility refactor`

> Strong: `Complete the login compatibility refactor and ensure all integration tests pass. Do not modify the public API. Use the login module and its test files. Record the changes and test results in each turn. If a dependent service is unavailable, stop and report the reason for the blocker.`

A strong Goal gives the agent three things: a clear result, a verifiable method, and the judgment to know when to stop.

If you are unsure how to write one, you can first send a regular message describing the task, ask the agent to draft a Goal using the framework above, and activate it after you confirm.

## Use Goal

### Control objectives

Send XML instructions through `user.message` to control objectives. The instruction must be the only content in the entire message:

|Action |XML |Description |
|---|---|---|
|Create |`<goal action="set"><objective>Complete the login compatibility refactor and pass tests</objective></goal>` |Creates an objective when none exists. The default `status` is `active`, and execution starts immediately. |
|Modify |`<goal action="set"><objective>Adjust the objective content</objective><token_budget>80000</token_budget></goal>` |Modifies an existing objective. Parameters that are not specified retain their original values, and the goal_id and usage remain unchanged. |
|Pause |`<goal action="set"><status>paused</status></goal>` |After pausing, continuation stops. The currently running turn is not interrupted. |
|Resume |`<goal action="set"><status>active</status></goal>` |Returns to `active` and continues immediately when the session is idle. |
|Clear |`<goal action="clear"/>` |Clears the objective. History and usage are retained. |

**Parameter rules**:

* `action` can be `set` or `clear`. When using `set`, provide at least one of `objective`, `status`, or `token_budget`. If no objective exists, `objective` is required.

* `objective` must be 1–4000 characters long and can directly contain text with special characters, such as `Fix A & B` or `a<b && c`.

* `status` can be `active`, `paused`, `blocked`, or `complete`. If omitted, the original status is retained.

* `token_budget` must be a positive integer and cannot exceed the platform limit. If it is omitted during creation, no limit is set.

**cURL — Set a goal**

```Bash
curl -sS --fail-with-body "https://ark.ap-southeast.bytepluses.com/api/v3/sessions/$SESSION_ID/events" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "events": [
      {
        "type": "user.message",
        "content": [
          {
            "type": "text",
            "text": "<goal action=\"set\"><objective>Complete the login compatibility refactor and pass tests</objective><token_budget>80000</token_budget></goal>"
          }
        ]
      }
    ]
  }'
```

### View objective status

Each change to the objective status is represented by a pair of `agent.tool_use` / `agent.tool_result` events, with the tool name fixed as `update_goal`. To get the current objective, read the last `agent.tool_result` with `name = "update_goal"` in the event history.

The `input` parameter of **`agent.tool_use`**:

|Parameter |Type |Description |
|---|---|---|
|`status` |string |The objective status after the change. Omitted when there is no objective. |
|`source` |string |`user`, `model`, or `system` |
|`action` |string |`create`, `update`, `pause`, `resume`, `clear`, `complete`, `blocked`, `budget_limited`, and others |
|`objective` |string |Objective description (provided when the user creates or modifies it) |
|`token_budget` |integer |Token budget (provided when set by the user) |
|`synthetic` |boolean |For platform\-generated events, this field is `true`; events from the model calling `update_goal` itself do not include this field. |

Content of **`agent.tool_result`** `content[0].text`:

```json
{
  "goal": {
    "state_version": 1,
    "goal_id": "goal-...",
    "objective_revision": 1,
    "objective": "Complete the login compatibility refactor and pass the tests",
    "status": "active",
    "token_budget": 80000,
    "tokens_used": 1234,
    "time_used_seconds": 56,
    "created_at": 1760000000,
    "updated_at": 1760000056,
    "result_summary": null,
    "evidence_refs": [],
    "awaiting_plan_confirmation": false
  },
  "remaining_tokens": 78766
}
```

|Parameter |Type |Description |
|---|---|---|
|`goal` |Object or null |The updated goal; `null` if there is no goal. |
|`goal.state_version` |integer |Goal state version, incremented on each change. |
|`goal.goal_id` |string |Unique goal identifier |
|`goal.objective_revision` |integer |Goal description revision version, incremented when `objective` is modified. |
|`goal.objective` |string |Goal description |
|`goal.status` |string |Goal status |
|`goal.token_budget` |Integer or null |Token budget; `null` if there is no budget. |
|`goal.tokens_used` |integer |Number of tokens used |
|`goal.time_used_seconds` |integer |Elapsed time (seconds) |
|`goal.created_at` |integer |Creation time (Unix seconds) |
|`goal.updated_at` |integer |Most recent change time (Unix seconds) |
|`goal.result_summary` |String or null |Result summary provided when the model marks the goal as complete or blocked |
|`goal.evidence_refs` |array |List of evidence references cited when the model marks the goal as complete or blocked |
|`goal.awaiting_plan_confirmation` |boolean |Reserved parameter, currently always `false`. |
|`remaining_tokens` |Integer or null |Remaining budget; `null` if there is no goal or no budget. |

**Source and action mapping**:

|**source** |**action** |When emitted |
|---|---|---|
|`user` |`create` / `update` / `pause` / `resume` / `clear` |After the user's goal XML instruction is processed, an additional pair is emitted before the response. |
|`model` |`complete` / `blocked` |The model calls `update_goal`; action is the status provided by the model. |
|`model` |`create` |An additional pair is emitted after the model successfully calls `create_goal`. |
|`system` |`pause` |The runtime pauses the goal (for example, when the user interrupts or when a round fails after retries are exhausted). |
|`system` |`budget_limited` |The runtime automatically updates the status when the budget is exhausted. |
|`system` |`usage` |An additional event is emitted when usage changes before the current round ends. |

### Model tools

The following three tools are available only in the main thread. The tools are always registered and are not added or removed based on goal status:

|Tool |Input |Description |
|---|---|---|
|`get_goal` |`{}` |Returns the current goal; `goal` is `null` if there is no goal. |
|`create_goal` |`objective` is required; `token_budget` is optional. |It creates a new goal only when explicitly requested by the user or system; it fails if there is an existing unfinished goal. |
|`update_goal` |`goal_id`, `status` (`complete` or `blocked`), and `result_summary` are required; `evidence_refs` is optional. |Updates are allowed only when the goal is `active` and `goal_id` matches. |

### Budget and continuation

**Budget**:

|Item |Rules |
|---|---|
|Counting method |Model calls in the main thread, child threads, and context compression: `input − cache hits + output` |
|Excluded |Failed requests, rounds in plan mode, and requests when the goal is not `active`. |
|After exhaustion |The status changes to `budget_limited`. In the current round, a finalization prompt is received before the next model call; after finalization is complete, the process stops. |
|Platform limit |The user's `token_budget` cannot exceed the platform limit; if omitted, the platform default is used. |

**Continuation**: When all of the following conditions are met, the next turn starts automatically after a turn ends:

* The goal is `active`.

* The current mode is the default mode (not Plan mode).

* There are no queued user messages.

* There are no pending approvals or custom tool results.

* Child threads and background tasks have all ended.

* The user has not interrupted.

Between continuation rounds, `idle` is emitted before `running`. User messages always take precedence over continuation.

Goal cannot be used with Plan at the same time: You cannot enter Plan when a goal is `active` (returns 409), and you cannot create or resume a goal to `active` in Plan mode (returns 400). Turns in Plan mode do not trigger continuation, nor do they count toward Goal's budget or duration. For full usage of Plan, see [Plan](ma-plan-mode.md).
