# Cancel or delete a 3D generation task

`DELETE https://ark.ap-southeast.bytepluses.com/api/v3/contents/generations/tasks/{id}`

Cancels a queued Hyper3D generation task or deletes a Hyper3D generation task record.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Path parameters

**id** `string` `Required`  |  Task ID

The ID of the Hyper3D generation task to cancel or delete.

The operation performed by the `DELETE` API depends on the task status:

|Current task status |Is DELETE supported? |Operation |Task status after DELETE |
|---|---|---|---|
|`queued` |Yes |The task is removed from the queue and its status is changed to `cancelled`. |`cancelled` |
|`running` |No |— |— |
|`succeeded` |Yes |The task record is deleted and can no longer be queried. |— |
|`failed` |Yes |The task record is deleted and can no longer be queried. |— |
|`cancelled` |No. Automatically deleted after 24 hours. |— |— |

## Response parameters

This API has no response\-specific parameters. On success the HTTP status is `200` and the response `Result` is an empty object `{}`.
