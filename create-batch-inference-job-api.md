# CreateBatchInferenceJob

`POST https://ark.ap-southeast-1.byteplusapi.com/?Action=CreateBatchInferenceJob&Version=2024-01-01`

Creates a batch inference task. To avoid extra inference and charges if a task is accidentally submitted more than once, ModelArk applies idempotency checks when creating tasks. If the user, project name, bucket, and input file name (object key) are all identical, ModelArk keeps only one task active (running or queued). A duplicate submission fails, and the error message includes the existing queued or running task ID for lookup.

> **Note**

> The following constraints apply to batch inference tasks:

* > The input file must be in JSONL format with one request per line. The output contains the model inference results.

* > The input and output buckets must be in the same region and belong to the same account as the task. A supported region is `ap-southeast-1`.

* > For the same user, project, bucket, and input file, the platform keeps only one active task (running or queued). Duplicate submissions return an error that includes the existing task ID.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* Access Key authentication. Go to the [Access Key management](https://console.byteplus.com/iam/keymanage) page. Obtain an Access Key. This API supports only Access Key authentication.

---

## Request parameters

### Body parameters

**InputFileTosLocation** `object` `Required`  |  Input file

TOS location of the batch inference input file. The file must be in JSONL format. A supported bucket region is `ap-southeast-1`.

**BucketName** `string` `Required`  |  TOS bucket name

`InputFileTosLocation.BucketName`

TOS bucket name. In ModelArk on BytePlus, `ap-southeast-1` is a supported TOS bucket region.

**ObjectKey** `string` `Required`  |  Object path

`InputFileTosLocation.ObjectKey`

TOS object path. For input, specify the full object key of the JSONL file. For the output folder, we recommend ending the path with `/`.

**ModelReference** `object` `Required`  |  Model reference

Model selected for the batch inference task. You must specify exactly one of *CustomModelId* (a custom model) and *FoundationModel* (a foundation model).

**CustomModelId** `string`  |  Custom model ID

`ModelReference.CustomModelId`

Custom model ID. Specify exactly one of this field and *FoundationModel*.

**FoundationModel** `object`  |  Foundation model reference

`ModelReference.FoundationModel`

Foundation model reference object. Specify exactly one of this field and *CustomModelId*.

**ModelVersion** `string` `Required`  |  Model version

`ModelReference.FoundationModel.ModelVersion`

Foundation model version, such as `240615`.

**Name** `string` `Required`  |  Model name

`ModelReference.FoundationModel.Name`

Foundation model name, such as `seed-2-0-lite-260428`.

**Name** `string` `Required`  |  Task name

Name that identifies the batch inference task in the console and in query APIs.

**OutputDirTosLocation** `object` `Required`  |  Output folder

TOS folder path for the batch inference results. The output bucket must be in the same region as the input bucket.

**BucketName** `string` `Required`  |  TOS bucket name

`OutputDirTosLocation.BucketName`

TOS bucket name. In ModelArk on BytePlus, `ap-southeast-1` is a supported TOS bucket region.

**ObjectKey** `string` `Required`  |  Object path

`OutputDirTosLocation.ObjectKey`

TOS object path. For input, specify the full object key of the JSONL file. For the output folder, we recommend ending the path with `/`.

**CompletionWindow** `string`  |  Maximum wait time

Maximum time to wait for the batch inference task to finish. If the task has not finished when this time elapses, it terminates automatically. A common value is `1d` (1 day).

**Description** `string`  |  Task description

Description of the batch inference task, which you can use to record its purpose.

**DryRun** `boolean` `Default false`  |  Dry run

Whether to perform only a dry run. `true` checks parameter validity and permissions without creating the task. `false` sends a normal request and creates the task.

**ProjectName** `string` `Default default`  |  Project name

Name of the project that owns the resource. If the resource is outside the default project, specify the correct project name. See [how to find the project name](modelark-faq.md).

**Tags** `object[]`  |  Task tags

Tags attached to the batch inference task. You can use them to group resources and allocate costs.

**Key** `string` `Required`  |  Tag key

`Tags.Key`

Tag key.

**Value** `string` `Required`  |  Tag value

`Tags.Value`

Tag value.

## Response parameters

**Id** `string`  |  Task ID

ID of the batch inference task returned after successful creation. Use it with an API such as *GetBatchInferenceJob* to check the task status.
