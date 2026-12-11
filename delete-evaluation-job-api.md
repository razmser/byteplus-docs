# Delete an evaluation job

`POST https://ark.ap-southeast-1.byteplusapi.com/?Action=DeleteEvaluationJob&Version=2024-01-01`

Deletes the specified model evaluation job. A deleted job cannot be recovered. Before deleting the job, make sure that it has stopped running and that you have reviewed its evaluation results.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* Access Key authentication. Go to the [Access Key management](https://console.byteplus.com/iam/keymanage) page. Obtain an Access Key. This API supports only Access Key authentication.

---

## Request parameters

### Body parameters

**Id** `string` `Required`  |  Evaluation job ID

The ID of the model evaluation job to delete. You can obtain the ID on the evaluation job list page in the console or by calling *ListEvaluationJobs*.

**DryRun** `boolean` `Default false`  |  Precheck only

Specifies whether to perform only a precheck for this request:

* `true`: Validates only the parameters and permissions without deleting the job.

* `false`: Sends a normal request and deletes the evaluation job.

## Response parameters

This API has no response\-specific parameters. On success the HTTP status is `200` and the response `Result` is an empty object `{}`.
