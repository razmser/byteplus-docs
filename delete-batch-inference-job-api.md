# DeleteBatchInferenceJob

`POST https://ark.ap-southeast-1.byteplusapi.com/?Action=DeleteBatchInferenceJob&Version=2024-01-01`

Deletes the specified batch inference task. You cannot recover the task or its status information after deletion. Proceed with caution.

> **Note**

> Deletion is irreversible. You cannot recover the task or its status information. Confirm that you want to delete the task before proceeding. We recommend that you first use `DryRun` to check the request.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* Access Key authentication. Go to the [Access Key management](https://console.byteplus.com/iam/keymanage) page. Obtain an Access Key. This API supports only Access Key authentication.

---

## Request parameters

### Body parameters

**Id** `string` `Required`  |  Task ID

ID of the batch inference task to delete.

**DryRun** `boolean` `Default false`  |  Dry run

Whether to perform only a dry run. `true` sends a validation request. `false` sends a normal request and deletes the task.

## Response parameters

This API has no response\-specific parameters. On success the HTTP status is `200` and the response `Result` is an empty object `{}`.
