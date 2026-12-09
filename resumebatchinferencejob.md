# ResumeBatchInferenceJob - restart batch inference task

`POST https://ark.ap-southeast-1.byteplusapi.com/?Action=ResumeBatchInferenceJob&Version=2024-01-01`

Restarts a batch inference task in the Terminated or Failed state so it can finish processing the remaining requests.

> **Note**

> You can restart only tasks in `Terminated` or `Failed` status. The task resumes from its previous progress and processes the remaining requests. Requests that have already completed successfully are not run again.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* Access Key authentication. Go to the [Access Key management](https://console.byteplus.com/iam/keymanage) page. Obtain an Access Key. This API supports only Access Key authentication.

---

## Request parameters

### Body parameters

**Id** `string` `Required`  |  Task ID

ID of the batch inference task to restart. Get this ID when you create a task with *CreateBatchInferenceJob*, or look it up with *ListBatchInferenceJobs*.

## Response parameters

**Id** `string`  |  Task ID

ID of the batch inference task returned after a successful restart. It matches the *Id* in the request.
