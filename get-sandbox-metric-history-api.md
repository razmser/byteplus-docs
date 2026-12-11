# Retrieve historical metrics for a sandbox instance

`GET https://ark.ap-southeast.bytepluses.com/api/v3/sandbox_instances/{id}/metrics`

Retrieves the resource sampling time series for a single standalone sandbox instance. You can filter by time range. Returns CPU, memory, and disk metrics sorted by sampling time.

> **Tip**

* > `start` and `end` are Unix timestamps in seconds, consistent with `timestamp_unix` in the response.

* > Metrics are returned by minute; data for the current minute has not been generated yet, so samples may be unavailable for the most recent 1 minute.

* > If the time range is omitted, samples from the instance creation time to the current time are returned.

* > `start` must be less than `end`; otherwise, 400 `InvalidParameter` is returned.

* > If no samples are available, an empty array is returned.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Path parameters

**id** `string` `Required`  |  Instance ID

Sandbox instance ID starting with `sbi-`.

### Query parameters

> Passed as URL query string.

**end** `integer`  |  End time

End time, as a Unix timestamp in seconds.

**Min**: `0`

**start** `integer`  |  Start time

Start time, as a Unix timestamp in seconds.

**Min**: `0`

## Response parameters

**data** `object[]`  |  Metric samples

Metric sample array, sorted by sampling time. An empty array is returned if no samples are available.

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
