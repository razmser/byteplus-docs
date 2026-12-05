# ListModelPrices - List model prices

`POST https://ark.ap-southeast-1.byteplusapi.com/?Action=ListModelPrices&Version=2024-01-01`

Queries pricing information for foundation models visible to the current account. Price groups can be filtered by service type, window, region, time period, resolution, and output size.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* Access Key authentication. Go to the [Access Key management](https://console.byteplus.com/iam/keymanage) page. Obtain an Access Key. This API supports only Access Key authentication.

---

## Request parameters

### Body parameters

**FoundationModelNames** `string[]` `Required`  |  Foundation model list

The list of foundation model names whose prices to query. Duplicate names are queried only once, and results are returned in the order of the deduplicated request list.

> **warning**

> Passing an empty list returns an empty `ModelPrices`.

**Dimensions** `object[]`  |  Pricing dimension filters

Filters price groups by service type, window, region, time period, resolution, and output size. If `service_type` is not specified, an empty model price list is returned.

> **tip**

> Multiple values for the same dimension are matched using OR, and different dimensions are matched using AND. An empty result is returned if no prices match.

**Name** `string` `Required`  |  Dimension name

`Dimensions.Name`

The name of a pricing filter dimension. Valid values: `service_type` (service type), `window` (window), `region` (region), `time_period_type` (time period type), `resolution` (resolution), and `output_size_level` (output size level).

**Values** `string[]` `Required`  |  Dimension values

`Dimensions.Values`

Filter values corresponding to `Dimensions.Name`. See the following table for the mappings.

|Dimension name |Values |Query rules |
|---|---|---|
|`service_type` |* `infer`: General inference. \<br><br>* `infer-storage`: Storage billing. \<br><br>* `fast-infer`: Online inference (low latency). \<br><br>* `flex-infer`: Online inference (low priority). \<br><br>* `batch-infer`: Batch inference. \<br><br>* `finetuned-infer`: Inference with fine\-tuned models. \<br><br>* `finetuned`: Model fine\-tuning. |Required. Only price groups for the specified service types are returned. |
|`window` |Complete window tier strings actually returned by the model, including the following forms:<br><br><br>* Input limit only: `input<=32k`.<br><br>* Input range: `32k<input<=128K`.<br><br>* Combined input and output conditions: `input<=32k，output<=200`.<br><br>   Preserve the Chinese comma, letter case, and symbols such as `≤` and `<=` exactly as returned. |Pass a tier string that exactly matches `window.Value` in the response. Do not convert or rewrite the value format. `Values` accepts one or more complete tier values, with multiple values matched using OR. If `window` is not specified, all window tiers matching the other filters are returned. If `window` is specified, only window tiers matching the supplied values are returned. |
|`region` |* `regional`: Regional tier. \<br><br>* `""`: Default global tier. |If not specified, only the default global tier is returned. If a region value is specified, only the corresponding regional tier is returned. If both `""` and a region value are specified, the default global tier and the specified regional tier are returned. |
|`time_period_type` |* `offpeak`: Off\-peak tier. \<br><br>* `""`: Regular/peak tier. |If not specified, the regular/peak tier is returned. If `offpeak` is specified, only the off\-peak tier is returned. If both `""` and `offpeak` are specified, the regular/peak tier and the off\-peak tier are returned. |
|`resolution` |* `1080p`: 1080p resolution tier. \<br><br>* `4k`: 4K resolution tier. \<br><br>* `""`: Default resolution tier. |If not specified, the default resolution tier is returned. If a resolution value is specified, only the corresponding tier is returned. If both `""` and a resolution value are specified, the default resolution tier and the specified resolution tier are returned. |
|`output_size_level` |* `large`: Large\-size tier. \<br><br>* `""`: Default size tier. |If not specified, the default size tier is returned. If a size value is specified, only the corresponding tier is returned. If both `""` and a size value are specified, the default size tier and the specified size tier are returned. |

## Response parameters

**ModelPrices** `object[]`  |  Model price list

The price list for models visible to the current account.

> **tip**

> An empty array is returned if there are no matches, the models are not visible, or the requested model list is empty.

**FoundationModelName** `string`  |  Foundation model name

`ModelPrices.FoundationModelName`

**PriceGroups** `object[]`  |  Price groups

`ModelPrices.PriceGroups`

Price groups for a foundation model under different billing conditions.

**Dimensions** `object[]`  |  Pricing dimensions

`ModelPrices.PriceGroups.Dimensions`

The combination of dimensions explicitly configured in the price group. Dimensions corresponding to default tiers are not included in this array.

**Name** `string`  |  Dimension name

`ModelPrices.PriceGroups.Dimensions.Name`

The name of a dimension explicitly configured in the price group. Options: `service_type`, `window`, `region`, `time_period_type`, `resolution`, `output_size_level`.

**Value** `string`  |  Dimension value

`ModelPrices.PriceGroups.Dimensions.Value`

The actual value of this dimension in the price group.

**PriceItems** `object[]`  |  Billing item prices

`ModelPrices.PriceGroups.PriceItems`

Pricing information for billing items in the price group.

**Label** `string`  |  Billing item name

`ModelPrices.PriceGroups.PriceItems.Label`

The name of a billing item. Only billing items applicable to the current model are returned.

The following are common billing items, not an exhaustive list. Refer to the billing items actually returned for the model.

* `Prompt`: Input tokens.

* `Completion`: Output tokens.

* `CacheHit`: Cache\-hit tokens.

* `Storage`: Cache storage.

* `ToICompletion`: Image generation output.

* `T2VCompletion`: Video generation output.

**PriceUnitCode** `string`  |  Price unit code

`ModelPrices.PriceGroups.PriceItems.PriceUnitCode`

The code for the unit of measurement used for the price.

**DiscountPriceEndTime** `string`  |  Promotion end time

`ModelPrices.PriceGroups.PriceItems.DiscountPriceEndTime`

The time when the promotional price expires, in RFC3339 format.

**DiscountPriceStartTime** `string`  |  Promotion start time

`ModelPrices.PriceGroups.PriceItems.DiscountPriceStartTime`

The time when the promotional price takes effect, in RFC3339 format.

**OriginalPrice** `number`  |  Original price

`ModelPrices.PriceGroups.PriceItems.OriginalPrice`

The price before discounts.

> **tip**

> If this field is absent, the original price is not provided. Do not treat an absent value as `0`.

**Price** `number`  |  Current price

`ModelPrices.PriceGroups.PriceItems.Price`

The price for the current account.

> **tip**

> If this field is absent, it does not mean the item is free. Do not treat an absent value as `0`.

**UsageUnit** `string`  |  Usage unit

`ModelPrices.PriceGroups.UsageUnit`

The usage unit used by the price group.

**DimensionAttributes** `object[]`  |  Matching dimension attributes

`ModelPrices.DimensionAttributes`

Dimension attributes that match the current model prices.

**Name** `string`  |  Dimension name

`ModelPrices.DimensionAttributes.Name`

The name of a dimension attribute. Options: `service_type`, `window`, `region`, `time_period_type`, `resolution`, `output_size_level`.

**Value** `string`  |  Dimension value

`ModelPrices.DimensionAttributes.Value`

The value of a dimension attribute.

**Ranges** `string[]`  |  Dimension ranges

`ModelPrices.DimensionAttributes.Ranges`

Range information associated with the dimension value. For off\-peak periods, the value may be a JSON string containing information such as days of the week, start time, end time, and time zone. The actual response determines the specific content.
