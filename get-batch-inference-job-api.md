# GetBatchInferenceJob

`POST https://ark.ap-southeast-1.byteplusapi.com/?Action=GetBatchInferenceJob&Version=2024-01-01`

Retrieves details of a batch inference task, including its status, model reference, and request counts.

> **Note**

> Task status transitions: `Queued` → `Initializing` → `Running` → `Completed`. A running task can move to `Terminating` and then `Terminated` through *StopBatchInferenceJob*. If the task fails, it enters `Failed`. You can restart a task in `Terminated` or `Failed` status through *ResumeBatchInferenceJob*.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* Access Key authentication. Go to the [Access Key management](https://console.byteplus.com/iam/keymanage) page. Obtain an Access Key. This API supports only Access Key authentication.

---

## Request parameters

### Body parameters

**Id** `string` `Required`  |  Task ID

Batch inference task ID.

## Response parameters

**CompletionWindow** `string`  |  Maximum wait time

Maximum wait time for the batch inference task.

**CreateTime** `string`  |  Creation time

Time when the batch inference task was created, in RFC 3339 format.

**Description** `string`  |  Task description

Batch inference task description.

**ErrorFileTosLocation** `object`  |  Error information file

TOS location where error information generated during task execution is written.

**BucketName** `string`  |  TOS bucket name

`ErrorFileTosLocation.BucketName`

TOS bucket name. In ModelArk on BytePlus, `ap-southeast-1` is a supported TOS bucket region.

**ObjectKey** `string`  |  Object path

`ErrorFileTosLocation.ObjectKey`

TOS object path. For input, specify the full object key of the JSONL file. For the output folder, we recommend ending the path with `/`.

**ExpireTime** `string`  |  Expiration time

Time when the batch inference task expires, in RFC 3339 format.

**Id** `string`  |  Task ID

Unique ID of the batch inference task.

**InputFileTosLocation** `object`  |  Input file

TOS location of the batch inference input file.

**BucketName** `string`  |  TOS bucket name

`InputFileTosLocation.BucketName`

TOS bucket name. In ModelArk on BytePlus, `ap-southeast-1` is a supported TOS bucket region.

**ObjectKey** `string`  |  Object path

`InputFileTosLocation.ObjectKey`

TOS object path. For input, specify the full object key of the JSONL file. For the output folder, we recommend ending the path with `/`.

**ModelReference** `object`  |  Model reference

Model selected for the batch inference task.

**CustomModelId** `string`  |  Custom model ID

`ModelReference.CustomModelId`

Custom model ID. Specify exactly one of this field and *FoundationModel*.

**FoundationModel** `object`  |  Foundation model reference

`ModelReference.FoundationModel`

Foundation model reference object. Specify exactly one of this field and *CustomModelId*.

**ModelVersion** `string`  |  Model version

`ModelReference.FoundationModel.ModelVersion`

Foundation model version, such as `240615`.

**Name** `string`  |  Model name

`ModelReference.FoundationModel.Name`

Foundation model name, such as `seed-2-0-lite-260428`.

**Name** `string`  |  Task name

Batch inference task name.

**OutputDirTosLocation** `object`  |  Output folder

TOS folder where the batch inference results are written.

**BucketName** `string`  |  TOS bucket name

`OutputDirTosLocation.BucketName`

TOS bucket name. In ModelArk on BytePlus, `ap-southeast-1` is a supported TOS bucket region.

**ObjectKey** `string`  |  Object path

`OutputDirTosLocation.ObjectKey`

TOS object path. For input, specify the full object key of the JSONL file. For the output folder, we recommend ending the path with `/`.

**ProjectName** `string`  |  Project name

Name of the project that owns the resource. If the resource is outside the default project, specify the actual project name.

**RequestCounts** `object`  |  Request counts

Request counts for the batch inference task.

**Completed** `number`  |  Completed requests

`RequestCounts.Completed`

Number of requests completed successfully.

**Failed** `number`  |  Failed requests

`RequestCounts.Failed`

Number of requests that failed in the batch inference task.

**Total** `number`  |  Total requests

`RequestCounts.Total`

Total number of requests in the batch inference task.

**Status** `object`  |  Task status

Status metadata for the batch inference task.

**Phase** `string`  |  Task status

`Status.Phase`

Current phase of the batch inference task. Possible values:

* `Queued`: The task is waiting to be scheduled, for example because the account has reached its concurrent task limit.

* `Initializing`: The task is initializing.

* `Running`: The task is running.

* `Terminating`: The task is being canceled because it expired, for a system reason, or because it was manually stopped.

* `Terminated`: The task has terminated.

* `Completed`: The task has finished processing all requests.

* `Failed`: The task failed, for example because input file validation failed.

**PhaseTime** `string`  |  Status update time

`Status.PhaseTime`

Time when the current status was last updated, in RFC 3339 format.

**Message** `string`  |  Status description

`Status.Message`

Description of the current status, with details about task progress or the reason for failure.

**Tags** `object[]`  |  Task tags

Tags attached to the batch inference task.

**Key** `string`  |  Tag key

`Tags.Key`

Tag key.

**Value** `string`  |  Tag value

`Tags.Value`

Tag value.

**UpdateTime** `string`  |  Last update time

Time when the batch inference task was last updated, in RFC 3339 format.
