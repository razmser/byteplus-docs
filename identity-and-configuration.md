# Identity & Configuration

Identity and configuration: sign\-in, local config, non\-interactive bootstrap, and the Profile identity context every command runs against.

* `auth` covers SSO sign\-in/out and ARK API keys; `config` covers local profile settings and the `update.mode` policy;

* `profile` bundles `type × region × project × owner_trn × api_keys` as the config source for all commands;

* `resources` resolves endpoints into their authoritative models and modalities, and manages local resource inventories.

## auth

Authentication and credential management: SSO login, status inspection, logout, and ARK API Key generation/selection.

* `auth login` is the interactive entry; use the `--no-browser` two\-phase flow in headless environments (fetch URL, paste back the Base64 code);

* `auth login` signs in with BytePlus SSO and configures the profile;

* Your credentials are managed through the profile; use the `auth`/`profile` commands instead of editing credential storage files directly.

### auth apikey

Fetch and configure an ARK API Key

```Bash
arkcli auth apikey
```

|Flag |Type |Description |
|---|---|---|
|`--key-id` |int64 |Specify the API Key ID to select (for non\-interactive mode) |

### auth apikey create

Create and save an ordinary ARK API Key

```Bash
arkcli auth apikey create
```

|Flag |Type |Description |
|---|---|---|
|`--yes` |bool |Skip the confirmation prompt (non\-interactive mode) |

### auth login

Log in to BytePlus ModelArk with BytePlus SSO.

```Bash
arkcli auth login
```

|Flag |Type |Description |
|---|---|---|
|`--code` |string |No\-browser Phase 2: enter the Base64 authorization code shown in the browser to complete login (for agents/sandboxes) |
|`--no-browser` |bool |No\-browser mode: complete SSO login on any device, then manually paste the authorization code |
|`--yes` |bool |Confirm replacement of local identity profiles when switching identities; required when confirmation is needed in non\-interactive mode |

After an explicit login succeeds, arkcli starts resource synchronization for the bound profiles. Interactive terminals show progress; press Enter to let synchronization continue in the background. Non\-interactive sessions start it in the background.

#### auth login aksk

Log in with BytePlus AK/SK. You can also select AK/SK in the interactive `auth login` menu.

```Bash
arkcli auth login aksk --access-key <access-key> --secret-key <secret-key>
arkcli auth login aksk --access-key <access-key> --secret-key-stdin
```

|Flag |Type |Description |
|---|---|---|
|`--access-key` |string |BytePlus Access Key |
|`--secret-key` |string |BytePlus Secret Key |
|`--secret-key-stdin` |bool |Read the Secret Key from standard input; mutually exclusive with `--secret-key` |
|`--yes` |bool |Confirm replacement of local identity profiles when switching identities |

Provide the Access Key and Secret Key as a pair. Non\-interactive login fails when credentials are missing. Switching an existing identity requires confirmation; use `--yes` in non\-interactive mode.

### auth logout

Remove stored credentials

```Bash
arkcli auth logout
```

|Flag |Type |Description |
|---|---|---|
|`--reset-service-account` |bool |Reserved for products that manage an additional SDK login state |

### auth status

Show current auth status

```Bash
arkcli auth status
```

### auth whoami

Show the current authenticated identity

```Bash
arkcli auth whoami
```

## init\-bp

Initialize BytePlus ModelArk non\-interactively on a cloud development machine, in a sandbox, or in CI with pre\-injected STS credentials. Use this BytePlus\-only command for automated environments, not as a replacement for the recommended interactive first sign\-in.

```Bash
arkcli init-bp
```

The command takes no arguments and does not prompt for input. It creates a platform Profile and selects it by default. The control plane uses STS V4 signing.

|Environment variable |Required |Description |
|---|---|---|
|`BYTEPLUS_INIT_STS_ACCESS_KEY` |Yes |STS Access Key |
|`BYTEPLUS_INIT_STS_SECRET_KEY` |Yes |STS Secret Key |
|`BYTEPLUS_INIT_STS_SESSION_TOKEN` |Yes |STS session token |
|`BYTEPLUS_INIT_API_KEY` |No |API Key; when omitted, Ark CLI attempts to retrieve one through the control plane |
|`BYTEPLUS_INIT_REGION` |No |Region for the initialized Profile |
|`BYTEPLUS_INIT_PROJECT_NAME` |No |Project for the initialized Profile |
|`BYTEPLUS_INIT_STS_EXPIRE` |No |Local credential\-expiry timestamp |
|`BYTEPLUS_INIT_ENV` |No |Control\-plane environment |
|`BYTEPLUS_INIT_ACCOUNT_ID` |No |Assertion\-only account ID; does not override the server\-resolved identity |
|`BYTEPLUS_INIT_TRN` |No |Assertion\-only TRN; does not override the server\-resolved identity |

