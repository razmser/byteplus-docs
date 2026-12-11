# Batch query the latest sandbox metrics

`GET https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/metrics`

Batch query the latest resource samples for standalone sandbox instances by instance ID, and return CPU, memory, and disk metrics for each instance.

> **Tip**

* > You can query up to 100 instances at a time. IDs must be unique.

* > Batch queries return only samples from running instances within the last 5 minutes. The first sample is available about 1 minute after an instance starts.

* > No metric data is returned for instances with no available samples.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Query parameters

> Passed as URL query string.

**ids** `string[]` `Required`  |  Instance ID list

List of sandbox instance IDs, such as those starting with `sbi-`. The number of IDs must be 1 to 100, and IDs must be unique.

Pass each instance ID as a separate `ids` parameter, for example, `?ids=sbi-xxxx&ids=sbi-yyyy`. Do not concatenate multiple IDs into a single parameter with commas.

## Response parameters

**data** `object`  |  Metric results

An object whose keys are instance IDs. Each value is a resource sample. Instances with no available samples are not included.

**cpu_count** `number`  |  Number of CPU cores

`data.cpu_count`

Indicates the number of CPU cores.

**cpu_used_pct** `number`  |  CPU usage

`data.cpu_used_pct`

Indicates the percentage of CPU used.

**disk_total** `number`  |  Total disk

`data.disk_total`

Indicates total disk space in bytes.

**disk_used** `number`  |  Used disk

`data.disk_used`

Indicates used disk space in bytes.

**mem_cache** `number`  |  Cached memory

`data.mem_cache`

Indicates cached memory in bytes.

**mem_total** `number`  |  Total memory

`data.mem_total`

Indicates total memory in bytes.

**mem_used** `number`  |  Used memory

`data.mem_used`

Indicates the amount of used memory in bytes.

**timestamp** `string`  |  Sampling time

`data.timestamp`

Sampling time in UTC using RFC 3339 format.

**timestamp_unix** `number`  |  Sampling timestamp

`data.timestamp_unix`

Indicates the sampling time as a Unix timestamp in seconds.
