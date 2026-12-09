# ListBatchInferenceJobs

`POST https://ark.ap-southeast-1.byteplusapi.com/?Action=ListBatchInferenceJobs&Version=2024-01-01`

Lists batch inference tasks. Supports filtering by tags, task status, model, and other criteria, as well as pagination and sorting.

> **Note**

> Filter tasks by tags (*TagFilters*) or task attributes (*Filter*), and paginate results with *PageNumber* and *PageSize*. Sort by `CreateTime` or `UpdateTime` in `Asc` or `Desc` order.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* Access Key authentication. Go to the [Access Key management](https://console.byteplus.com/iam/keymanage) page. Obtain an Access Key. This API supports only Access Key authentication.

---

## Request parameters

### Body parameters

**Filter** `object`  |  Attribute filter

Set of conditions for filtering by task attributes.

**CustomModelIds** `string[]`  |  Custom model filter

`Filter.CustomModelIds`

Filters by a list of custom model IDs.

**FoundationModels** `object[]`  |  Foundation model filter

`Filter.FoundationModels`

Filters by foundation model name and version.

**Name** `string` `Required`  |  Model name

`Filter.FoundationModels.Name`

Foundation model name, such as `seed-2-0-lite-260428`.

**ModelVersions** `string[]`  |  Version list

`Filter.FoundationModels.ModelVersions`

List of foundation model versions.

**Ids** `string[]`  |  Task IDs

`Filter.Ids`

IDs of the batch inference tasks to query.

**Name** `string`  |  Fuzzy name match

`Filter.Name`

Finds tasks by fuzzy matching against the batch inference task name.

**Phases** `string[]`  |  Status filter

`Filter.Phases`

Filters by task status. Valid values: `Initializing`, `Queued`, `Running`, `Completed`, `Terminating`, `Terminated`, and `Failed`.

**PageNumber** `integer` `Default 1`  |  Starting page number

Page number for pagination, starting at 1.

**PageSize** `integer` `Default 10`  |  Records per page

Number of records to return per page.

**Range**: `[1, 100]`

**ProjectName** `string` `Default default`  |  Project name

Name of the project that owns the resource. If the resource is outside the default project, specify the actual project name.

**SortBy** `string`  |  Sort field

Field to sort by. Valid values: `CreateTime` and `UpdateTime`.

**SortOrder** `string`  |  Sort order

Sort direction. Valid values: `Asc` (ascending) and `Desc` (descending). Default: `Desc`.

**TagFilters** `object[]`  |  Tag filters

Filters by tags attached to the task.

**Key** `string` `Required`  |  Tag key

`TagFilters.Key`

Tag key. Required.

**Values** `string[]`  |  Tag values

`TagFilters.Values`

List of tag values.

## Response parameters

**Items** `object[]`  |  Task list

List of batch inference tasks.

**CreateTime** `string`  |  Creation time

`Items.CreateTime`

Time when the task was created, in RFC 3339 format.

**Description** `string`  |  Task description

`Items.Description`

Batch inference task description.

**Id** `string`  |  Task ID

`Items.Id`

Unique ID of the batch inference task.

**InputFileTosLocation** `object`  |  Input file

`Items.InputFileTosLocation`

TOS location of the batch inference input file.

**BucketName** `string`  |  TOS bucket name

`Items.InputFileTosLocation.BucketName`

TOS bucket name. In ModelArk on BytePlus, `ap-southeast-1` is a supported TOS bucket region.

**ObjectKey** `string`  |  Object path

`Items.InputFileTosLocation.ObjectKey`

TOS object path. For input, specify the full object key of the JSONL file. For the output folder, we recommend ending the path with `/`.

**ModelReference** `object`  |  Model reference

`Items.ModelReference`

Reference to the model used by the task.

**CustomModelId** `string`  |  Custom model ID

`Items.ModelReference.CustomModelId`

Custom model ID. Specify exactly one of this field and *FoundationModel*.

**FoundationModel** `object`  |  Foundation model reference

`Items.ModelReference.FoundationModel`

Foundation model reference object. Specify exactly one of this field and *CustomModelId*.

**ModelVersion** `string`  |  Model version

`Items.ModelReference.FoundationModel.ModelVersion`

Foundation model version, such as `240615`.

**Name** `string`  |  Model name

`Items.ModelReference.FoundationModel.Name`

Foundation model name, such as `seed-2-0-lite-260428`.

**Name** `string`  |  Task name

`Items.Name`

Batch inference task name.

**OutputDirTosLocation** `object`  |  Output folder

`Items.OutputDirTosLocation`

TOS folder where the batch inference results are written.

**BucketName** `string`  |  TOS bucket name

`Items.OutputDirTosLocation.BucketName`

TOS bucket name. In ModelArk on BytePlus, `ap-southeast-1` is a supported TOS bucket region.

**ObjectKey** `string`  |  Object path

`Items.OutputDirTosLocation.ObjectKey`

TOS object path. For input, specify the full object key of the JSONL file. For the output folder, we recommend ending the path with `/`.

**ProjectName** `string`  |  Project name

`Items.ProjectName`

Name of the project that owns the resource. If the resource is outside the default project, specify the actual project name.

**RequestCounts** `object`  |  Request counts

`Items.RequestCounts`

Request counts for the task.

**Completed** `number`  |  Completed requests

`Items.RequestCounts.Completed`

Number of requests completed successfully.

**Failed** `number`  |  Failed requests

`Items.RequestCounts.Failed`

Number of requests that failed in the batch inference task.

**Total** `number`  |  Total requests

`Items.RequestCounts.Total`

Total number of requests in the batch inference task.

**Tags** `object[]`  |  Task tags

`Items.Tags`

List of tags.

**Key** `string`  |  Tag key

`Items.Tags.Key`

Tag key.

**Value** `string`  |  Tag value

`Items.Tags.Value`

Tag value.

**UpdateTime** `string`  |  Last update time

`Items.UpdateTime`

Time when the task was last updated, in RFC 3339 format.

**CompletionWindow** `string`  |  Maximum wait time

`Items.CompletionWindow`

Maximum time to wait for the task to finish. If the task has not finished when this time elapses, it terminates automatically.

**ExpireTime** `string`  |  Expiration time

`Items.ExpireTime`

Time when the task expires, in RFC 3339 format.

**Status** `object`  |  Task status

`Items.Status`

Status metadata for the task.

**Phase** `string`  |  Task status

`Items.Status.Phase`

Current phase of the batch inference task. Possible values:

* `Queued`: The task is waiting to be scheduled, for example because the account has reached its concurrent task limit.

* `Initializing`: The task is initializing.

* `Running`: The task is running.

* `Terminating`: The task is being canceled because it expired, for a system reason, or because it was manually stopped.

* `Terminated`: The task has terminated.

* `Completed`: The task has finished processing all requests.

* `Failed`: The task failed, for example because input file validation failed.

**PhaseTime** `string`  |  Status update time

`Items.Status.PhaseTime`

Time when the current status was last updated, in RFC 3339 format.

**Message** `string`  |  Status description

`Items.Status.Message`

Description of the current status, with details about task progress or the reason for failure.

**PageNumber** `integer`  |  Page number

Page number of the returned results.

**PageSize** `integer`  |  Records per page

Number of records returned per page.

**TotalCount** `integer`  |  Total tasks

Total number of batch inference tasks that match the query.
