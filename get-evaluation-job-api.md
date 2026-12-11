# Get an evaluation job

`POST https://ark.ap-southeast-1.byteplusapi.com/?Action=GetEvaluationJob&Version=2024-01-01`

Gets details about the specified model evaluation job, including its name, status, associated model, and evaluation result storage location.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* Access Key authentication. Go to the [Access Key management](https://console.byteplus.com/iam/keymanage) page. Obtain an Access Key. This API supports only Access Key authentication.

---

## Request parameters

### Body parameters

**Id** `string` `Required`  |  Evaluation job ID

The ID of the model evaluation job. You can obtain the ID on the evaluation job list page in the console or by calling *ListEvaluationJobs*.

## Response parameters

**BatchInferenceJobId** `string`  |  Batch inference job ID

The ID of the associated batch inference job. This parameter is returned only when *InferenceType* is `BatchInference`.

**CreateTime** `string`  |  Creation time

The creation time of the model evaluation job in RFC 3339 format.

**Description** `string`  |  Job description

The description of the model evaluation job.

**EndpointId** `string`  |  Endpoint ID

The ID of the Endpoint associated with the evaluation job, if an Endpoint is used to specify the evaluation target.

**Id** `string`  |  Evaluation job ID

The model evaluation job ID.

**InferenceType** `string`  |  Inference type

The inference type:

* `BatchInference`: Batch inference.

* `ChatInference`: Online inference.

**ModelReference** `object`  |  Evaluation target

The reference information of the evaluation target (model), including a base model or custom model reference.

**CustomModelId** `string`  |  Custom model ID

`ModelReference.CustomModelId`

The ID of the custom model.

**FoundationModel** `object`  |  Base model

`ModelReference.FoundationModel`

A base model reference.

**ModelVersion** `string`  |  Base model version

`ModelReference.FoundationModel.ModelVersion`

The version number of the base model.

**Name** `string`  |  Base model name

`ModelReference.FoundationModel.Name`

The name of the base model.

**Name** `string`  |  Job name

The name of the model evaluation job.

**ProjectName** `string`  |  Project

The name of the project the resource belongs to. If the resource is outside the default project, specify its actual project name.

**ResultTosLocation** `object`  |  Evaluation result TOS location

The TOS storage location of the evaluation results after the job succeeds.

**BucketName** `string`  |  TOS bucket name

`ResultTosLocation.BucketName`

The TOS bucket name.

> **Note**

> Use TOS buckets in Johor (`ap-southeast-1`).

**ObjectKey** `string`  |  TOS object path

`ResultTosLocation.ObjectKey`

The TOS object path (Object Key).

**Status** `object`  |  Job status

Status metadata for the model evaluation job, including its current status, status update time, and additional details.

> **Note**

> A model evaluation job typically transitions from `Queued` (queued) to `Running` (running), then to `Succeeded` (completed), `Failed` (failed), or `Terminated` (stopped). A stopped or failed job cannot be resumed. Create a new job to run the evaluation again.

**Phase** `string`  |  Job status

`Status.Phase`

The current status phase of the evaluation job. Common values include `Queued`, `Running`, `Succeeded`, `Failed`, and `Terminated`.

**PhaseTime** `string`  |  Status update time

`Status.PhaseTime`

The most recent time when the job entered its current status, in RFC 3339 format.

**Message** `string`  |  Status details

`Status.Message`

Additional status details. When the job is in the `Failed` status, this parameter typically contains the failure reason.

**Tags** `object[]`  |  Job tags

The list of tags bound to the model evaluation job.

**Key** `string`  |  Tag key

`Tags.Key`

The tag key.

**Value** `string`  |  Tag value

`Tags.Value`

The tag value.

**UpdateTime** `string`  |  Update time

The most recent update time of the model evaluation job in RFC 3339 format.
