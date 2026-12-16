# Tools & Platform

Integration and tooling: connecting ModelArk to third\-party agents, installing Skills, using the raw API fallback, and updating the CLI.

* `helper` configures model/provider and Harness tools; `+connect` installs ArkCLI Skills;

* `api` is the fallback path for registered actions — use a product command first, and reach for this only when nothing covers the case;

* `update` manually upgrades to the latest stable release; automatic updates are controlled separately by the `update.mode` policy.

## +connect

Install ArkCLI AI Skills for all detected local agents

```Bash
arkcli +connect
```

|Flag |Type |Description |
|---|---|---|
|`--path` |string |Install ArkCLI Skills to a specific local skills directory instead of detected global agent dirs; relative paths resolve from the current working directory |
|`--refresh` |bool |Sync Skills for the current CLI version. Public npm installs use the local platform package and repair missing or damaged files from npm. |
|`--remove-conflicting` |bool |Explicitly remove third\-party Seedance/Seedream generation Skills that otherwise hijack +gen routing. Only the two exact conflict names are matched, never a prefix. +connect keeps all third\-party Skills by default; confirm the exact names shown in command output before removal |
|`--keep-conflicting` |bool |Deprecated compatibility no\-op; third\-party Skills are kept by default. If combined with \-\-remove\-conflicting, the Skills are still kept |

### +connect list

List supported AI agents and detection status

```Bash
arkcli +connect list
```

### +connect uninstall

Uninstall ArkCLI AI Skills from detected local agents

```Bash
arkcli +connect uninstall
```

|Flag |Type |Description |
|---|---|---|
|`--path` |string |Uninstall ArkCLI Skills only from a specific local skills directory instead of detected global agent dirs; relative paths resolve from the current working directory |
|`--purge-prefix` |bool |Destructively remove every ark\-/arkcli\- prefixed directory or symlink, including entries not managed by ArkCLI |

## api

Raw API explorer for registered actions

```Bash
arkcli api [registered-action]
```

|Flag |Type |Description |
|---|---|---|
|`--dry-run` |bool |Preview the client execution plan without network requests or side effects |
|`--list` |bool |List all registered API actions |
|`--params` |string |JSON request payload |

## helper

Interactive wizard: configure local AI agents for a Platform Endpoint or supported Plan

```Bash
arkcli helper
```

### helper configure

Configure one harness non\-interactively for a Platform Endpoint, supported Plan, or custom endpoint

```Bash
arkcli helper configure <harness>
```

