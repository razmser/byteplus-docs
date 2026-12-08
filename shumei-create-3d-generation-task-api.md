# Create a 3D generation task

`POST https://ark.ap-southeast.bytepluses.com/api/v3/contents/generations/tasks`

This topic describes the input and output parameters of the API for creating Hitem3d generation tasks, including field descriptions for your reference. The model generates 3D content based on the input images. After generation is complete, you can query tasks by conditions and retrieve the generated 3D files.

> **Billing notes**

> This API charges for output tokens at USD 0.02/1K tokens. Each generated 3D model costs between USD 0.80 and USD 1.80, depending on the generation mode. For details, see [Model pricing](model-pricing.md).

**Model capabilities**

* **Hitem3d\-2.0**

   * Image\-to\-3D: Generates a 3D model file based on your input images (1\-4 images) + text prompt (optional) + parameters (optional).

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Body parameters

**model** `string` `Required`  |  Model ID

ID of the model you need to call. You can [activate a model service](https://ai.byteplus.com/ark/region:ap-southeast-1/openManagement?LLM=%7B%7D&OpenTokenDrawer=false) and [query the model ID](model-list.md).

You can also use an endpoint ID to call a model and access advanced capabilities such as rate limiting, billing methods (prepaid or postpaid), runtime status queries, monitoring, and security. For more information, refer to [Obtaining an endpoint ID](online-inference-standard.md).

**content** `object[]` `Required`  |  Input content list

The information provided to the model for 3D generation, supporting images and model text commands.

The following combinations are supported:

* Image

* Image + parameters (optional)

Text `object`

The text portion used as a prompt for content generation.

**type** `string` `Required`  |  Content type

`content.type`

The type of the input content. In this case, set the value to `text`.

**text** `string` `Required`  |  Text prompt

`content.text`

Model text commands provided to the model. Only parameters are supported.

* **Parameters (optional)** : Use \-\-[parameters] to control the specifications of the output 3D file. For details, see Model text commands (optional).

Image `object`

Image information provided to the model.

**type** `string` `Required`  |  Content type

`content.type`

The type of the input content. In this case, set the value to `image_url`.

**image_url** `object` `Required`  |  Image object

`content.image_url`

The input image object for the model.

**url** `string` `Required`  |  Image source

`content.image_url.url`

An image URL. Make sure the image URL is accessible.

> **Input image requirements**

* > **Formats**: `jpg`, `jpeg`, `png`, `webp`

* > **Size**: Each image must not exceed 10 MB.

* > **Total pixels**: Less than `4096 × 4096`

* > **Number of images**: Up to 4

**callback_url** `string`  |  Callback URL

The callback notification URL for the results of this generation task. When the status of the 3D generation task changes, ModelArk sends a POST request to this URL. The request body has the same structure as the response body of [Retrieve a 3D generation task](shumei-get-3d-generation-task-api.md).

The status returned in the callback can be:

* queued: The task is queued.

* running: The task is running.

* succeeded: The task succeeded. If delivery fails, that is, no confirmation of successful delivery is received within 5 seconds, the callback is sent three times.

* failed: The task failed. If delivery fails, that is, no confirmation of successful delivery is received within 5 seconds, the callback is sent three times.

### Model text command parameters (optional)

Pass the following parameters through `content.text` in the format `--<parameter name> <parameter value>`.

**Example of passing parameters**

```JSON
{
    "content": [
        {
            "type": "text",
            "text": "--resolution 1536 --request_type 3 --ff 1 --face 2000000"

        }
    ]
}
```

**resolution** `string` `Default: 1536`  |  Model resolution

Controls the resolution of the 3D model. Valid values:

* `1536`

* `1536pro`

**face** `integer`  |  Model face count

Customizes the number of model faces. The value range is `[100000, 2000000]`.

For both `1536` and `1536pro` resolutions, a value of `2000000` is recommended.

**fileformat** `integer` `Default: 1` `Alias: ff`  |  File format

The format of the generated textured 3D model file. Valid values:

* `1`: obj

* `2`: glb

* `3`: stl

* `4`: fbx

* `5`: usdz

**request_type** `integer` `Default: 3`  |  Request type

The request type. Valid values:

* `1`: Generates geometry only.

* `3`: Generates geometry and textures in one operation.

**multi_images_bit** `string`  |  Multi\-view bitmap identifier

A bitmap identifier for the uploaded image array, used to indicate the view type of each image in `content.image_url`. The string consists of `0` and `1`, with views ordered as front, back, left, and right.

|Parameter value |Meaning |Image array order |
|---|---|---|
|`1010` |Front and left views are present. |`[front view, left view]` |
|`1011` |Front, left, and right views are present. |`[front view, left view, right view]` |
|`1111` |All four views are present. |`[front view, back view, left view, right view]` |
|`0101` |Back and right views are present. |`[back view, right view]` |

## Response parameters

**id** `string`  |  Task ID

The 3D generation task ID. It is retained for only 7 days, measured from the `created_at` timestamp, and is automatically removed after this period.

Creating a 3D generation task is an asynchronous operation. After obtaining the ID, use [Retrieve a 3D generation task](shumei-get-3d-generation-task-api.md) to query the task status. When the task succeeds, the query API returns the URL of the generated 3D file in `file_url`.
