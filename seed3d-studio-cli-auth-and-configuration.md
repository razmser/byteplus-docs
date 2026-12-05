# Authentication and configuration

Studio commands use BytePlus SSO login. After `auth login`, the CLI automatically obtains the temporary session required to call Studio. You do not need to manually configure a cookie, API key, EP, project ID, or conversation ID. Your account must have allowlisted access to Seed3D Studio.

Authentication state is stored separately in `~/.s3dcli` and is not shared with other CLIs. s3dcli has no `config` or `profile` command.

## Sites

s3dcli connects to Volcengine (`cn`) by default. When using a BytePlus account, specify `--site byteplus` for each command, or set the environment variable in your current terminal:

```Bash
export S3D_SITE=byteplus
s3dcli auth login
s3dcli auth verify
```

|Site |Login account |Studio |Default TOS region |
|---|---|---|---|
|`cn` (default) |Volcengine |`https://ark.volcengine.com/seed3dstudio` |`cn-beijing` |
|`byteplus` |BytePlus |`https://ai.byteplus.com/ark/seed3dstudio` |`ap-southeast-1` |

`--site` is available for all commands and takes precedence over `S3D_SITE`. Login credentials for the two sites are stored separately and do not affect each other. Login, logout, and verification apply only to the selected site.

## auth login

Log in to your BytePlus account and save credentials locally for subsequent Studio calls and TOS uploads.

```Bash
s3dcli auth login
```

By default, this opens a browser for SSO. The callback listens on local `127.0.0.1` and waits for up to 5 minutes. Press Ctrl\-C to cancel. If the browser does not open automatically, manually open the authorization link displayed in the terminal.

|Parameter |Type |Description |
|---|---|---|
|`--no-browser` |boolean |Defaults to `false`. Does not open the browser automatically and starts a two\-step authorization flow |
|`--code` |string |Submits the complete encoded authorization response provided by the browser; requires `--no-browser` |

For remote terminals or environments without a browser, use two\-step authorization:

1. Start authorization:

   ```Bash
   s3dcli auth login --no-browser
   ```

   Open the returned `authorization_url` in an available browser. After logging in, copy the encoded authorization response provided by the page.

2. Submit the authorization response on the same machine and under the same operating system user that started authorization:

   ```Bash
   s3dcli auth login --no-browser --code <RESPONSE_FROM_BROWSER>
   ```

   Replace `<RESPONSE_FROM_BROWSER>` with the actual response. The two\-step authorization session is valid for 10 minutes. If it expires, start again. The login result includes `logged_in`, account information, and credential expiration time. After logging in successfully, use `auth verify` to verify platform access.

## auth status

View local login status without making network requests or refreshing credentials.

```Bash
s3dcli auth status
```

Main result fields:

|Field |Meaning |
|---|---|
|`configured` / `logged_in` |Whether complete login credentials exist locally; does not mean that the server has confirmed access permissions |
|`state` |`not_configured`, `configured`, or `expired` |
|`expired` / `expires_at` |Whether cached credentials have expired and their expiration time; some fields may be omitted when not logged in |
|`verified` |This command does not verify online, so the value is `false` |
|`environment` / `endpoint` |The currently connected Studio platform and its address |
|`next_action` |The recommended next action |

When you run a command that requires authentication, the CLI refreshes credentials as needed. If you see `expired`, try `auth verify` first. Log in again if the refresh fails.

## auth verify

Verify online whether the current SSO identity can access Studio, and check the session and CSRF validation required for platform read\-only requests.

```Bash
s3dcli auth verify
```

A successful result includes `verified: true`, `csrf_verified: true`, `account_id`, `user_id`, `environment`, and `endpoint`. This command does not create generation tasks, upload resources, or activate models. It verifies platform access. Use `models list` to check whether models are available.

## auth logout

Delete local credentials and incomplete two\-step authorization sessions.

```Bash
s3dcli auth logout
```

Returns `logged_in: false` on success. This command does not log out the account in the browser or revoke server\-side sessions. To switch accounts, select the intended account during the next browser authorization.

## Local state

Login credentials are stored as plaintext JSON in `~/.s3dcli` (under its `byteplus` subdirectory for the BytePlus site). Directory permissions are `0700`, and credential file permissions are `0600`. Do not share this directory or browser authorization responses. The CLI automatically obtains temporary Studio sessions; you do not need to copy browser cookies.

Recovery state for `+text-to-3d` is also stored under this directory. For details, see [Text-to-3D](seed3d-studio-cli-generation-and-assets.md).

## help / \-\-help

View the commands and parameters supported by the installed version. Login is not required.

```Bash
s3dcli help
s3dcli help image submit
s3dcli image submit --help
s3dcli simready task list --help
```

`help [COMMAND...]` is equivalent to the corresponding command's `--help`.

## version / \-\-version

View the current CLI version. Login is not required.

```Bash
s3dcli version
s3dcli --version
```

`version` returns JSON with the version in `result.version`. `--version` outputs a short version string.
