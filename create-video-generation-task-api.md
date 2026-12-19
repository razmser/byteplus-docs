# Create a video generation task

`POST https://ark.ap-southeast.bytepluses.com/api/v3/contents/generations/tasks`

This topic describes the input and output parameters of the API for creating video generation tasks. The model generates a video based on the input text, images, audio, videos, or sample task ID. After generation is complete, you can query the task and obtain the generated video.

> **Must\-read before use**

> Before calling Dreamina\-Seedance\-2.6, Dreamina\-Seedance\-2.5, or Dreamina\-Seedance\-2.5\-flash, read [Must\-read before use](https://ai.byteplus.com/ark/region:ap-southeast-1/docs/seedance-2-5-and-2-6#2.5_compatibility) to understand the parameter constraints for each task type.

> **New models**

> **Dreamina\-Seedance\-2.6** is now publicly available and supports [online trials](https://ai.byteplus.com/ark/region:ap-southeast-1/experience/gen_video?model=dreamina-seedance-2-6-261215) and [API calls](create-video-generation-task-api.md).

> Information about **Dreamina\-Seedance\-2.6\-flash** is available on the [model details page](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dreamina-seedance-2-6-flash). Online trials and API calls will be available soon. Stay tuned.

**Model activation**

Before enabling Dreamina\-Seedance\-2.6, Dreamina\-Seedance\-2.5 series, and Dreamina\-Seedance\-2.0 series models, make sure you meet one of the following conditions:

* **Recommended:**  BytePlus account balance \> USD 30 ([Top up](https://console.byteplus.com/finance/overview))

* **Recommended:**  Purchase a dedicated AI Savings Plan at the USD 30 tier or above and maintain a remaining balance. Purchase entry: [AI Savings Plan](https://console.byteplus.com/common-buy/AI-SavingsPlans%7C%7Cd9urs77og65q382arfog).

* You have purchased a resource pack for the corresponding model with available quota ([Purchase](https://console.byteplus.com/common-buy/ModelArk%7C%7Cd7d6aanpgiftptb9ajcg)).

For detailed rules, see [Activate, use, and cancel Dreamina-Seedance models](seedance-model-activation-usage-and-refund.md).

**Model capabilities**

* **Dreamina\-Seedance\-2.6new** ** and Dreamina\-Seedance\-2.5 series** (video with audio / silent video)

   * **Omni reference\-to\-video**: Input reference images, reference videos, reference audio clips, and an optional text prompt to generate one target video. Audio\-only input is supported. The model supports generating new videos, editing videos, extending videos, and coherently generating videos up to 30 seconds long.

      * **Dreamina\-Seedance\-2.6 and Dreamina\-Seedance\-2.5**: 0\-30 reference images, 0\-10 reference videos, and 0\-10 reference audio clips.

      * **Dreamina\-Seedance\-2.5\-flash**: 0\-10 reference images, 0\-5 reference videos, and 0\-5 reference audio clips.

   * **Image\-to\-video (first and last frames)** : Input a first\-frame image, a last\-frame image, and an optional text prompt to generate one target video.

   * **Image\-to\-video (first frame)** : Input a first\-frame image and an optional text prompt to generate one target video.

   * **Text\-to\-video**: Input a text prompt to generate one target video.

* **Dreamina\-Seedance\-2.0 series** (video with audio / silent video)

   * **Omni reference\-to\-video**: Input reference images (0–9), reference videos (0–3), reference audio clips (0–3), and an optional text prompt to generate one target video. Audio\-only input is not supported; include at least one reference image or video. The models support generating new videos, editing videos, and extending videos.

   * **Image\-to\-video (first and last frames)** : Input a first\-frame image, a last\-frame image, and an optional text prompt to generate one target video.

   * **Image\-to\-video (first frame)** : Input a first\-frame image and an optional text prompt to generate one target video.

   * **Text\-to\-video**: Input a text prompt to generate one target video.

* **Seedance\-1.0\-pro**

   * Supports image\-to\-video (first and last frames), image\-to\-video (first frame), and text\-to\-video.

* **Seedance\-1.0\-pro\-fast**

   * Supports image\-to\-video (first frame) and text\-to\-video.

**Parameter input methods**

> **tip**

* > For `resolution`, `ratio`, `duration`, `frames`, `seed`, `camera_fixed`, and `watermark`, in addition to passing them directly in the request body, you can append `--[parameters]` after the text prompt to use weak validation.

* > Supported parameters and values vary by model. For details, see [Set video output specifications](video-generation-tutorial.md#9fe4cce0). When a parameter or value is invalid or unsupported:

   * > **Conventional method (recommended)**: Pass parameters directly in the request body. This method uses strict validation and returns an error for invalid parameters.

   * > **Legacy method**: Append `--[parameters]` after the text prompt. Invalid parameters are ignored or cause an error.

**Conventional method (recommended): Pass parameters directly in the request body**

```json
{
    "model": "dreamina-seedance-2-0-260128",
    "content": [
        {
            "type": "text",
            "text": "The kitten is yawning at the camera."
        }
    ],
    "resolution": "720p",
    "ratio": "16:9",
    "duration": 5,
    "seed": 11,
    "camera_fixed": false,
    "watermark": true
}
```

**Weak\-validation method: Append **  **`--[parameters]`**  ** after the text prompt**

```json
{
    "model": "dreamina-seedance-2-0-260128",
    "content": [
        {
            "type": "text",
            "text": "The kitten is yawning at the camera. --rs 720p --rt 16:9 --dur 5 --seed 11 --cf false --wm true"
        }
    ]
}
```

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

The references provided to the model for video generation, supporting text, image, audio, video, and sample task ID.

The following combinations are supported:

* Text

* Text (optional) + image

* Text (optional) + video

* Text (optional) + audio (Only Dreamina\-Seedance\-2.6 and Dreamina\-Seedance\-2.5 series support audio\-only input)

* Text (optional) + image + audio

* Text (optional) + image + video

* Text (optional) + video + audio

* Text (optional) + image + video + audio

* Sample task ID: A sample video successfully generated using a Seedance model. The model can generate a high\-quality final video based on the sample.

> **warning**

> Dreamina\-Seedance\-2.6, Dreamina\-Seedance\-2.5 series, and Dreamina\-Seedance\-2.0 series models do not support directly uploading reference images or videos that contain real human faces. ModelArk provides the following solutions to help you create videos with portrait assets. For details, see [the tutorial](seedance-2-0.md#5c67c9a1).

* > Supports using original outputs containing human faces from certain models as input assets

* > Supports using preset digital characters as input assets

* > Supports using authorized real\-person assets as input assets

Text `object`

The input text information for the model to generate a video.

**type** `string` `Required`  |  Content type

`content.type`

The type of the input content. In this case, set the value to `text`.

**text** `string` `Required`  |  Text prompt

`content.text`

Text prompt input to the model, describing the expected generated video.

> **Tip**

* > **Supported prompt languages**: All models support Chinese and English prompts.

   * > **Dreamina\-Seedance\-2.6 and Dreamina\-Seedance\-2.5 series** additionally supports Spanish, Indonesian, Portuguese, Japanese, Malay, Thai, Arabic, Vietnamese, and Korean.

   * > **Dreamina\-Seedance\-2.0 series** additionally supports Spanish, Indonesian, Portuguese, and Japanese.

* > Recommended prompt length: no more than 500 Chinese characters or 1,000 English words. Lengthy text will lead to scattered information, and the model may ignore details and only focus on key points, resulting in missing elements in the generated video.

* > See [Dreamina\-Seedance\-2.0 series prompt guide](seedance-2-0-prompt-guide.md) for more tips on using prompts.

Image `object`

The input image information for the model to generate a video.

**type** `string` `Required`  |  Content type

`content.type`

The type of the input content. In this case, set the value to `image_url`. Supports image URL or image Base64 encoding.

**image_url** `object` `Required`  |  Image object

`content.image_url`

The input image object for the model.

**url** `string` `Required`  |  Image source

`content.image_url.url`

Accepts image URL, Base64\-encoded image, or asset ID.

* URL: Enter the publicly accessible URL of the image.

* Base64 encoding: Convert the local file to a Base64\-encoded string, then submit to the model. Follow the format: `data:image/<image format>;base64,<Base64 encoding>`. Note that `<image format>` must be lowercase, for example `data:image/png;base64,{base64_image}`.

* Asset ID: The ID of a preset asset or digital character image used for video generation. It follows the format `asset://<ASSET_ID>` and can be obtained from the [Digital characters library](https://ai.byteplus.com/ark/region:ap-southeast-1/experience/gen_video?model=dreamina-seedance-2-0-260128).

> **Requirements for uploading a single image**

* > Format: `jpeg`, `png`, `webp`, `bmp`, `tiff`, or `gif`. Dreamina\-Seedance\-2.0 series and later models also support `heic` and `heif`.

* > Aspect ratio (width/height): `[0.4, 2.5]`

* > Width and height (px): `[300, 6000]`

* > Size:

   * > Single image must be less than 30 MB

   * > Request body size does not exceed 64 MB.

   * > Do not use Base64 encoding for large files.

* > Quantity limit:

   * > Image\-to\-video (first frame): 1

   * > Image\-to\-video (first and last frames): 2

   * > Omni reference\-to\-video:

      * > Dreamina\-Seedance\-2.6 and Dreamina\-Seedance\-2.5: 30 images

      * > Dreamina\-Seedance\-2.5\-flash: 10 images

      * > Dreamina\-Seedance\-2.0 series: 9 images

**role** `string`  |  Role/purpose

`content.role`

The location or purpose of the image.

Image\-to\-video (first frame)

**Values for ** **`role`**: Provide one `image_url` object and set `role` to `first_frame`, or omit `role`.

Image\-to\-video (first and last frames)

**Values for ** **`role`**: Provide two `image_url` objects. The `role` field is required.

* First\-frame image: `first_frame`

* Last\-frame image: `last_frame`

> **Tip**

> The first\-frame and last\-frame images can be identical. If their aspect ratios differ, the first frame takes precedence and the last frame is automatically cropped to fit.

Image\-to\-video (reference images)

**Values for ** **`role`**: Required. Set `role` to `reference_image` for every reference image.

> **tip**

* > **Image\-to\-video (first frame)**, **image\-to\-video (first and last frames)**, and **omni reference\-to\-video** (including reference images, videos, and audio) are mutually exclusive and cannot be combined.

* > For omni reference\-to\-video, you can state in the prompt that a reference image is the first and/or last frame to approximate a first/last\-frame plus omni\-reference effect. To ensure that the first and last frames exactly match the specified images, use **image\-to\-video (first and last frames)** instead and set `role` to `first_frame` or `last_frame`.

Video `object`

Video information provided to the model.

ModelArk trusts videos containing human faces generated by Dreamina\-Seedance\-2.6, Dreamina\-Seedance\-2.5 series, and Dreamina\-Seedance\-2.0 series models. You can use the original videos containing human faces generated by these models **under your account within the past 30 days** as input assets for further creation.

For details, see [the tutorial](seedance-portrait-asset-guide.md#trust-model-output).

**type** `string` `Required`  |  Content type

`content.type`

Type of the input; in this case, set to `video_url`.

**video_url** `object` `Required`  |  Video object

`content.video_url`

The video object provided to the model.

**url** `string` `Required`  |  Video source

`content.video_url.url`

Video URL or asset ID.

* Video URL: Enter the public URL of the video.

* Asset ID: The ID of a preset asset or digital character video used for video generation. It follows the format `asset://<ASSET_ID>` and can be obtained from the [digital characters library](https://ai.byteplus.com/ark/region:ap-southeast-1/experience/gen_video?model=dreamina-seedance-2-0-260128).

> **Video input requirements**

* > Video format: `mp4`, `mov`. Supported encoding formats are listed in the table below.

* > Resolution: `480p`, `720p`, `1080p`, `4K`

* > Duration:

   * > **Dreamina\-Seedance\-2.6 and Dreamina\-Seedance\-2.5 series:**

      * > Each video must be 2–30 seconds long. The total duration of all videos must not exceed 30 seconds.

      * > In [video editing tasks](https://ai.byteplus.com/ark/region:ap-southeast-1/docs/seedance-2-5-and-2-6#2.5_task_type_intro), the video identified by the model as the video to edit must be 4–30 seconds long.

   * > **Dreamina\-Seedance\-2.0 series:** Each video must be 2–15 seconds long. The total duration of all videos must not exceed 15 seconds.

* > Quantity limit:

   * > **Dreamina\-Seedance\-2.6 and Dreamina\-Seedance\-2.5:** 10 videos

   * > **Dreamina\-Seedance\-2.5\-flash:** 5 videos

   * > **Dreamina\-Seedance\-2.0 series:** 3 videos

* > Dimensions:

   * > Aspect ratio (width/height): `[0.4, 2.5]`

   * > Width and height (px): `[300, 6000]`

   * > Total pixels:

      * > **Dreamina\-Seedance\-2.6 and Dreamina\-Seedance\-2.5 series:** `[614 × 664 = 407696, 4096 × 2160 = 8847360]`

      * > **Dreamina\-Seedance\-2.0 series:** `[614 × 664 = 407696, 3326 × 2494 = 8295044]`

* > Size: Each video must not exceed 200 MB.

* > Frame rate (FPS): `[24, 60]`

> **Supported video encoding formats**

> |Container Format |Common Extension Name |**MIME** |Supported Encodings |
> |---|---|---|---|
> |MP4 |.mp4 |video/mp4 |Video: H.264/AVC, H.265/HEVC<br><br>Audio: AAC, MP3 |
> |QuickTime |.mov |video/quicktime |Video: H.264/AVC, H.265/HEVC<br><br>Audio: AAC, MP3, PCM |

**role** `string` `Required`  |  Role/purpose

`content.role`

Position or purpose of the video. Fixed to `reference_video`.

Audio `object`

Audio provided to the model. Dreamina\-Seedance\-2.5 series and Dreamina\-Seedance\-2.0 series models support audio input.

**Supported models**:

* **Dreamina\-Seedance\-2.6 and Dreamina\-Seedance\-2.5 series**: Supports audio\-only input and combining audio with images or videos.

* **Dreamina\-Seedance\-2.0 series**: Audio\-only input is not supported; include at least one reference image or video.

**type** `string` `Required`  |  Content type

`content.type`

Type of the input; in this case, set to `audio_url`. Supports audio URL or Base64\-encoded audio string.

**audio_url** `object` `Required`  |  Audio object

`content.audio_url`

Audio object provided to the model.

**url** `string` `Required`  |  Audio source

`content.audio_url.url`

URL, Base64\-encoded string or asset ID of the audio.

* Audio URL: The publicly accessible URL of the audio.

* Base64 encoding: Convert the local file to a Base64\-encoded string, then submit it to the model. Follow the format: `data:audio/<audio format>;base64,<Base64 encoding>`.

   `<audio format>` must be lowercase, for example, `data:audio/wav;base64,{base64_audio}`.

* Asset ID: The ID of a digital character audio asset used for video generation. It follows the format `asset://<ASSET_ID>` and can be obtained from the [digital character library](https://ai.byteplus.com/ark/region:ap-southeast-1/experience/gen_video?model=dreamina-seedance-2-0-260128).

> **Audio input requirements**

* > Format: `wav`, `mp3`

* > Duration:

   * > **Dreamina\-Seedance\-2.6 and Dreamina\-Seedance\-2.5 series:** Each audio clip must be 2–30 seconds long. The total duration of all audio clips must not exceed 30 seconds.

   * > **Dreamina\-Seedance\-2.0 series:** Each audio clip must be 2–15 seconds long. The total duration of all audio clips must not exceed 15 seconds.

* > Quantity limit:

   * > **Dreamina\-Seedance\-2.6 and Dreamina\-Seedance\-2.5:** 10 audio clips

   * > **Dreamina\-Seedance\-2.5\-flash:** 5 audio clips

   * > **Dreamina\-Seedance\-2.0 series:** 3 audio clips

* > Size:

   * > Each audio file must not exceed 15 MB.

   * > The request body size must not exceed 64 MB.

   * > Do not use Base64 encoding for large files.

**role** `string` `Required`  |  Role/purpose

`content.role`

Position or purpose of the audio. Fixed to `reference_audio`.

Draft information `object`

Generate a final video based on a Draft video task ID. For instructions and important notes, see [Draft mode](video-generation-tutorial.md#5acd28c8).

**Supported models**:

* `Dreamina-Seedance-2.5`

**type** `string` `Required`  |  Content type

`content.type`

Type of input content. In this case, set it to `draft_task`.

**draft_task** `object` `Required`  |  Draft task object

`content.draft_task`

Draft task input to the model.

**id** `string` `Required`  |  Draft task ID

`content.draft_task.id`

Draft task ID.

When generating a final video based on a Draft video, the model automatically reuses some parameters. Some parameters must not be provided again, while others can be specified again.

For parameter handling rules, see [Dreamina-Seedance-2.5 Draft mode](https://ai.byteplus.com/ark/region:ap-southeast-1/docs/seedance-2-5-and-2-6#2.5_draft_mode).

Two steps are required:

1. Call this API to generate a Draft video.

2. If the Draft video meets expectations, call this API to generate the final video based on the Draft video task ID returned in Step 1.

> **tip**

* > A Draft video task ID has a validity period, measured from its `created_at` timestamp. The ID automatically becomes invalid when this period expires.

* > Draft video task IDs created at or after 10:00 on October 28, 2026 (UTC+8) are valid for 14 days. IDs created before this time remain valid for seven days. After a Draft video task ID expires, it cannot be used to generate a final video.

**omni_reference_task_typenew** `string` `Default auto`  |  Task type hint

Dreamina\-Seedance\-2.6 and Dreamina\-Seedance\-2.5 series **omni reference\-to\-video tasks** include three subtasks: reference\-to\-video, video editing, and video extension. Different task types have special parameter constraints. To reduce asynchronous errors after task creation, use this parameter to specify the subtask type and validate the corresponding constraints earlier.

* By default, when `omni_reference_task_type=auto`, the model automatically determines the task type from the input assets and prompt, and then validates the parameter values. If the parameters are incompatible with the actual task type, the task triggers an [asynchronous error](https://ai.byteplus.com/ark/region:ap-southeast-1/docs/seedance-2-5-and-2-6#2.5_error_handling) (error code: [InvalidParameter.TaskTypeConstraint](error-codes.md)).

* When `omni_reference_task_type` is explicitly set to `reference`, `edit`, or `extend`, the API validates the special constraints for the specified task when you submit the task. If the request does not meet the requirements, the API immediately returns an error and the task is not created.

> **tip**

> When actually processing the task, the model still further determines the task type based on the prompt. If the actual task type identified by the model does not match the specified value, the task still triggers an [asynchronous error](https://ai.byteplus.com/ark/region:ap-southeast-1/docs/seedance-2-5-and-2-6#2.5_error_handling) (error code: [`InvalidParameter.TaskTypeMismatch`](error-codes.md)). Follow the [prompting guidance for each task type](https://ai.byteplus.com/ark/region:ap-southeast-1/docs/seedance-2-5-and-2-6#2.5_param_constraints) to reduce the chance of errors.

**Supported values:**

* `auto`: The model determines the task type from the input assets and prompt.

* `reference`: A reference\-to\-video task that generates a new video based on reference images, reference videos, or reference audio. When set to `reference`, `ratio` and `duration` have no special constraints.

* `edit`: A video editing task that edits the visuals or audio of an original video. When set to `edit`, `content` must contain at least one `reference_video`, the video identified by the model as the video to edit must be 4–30 seconds long, `ratio` must be `adaptive`, and `duration` must be `-1`.

* `extend`: A video extension task that extends an original video forward or backward. When set to `extend`, `content` must contain at least one `reference_video`, and `ratio` must be `adaptive`.

**Supported models**:

* `Dreamina-Seedance-2.6`

* `Dreamina-Seedance-2.5 series`

**resolution** `string`  |  Video resolution

Output video resolution. Options: `480p`, `720p`, `1080p`, `4k`.

> **Tip**

* > Dreamina\-Seedance\-2.6 and Dreamina\-Seedance\-2.5 1080p and 4K output, and Dreamina\-Seedance\-2.0 4K output, use 10\-bit color depth and H.265/HEVC encoding.

   * > Compared with standard 8\-bit color depth, 10\-bit color depth preserves richer color gradations and smoother tonal transitions, making it suitable for professional video production and HDR content.

   * > H.265/HEVC encoding may not be compatible with some playback environments. If playback fails, upgrade your system, use another device, or try a player such as VLC, MPV, or QuickTime Player. For details, see [Playback compatibility for videos with 10\-bit color depth and H.265/HEVC encoding](seedance-2-0.md#4k_player).

**Supported models**:

* **Seedance\-2.6**: Default `720p`; Options `720p`, `1080p`, `4k`

* **Seedance\-2.5**: Default `720p`; Options `480p`, `720p`, `1080p`, `4k`

* **Seedance\-2.5\-flash**: Default `720p`; Options `480p`, `720p`

* **Seedance\-2.0**: Default `720p`; Options `480p`, `720p`, `1080p`, `4k`

* **Seedance\-2.0\-fast**: Default `720p`; Options `480p`, `720p`

* **Seedance\-2.0\-mini**: Default `720p`; Options `480p`, `720p`

**ratio** `string` `Default adaptive`  |  Video aspect ratio

Aspect ratio of the generated video.

* Supported values: `16:9`, `4:3`, `1:1`, `3:4`, `9:16`, `21:9`, and `adaptive`. The `adaptive` value automatically selects an aspect ratio based on the task type and input.

Value restrictions and `adaptive` behavior by model

|Task type | |Dreamina\-Seedance\-2.6 and Dreamina\-Seedance\-2.5 series |Dreamina\-Seedance\-2.0 series |
|---|---|---|---|
|Text\-to\-video | |Supports specifying an available aspect ratio or allowing the model to select one based on the prompt<br><br>> Supports `adaptive` or a specified aspect ratio |Supports specifying an available aspect ratio or allowing the model to select one based on the prompt<br><br>> Supports `adaptive` or a specified aspect ratio |
|First\-frame or first\-and\-last\-frame image\-to\-video | |**Automatically preserves the aspect ratio of the first\-frame image specified by ** **`first_frame`**<br><br>> Defaults to and only supports `adaptive` |Supports specifying an available aspect ratio or allowing the model to select one based on the first\-frame image<br><br>> Supports `adaptive` or a specified aspect ratio |
|Omni reference\-to\-video |Video editing / video extension |**The model selects the video to edit or extend based on the prompt intent, then automatically preserves the aspect ratio of the selected video; you cannot specify another ratio**<br><br>> Defaults to and only supports `adaptive` |Supports specifying an available aspect ratio or allowing the model to select one based on the video to edit or extend<br><br>> Supports `adaptive` or a specified aspect ratio |
||Reference\-to\-video |Supports specifying an available aspect ratio or allowing the model to select one based on the prompt<br><br>> Supports `adaptive` or a specified aspect ratio |Supports specifying an available aspect ratio or allowing the model to select one based on the prompt<br><br>> Supports `adaptive` or a specified aspect ratio |

Width and height pixel values corresponding to different aspect ratios

For image\-to\-video tasks, if the selected video aspect ratio differs from that of the uploaded image, ModelArk crops the image from the center. For details, see [Image cropping rules](video-generation-tutorial.md#f76aafc8).

|Resolution |Aspect ratio |Width and height in pixels: Dreamina\-Seedance\-2.6 and Dreamina\-Seedance\-2.5 series |Width and height in pixels: Dreamina\-Seedance\-2.0 series |
|---|---|---|---|
|480p<br><br>(not supported by Dreamina\-Seedance\-2.6) |`16:9` |854×480 |864×496 |
||`4:3` |752×560 |752×560 |
||`1:1` |640×640 |640×640 |
||`3:4` |560×752 |560×752 |
||`9:16` |480×854 |496×864 |
||`21:9` |992×432 |992×432 |
|720p |`16:9` |1280×720 |1280×720 |
||`4:3` |1112×834 |1112×834 |
||`1:1` |960×960 |960×960 |
||`3:4` |834×1112 |834×1112 |
||`9:16` |720×1280 |720×1280 |
||`21:9` |1470×630 |1470×630 |
|1080p<br><br>(Dreamina\-Seedance\-2.5\-flash and Dreamina\-Seedance\-2.0\-fast/mini are not currently supported) |`16:9` |1920×1080 |1920×1080 |
||`4:3` |1664×1248 |1664×1248 |
||`1:1` |1440×1440 |1440×1440 |
||`3:4` |1248×1664 |1248×1664 |
||`9:16` |1080×1920 |1080×1920 |
||`21:9` |2206×946 |2206×946 |
|4K<br><br>(Dreamina\-Seedance\-2.5\-flash and Dreamina\-Seedance\-2.0\-fast/mini are not currently supported) |`16:9` |3840×2160 |3840×2160 |
||`4:3` |3326×2494 |3326×2494 |
||`1:1` |2880×2880 |2880×2880 |
||`3:4` |2494×3326 |2494×3326 |
||`9:16` |2160×3840 |2160×3840 |
||`21:9` |4398×1886 |4398×1886 |

> **tip**

> Dreamina\-Seedance\-2.6 and Dreamina\-Seedance\-2.5 series have special constraints for **video editing, video extension, and first\-frame/first\-and\-last\-frame image\-to\-video tasks**. For task definitions, see [Task types and identification criteria](https://ai.byteplus.com/ark/region:ap-southeast-1/docs/seedance-2-5-and-2-6#2.5_task_type_intro).

* > `ratio` only supports `adaptive`; you cannot specify another aspect ratio.

   * > For video editing and extension, the model selects the video to edit or extend based on the prompt intent, then automatically preserves the aspect ratio of the selected video.

   * > For first\-frame and first\-and\-last\-frame image\-to\-video, the model automatically preserves the aspect ratio of the first\-frame image specified by `first_frame`.

**duration** `integer`  |  Video duration

Generated video duration in seconds. Specify either `duration` or `frames`; `frames` takes precedence. To generate a whole\-second video, specify `duration`.

Behavior when `duration` is `-1`

When `duration` is set to `-1`, obtain the generated video duration from the `duration` field returned by the [Retrieve a video generation task API](get-video-generation-task-api.md). Video duration affects billing, so set this parameter carefully.

|Model |Behavior when **duration** is `-1` |
|---|---|
|Dreamina\-Seedance\-2.0 series |The model selects an appropriate whole\-second video length within the valid `duration` range. |
|Dreamina\-Seedance\-2.6 and Dreamina\-Seedance\-2.5 series (video editing) |The model selects the video to edit based on the prompt intent, then automatically keeps the output duration approximately the same as the selected video; you cannot specify another duration.<br><br>> The output duration may be a non\-integer number of seconds.<br><br>> The output may be about 0.4 seconds shorter than the selected video. |
|Dreamina\-Seedance\-2.6 and Dreamina\-Seedance\-2.5 series (other task types) |The model selects an appropriate whole\-second video length within the valid `duration` range. |

> **Returned duration**

> The `duration` returned by the [Retrieve a video generation task API](get-video-generation-task-api.md) is an integer approximation and may differ from the actual duration.

* > Calculation: returned `duration` = actual total frames / 24, rounded down.

* > Example: For a 133\-frame video, the actual duration is 133 / 24 = 5.54 seconds, while the returned `duration` is 5.

> **tip**

> Dreamina\-Seedance\-2.6 and Dreamina\-Seedance\-2.5 series have special constraints for **video editing tasks**. For task definitions, see [Task types and identification criteria](https://ai.byteplus.com/ark/region:ap-southeast-1/docs/seedance-2-5-and-2-6#2.5_task_type_intro).

* > `duration` only supports `-1`; you cannot specify an output duration.

* > The video to edit must be 4–30 seconds long; otherwise, an error is returned.

**Supported models**:

* **Dreamina\-Seedance\-2.6 and Dreamina\-Seedance\-2.5 series**: Default `-1`; Range `[4, 30]`; or set to `-1` (automatic selection)

* **Dreamina\-Seedance\-2.0 series**: Range `[4, 15]`; or set to `-1` (automatic selection)

**frames** `integer`  |  Video frame count

> You only need to specify either duration or frames, and frames takes precedence over duration. If you want to generate a video with fractional seconds, it is recommended to specify frames.

Frame count of the generated video. By specifying the number of frames, you can flexibly control the length of the generated video and generate videos with fractional seconds. Due to the value limit of frames, only certain fractional seconds are supported. You need to calculate the closest number of frames according to the formula.

* Calculation formula: Number of frames = duration × frame rate (24).

* Value range: All integer values in the range `[29, 289]` that fit the format `25 + 4n` are supported, where n is a positive integer.

Example: If you need to generate a 2.4\-second video, the number of frames = 2.4 × 24 = 57.6. However, since frames value cannot be 57.6, you can only select the closest value. The closest number of frames calculated according to 25 + 4n is 57, and the actually generated video is 57 / 24 = 2.375 seconds.

**Range**: `[29, 289]`

**Supported models**:

* `Seedance-1.0-pro`

* `Seedance-1.0-pro-fast`

**generate_audio** `boolean` `Default true`  |  Generate audio

Controls whether the generated video includes sound synchronized with the footage.

* `true`: The video output by the model includes synchronized audio. The model will automatically generate matching human voice, sound effects and background music based on the text prompt and visual content. It is recommended to put dialogue content in double quotes to optimize the audio generation effect. For example: The man stopped the woman and said: "Remember, you can't point at the moon with your finger in the future."

* `false`: The video output by the model is a silent video.

> **tip**

> Audio\-enabled videos generated by Seedance\-2.0 and later versions are dual\-channel (stereo), regardless of the number of input audio channels.

**watermark** `boolean` `Default false`  |  Video watermark

Whether the generated video contains a watermark. Valid values:

* `true`: An `AI Generated` watermark will be displayed in the lower right corner of the generated video.

* `false`: The generated video does not contain a watermark.

**output_formatnew** `string` `Default mp4`  |  Output format

Output video format.

* `mp4`: A general\-purpose format with broad compatibility and standard color precision. It can be played directly in browsers, on mobile devices, in media players, and on distribution platforms.

* `mov`: A high\-color\-precision format for professional workflows. It better preserves color and brightness consistency and is suitable for color grading, keying, compositing, and other professional post\-production tasks. For video editing and extension, using MOV for both input and output is recommended.

> **MOV playback compatibility**

> MOV output uses H.264 video encoding, YUV 4:4:4 chroma sampling, and PCM audio encoding. Some players may not support this combination.

> |Player |macOS |Windows |
> |---|---|---|
> |IINA |● |— |
> |VLC |● |● |
> |MPV |● |● |
> |ffplay |● |● |

**Supported models**:

* `Dreamina-Seedance-2.6`

* `Dreamina-Seedance-2.5 series`

**seed** `integer` `Default -1`  |  Random seed

Seed integer used to control the randomness of generated content. `-1` uses a random number instead.

> **tip**

* > For the same request, if the model receives different seed values, such as not specifying a seed value, setting the seed to \-1 (which will be replaced by a random number), or manually changing the seed value, different results will be generated.

* > For the same request, if the model receives the same seed value, similar results will be generated, but complete consistency is not guaranteed.

**Range**: `[-1, 2147483647]`

**camera_fixed** `boolean` `Default false`  |  Fix camera

> Reference\-image scenarios are not supported.

Whether to fix the camera. Valid values:

* `true`: Fix the camera. ModelArk will append the fixed camera instruction to the user's prompt, but the actual result is not guaranteed.

* `false`: Do not fix the camera.

**Supported models**:

* `Seedance-1.0-pro`

* `Seedance-1.0-pro-fast`

**return_last_frame** `boolean` `Default false`  |  Return last frame

Whether to return the last frame image of the generated video.

* `true`: Return the last frame image of the generated video. Obtain it through the [Retrieve a video generation task API](get-video-generation-task-api.md).

* `false`: Do not return the last frame image of the generated video.

> **Tip**

* > The last frame image is in `jpeg` format and has the same pixel dimensions as the generated video.

* > Whether the last frame image contains a watermark depends on `watermark`: `true` includes a watermark, and `false` does not.

* > Use this parameter to generate multiple consecutive videos: use the last frame of one generated video as the first frame of the next task. For an example, see [the tutorial](video-generation-tutorial.md#141cf7fa).

**draft** `boolean` `Default false`  |  Draft mode

Controls whether to enable draft mode. See [Draft mode](video-generation-tutorial.md#5acd28c8) for detailed instructions and notes.

* `true`: Enable draft mode and generate a preview video to confirm whether the scene structure, shot scheduling, subject motion, and prompt intent meet expectations.

* `false`: Disable draft mode and generate a video normally.

> **Tip**

* > After you enable draft mode, only 480p Draft videos can be generated. Using another resolution causes an error.

* > A Draft video task ID has a validity period, measured from its `created_at` timestamp. The ID automatically becomes invalid when this period expires. Draft video task IDs created at or after 10:00 on October 28, 2026 (UTC+8) are valid for 14 days. IDs created before this time remain valid for seven days. After a Draft video task ID expires, it cannot be used to generate a final video.

* > For parameter restrictions and billing rules, see [Dreamina\-Seedance\-2.5 Draft mode](https://ai.byteplus.com/ark/region:ap-southeast-1/docs/seedance-2-5-and-2-6#2.5_draft_mode).

**Supported models**:

* `Dreamina-Seedance-2.5`

**service_tier** `string` `Default default`  |  Service tier

> Modifying the service tier of a submitted task is not supported.

Specify the service tier type for processing this request. Valid values:

* `default`: Online inference mode, with lower RPM and concurrency quotas (see [Video generation](model-list.md#video-generation)), suitable for scenarios that require low inference latency.

* `flex`: Offline inference mode, with higher TPD quota (see [Video generation](model-list.md#video-generation)), priced at 50% of online inference, suitable for scenarios with high tolerance for inference latency. Dreamina\-Seedance\-2.6, Dreamina\-Seedance\-2.5 series, and Dreamina\-Seedance\-2.0 series models are not currently supported.

**Supported models**:

* `Seedance-1.0-pro`

* `Seedance-1.0-pro-fast`

**callback_url** `string`  |  Callback URL

Fill in the callback notification address for the result of this generation task. When the status of the video generation task changes, ModelArk will send a POST request to this address. The callback request content structure is consistent with the response body of the [Retrieve a video generation task API](get-video-generation-task-api.md).

> **tip**

> The status returned by the callback can be one of the following values:

* > `queued`: In queue.

* > `running`: Task is running.

* > `succeeded`: Task succeeded. If sending fails, that is, no successful delivery confirmation is received within 5 seconds, the callback is sent three times.

* > `failed`: Task failed. If sending fails, that is, no successful delivery confirmation is received within 5 seconds, the callback is sent three times.

* > `expired`: Task timed out, that is, the task has been in the `running` or `queued` state for longer than the expiration time. You can set the expiration time via `execution_expires_after`.

**execution_expires_after** `integer` `Default 172800`  |  Task expiration threshold

The task expiration threshold in seconds, measured from the `created_at` timestamp. The default is 48 hours.

If the task is not completed within this period, it is automatically terminated and marked as `expired`.

Set an appropriate timeout based on your business scenario.

**Range**: `[3600, 259200]`

**priority** `integer` `Default 0`  |  Execution priority

Sets the execution priority of the current request and determines its position in the queue. Value range: `[0, 9]`.

A larger value indicates a higher priority. By default, requests are executed in **FIFO** (First In, First Out) order. After you set a higher priority, the request is inserted before all lower\-priority requests under the same **Endpoint**. **Example**: Assume an Endpoint currently has three queued tasks (`status=queued`), all with the default priority of 0.

```text
Queue: [Task A: priority=0] → [Task B: priority=0] → [Task C: priority=0]
```

If you submit a new request with `priority=5`, the request is moved directly to the front of the queue:

```text
Queue: [New request: priority=5] → [Task A: priority=0] → [Task B: priority=0] → [Task C: priority=0]
```

> **Note**

* > Requests with the same priority are still ordered by FIFO.

* > Priority affects only the queue order. It does not interrupt tasks that are already running (status = `running`).

* > Priority takes effect only within the same Endpoint and does not affect other Endpoints.

**Range**: `[0, 9]`

**safety_identifier** `string`  |  End\-user identifier

Unique identifier of end users, used to help the platform detect users in your application who may violate the ModelArk usage policy. This identifier is an English string, which must be fixed and unique for a single user, and the length cannot exceed 64 characters.

It is recommended to pass in a string generated by hashing the username, user ID or email address to avoid leaking user privacy information.

## Response parameters

**id** `string`  |  Task ID

Video generation task IDs have a validity period, measured from the `created_at` timestamp. An ID automatically becomes invalid when this period expires.

* **Draft video task IDs:**  IDs created at or after 10:00 on October 28, 2026 (UTC+8) are valid for 14 days. IDs created before this time remain valid for seven days. After a Draft video task ID expires, it cannot be used to generate a final video.

* **Other video task IDs:**  Valid for seven days.

The video generation task creation is an asynchronous API. After obtaining the ID, you need to query the status of the video generation task through the [Retrieve a video generation task API](get-video-generation-task-api.md). After the task is successful, the `video_url` of the generated video will be output.