The command exits with an error if any required STS variable is missing. If `BYTEPLUS_INIT_ACCOUNT_ID` or `BYTEPLUS_INIT_TRN` differs from the STS\-resolved identity, the command fails; correct or remove the assertion and rerun `arkcli init-bp`.

Best\-effort Coding Plan discovery can create additional Coding Plan or Coding Plan Team Profiles while the platform Profile remains the default. Discovery failures produce warnings. If no API Key is injected or retrieved, the platform Profile is still created and control\-plane commands remain available; create or inject an API Key and rerun `arkcli init-bp` before data\-plane calls.

An identity initialized by `init-bp` has no refresh token. After the STS credentials expire, inject a fresh STS triple and rerun `arkcli init-bp`.

## config

Manage local configuration here. Profile creation, inspection, switching, and deletion belong to the `profile` domain.

* Still supported here: `config reset` (wipes all local state, destructive), `config set update.mode automatic|disabled` (update policy), `config set observability.enabled on|off` (observability policy), and `config lang`;

* For profile\-related configuration questions and legacy YAML troubleshooting, see the `profile` domain.

### config lang get

Print the effective persisted UI language

```Bash
arkcli config lang get
```

### config lang set

Persist the global UI language

```Bash
arkcli config lang set <locale>
```

### config lang unset

Remove the persisted UI language and use the build default

```Bash
arkcli config lang unset
```

### config reset

Remove all local config files

```Bash
arkcli config reset
```

### config set

Set an allowlisted global configuration value. The `observability.enabled` key accepts `on|off`, with `true|false` as aliases.

```Bash
arkcli config set <key> <value>
arkcli config set observability.enabled on
```

## profile

A Profile is arkcli's unified identity context between the control plane and data plane: `type × region × project × owner_trn × api_keys` bound as one group, serving as the central config source for every command.

* Common operations: list/show/create/switch/delete/rename, manage API Keys and per\-type default resources inside a profile;

* `profile project` re\-selects the active project after login: it re\-derives the Platform Profile and refreshes Plan Profiles. Profiles with a subscription or seat in the new project are updated (team profiles may be created), while those without one are deleted — no identity swap, no re\-login;

* The first\-login project selector offers a synthetic "all account resources" option (the default), meaning no ProjectName is set and everything is account\-wide.

### profile apikey get

Print the plaintext default API key for a profile (machine\-readable)

```Bash
arkcli profile apikey get
```

|Flag |Type |Description |
|---|---|---|
|`--profile` |string |Profile name (default: active profile) |
|`--plain` |bool |Print only the key itself, without the JSON envelope |
|`--no-verify` |bool |Skip control\-plane validity checking and export the stored key as\-is |

### profile create

Create a new profile (interactive or inline)

```Bash
arkcli profile create
```

|Flag |Type |Description |
|---|---|---|
|`--name` |string |Profile name (default: {type} *{region}* {project}; `inference` for key\-only) |
|`--type` |string |Profile type: platform \| agent\-plan \| agent\-plan\-team \| coding\-plan \| coding\-plan\-team \| agent\-plan\-team\-shared\-pool (full Agent Plan support since arkcli v1.0.66; agent\-plan\-team\-shared\-pool added in arkcli v1.0.64: Agent Plan Team shared package; it must be paired with \-\-default\-api\-key carrying the admin\-distributed pool API key) |
|`--region` |string |Region: `ap-southeast-1` (default) or `eu-west-1`; the control\-plane region and public data\-plane host are derived from this value |
|`--project` |string |Project name (default: default) |
|`--default-api-key` |string |Default API key to bind (optional; non\-interactive key\-only setup reads `ARK_API_KEY` when omitted) |
|`--owner-trn` |string |Owner TRN (optional; usually left empty — arkcli fills it in automatically) |
|`--plan-tier` |string |[personal plan only] Force PlanTier (small\|medium\|large\|max for Agent Plan, lite\|pro for Coding Plan); bypasses automatic subscription detection |
|`--set-default` |bool |Set this profile as default after creation |
|`--no-interactive` |bool |Skip prompts; fail fast on missing required fields |

### profile delete

