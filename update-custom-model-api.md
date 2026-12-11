# Update a custom model

`POST https://ark.ap-southeast-1.byteplusapi.com/?Action=UpdateCustomModel&Version=2024-01-01`

Updates the name or description of a specified custom model. This API modifies only metadata. It does not change the model version or affect inference endpoints created from the custom model.

> **Note**

> This API updates only metadata such as the custom model name or description. It does not modify training artifacts or versions. To associate a new version or modify other properties, use the corresponding version management API.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* Access Key authentication. Go to the [Access Key management](https://console.byteplus.com/iam/keymanage) page. Obtain an Access Key. This API supports only Access Key authentication.

---

## Request parameters

### Body parameters

**Id** `string` `Required`  |  Custom model ID

The ID of the custom model to update. Call *ListCustomModels* to query the custom models under the current account.

**ClientToken** `string`  |  Idempotency token

A string used to ensure request idempotency. The caller must provide a unique value for each request. Requests that use the same *ClientToken* are performed only once.

**Description** `string`  |  Custom model description

The new description of the custom model. You can use it to describe the model purpose, training data source, or version.

**DryRun** `boolean` `Default false`  |  Whether to perform a dry run

Specifies whether to perform a dry run without updating the custom model.

* `true`: Validates the request parameters and permissions without updating the custom model.

* `false` (default): Performs the update.

**Name** `string`  |  Custom model name

The new name of the custom model, used to identify it in the console and API lists. We recommend using a readable name that conveys its business purpose.

## Response parameters

**Id** `string`  |  Custom model ID

The ID of the updated custom model. This value is the same as *Id* in the request.
