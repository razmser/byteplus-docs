# Get a sandbox terminal

`POST https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/{id}/terminal`

Get a temporary WebSocket connection URL for a running sandbox instance. Accessing the terminal does not resume a paused instance or renew it. The return value contains a one\-time access credential. Do not log or cache it.

> **Tip**

* > The terminal URL contains temporary credentials and should not be hard\-coded or stored persistently. Retrieve it again before each use.

* > You can get a terminal only for running instances.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Path parameters

**id** `string` `Required`  |  Sandbox instance ID

Sandbox instance ID starting with `sbi-`.

## Response parameters

**url** `string`  |  Terminal URL

Temporary terminal WebSocket connection URL. It contains access credentials and should not be stored persistently.
