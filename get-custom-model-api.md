# Get custom model information

`POST https://ark.ap-southeast-1.byteplusapi.com/?Action=GetCustomModel&Version=2024-01-01`

Gets detailed information about a specified custom model, including its name, source type, training hyperparameters, and tags.

> **Note**

> This API returns only custom models visible to the current account. To query another project, specify the correct ProjectName.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* Access Key authentication. Go to the [Access Key management](https://console.byteplus.com/iam/keymanage) page. Obtain an Access Key. This API supports only Access Key authentication.

---

## Request parameters

### Body parameters

**Id** `string` `Required`  |  Custom model ID

The custom model ID. Call *ListCustomModels* to query the custom models under the current account.

## Response parameters

**AvailableDeploymentTypes** `string[]`  |  Supported deployment types

The deployment types supported by the custom model.

**Compressible** `boolean`  |  Whether compression is supported

Whether the custom model supports compression.

**CompressionJobs** `object[]`  |  Compression job list

The compression jobs associated with the custom model.

**CreateTime** `string`  |  Creation time

`CompressionJobs.CreateTime`

The time when the compression job was created.

**Index** `integer`  |  Job sequence number

`CompressionJobs.Index`

The sequence number of the compression job in the list.

**Phase** `string`  |  Job phase

`CompressionJobs.Phase`

The current phase of the compression job. Options: `Completed`, `Failed`, `Running`.

**PhaseTime** `string`  |  Phase start time

`CompressionJobs.PhaseTime`

The time when the compression job entered its current phase.

**Message** `string`  |  Job message

`CompressionJobs.Message`

Descriptive information about the compression job.

**Config** `object`  |  Custom model configuration

The custom model configuration.

**ModelType** `string`  |  Model type

`Config.ModelType`

The model type identifier.

**CreateTime** `string`  |  Creation time

The time when the custom model was created, in RFC 3339 format.

**CustomizationType** `string`  |  Customization type

The fine\-tuning method. For example, `FinetuneLoRA` indicates LoRA fine\-tuning.

**Description** `string`  |  Custom model description

The custom model description.

**Encrypted** `boolean`  |  Whether encrypted

Whether the custom model is encrypted.

**FoundationModel** `object`  |  Base model reference

Information about the base model on which the custom model is based. For example, the BytePlus model catalog lists `seed-2-0-lite-260428`. This ID is illustrative; check the foundation model name and version for the operation.

**ModelVersion** `string`  |  Base model version

`FoundationModel.ModelVersion`

The base model version.

**Name** `string`  |  Base model name

`FoundationModel.Name`

**ConfigurationId** `string`  |  Base model configuration ID

`FoundationModel.ConfigurationId`

**HyperParameters** `object[]`  |  Hyperparameter list

The hyperparameters used to train the custom model.

**Name** `string`  |  Parameter name

`HyperParameters.Name`

The hyperparameter name.

**Value** `string`  |  Parameter value

`HyperParameters.Value`

The hyperparameter value.

**Id** `string`  |  Custom model ID

The custom model ID.

**LoraBaseModelAvailable** `boolean`  |  Whether the LoRA base model is available

If the current custom model was incrementally fine\-tuned from a full\-parameter SFT model, this field indicates whether that SFT model remains available. `true` indicates that the SFT model is available. `false` indicates that it is unavailable, which affects the availability of the current model.

**ModelCustomizationJobId** `string`  |  Fine\-tuning job ID

The ID of the fine\-tuning job that created the custom model.

**Name** `string`  |  Custom model name

The custom model name.

**OwnerAccountId** `number`  |  Owner account ID

The ID of the account that owns the custom model.

**ProjectName** `string`  |  Project name

The name of the project to which the custom model belongs.

**ResourceOrigin** `string`  |  Resource source

The resource source identifier.

**SourceModelAvailable** `boolean`  |  Whether the source model is available

If the current custom model was incrementally trained from a shared model, this field indicates whether the source shared model remains available. `true` indicates that the source shared model is available. `false` indicates that it is unavailable, which affects the availability of the current model.

**SourceType** `string`  |  Source type

The source type of the custom model. For example, `Customization` indicates that the model was created by a fine\-tuning job.

**Status** `string`  |  Custom model status

The current status of the custom model. Values include `Ready`.

**SupportInferenceFoundry** `boolean`  |  Whether inference casting is supported

Whether the custom model supports inference casting.

**Tags** `object[]`  |  Tag list

The tags associated with the custom model.

**Key** `string`  |  Tag key

`Tags.Key`

**Value** `string`  |  Tag value

`Tags.Value`

**TosConfig** `object`  |  TOS storage configuration

The TOS storage configuration of the custom model.

**BucketName** `string`  |  TOS bucket name

`TosConfig.BucketName`

**PrefixPath** `string`  |  TOS folder path

`TosConfig.PrefixPath`

**UpdateTime** `string`  |  Update time

The time when the custom model was last updated, in RFC 3339 format.
