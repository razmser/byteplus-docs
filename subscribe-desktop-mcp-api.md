# Subscribe to desktop MCP events

`GET https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/{sandbox_id}/cua`

Subscribe to the desktop MCP service message stream by using Server\-Sent Events. The established `Mcp-Session-Id` is required.

Events in the SSE stream are MCP JSON\-RPC notifications, such as `notifications/message` (server logs or progress). Other notification types and parameters are subject to the MCP protocol and the capabilities returned by `initialize`; this endpoint does not define an additional event schema.

> **Tip**

* > Use `Last-Event-ID` to resume the subscription after the specified event to avoid duplicate consumption.

* > After the connection closes, you can resubscribe without affecting the sandbox instance.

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

Response type, fixed as `text/event-stream`.

**MCP\-Protocol\-Version** `string` `Required`  |  Protocol version

MCP protocol version.

**Mcp\-Session\-Id** `string` `Required`  |  MCP session ID

The MCP session ID to subscribe to. Obtain it from the Mcp\-Session\-Id response header after the first initialize call.

**Last\-Event\-ID** `string`  |  Last event ID

The last received event ID. Resume the subscription after this event.

## Response parameters

This API has no response\-specific parameters. On success the HTTP status is `200` and the response `Result` is an empty object `{}`.
