# Create an evaluation job

`POST https://ark.ap-southeast-1.byteplusapi.com/?Action=CreateEvaluationJob&Version=2024-01-01`

Creates a model evaluation job that automatically evaluates the specified model against evaluation datasets.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* Access Key authentication. Go to the [Access Key management](https://console.byteplus.com/iam/keymanage) page. Obtain an Access Key. This API supports only Access Key authentication.

---

## Request parameters

### Body parameters

**EvaluationDatasets** `object[]` `Required`  |  Evaluation dataset list

The evaluation dataset list used to assess the target model across different capability dimensions. You can specify multiple evaluation datasets for a combined evaluation.

> **Note**

> Evaluation datasets can be platform\-provided (`AdminDataset`) or user\-defined (`UserDataset`). Upload user\-defined datasets to TOS first and organize the samples in the JSONL format required by the platform. For BytePlus, upload to TOS in Johor (`ap-southeast-1`).

**DatasetType** `string` `Required`  |  Evaluation dataset type

`EvaluationDatasets.DatasetType`

The evaluation dataset type, which determines the dataset source:

* `AdminDataset`: A platform\-provided evaluation dataset.

* `UserDataset`: A user\-defined evaluation dataset uploaded through TOS.

**Method** `string` `Required`  |  Evaluation algorithm

`EvaluationDatasets.Method`

The evaluation algorithm, which determines how model output is scored:

* `Include`: Inclusion matching. The output is considered correct if it contains the expected answer.

* `BuiltIn`: A platform\-provided algorithm, such as LLM\-as\-a\-Judge.

* `Match`: Exact matching. The output is considered correct only if it exactly matches the expected answer.

* `InferenceOnly`: Performs inference without scoring, typically for data collection.

**AdminEvaluationDatasetId** `string`  |  Platform\-provided evaluation dataset ID

`EvaluationDatasets.AdminEvaluationDatasetId`

The ID of the platform\-provided evaluation dataset. Specify this parameter when *DatasetType* is `AdminDataset`.

**EvaluationAbility** `string`  |  Evaluation capability dimension

`EvaluationDatasets.EvaluationAbility`

The name of the capability dimension covered by the evaluation dataset, such as MMLU or CMMLU.

**ScoringWeight** `integer`  |  Evaluation score weight

`EvaluationDatasets.ScoringWeight`

The weight of the evaluation dataset in the final aggregate score. A larger value gives the dataset greater influence on the aggregate score.

**TosLocation** `object`  |  Evaluation dataset TOS location

`EvaluationDatasets.TosLocation`

The TOS storage location of the user\-defined evaluation dataset. This parameter is required when *DatasetType* is `UserDataset`.

**BucketName** `string` `Required`  |  TOS bucket name

`EvaluationDatasets.TosLocation.BucketName`

The TOS bucket name.

> **Note**

> Use TOS buckets in Johor (`ap-southeast-1`). Verify the region when creating or selecting a bucket.

**ObjectKey** `string` `Required`  |  TOS object path

`EvaluationDatasets.TosLocation.ObjectKey`

The TOS object path (Object Key) that points to a specific evaluation dataset or result file.

**Name** `string` `Required`  |  Job name

The name of the model evaluation job. It identifies the job in the console and through the API.

**DatasetFormat** `string` `Default SingleTurn`  |  Evaluation dataset format

The evaluation dataset format, which determines how the platform parses evaluation samples:

* `SingleTurn`: Single\-turn conversation format.

* `MultiTurn`: Multi\-turn conversation format.

**Description** `string`  |  Job description

The description of the model evaluation job. It provides additional information about the purpose and background of the job.

**DryRun** `boolean` `Default false`  |  Precheck only

Specifies whether to perform only a precheck for this request:

* `true`: Validates only the parameters and permissions without creating an evaluation job.

* `false`: Sends a normal request and creates an evaluation job.

**EndpointId** `string`  |  Endpoint ID

The Endpoint ID. Specify this parameter when using an Endpoint as the evaluation target. You can obtain the ID on the Endpoint list page in the console. Specify either this parameter or *ModelReference*.

**EvaluationJobSettings** `object`  |  Advanced settings

Advanced settings for the evaluation job, including inference parameters, the result storage location, and the system prompt for the judge model.

**EnableLogProbs** `boolean`  |  Enable log probabilities

`EvaluationJobSettings.EnableLogProbs`

Specifies whether to enable log probabilities during evaluation and return the log probability of each token.

**InferenceParameters** `object`  |  Inference parameters

`EvaluationJobSettings.InferenceParameters`

The inference parameter configuration that controls model generation during evaluation.

**FrequencyPenalty** `string`  |  Frequency penalty

`EvaluationJobSettings.InferenceParameters.FrequencyPenalty`

The frequency penalty. A positive value penalizes new tokens based on their frequency in the generated text, reducing the likelihood of verbatim repetition.

**Range**: `[-2, 2]`

**Logprobs** `boolean`  |  Enable log probabilities

`EvaluationJobSettings.InferenceParameters.Logprobs`

Specifies whether to return the log probability (logprobs) of each token in the inference result.

**MaxTokens** `integer`  |  Maximum output tokens

`EvaluationJobSettings.InferenceParameters.MaxTokens`

The maximum number of tokens the model can generate for this inference request.

**Range**: `[0, 4096]`

**Stop** `string[]`  |  Stop sequences

`EvaluationJobSettings.InferenceParameters.Stop`

The list of stop sequences. The model stops generating immediately when it encounters any sequence in the list, and the sequence itself is not included in the output. You can specify up to 4 sequences.

**Temperature** `string`  |  Sampling temperature

`EvaluationJobSettings.InferenceParameters.Temperature`

The sampling temperature. It controls the smoothness of the probability distribution over candidate tokens. Higher values produce more random output, while lower values produce more deterministic output.

**Range**: `[0, 1]`

**TopLogprobs** `integer`  |  Number of top log probabilities

`EvaluationJobSettings.InferenceParameters.TopLogprobs`

The maximum number of most likely tokens to return for each output token position. Each token comes with its log probability. Takes effect only when `Logprobs` is `true`.

**Range**: `[0, 20]`

**TopP** `string`  |  Top\-p probability threshold

`EvaluationJobSettings.InferenceParameters.TopP`

The nucleus sampling probability threshold. The model considers only the set of candidate tokens whose cumulative probability is within `TopP`.

**Range**: `[0, 1]`

**LLMJudgeMetricSystemPrompt** `string`  |  Judge model system prompt

`EvaluationJobSettings.LLMJudgeMetricSystemPrompt`

The system prompt for the judge model (LLM\-as\-a\-Judge). It describes the evaluation criteria and scoring rules. This parameter takes effect only when the evaluation algorithm is `BuiltIn` and uses an LLM judge.

**ResultTosLocation** `object`  |  Result TOS storage location

`EvaluationJobSettings.ResultTosLocation`

The TOS storage location of the evaluation results. If this parameter is not specified, the platform default storage is used.

**BucketName** `string` `Required`  |  TOS bucket name

`EvaluationJobSettings.ResultTosLocation.BucketName`

The TOS bucket name.

> **Note**

> Use TOS buckets in Johor (`ap-southeast-1`). Verify the region when creating or selecting a bucket.

**ObjectKey** `string` `Required`  |  TOS object path

`EvaluationJobSettings.ResultTosLocation.ObjectKey`

The TOS object path (Object Key) that points to a specific evaluation dataset or result file.

**IgnoreCache** `boolean`  |  Ignore cache

Specifies whether to ignore the inference cache. If enabled, the model is called again even when a cached inference result exists for the same input.

**InferenceType** `string` `Default ChatInference`  |  Inference type

The inference type, which determines how the model is called during evaluation:

* `BatchInference`: Batch inference, suitable for large\-scale evaluations that require high throughput and are not latency\-sensitive.

* `ChatInference`: Online inference, which processes requests individually with low latency.

**ModelReference** `object`  |  Evaluation target (model)

The reference information of the evaluation target (model). Specify either this parameter or *EndpointId* to select the model to evaluate.

**CustomModelId** `string`  |  Custom model ID

`ModelReference.CustomModelId`

The ID of the custom model. Specify this parameter when evaluating a custom (fine\-tuned) model.

**FoundationModel** `object`  |  Base model

`ModelReference.FoundationModel`

The base model reference. Specify this parameter when evaluating a base model.

**ModelVersion** `string` `Required`  |  Base model version

`ModelReference.FoundationModel.ModelVersion`

The version number of the base model.

**Name** `string` `Required`  |  Base model name

`ModelReference.FoundationModel.Name`

The foundation model name. For example, the BytePlus model catalog lists `seed-2-0-lite-260428`. This ID is illustrative; check the foundation model name and version for the operation.

**Platform** `string`  |  Platform identifier

The identifier of the calling platform, used for platform\-side statistics and routing. You typically do not need to set this parameter manually.

**ProjectName** `string` `Default default`  |  Project name

The name of the project the resource belongs to. If the resource is outside the default project, specify its actual project name.

**Tags** `object[]`  |  Job tags

The list of tags bound to the model evaluation job. Tags are used to categorize and search for resources.

**Key** `string` `Required`  |  Tag key

`Tags.Key`

The tag key.

**Value** `string` `Required`  |  Tag value

`Tags.Value`

The tag value.

## Response parameters

**Id** `string`  |  Evaluation job ID

The ID of the newly created model evaluation job. Use it to subsequently query, update, terminate, or delete the job.
