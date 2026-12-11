# Get an evaluation result

`POST https://ark.ap-southeast-1.byteplusapi.com/?Action=GetEvaluationResult&Version=2024-01-01`

Gets details about the specified model evaluation result, including the evaluation dataset, evaluation metrics, and token usage.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* Access Key authentication. Go to the [Access Key management](https://console.byteplus.com/iam/keymanage) page. Obtain an Access Key. This API supports only Access Key authentication.

---

## Request parameters

### Body parameters

**Id** `string` `Required`  |  Evaluation result ID

The ID of the model evaluation result. You can obtain it by calling *ListEvaluationResults*.

## Response parameters

**AdminEvaluationDatasetId** `string`  |  Platform\-provided evaluation dataset ID

The ID of the platform\-provided evaluation dataset. This parameter is returned when *DatasetType* is `AdminDataset`.

**CreateTime** `string`  |  Creation time

The creation time of the model evaluation result in RFC 3339 format.

**DatasetDisplayName** `string`  |  Evaluation dataset display name

The user\-facing display name of the evaluation dataset.

**DatasetName** `string`  |  Evaluation dataset name

The internal, machine\-readable name of the evaluation dataset.

**DatasetTosLocation** `object`  |  Custom dataset TOS location

The TOS storage location of the user\-defined evaluation dataset. This parameter is returned when *DatasetType* is `UserDataset`.

**BucketName** `string`  |  TOS bucket name

`DatasetTosLocation.BucketName`

The TOS bucket name.

> **Note**

> Use TOS buckets in Johor (`ap-southeast-1`).

**ObjectKey** `string`  |  TOS object path

`DatasetTosLocation.ObjectKey`

The TOS object path (Object Key).

**DatasetType** `string`  |  Evaluation dataset type

The evaluation dataset type:

* `AdminDataset`: A platform\-provided evaluation dataset.

* `UserDataset`: A user\-defined evaluation dataset.

**EvaluationAbility** `string`  |  Capability dimension

The name of the capability dimension covered by the evaluation dataset, such as MMLU or CMMLU.

**EvaluationJobId** `string`  |  Evaluation job ID

The ID of the model evaluation job associated with the evaluation result.

**HasCompleted** `boolean`  |  Completed

Indicates whether evaluation result statistics are complete. `false` indicates that the evaluation job is still running or that some metrics have not yet been generated.

**Id** `string`  |  Evaluation result ID

The model evaluation result ID.

**Method** `string`  |  Evaluation algorithm

The evaluation algorithm:

* `Include`: Inclusion matching.

* `BuiltIn`: A platform\-provided algorithm.

* `Match`: Exact matching.

* `InferenceOnly`: Performs inference without scoring.

**Metrics** `object[]`  |  Evaluation metrics

The array of evaluation metrics. Each element contains a metric name and score.

> **Note**

> The metric Name depends on the evaluation dataset and algorithm. Examples include accuracy, F1 score, BLEU, and ROUGE. Value is typically a string representing a score from 0 to 100.

**Name** `string`  |  Metric name

`Metrics.Name`

The evaluation metric name, such as Accuracy, F1, or BLEU.

**Value** `string`  |  Metric score

`Metrics.Value`

The evaluation metric value, represented as a string to support different levels of precision.

**SamplesTosLocation** `object`  |  All\-sample TOS location

The TOS location of the file containing all evaluation result samples.

**BucketName** `string`  |  TOS bucket name

`SamplesTosLocation.BucketName`

The TOS bucket name.

> **Note**

> Use TOS buckets in Johor (`ap-southeast-1`).

**ObjectKey** `string`  |  TOS object path

`SamplesTosLocation.ObjectKey`

The TOS object path (Object Key).

**SampleTosLocation** `object`  |  Sample TOS location (up to 50 samples)

The TOS location of the evaluation result sample file, which contains up to 50 samples.

**BucketName** `string`  |  TOS bucket name

`SampleTosLocation.BucketName`

The TOS bucket name.

> **Note**

> Use TOS buckets in Johor (`ap-southeast-1`).

**ObjectKey** `string`  |  TOS object path

`SampleTosLocation.ObjectKey`

The TOS object path (Object Key).

**ScoringWeight** `integer`  |  Score weight

The weight of the evaluation dataset in the aggregate score for the job.

**TokenUsage** `object`  |  Token usage

The total token usage of this evaluation, with prompt and response tokens counted separately.

**TotalTokenCount** `integer`  |  Total tokens

`TokenUsage.TotalTokenCount`

The total number of tokens used for the evaluation, equal to the sum of *PromptTokenCount* and *ResponseTokenCount*.

**PromptTokenCount** `integer`  |  Prompt tokens

`TokenUsage.PromptTokenCount`

The cumulative number of prompt tokens used during the evaluation.

**ResponseTokenCount** `integer`  |  Response tokens

`TokenUsage.ResponseTokenCount`

The cumulative number of model response tokens used during the evaluation.

**UpdateTime** `string`  |  Update time

The update time of the model evaluation result in RFC 3339 format.
