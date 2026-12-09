# UpdateBatchInferenceJob

`POST https://ark.ap-southeast-1.byteplusapi.com/?Action=UpdateBatchInferenceJob&Version=2024-01-01`

Updates the name or description of a batch inference task.

> **Note**

> This API updates only *Name* and *Description*. You cannot change key settings such as the model reference, input and output locations, or maximum wait time after task creation.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* Access Key authentication. Go to the [Access Key management](https://console.byteplus.com/iam/keymanage) page. Obtain an Access Key. This API supports only Access Key authentication.

---

## Request parameters

### Body parameters

**Id** `string` `Required`  |  Task ID

ID of the batch inference task to update.

**Description** `string`  |  Task description

Description of the batch inference task.

**DryRun** `boolean` `Default false`  |  Dry run

Whether to perform only a dry run. `true` sends a validation request. `false` sends a normal request and updates the task.

**Name** `string`  |  Task name

Batch inference task name.

## Response parameters

This API has no response\-specific parameters. On success the HTTP status is `200` and the response `Result` is an empty object `{}`.
