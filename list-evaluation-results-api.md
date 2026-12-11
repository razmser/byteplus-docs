# List evaluation results

`POST https://ark.ap-southeast-1.byteplusapi.com/?Action=ListEvaluationResults&Version=2024-01-01`

Lists the evaluation results of the specified model evaluation job. You can filter and sort the results by evaluation dimension, creation time, and other attributes.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* Access Key authentication. Go to the [Access Key management](https://console.byteplus.com/iam/keymanage) page. Obtain an Access Key. This API supports only Access Key authentication.

---

## Request parameters

### Body parameters

**EvaluationJobId** `string` `Required`  |  Evaluation job ID

The ID of the model evaluation job whose evaluation results you want to query.

**Filter** `object`  |  Filters

Filters for evaluation results. You can filter by capability dimension, ID, and other attributes.

**EvaluationAbilities** `string[]`  |  Capability dimension list

`Filter.EvaluationAbilities`

The list of capability dimensions used to filter evaluation results. Multiple values use OR logic.

**Ids** `string[]`  |  Evaluation result ID list

`Filter.Ids`

The list of evaluation result IDs to match exactly.

**PageNumber** `integer` `Default 1`  |  Page number

The page number for the paginated query, starting at 1.

**Min**: `1`

**PageSize** `integer` `Default 10`  |  Page size

The number of records returned per page.

**Range**: `[1, 100]`

**ProjectName** `string` `Default default`  |  Project name

The name of the project the resource belongs to. If the resource is outside the default project, specify its actual project name.

**SortBy** `string` `Default CreateTime`  |  Sort field

The field by which to sort results:

* `CreateTime`: Sorts by creation time.

* `UpdateTime`: Sorts by update time.

**SortOrder** `string` `Default Desc`  |  Sort order

The sort order:

* `Asc`: Ascending order.

* `Desc`: Descending order.

## Response parameters

**Items** `object[]`  |  Evaluation result list

The list of model evaluation results.

**CreateTime** `string`  |  Creation time

`Items.CreateTime`

The creation time of the evaluation result in RFC 3339 format.

**DatasetDisplayName** `string`  |  Evaluation dataset display name

`Items.DatasetDisplayName`

The user\-facing display name of the evaluation dataset.

**DatasetName** `string`  |  Evaluation dataset name

`Items.DatasetName`

The internal, machine\-readable name of the evaluation dataset.

**DatasetType** `string`  |  Evaluation dataset type

`Items.DatasetType`

The evaluation dataset type:

* `AdminDataset`: A platform\-provided evaluation dataset.

* `UserDataset`: A user\-defined evaluation dataset.

**EvaluationAbility** `string`  |  Capability dimension

`Items.EvaluationAbility`

The capability evaluated.

**EvaluationJobId** `string`  |  Evaluation job ID

`Items.EvaluationJobId`

The ID of the model evaluation job associated with the evaluation result.

**Id** `string`  |  Evaluation result ID

`Items.Id`

The model evaluation result ID.

**Method** `string`  |  Evaluation algorithm

`Items.Method`

The evaluation algorithm:

* `Include`: Inclusion matching.

* `BuiltIn`: A platform\-provided algorithm.

* `Match`: Exact matching.

* `InferenceOnly`: Performs inference without scoring.

**Metrics** `object[]`  |  Evaluation metrics

`Items.Metrics`

The array of evaluation metrics. Each element contains a metric name and score.

**Name** `string`  |  Metric name

`Items.Metrics.Name`

The evaluation metric name, such as Accuracy, F1, or BLEU.

**Value** `string`  |  Metric score

`Items.Metrics.Value`

The evaluation metric value, represented as a string to support different levels of precision.

**ScoringWeight** `string`  |  Score weight

`Items.ScoringWeight`

The weight of the evaluation dataset in the aggregate score.

**UpdateTime** `string`  |  Update time

`Items.UpdateTime`

The update time of the evaluation result in RFC 3339 format.

**AdminEvaluationDatasetId** `string`  |  Platform\-provided evaluation dataset ID

`Items.AdminEvaluationDatasetId`

The ID of the platform\-provided evaluation dataset. This parameter is returned when *DatasetType* is `AdminDataset`.

**DatasetTosLocation** `object`  |  Custom evaluation dataset TOS location

`Items.DatasetTosLocation`

The TOS storage location of the user\-defined evaluation dataset. This parameter is returned when *DatasetType* is `UserDataset`.

**BucketName** `string`  |  TOS bucket name

`Items.DatasetTosLocation.BucketName`

The TOS bucket name.

> **Note**

> Use TOS buckets in Johor (`ap-southeast-1`).

**ObjectKey** `string`  |  TOS object path

`Items.DatasetTosLocation.ObjectKey`

The TOS object path (Object Key).

**SamplesTosLocation** `object`  |  Sample TOS location

`Items.SamplesTosLocation`

The TOS location of the evaluation result sample file.

**BucketName** `string`  |  TOS bucket name

`Items.SamplesTosLocation.BucketName`

The TOS bucket name.

> **Note**

> Use TOS buckets in Johor (`ap-southeast-1`).

**ObjectKey** `string`  |  TOS object path

`Items.SamplesTosLocation.ObjectKey`

The TOS object path (Object Key).

**TokenUsage** `object`  |  Token usage

`Items.TokenUsage`

The total token usage of this evaluation.

**TotalTokenCount** `integer`  |  Total tokens

`Items.TokenUsage.TotalTokenCount`

The total number of tokens used for the evaluation, equal to the sum of *PromptTokenCount* and *ResponseTokenCount*.

**PromptTokenCount** `integer`  |  Prompt tokens

`Items.TokenUsage.PromptTokenCount`

The cumulative number of prompt tokens used during the evaluation.

**ResponseTokenCount** `integer`  |  Response tokens

`Items.TokenUsage.ResponseTokenCount`

The cumulative number of model response tokens used during the evaluation.

**PageNumber** `integer`  |  Page number

The page number of the current result set.

**PageSize** `integer`  |  Page size

The number of entries returned per page.

**TotalCount** `integer`  |  Total results

The total number of model evaluation results that match the query.
