# List evaluation jobs

`POST https://ark.ap-southeast-1.byteplusapi.com/?Action=ListEvaluationJobs&Version=2024-01-01`

Lists evaluation jobs. You can sort the results by creation time or update time and filter them by tag, status, model, and other attributes.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* Access Key authentication. Go to the [Access Key management](https://console.byteplus.com/iam/keymanage) page. Obtain an Access Key. This API supports only Access Key authentication.

---

## Request parameters

### Body parameters

**Filter** `object`  |  Job filters

Filters for evaluation jobs. You can filter by status, model, ID, and other attributes.

**CustomModelIds** `string[]`  |  Custom model ID list

`Filter.CustomModelIds`

The list of custom model IDs used to filter jobs whose evaluation targets are the specified custom models.

**Description** `string`  |  Partial job description match

`Filter.Description`

The keyword used for a partial match against evaluation job descriptions.

**FoundationModels** `object[]`  |  Base model filter

`Filter.FoundationModels`

The list of base model filters. Multiple filters use OR logic.

**Name** `string` `Required`  |  Base model name

`Filter.FoundationModels.Name`

The name of the base model.

**ModelVersions** `string[]`  |  Base model version list

`Filter.FoundationModels.ModelVersions`

The list of base model versions. Multiple versions use OR logic.

**Id** `string`  |  Partial job ID match

`Filter.Id`

The keyword used for a partial match against evaluation job IDs.

**Ids** `string[]`  |  Job ID list

`Filter.Ids`

The list of evaluation job IDs to match exactly.

**Name** `string`  |  Partial job name match

`Filter.Name`

The keyword used for a partial match against evaluation job names.

**Phases** `string[]`  |  Job status list

`Filter.Phases`

The list of evaluation job statuses. For supported values, see *EvaluationJobStatus.Phase*. Multiple values use OR logic.

**PageNumber** `integer` `Default 1`  |  Page number

The page number for the paginated query, starting at 1.

**Min**: `1`

**PageSize** `integer` `Default 10`  |  Page size

The number of records returned per page.

**Range**: `[1, 100]`

**ProjectName** `string` `Default default`  |  Project

The name of the project the resource belongs to. If the resource is outside the default project, specify its actual project name.

**SortBy** `string` `Default CreateTime`  |  Sort field

The field by which to sort results:

* `CreateTime`: Sorts by creation time.

* `UpdateTime`: Sorts by update time.

**SortOrder** `string` `Default Desc`  |  Sort order

The sort order:

* `Asc`: Ascending order.

* `Desc`: Descending order.

**TagFilters** `object[]`  |  Tag filters

Filters based on bound tags. Multiple tags use AND logic.

**Key** `string` `Required`  |  Tag key

`TagFilters.Key`

The tag key.

**Values** `string[]`  |  Tag value list

`TagFilters.Values`

The list of tag values. Multiple values use OR logic.

## Response parameters

**Items** `object[]`  |  Job list

The list of model evaluation jobs returned on the current page.

**CreateTime** `string`  |  Creation time

`Items.CreateTime`

The creation time of the evaluation job in RFC 3339 format.

**Description** `string`  |  Job description

`Items.Description`

The description of the model evaluation job.

**Id** `string`  |  Evaluation job ID

`Items.Id`

The model evaluation job ID.

**ModelReference** `object`  |  Evaluation target

`Items.ModelReference`

The reference information of the evaluation target (model).

**CustomModelId** `string`  |  Custom model ID

`Items.ModelReference.CustomModelId`

The ID of the custom model.

**FoundationModel** `object`  |  Base model

`Items.ModelReference.FoundationModel`

A base model reference.

**ModelVersion** `string`  |  Base model version

`Items.ModelReference.FoundationModel.ModelVersion`

The version number of the base model.

**Name** `string`  |  Base model name

`Items.ModelReference.FoundationModel.Name`

The name of the base model.

**Name** `string`  |  Job name

`Items.Name`

The name of the model evaluation job.

**ProjectName** `string`  |  Project

`Items.ProjectName`

The name of the project the resource belongs to. If the resource is outside the default project, specify its actual project name.

**Tags** `object[]`  |  Job tags

`Items.Tags`

The list of tags bound to the evaluation job.

**Key** `string`  |  Tag key

`Items.Tags.Key`

The tag key.

**Value** `string`  |  Tag value

`Items.Tags.Value`

The tag value.

**UpdateTime** `string`  |  Update time

`Items.UpdateTime`

The most recent update time of the evaluation job in RFC 3339 format.

**EndpointId** `string`  |  Endpoint ID

`Items.EndpointId`

The ID of the Endpoint associated with the evaluation job.

**ResultTosLocation** `object`  |  Evaluation result TOS location

`Items.ResultTosLocation`

The TOS storage location of the evaluation results.

**BucketName** `string`  |  TOS bucket name

`Items.ResultTosLocation.BucketName`

The TOS bucket name.

> **Note**

> Use TOS buckets in Johor (`ap-southeast-1`).

**ObjectKey** `string`  |  TOS object path

`Items.ResultTosLocation.ObjectKey`

The TOS object path (Object Key).

**Status** `object`  |  Job status

`Items.Status`

Status metadata for the evaluation job.

**Phase** `string`  |  Job status

`Items.Status.Phase`

The current status phase of the evaluation job. Common values include `Queued`, `Running`, `Succeeded`, `Failed`, and `Terminated`.

> **Note**

> A job transitions from `Queued` to `Running`, then to `Succeeded`, `Failed`, or `Terminated`. A job cannot resume after it reaches a terminal state.

**PhaseTime** `string`  |  Status update time

`Items.Status.PhaseTime`

The most recent time when the job entered its current status, in RFC 3339 format.

**Message** `string`  |  Status details

`Items.Status.Message`

Additional status details. When the job is in the `Failed` status, this parameter typically contains the failure reason.

**PageNumber** `integer`  |  Page number

The page number of the current result set.

**PageSize** `integer`  |  Page size

The number of entries returned per page.

**TotalCount** `integer`  |  Total jobs

The total number of model evaluation jobs that match the query.
