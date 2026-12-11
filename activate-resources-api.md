# Activate resources in a batch

`POST https://ark.ap-southeast-1.byteplusapi.com/?Action=ActivateResources&Version=2024-01-01`

Activates product services for the current account in a batch. This covers Managed Agents and the following services in the application component library: Official Production Verification. Specify the service type with `ResourceType` and the resources to activate within that service with `ResourceNames`.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* Access Key authentication. Go to the [Access Key management](https://console.byteplus.com/iam/keymanage) page. Obtain an Access Key. This API supports only Access Key authentication.

---

## Request parameters

### Body parameters

**ResourceNames** `string[]` `Required`  |  Resource names

Names of the resources to activate for this service type. The list must not be empty and cannot contain empty strings or duplicates. The names must match `ResourceType`.

**ResourceType** `string` `Required`  |  Resource type

The service type. See the table below for the values that correspond to each product. Specify one type per request.

> **Note**

> |Product or service in the console |`ResourceType` |`ResourceNames` |
> |---|---|---|
> |Managed Agents |`DataManagedAgentSum` |* `sandbox`: Agent runtime<br><br>* `web_search`: Doubao web search. The console submits both values when you activate the service. |
> |Application component library \> Official Production Verification |`OfficialVerifySum` |* `seedance_watermark`: Official Production Verification. |

**DryRun** `boolean`  |  Dry run

Whether to run a precheck only. Set `DryRun` to `true` to skip resource activation and run the precheck. Set it to `false` to activate the resources.

## Response parameters

This API has no response\-specific parameters. On success the HTTP status is `200` and the response `Result` is an empty object `{}`.
