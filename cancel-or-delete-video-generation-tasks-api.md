# Cancel or delete a video generation task

`DELETE https://ark.ap-southeast.bytepluses.com/api/v3/contents/generations/tasks/{id}`

Cancels a queued video generation task, or deletes a video generation task record.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Path parameters

**id** `string` `Required`  |  Task ID

The ID of the video generation task to be canceled or deleted.

Operation performed by the `DELETE` API varies depending on the status of the video generation task:

|**Task status** |**Supports DELETE** |**Operation description** |**Post\-DELETE task status** |
|---|---|---|---|
|`queued` |Yes |The task is removed from the queue and its status is updated to `cancelled`. |`cancelled` |
|`running` |No |\- |\- |
|`succeeded` |Yes |The video generation task record is deleted and will no longer be queryable. |\- |
|`failed` |Yes |The video generation task record is deleted and will no longer be queryable. |\- |
|`cancelled` |Yes |The video generation task record is deleted and will no longer be queryable. |\- |
|`expired` |Yes |The video generation task record is deleted and will no longer be queryable. |\- |

## Response parameters

This API has no response\-specific parameters. On success the HTTP status is `200` and the response `Result` is an empty object `{}`.
