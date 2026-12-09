# StopBatchInferenceJob

`POST https://ark.ap-southeast-1.byteplusapi.com/?Action=StopBatchInferenceJob&Version=2024-01-01`

Stops a running (Running) or queued (Queued) batch inference task before it finishes.

> **Note**

> You can stop only tasks in `Running` or `Queued` status. After you stop a task, it transitions from `Terminating` to `Terminated`. Results for completed requests remain in *OutputDirTosLocation*. Use *ResumeBatchInferenceJob* to restart the task and process the remaining requests.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* Access Key authentication. Go to the [Access Key management](https://console.byteplus.com/iam/keymanage) page. Obtain an Access Key. This API supports only Access Key authentication.

---

## Request parameters

### Body parameters

**Id** `string` `Required`  |  Task ID

ID of the batch inference task to stop. Get this ID when you create a task with *CreateBatchInferenceJob*, or look it up with *ListBatchInferenceJobs*.

**DryRun** `boolean` `Default false`  |  Dry run

Whether to perform only a dry run. `true` checks parameter validity and permissions without stopping the task. `false` sends a normal request and stops the task.

## Response parameters

This API has no response\-specific parameters. On success the HTTP status is `200` and the response `Result` is an empty object `{}`.
