# Model deprecation announcement

As the ModelArk Coding Plan continues to evolve, newer model versions significantly outperform older versions in output quality and inference latency. Therefore, we will gradually deprecate older models.

When a model has a confirmed deprecation plan, we will notify you through SMS, in\-product messages, and other channels. Please stay tuned.

Model availability is subject to what is shown in the console. For the full list, see [Supported models](coding-plan-personal-plan-overview.md#9f209b6d). To switch models in the tool, see [Switch models](https://docs.byteplus.com/en/docs/178/121525#steps-to-switch-models).

# Deprecated models

|Model |Deprecation date |
|---|---|
|GLM\-5.1 |09.23 |
|Kimi\-K2.5 |09.23 |
|GPT\-OSS\-120B |09.23 |
|ByteDance\-Seed\-Code |09.23 |

# Steps to switch models

The following methods apply to text generation models.

## Method 1: Use the latest alias (recommended)

When configuring the model name, we recommend using the latest alias to avoid the impact of old model deprecation:

* ark\-code\-latest: You can select or switch the target model in the console without modifying the tool configuration file.

* glm\-latest, minimax\-latest, kimi\-latest, deepseek\-latest: These aliases use the latest supported model version by default, so you can start using the latest version immediately.

|Latest model |Mapped model |
|---|---|
|ark\-code\-latest |Auto\-selected by console configuration (recommended for BP endpoint) |

> **warning**

> On the BytePlus endpoint, only `ark-code-latest` is routed as a latest alias. Other `*-latest` variants (`glm-latest`, `minimax-latest`, `kimi-latest`, `deepseek-latest`) are not accepted at the coding\-plan endpoint.

## Method 2: Update the configuration file

If your tool is configured with a specific Model Name, update the model information in the configuration file to a currently supported model name before the old model is deprecated. For configuration entry points in different tools, see the following documents:

* Claude Code: [Configure Claude Code](coding-plan-personal-ai-claude-code.md#92b07719)

* OpenClaw: [Configure OpenClaw](coding-plan-personal-ai-openclaw.md#48c0b1ea)

* Codex: [Configure Codex](coding-plan-personal-ai-codex.md#method-1-auto-helper)

* OpenCode: [Configure OpenCode](coding-plan-personal-ai-opencode.md#a17f2e1a)

* TraeCode: [Configure TraeCode](coding-plan-personal-ai-trae.md#e0525cf3)

* Hermes Agent: [Configure Hermes Agent](coding-plan-personal-ai-hermes-agent.md#14207659)

* Other tools: [Other tools](coding-plan-personal-ai-other-tools.md)
