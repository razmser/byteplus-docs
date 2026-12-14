# Call desktop MCP

`POST https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/{sandbox_id}/cua`

Streamable HTTP transport endpoint. Send JSON\-RPC messages to the desktop MCP service; the tool list and parameter schema are obtained through MCP `tools/list`, and supported tools vary by image.

> **Tip**

* > The first request returns the `Mcp-Session-Id` response header, and subsequent requests must include this header.

* > The request body is an MCP JSON\-RPC message with `Content-Type: application/json`.

* > `Accept` must declare both `application/json` and `text/event-stream`.

* > Closing the session does not affect the sandbox instance.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Path parameters

**sandbox_id** `string` `Required`  |  Sandbox instance ID

Sandbox instance ID starting with `sbi-`.

### Header parameters

> Passed in HTTP request headers.

**Accept** `string` `Required`  |  Response type

Response type. You must declare both `application/json` and `text/event-stream`.

**MCP\-Protocol\-Version** `string`  |  Protocol version

MCP protocol version. After the session is established, include the version returned by the server.

**Mcp\-Session\-Id** `string`  |  MCP session ID

The MCP session ID to subscribe to. Obtain it from the Mcp\-Session\-Id response header after the first initialize call. It is not required for the first request. For subsequent requests, use the value returned by the server.

## Response parameters

This API has no response\-specific parameters. On success the HTTP status is `200` and the response `Result` is an empty object `{}`.