|Flag |Type |Description |
|---|---|---|
|`--profile` |string |Target Platform / Plan profile (default: currently active profile) |
|`--model` |string |Plan ModelName in profile mode. Default order: direct model matching the current route; ark\-code\-latest when routes exist but none matches; first direct model when no routes exist. Required for a custom endpoint; unavailable for Platform |
|`--endpoint` |string |Verified Platform text Endpoint ID (required only for a Platform profile) |
|`--codex-config-scope` |string |(Codex only) Config scope: profile (default, writes ~/.codex/arkcli.config.toml) \| global (writes ~/.codex/config.toml) |
|`--codex-profile` |string |(Codex profile mode only) Codex profile name; default: arkcli |
|`--dsh-config-scope` |string |(DSH only) config scope: home (default, writes $DSH_HOME/cordis.patch.yml) \| profile (writes $DSH_HOME/profiles//cordis.patch.yml; requires \-\-dsh\-profile) |
|`--dsh-profile` |string |(DSH only) DSH profile name for profile scope |

### Custom endpoint / BYOK

All products support configuring a Harness with model/provider settings through a custom endpoint. This mode does not need a Platform / Plan profile and cannot be combined with \-\-profile, \-\-endpoint, or Agent Plan tool flags. \-\-base\-url, \-\-api\-key, and \-\-model are required together. Restart the target Harness after configuration; a successful write does not verify runtime acceptance.

```Bash
arkcli helper params claude-code
arkcli helper configure claude-code \
  --base-url https://gateway.example.com/v1 \
  --api-key @./gateway.key \
  --model my-model
```

|Flag |Type |Description |
|---|---|---|
|`--base-url` |string |Custom Harness API base URL; required for custom mode. Claude Desktop connects directly without a local gateway |
|`--api-key` |string |Custom key as a literal, @file, or \- for stdin; required for custom mode |
|`--model` |string |Default model ID; required for custom mode |
|`--custom-config` |string |Native Harness provider/models/settings JSON, inline or @file; stdin is reserved for \-\-api\-key |
|`--provider-route` |string |Provider route ID written into the Harness (default: arkcli\-custom) |
|`--profile-name` |string |Display name for the Claude Desktop gateway profile (default: ArkCLI) |
|`--model-option` |string_slice |Repeat native model PATH[:TYPE]=VALUE; optional MODEL:: prefix; PATH[]=VALUE appends an array item |
|`--max-input-tokens` |string_slice |Repeat MODEL=CONTEXT:INPUT:OUTPUT to set model capacity budgets; used only for internal budgets and never written directly to native fields, except for WorkBuddy's native int64 parameter of the same name |
|`--provider-option` |string_slice |Repeat native provider PATH[:TYPE]=VALUE, for example options.headers.X\-Tenant=team |
|`--setting-option` |string_slice |Repeat native settings PATH[:TYPE]=VALUE; supports string/int/bool/number/json types |
|`--disable-native-websearch` |bool |Claude Code, Codex, and DeepSeek Harness only: disable native WebSearch; reset restores the ArkCLI\-managed switch from its ledger |
|`--additional-model` |string_slice |Repeat to add another model ID; set its fields with \-\-model\-option MODEL::PATH=VALUE |
|`--allow-insecure-http` |bool |Allow a custom HTTP base URL outside loopback |
|`--claude-profile` |string |Claude Code only: cli (default) \| desktop \| all; with all, place native options under custom\-config.profiles.cli or .desktop |

ArkCLI owns the native fields controlled by `--disable-native-websearch`. If `--custom-config` or `--setting-option` also writes to the same managed path, configuration reports a conflict so that reset does not overwrite the other input while restoring the field.

For `--max-input-tokens`, the three values are the total context window, input limit, and output limit. Leave an unknown segment empty, for example `--max-input-tokens deepseek-v4.1-flash=1048576::393216`. The entry participates only in helper's internal capacity and compaction budgets. When `--model-option MODEL::__ark_max_input_tokens:int=N` is also provided, the input limits must match or configuration fails. Discover this entry through `extensions.max-input-tokens` in `helper params <harness>` output. WorkBuddy's flag of the same name is a native int64 field; use `helper params workbuddy` for its contract.

`--client` is a hidden compatibility alias for \-\-claude\-profile; conflicting values are rejected. Cursor is a special case: it supports only local model selection with \-\-model, not BYOK, \-\-base\-url, \-\-api\-key, or \-\-custom\-config. Use helper paramsfor each Harness's parameters, types, choices, and required fields.

### Reasoning effort

For WorkBuddy, explicitly passing \-\-default\-effort (or \-\-model\-option::reasoning.defaultEffort=...) overrides the saved effort; omitting it preserves an existing preference supported by the model. For Hermes and Grok, \-\-default\-effort updates the global reasoning effort; changing only the model or omitting the flag preserves the current global value. Use helper paramsto confirm the extensions exposed by the current version.

### helper list

List supported AI agents with their installation status and config paths

```Bash
arkcli helper list
```

### helper params

Read the local parameter contract for one Harness, including the base\-url/api\-key/model fields required for custom endpoints, Harness\-specific native parameters, configuration scopes, and reasoning\-effort extensions. This command does not read account data or write files.

```Bash
arkcli helper params <harness>
arkcli helper params claude-code --claude-profile desktop
```

|Flag |Type |Description |
|---|---|---|
|`--claude-profile` |string |Claude Code only: cli (default) \| desktop \| all; selects the client contract to inspect |
|`--client` |string |Hidden compatibility alias for \-\-claude\-profile |

### helper status

Read\-only installation, configuration, file\-permission, and MCP status for one Harness. Output also covers model and native WebSearch support and configuration paths. It does not read account data, write files, or trigger installation.

```Bash
arkcli helper status <harness>
arkcli helper status claude-code --claude-profile all
```

|Flag |Type |Description |
|---|---|---|
|`--claude-profile` |string |Claude Code only: cli (default) \| desktop \| all |
|`--client` |string |Hidden compatibility alias for \-\-claude\-profile |
|`--codex-config-scope` |string |Codex only: profile (default) \| global; when set, inspect only the selected file |
|`--codex-profile` |string |Codex profile mode only: Codex profile name (default: arkcli) |
|`--dsh-config-scope` |string |DSH only: home \| profile; when set, inspect only the selected file |
|`--dsh-profile` |string |DSH only: profile name; when used alone, inspect profile scope |

### helper reset

Remove configuration injected by ArkCLI for a harness while preserving other user settings

```Bash
arkcli helper reset <claude-code|codex|deepseek-harness|pi|opencode|openclaw|hermes|trae|zcode|kimi-code|cursor|grok|workbuddy>
```

|Flag |Type |Description |
|---|---|---|
|`--claude-profile` |string |Claude Code only: reset requires an explicit cli \| desktop \| all selection |
|`--client` |string |Hidden compatibility alias for \-\-claude\-profile |
|`--model-only` |bool |Roll back the model/provider configuration written by ArkCLI and restore the ArkCLI\-managed native WebSearch switch; retain MCP and strong routing |
|`--require-custom-ownership` |bool |Claude Code CLI with explicit \-\-claude\-profile cli only: restore recorded custom changes; succeed without changes when history is unavailable |
|`--codex-config-scope` |string |(Codex only) Removal scope: profile (default, ~/.codex/arkcli.config.toml) \| global (~/.codex/config.toml) |
|`--codex-profile` |string |(Codex profile mode only) Codex profile name; default: arkcli |
|`--dsh-config-scope` |string |(DSH only) config scope: home (default, writes $DSH_HOME/cordis.patch.yml) \| profile (writes $DSH_HOME/profiles//cordis.patch.yml; requires \-\-dsh\-profile) |
|`--dsh-profile` |string |(DSH only) DSH profile name for profile scope |

```Bash
# Partial reset: roll back model/provider and restore the ArkCLI-managed native WebSearch switch; retain MCP and strong routing
arkcli helper reset claude-code --claude-profile cli --model-only
```

Ark Connector defaults to model\-only reset. Explicitly pass `--model-only=false` to request a full reset.

\-\-model\-only and \-\-require\-custom\-ownership are independent: the former limits the reset scope, while the latter restricts cleanup to recorded custom ownership for Claude Code CLI.

## update

Upgrade ArkCLI to the latest stable release

```Bash
arkcli update
```

This command performs an explicit manual upgrade. Automatic updates use a separate policy: `arkcli config set update.mode automatic` allows a supported stable installation to apply a stable patch in the background after an eligible regular command succeeds; `arkcli config set update.mode disabled` disables automatic apply. BytePlus supports automatic staged apply only when update.mode=automatic and the installation and version meet the policy requirements.

|Flag |Type |Description |
|---|---|---|
|`--check` |bool |Only check for a new version; do not upgrade |
|`--refresh` |bool |With \-\-check: force a live registry query (default reads the local cache) |
|`--yes` |bool |Skip the interactive confirmation and upgrade directly |
