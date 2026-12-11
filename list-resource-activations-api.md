# List resource activations

`POST https://ark.ap-southeast-1.byteplusapi.com/?Action=ListResourceActivations&Version=2024-01-01`

Lists activation statuses for specified product services. This covers Managed Agents and the following services in the application component library: Official Production Verification. Specify the service type with `Filter.ResourceType`. You can filter by resource name and activation status, and optionally request prices and free resource pack information.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* Access Key authentication. Go to the [Access Key management](https://console.byteplus.com/iam/keymanage) page. Obtain an Access Key. This API supports only Access Key authentication.

---

## Request parameters

### Body parameters

**Filter** `object` `Required`  |  Filters

Filters for the resource activation list. You can filter by resource type, resource name, and activation status.

**ResourceType** `string` `Required`  |  Resource type

`Filter.ResourceType`

The service type. Use `DataManagedAgentSum` or `OfficialVerifySum` for the corresponding product, as described in [Activate resources in a batch](activate-resources-api.md).

**ResourceNames** `string[]`  |  Resource names

`Filter.ResourceNames`

Filters by resource name within the service. To check the activation results, pass the names used in [Activate resources in a batch](activate-resources-api.md). If omitted, the results are not filtered by name.

**States** `string[]`  |  Activation status filter

`Filter.States`

Filters by activation status. `Available` means activated and `Unavailable` means not activated. If omitted, the results are not filtered by activation status.

**PageNumber** `integer` `Default 1`  |  Page number

The page number for the paginated query.

**PageSize** `integer` `Default 10`  |  Page size

The number of records to return per page.

**SortBy** `string`  |  Sort field

The name of the field to sort by. Default: `ResourceName`

**SortOrder** `string` `Default Desc`  |  Sort order

The sort order. `Desc` means descending and `Asc` means ascending.

**WithFreeResourcePack** `boolean`  |  Include resource pack information

Whether to include information about the resource's free resource packs in the response.

**WithPrice** `boolean`  |  Include pricing information

Whether to include the resource's pricing information in the response.

## Response parameters

**Items** `object[]`  |  Resource activations

The resource activation records. Each item contains the activation status, pricing information, and free resource pack information for one resource.

**ChargeItems** `object[]`  |  Charge items

`Items.ChargeItems`

The charge items associated with the resource. Returns an empty array when *WithPrice* is `false`.

**Price** `number`  |  Unit price

`Items.ChargeItems.Price`

The unit price of the charge item.

**Type** `string`  |  Charge item type

`Items.ChargeItems.Type`

The identifier for the charge item type.

**UnitCode** `string`  |  Billing unit code

`Items.ChargeItems.UnitCode`

The billing unit code of the charge item.

**DiscountPriceEndTime** `string`  |  Discount end time

`Items.ChargeItems.DiscountPriceEndTime`

The time when the discounted price ends, in RFC 3339 format.

**DiscountPriceStartTime** `string`  |  Discount start time

`Items.ChargeItems.DiscountPriceStartTime`

The time when the discounted price takes effect, in RFC 3339 format.

**OriginalPrice** `number`  |  Original price

`Items.ChargeItems.OriginalPrice`

The original price of the charge item before discounts.

**FreeResourcePackItems** `object[]`  |  Free resource packs

`Items.FreeResourcePackItems`

The free resource packs associated with the resource. Returns an empty array when *WithFreeResourcePack* is `false`.

**Consumed** `number`  |  Consumed amount

`Items.FreeResourcePackItems.Consumed`

The amount consumed from the free resource pack.

**Reclaimed** `number`  |  Reclaimed amount

`Items.FreeResourcePackItems.Reclaimed`

The amount reclaimed from the free resource pack.

**ResourceName** `string`  |  Resource name

`Items.FreeResourcePackItems.ResourceName`

The name of the resource associated with the free resource pack.

**Total** `integer`  |  Total amount

`Items.FreeResourcePackItems.Total`

The total amount in the free resource pack.

**Type** `string`  |  Resource pack type

`Items.FreeResourcePackItems.Type`

The free resource pack type. The value is always `FreeResourcePack`.

**SyncTime** `string`  |  Sync time

`Items.FreeResourcePackItems.SyncTime`

The last time the free resource pack data was synced, in RFC 3339 format.

**ResourceName** `string`  |  Resource name

`Items.ResourceName`

The name that identifies the resource to activate.

**ResourceType** `string`  |  Resource type

`Items.ResourceType`

The service type, corresponding to the `Filter.ResourceType` request parameter.

**State** `string`  |  Activation status

`Items.State`

The activation status. `Available` means activated and `Unavailable` means not activated. This status does not indicate real\-time service health or establish whether a call succeeds.

**IsLimitedActivation** `boolean`  |  Activation restriction

`Items.IsLimitedActivation`

Whether activation is subject to restrictions. This value does not indicate whether the resource is activated.

**PageNumber** `integer`  |  Current page number

The page number of the current result set.

**PageSize** `integer`  |  Page size

The number of records per page in the current result set.

**TotalCount** `integer`  |  Total count

The total number of resource activation records that match the filters.
