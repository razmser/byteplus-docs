# Plan

Plan lets an agent research and produce a plan first, then implement it only after the user confirms it, preventing changes in the wrong direction from the start.

## When to use Plan

Tasks that require careful thinking before taking action are a good fit for Plan:

* **Architecture refactoring and API migration**: These have a large impact, so you need to understand the current state before deciding on an approach.

* **Comparing multiple options**: Let the agent research several feasible paths first, then choose after it presents the trade\-offs.

* **Changes that require review**: Have someone review the plan and confirm the scope before execution.

Key differences between Plan and the other two approaches:

|Approach |Behavior |
|---|---|
|Normal conversation |The agent talks and acts at the same time, making changes directly. |
|**Plan mode** |It only researches and does not take action, producing a plan for human confirmation. |
|Goal |It continues executing until completion and automatically keeps running without stopping. |

## Prerequisites

Before you start, you need:

* A preset policy with `ArkAgentDevAccess` or higher permissions. When permissions are isolated by project, you need `ArkGlobalInitAccess` and project\-level `ArkAgentDevAccess`. For details, see [Use IAM to manage permissions](use-iam-to-manage-permissions.md).

* An API key. Configure it as the `ARK_API_KEY` environment variable. For details, see [API key management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey). Sub\-accounts with only the `ArkAgentDevAccess` permission cannot create API keys or view API keys in plaintext. If you use this type of account, contact the account administrator to obtain an available API key.

* An agent. For details, see [Define an agent](define-agent.md).

* An environment. For details, see [Configure cloud environments](configure-cloud-environment.md).

For details about the base URL and authentication method used in the examples in this section, see [Base URL and authentication](base-url-and-authentication.md).

## Understand Plan

### Two stages

Plan mode splits work into two stages:

1. **Plan first**: The agent reads code, searches for information, analyzes the current state, and outputs a complete plan in the `<proposed_plan>` tag.

2. **Implement after confirmation**: After the plan is submitted, the agent waits for confirmation. After the user confirms it, the agent switches back to default mode and executes according to the plan.

If more information is needed during the planning stage, the agent asks directly in its reply and ends the current turn. The user can answer with a normal message. Similarly, sending a normal message also lets the agent continue discussing or modifying the plan. None of these actions count as confirmation to implement.

### Read\-only is constrained by the prompt instead of the sandbox.

The "read\-only" behavior in Plan mode is enforced by prompts. It is **not a hard constraint**. In theory, the model can still call tools that write files, execute commands, and so on. Do not treat Plan mode as a security boundary. It only makes the agent work in a "plan first, implement later" way.

## Use Plan

### Switch modes

Send the `<plan_mode>` XML instruction through `user.message`. The instruction must be the only content in the entire message:

|Action |XML |Description |
|---|---|---|
|Enter only |`<plan_mode action="enter"/>` |Switches to Plan mode without invoking the model. |
|Enter and plan |`<plan_mode action="enter"><objective>Research the login module and propose a refactoring plan</objective></plan_mode>` |Switches to Plan mode and starts a planning turn with `objective`. |
|Exit only |`<plan_mode action="exit"/>` |Switches back to default mode without implementing the plan. |
|Confirm and implement |`<plan_mode action="exit"><objective>Implement based on the confirmed content: Keep the legacy API and complete compatibility tests</objective></plan_mode>` |Switches back to default mode and starts an implementation turn with `objective`. |

`exit` can also include an optional `goal_id` attribute: If provided, it must be equal to the current goal's `goal_id`; otherwise, a 400 is returned. It is not involved in any other logic.

> **Tip**

> Mode switching is accepted only when the session is completely idle (no running turns, no queued messages, and no pending approvals). You cannot enter Plan when there is an `active` goal. Pause the goal or interrupt it first.

> If you send a normal message in Plan mode, the agent continues discussing or modifying the plan in planning mode. This does not count as confirmation to implement.

**Switch event**: After entering Plan mode, the server returns an `agent.message` whose body is fixed as `Plan mode on.`; when exiting, the body is fixed as `Default mode on.`. The client identifies the current mode using the exact text of these two messages.

**cURL — Enter and plan**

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
            "text": "<plan_mode action=\"enter\"><objective>Research the login module and provide an implementation plan that keeps the legacy API and adds phone-number login</objective></plan_mode>"
          }
        ]
      }
    ]
  }'
```

### Plan output

In Plan mode, the agent writes the plan body inside the `<proposed_plan>…</proposed_plan>` tag. The server splits it into a separate `agent.message` (with the tag retained in the body), and the remaining text becomes another `agent.message`.

The client identifies the plan by the `<proposed_plan>` tag and displays the "Confirm and implement" entry point. When confirming, send `<plan_mode action="exit"><objective>…</objective></plan_mode>` and specify the implementation scope.

```json
{
  "type": "agent.message",
  "content": [
    {
      "type": "text",
      "text": "<proposed_plan>\nLogin refactoring implementation plan\n\n1. Keep the legacy API POST /api/v1/login\n2. Add phone-number login POST /api/v2/login/phone\n3. Complete compatibility tests for legacy clients\n4. Provide rollout and rollback steps\n</proposed_plan>"
    }
  ]
}
```

**cURL — Confirm and implement**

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
            "text": "<plan_mode action=\"exit\"><objective>Implement based on the confirmed content: Keep the legacy API and complete compatibility tests</objective></plan_mode>"
          }
        ]
      }
    ]
  }'
```

### Model tools

The following two tools are registered in the main thread, but `update_plan` is available only in default mode:

|Tool |Input |Description |
|---|---|---|
|`get_plan` |`{}` |Returns the current `mode`, `mode_version`, `plan_revision`, `explanation`, `plan`, and `latest_proposed_plan`. |
|`update_plan` |`plan`: full step list `[{step, status}]`; `explanation` is optional. |Replaces the entire list. `status` can be `pending`, `in_progress`, or `completed`, with at most one step as `in_progress` at a time. Returns an error when called in Plan mode. |

Response example of `get_plan`:

```json
{
  "mode": "default",
  "mode_version": 2,
  "plan_revision": 3,
  "explanation": "The API refactoring is complete, and compatibility tests are being added",
  "plan": [
    { "step": "Keep the legacy login API", "status": "completed" },
    { "step": "Complete compatibility tests", "status": "in_progress" }
  ],
  "latest_proposed_plan": "Login refactoring implementation plan\n\n1. ……"
}
```

> `latest_proposed_plan` is the original plan confirmed by the user. Even if context compression has occurred, the model can still read it back through `get_plan`, ensuring that no confirmed content is missed during implementation.

Plan cannot be used with Goal at the same time: You cannot enter Plan when a goal is `active` (returns 409), and you cannot create or resume a goal to `active` in Plan mode (returns 400). Turns in Plan mode do not trigger Goal continuation, nor do they count toward Goal's budget or duration. For full usage of Goal, see [Goal](goal.md).
