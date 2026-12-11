# Delete a custom model

`POST https://ark.ap-southeast-1.byteplusapi.com/?Action=DeleteCustomModel&Version=2024-01-01`

Deletes a specified custom model. The deleted custom model cannot be restored. Before deletion, make sure that the custom model is not used by any inference endpoint.

> **Warning**

> Deletion is irreversible. Deleting a custom model also removes its associated training artifacts and version information. You cannot restore them through the API or console. If the custom model is used by an inference endpoint, detach the model or delete the endpoint before deleting the model.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* Access Key authentication. Go to the [Access Key management](https://console.byteplus.com/iam/keymanage) page. Obtain an Access Key. This API supports only Access Key authentication.

---

## Request parameters

### Body parameters

**Id** `string` `Required`  |  Custom model ID

The ID of the custom model to delete. Call *ListCustomModels* to query the custom models under the current account.

**DryRun** `boolean` `Default false`  |  Whether to perform a dry run

Specifies whether to perform a dry run without deleting the custom model.

* `true`: Validates the request parameters and permissions without performing the deletion.

* `false` (default): Performs the deletion.

## Response parameters

This API has no response\-specific parameters. On success the HTTP status is `200` and the response `Result` is an empty object `{}`.
