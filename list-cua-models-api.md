# Query the available CUA models

`GET https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/{id}/models`

Query the models currently available to a CUA sandbox instance. Returns each model's reference name, display name, capability toggles, whether additional authorization is required, and the instance's default model reference.

> **Tip**

* > If `model_ref` is omitted, the instance's default model is used for the task. If the instance does not have a default model configured, the platform default model is used.

* > A model with `authorization_required` set to true requires model authorization before it can be used.

* > The list is returned in pages. `next_cursor` is null when there is no more data.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Path parameters

**id** `string` `Required`  |  Sandbox instance ID

Sandbox instance ID starting with `sbi-`.

### Query parameters

> Passed as URL query string.

**cursor** `string`  |  Pagination cursor

Pagination cursor. Obtain it from `next_cursor` in the response for the previous page.

**limit** `integer`  |  Items per page

Number of models returned per page. Valid range: 1 to 128.

**Range**: `[1, 128]`

**usage** `string`  |  Usage filter

Filter models by usage. Currently, only `cua-agent` is supported.

## Response parameters

**catalog_revision** `string`  |  Catalog version

Model catalog version.

**items** `object[]`  |  Model list

List of models on the current page.

**authorization_required** `boolean`  |  Authorization required

`items.authorization_required`

Whether model authorization must be completed before the model can be used.

**capabilities** `object`  |  Capability toggles

`items.capabilities`

Capability toggles. Each key is a capability name, and each value indicates whether it is supported.

**display_name** `string`  |  Display name

`items.display_name`

Model display name.

**model_ref** `string`  |  Model reference

`items.model_ref`

Model reference to enter when configuring an environment or instance.

**default_model_ref** `string`  |  Default model

Default model reference of the instance. This value is null if no default model is configured for the instance.

**next_cursor** `string`  |  Next page cursor

Pagination cursor for the next page. This value is null when there is no more data.
