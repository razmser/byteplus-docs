# Create a 3D generation task

`POST https://ark.ap-southeast.bytepluses.com/api/v3/contents/generations/tasks`

This topic describes the input and output parameters of the API for creating Hyper3D generation tasks, including field descriptions for your reference. The model generates 3D content based on the input images. After generation is complete, you can query tasks by conditions and retrieve the generated 3D files.

> **Billing notes**

> This API charges for output tokens at USD 0.0133/1K tokens. Each generated 3D model consumes a fixed 30,000 tokens, equivalent to USD 0.399 per model. Resource packs are also available. For details, see [Model pricing](model-pricing.md).

**Model capabilities**

* **Hyper3d\-Gen2**

   * Text\-to\-3D: Generates a 3D model file based on your input text prompt + parameters (optional).

   * Image\-to\-3D: Generates a 3D model file based on your input images (1\-5 images) + text prompt (optional) + parameters (optional).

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

The information provided to the model for 3D generation, supporting text, images, and other types of elements.

The following combinations are supported:

**Text\-to\-3D**

* Text only

* Text + parameters (optional)

**Image\-to\-3D**

* Image

* Image + text (optional)

* Image + parameters (optional)

* Image + text (optional) + parameters (optional)

Text `object`

The text portion used as a prompt for content generation.

**type** `string` `Required`  |  Content type

`content.type`

The type of the input content. In this case, set the value to `text`.

**text** `string` `Required`  |  Text prompt

`content.text`

The text content provided to the model, including:

* **Text prompt**: Only English is supported. The maximum length is 400 characters. Longer prompts are truncated.

* **Parameters (optional)** : Use \-\-[parameters] to control the specifications of the output 3D file. For details, see Model text commands (optional).

Image `object`

Image information provided to the model.

**type** `string` `Required`  |  Content type

`content.type`

The type of the input content. In this case, set the value to `image_url`. Supports image URL or image Base64 encoding.

**image_url** `object` `Required`  |  Image object

`content.image_url`

The input image object for the model.

**url** `string` `Required`  |  Image source

`content.image_url.url`

An image URL or a Base64\-encoded image.

* **Image URL**: Make sure the image URL is accessible.

* **Base64 encoding**: Use the format `data:image/<image format>;base64,<Base64 encoding>`. Note that `<image format>` must be lowercase, for example, `data:image/png;base64,{base64_image}`.

> **Input image requirements**

* > **Formats**: `jpg`, `jpeg`, `png`

* > **Total pixels**: Less than `4096 × 4096` px

* > **Size**: Each image must not exceed 30 MB.

* > **Number of images**: Up to 5

**seed** `integer`  |  Random seed

An integer seed used to control the randomness of the generated content.

**Range**: `[0, 65535]`

> **Note**

* > For the same request, different `seed` values produce different results.

* > For the same request, identical `seed` values produce similar results, but identical results are not guaranteed.

**callback_url** `string`  |  Callback URL

The callback notification URL for the results of this generation task. When the status of the 3D generation task changes, ModelArk sends a POST request to this URL. The request body has the same structure as the response body of [Retrieve a 3D generation task](shadoweye-get-3d-generation-task-api.md).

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
            "text": "Complete full-body quadrupedal mech robot, orange and black armored, rounded head with glowing blue sensors, 4 articulated mechanical legs, hard-surface sci-fi design, high-detail joints, photorealistic 8K, fully assembled, no missing parts. --mesh_mode Raw --hd_texture true --material PBR --addons HighPack --quality_override 1000000 --use_original_alpha false --bbox_condition [100,100,100] --TAPose false"
        }
    ]
}
```

**material** `string` `Default: PBR`  |  Material type

Controls the material type of the 3D model. Valid values:

* `PBR`: Physically based materials, including base color, metallic, normal, and roughness textures. These provide high realism and physical accuracy under dynamic lighting.

* `Shaded`: Stylized materials, including base color textures and baked lighting.

* `All`: Generates both PBR and Shaded materials.

* `None`: No textures. Generates an untextured model.

**mesh_mode** `string` `Default: Quad`  |  Mesh shape

Controls the mesh shape of the generated model. Valid values:

* `Raw`: Generates a model with triangular faces.

* `Quad`: Generates a model with quadrilateral faces.

**quality_override** `number`  |  Polygon face count

Customizes the number of polygon faces in the 3D model. The values differ by mesh shape:

* When `mesh_mode=Raw`: The value range is `[500, 1000000]`, and the default is `500000`.

* When `mesh_mode=Quad`: The value range is `[1000, 200000]`, and the default is `18000`.

> **Note**

* > If both `quality_override` and `subdivisionlevel` are set, `subdivisionlevel` has no effect.

* > A value ≥150000 is recommended.

**addons** `string`  |  Texture enhancement

Enhances the resolution of texture maps. Valid values:

* `HighPack`: Provides texture maps at 4K resolution.

> **Note**

> If this parameter is not set, texture maps at 2K resolution are generated by default.

**use_original_alpha** `boolean` `Default: false`  |  Transparent area handling

Whether to preserve transparent areas in the input image.

* `true`: Preserves transparent areas. The generated 3D model or texture follows the transparent outline of the original image.

* `false`: Automatically fills transparent areas, which may cause the original transparency effect to be lost.

**bbox_condition** `integer[]`  |  Model bounds

Specifies the width, height, and length of the model bounds, for example, `[100, 100, 100]`.

> **Note**

> Unless you have specific requirements, leave this parameter unset and let the model determine the bounds automatically.

**TAPose** `boolean` `Default: false`  |  Standard rigging pose

Whether to force a standard T\-Pose or A\-Pose rigging pose when generating humanoid models.

* `true`: Forces a standard rigging pose. The model determines whether to use T\-Pose or A\-Pose.

* `false`: Does not force a standard rigging pose. The model decides the pose.

**subdivisionlevel** `string` `Alias: sl`  |  Polygon face count level

Controls the number of polygon faces in the 3D model. The values differ by mesh shape:

* When `mesh_mode=Raw`, valid values:

   * `high` (default): 500K

   * `medium`: 150K

   * `low`: 20K

* When `mesh_mode=Quad`, valid values:

   * `high`: 50K

   * `medium` (default): 18K

   * `low`: 8K

**fileformat** `string` `Default: glb` `Alias: ff`  |  File format

The format of the generated textured 3D model file. Valid values:

* `glb`

* `obj`

* `usdz`

* `fbx`

* `stl`

**hd_texture** `boolean` `Default: false`  |  HD textures

Whether to enable HD textures.

* `true`: Enables HD textures.

* `false`: Does not enable HD textures.

## Response parameters

**id** `string`  |  Task ID

The 3D generation task ID. It is retained for only 7 days, measured from the `created_at` timestamp, and is automatically removed after this period.

Creating a 3D generation task is an asynchronous operation. After obtaining the ID, use [Retrieve a 3D generation task](shadoweye-get-3d-generation-task-api.md) to query the task status. When the task succeeds, the query API returns the URL of the generated 3D file in `file_url`.
