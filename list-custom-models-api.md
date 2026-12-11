# List custom models

`POST https://ark.ap-southeast-1.byteplusapi.com/?Action=ListCustomModels&Version=2024-01-01`

Lists custom models under the current account. You can filter the results by model ID, name, tag, and project, and paginate and sort the results.

> **Note**

> This API returns only custom models visible to the current account. To query another project, specify the correct ProjectName.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* Access Key authentication. Go to the [Access Key management](https://console.byteplus.com/iam/keymanage) page. Obtain an Access Key. This API supports only Access Key authentication.

---

## Request parameters

### Body parameters

**Filter** `object`  |  Custom model filter

The filter criteria for custom models.

**Ids** `string[]`  |  Custom model ID list

`Filter.Ids`

An array of custom model IDs for exact matching.

**Name** `string`  |  Custom model name

`Filter.Name`

A custom model name for fuzzy matching.

**PageNumber** `integer` `Default 1`  |  Page number

The page number for the paginated query, starting at 1.

**Min**: `1`

**PageSize** `integer` `Default 10`  |  Page size

The number of records displayed on each page.

**Range**: `[1, 100]`

**ProjectName** `string` `Default default`  |  Project name

The name of the project the resource belongs to. If the resource is outside the default project, specify its actual project name.

**SortBy** `string` `Default CreateTime`  |  Sort field

The field to sort by. Valid values: `CreateTime` and `UpdateTime`.

**SortOrder** `string` `Default Desc`  |  Sort order

The sort direction. Valid values:

* `Asc`: Ascending.

* `Desc`: Descending.

**TagFilters** `object[]`  |  Tag filter

The filter criteria based on associated tags.

**Key** `string` `Required`  |  Tag key

`TagFilters.Key`

**Values** `string[]`  |  Tag value list

`TagFilters.Values`

The tag values.

## Response parameters

**Items** `object[]`  |  Custom model list

The custom models returned on the current page.

**CreateTime** `string`  |  Creation time

`Items.CreateTime`

The time when the custom model was created, in RFC 3339 format.

**CustomizationType** `string`  |  Customization type

`Items.CustomizationType`

The customization type.

* `FinetuneSft`: SFT fine\-tuning.

* `FinetuneLoRA`: LoRA fine\-tuning.

* `Pretrain`: Pre\-training.

**FoundationModel** `object`  |  Base model reference

`Items.FoundationModel`

The reference to the base model on which the custom model is based.

**ModelVersion** `string`  |  Base model version

`Items.FoundationModel.ModelVersion`

**Name** `string`  |  Base model name

`Items.FoundationModel.Name`

**HyperParameters** `object[]`  |  Hyperparameter list

`Items.HyperParameters`

The hyperparameters of the custom model.

**Name** `string`  |  Hyperparameter name

`Items.HyperParameters.Name`

The hyperparameter name.

**Value** `string`  |  Hyperparameter value

`Items.HyperParameters.Value`

The hyperparameter value.

**Id** `string`  |  Custom model ID

`Items.Id`

The custom model ID.

**Name** `string`  |  Custom model name

`Items.Name`

The custom model name.

**ProjectName** `string`  |  Project name

`Items.ProjectName`

The name of the project the resource belongs to. If the resource is outside the default project, specify its actual project name.

**SourceType** `string`  |  Source type

`Items.SourceType`

The source type of the custom model.

* `Customization`: A fine\-tuned model.

* `Import`: An imported model.

**Status** `string`  |  Custom model status

`Items.Status`

The status of the custom model. Values include `Ready`.

**Tags** `object[]`  |  Associated tags

`Items.Tags`

The tags associated with the custom model.

**Key** `string`  |  Tag key

`Items.Tags.Key`

**Value** `string`  |  Tag value

`Items.Tags.Value`

**UpdateTime** `string`  |  Update time

`Items.UpdateTime`

The time when the custom model was last updated, in RFC 3339 format.

**Description** `string`  |  Custom model description

`Items.Description`

The custom model description.

**LoraBaseModelAvailable** `boolean`  |  Whether the LoRA base model is available

`Items.LoraBaseModelAvailable`

If the current custom model was incrementally trained from a shared model, this field indicates whether the source shared model remains available.

**ModelCustomizationJobId** `string`  |  Fine\-tuning job ID

`Items.ModelCustomizationJobId`

The model fine\-tuning job ID.

**SourceModelAvailable** `boolean`  |  Whether the source model is available

`Items.SourceModelAvailable`

If the current custom model was incrementally fine\-tuned from a full\-parameter SFT model, this field indicates whether that SFT model remains available.

**PageNumber** `integer`  |  Page number

The page number for the paginated query.

**PageSize** `integer`  |  Page size

The number of entries returned per page.

**TotalCount** `integer`  |  Total number of custom models

The total number of custom models that match the filter criteria.
