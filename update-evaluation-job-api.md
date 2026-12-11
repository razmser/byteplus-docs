# Update an evaluation job

`POST https://ark.ap-southeast-1.byteplusapi.com/?Action=UpdateEvaluationJob&Version=2024-01-01`

Updates mutable attributes of the specified model evaluation job, such as its name or description. Only the job name (*Name*) and description (*Description*) can be updated after creation. Other settings, such as the model and evaluation datasets, cannot be modified.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* Access Key authentication. Go to the [Access Key management](https://console.byteplus.com/iam/keymanage) page. Obtain an Access Key. This API supports only Access Key authentication.

---

## Request parameters

### Body parameters

**Id** `string` `Required`  |  Evaluation job ID

The ID of the model evaluation job to update. You can obtain the ID on the evaluation job list page in the console or by calling *ListEvaluationJobs*.

**Description** `string`  |  Job description

The updated description of the model evaluation job.

**DryRun** `boolean` `Default false`  |  Precheck only

Specifies whether to perform only a precheck for this request:

* `true`: Validates only the parameters and permissions without updating the job.

* `false`: Sends a normal request and updates the evaluation job.

**Name** `string`  |  Job name

The updated name of the model evaluation job.

## Response parameters

This API has no response\-specific parameters. On success the HTTP status is `200` and the response `Result` is an empty object `{}`.