Delete a profile (must confirm with \-\-yes in non\-interactive mode)

```Bash
arkcli profile delete <profile>
```

|Flag |Type |Description |
|---|---|---|
|`--yes` |bool |Skip interactive confirmation (inline\-friendly) |

### profile apikey list

List the API keys in the current or specified profile (masked)

```Bash
arkcli profile apikey list
```

|Flag |Type |Description |
|---|---|---|
|`--profile` |string |Profile name (default: active) |

### profile apikey refresh

Re\-fetch the API key list from the control plane and update the profile

```Bash
arkcli profile apikey refresh
```

|Flag |Type |Description |
|---|---|---|
|`--profile` |string |Profile name (default: active) |

### profile apikey use

Set default API key by 1\-based index (from `apikey list`) or full key

```Bash
arkcli profile apikey use <index|api-key>
```

|Flag |Type |Description |
|---|---|---|
|`--profile` |string |Profile name (default: active) |

### profile list

List all profiles (active profile marked)

```Bash
arkcli profile list
```

### profile models list

Show the PlanTier and default resources for each modality

```Bash
arkcli profile models list
```

|Flag |Type |Description |
|---|---|---|
|`--profile` |string |Profile name (default: active) |

### profile models refresh

Re\-fetch the model catalog for the current PlanTier and update the default resources: Text.Default for all supported plan types, plus Image.Default and Video.Default for Agent Plan and Agent Plan Team

```Bash
arkcli profile models refresh
```

|Flag |Type |Description |
|---|---|---|
|`--profile` |string |Profile name (default: active) |

### profile project

Re\-select the active project; delete the old platform profile and create a fresh one for the new project. Plan Profiles are updated, created, or removed according to the subscriptions and seats in the new project.

```Bash
arkcli profile project [<project-name>]
```

|Flag |Type |Description |
|---|---|---|
|`--yes` |bool |Skip interactive confirmation (inline\-friendly) |

### profile rename

Set display name for a profile (can contain Chinese characters and spaces)

```Bash
arkcli profile rename <profile> --to <display-name>
```

|Flag |Type |Description |
|---|---|---|
|`--to` |string (required) |Display name (can contain Chinese characters and spaces; empty string clears label) |

### profile set\-default

Set the default resource ID for a modality on the active profile

```Bash
arkcli profile set-default <id>
```

|Flag |Type |Description |
|---|---|---|
|`--profile` |string |Profile name (default: active) |
|`--modality` |string |Modality: text \| image \| video \| audio |
|`--skip-verify` |bool |Skip inline verification (bypass the control\-plane availability check) |

### profile show

Show profile detail (masked secrets, derived base_url)

```Bash
arkcli profile show [profile]
```

|Flag |Type |Description |
|---|---|---|
|`--profile` |string |Profile name (alternative to positional arg) |

### profile use

Switch the active profile used by all subsequent commands

```Bash
arkcli profile use [profile]
```

## resources

Query live resources and resolve endpoints. BytePlus also supports saved resource queries and local model and endpoint inventory management.

* By default, `resources list` and `resources resolve` only read cloud resources and do not write `profile.yaml`;

* `resources list --saved` reads the local inventory. `resources sync` manages local state and writes the local inventory;

* Returned model bindings and modalities are the authoritative reference for Skills and the API Explorer.

### resources list

By default, list resources available to the active profile in real time without using the cache. On BytePlus, use `--saved` to read the local inventory and defaults instead.

```Bash
arkcli resources list
```

|Flag |Type |Description |
|---|---|---|
|`--profile` |string |Profile name (default: active) |
|`--modality` |string |Live modality: text \| image \| video \| audio \| 3d; with `--saved`, `all` and `unknown` are also accepted |
|`--saved` |bool |Read the local inventory and defaults without querying live resources |
|`--include-models` |bool |With `--saved`, include distinct model version observations for the listed resources; cannot be used alone |

### resources sync

Synchronize local model and endpoint inventories for bound profiles without modifying cloud resources. Interactive terminals show progress. An explicit successful login also starts this synchronization; non\-interactive sessions run it in the background.

```Bash
arkcli resources sync
```

On BytePlus, `resources sync` only refreshes local resource snapshots. Credential discovery is handled during login, and this command has no additional product\-specific flags.

### resources resolve

Resolve an endpoint to its bound model, modalities, APIs, and candidate workflows. This command is read\-only and does not write `profile.yaml`.

```Bash
arkcli resources resolve <endpoint-id>
```
