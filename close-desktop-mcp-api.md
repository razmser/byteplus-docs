# Close a desktop MCP session

`DELETE https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/{sandbox_id}/cua`

Close a desktop MCP transport session and release the connection. Closing the session does not affect the sandbox instance.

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

**MCP\-Protocol\-Version** `string` `Required`  |  Protocol version

MCP protocol version.

**Mcp\-Session\-Id** `string` `Required`  |  MCP session ID

The MCP session ID to close.

## Response parameters

**ok** `boolean`  |  Close result

Whether the session has been closed.
