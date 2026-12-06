# Audio generation API

`POST https://ark.ap-southeast.bytepluses.com/api/v3/contents/generations`

Synchronously generates audio. Supports text\-to\-audio, multimodal reference\-to\-audio, audio track separation, and video translation and dubbing. After a request succeeds, the API directly returns the generated audio, video, or subtitle artifacts.

**Get started with Skills**

|Skill |Function |Suitable tasks |
|---|---|---|
|`seed-audio-1-5-pe` |Optimizes prompts according to the prompt guidelines without calling APIs. If you are unsure how to write audio prompts, have dialogue without performance directions, or have an unstructured draft, provide the original text. The Skill preserves the dialogue and explicit requirements while adding actionable descriptions of performance, music, ambience, sound effects, and timing. |Text\-to\-audio, multimodal reference\-to\-audio, and audio track separation |

1. Run the following command to install the Skill.

   ```bash
   npx --yes skills@latest add "https://arkdocs-en.tos-ap-southeast-1.volces.com/skills/" \
     --skill seed-audio-1-5-pe \
     --yes
   ```

2. Enter the following in the Agent dialog box to start refining your prompt.

   ```text
   Use the seed-audio-1-5-pe Skill to optimize the following prompt. Optimize the text only; do not generate audio:
   <Your prompt>
   ```

**Model capabilities**

**Seed Audio 1.5**

* **Text\-to\-audio**: Provide a text prompt to generate 1 audio clip.

* **Multimodal reference\-to\-audio**: Provide audio (0–6 clips), video (0–1 clip), images (0–1 image), and a text prompt (required) to generate 1 audio clip. Images cannot be provided together with audio or video.

* **Audio track separation**: Provide 1 audio clip and a text prompt (required) to split the audio into up to 6 tracks. Use the prompt to describe combinations such as voice + BGM or voice + sound effects to merge multiple audio categories into one composite track.

* **Video translation and dubbing**: Provide 1 video to return dubbed audio, video, and subtitles. The following two modes are supported:

   * Automatic translation and dubbing: The model translates the speech in the source video, then dubs it using the translation.

   * Dubbing from target\-language subtitles: The model skips translation and dubs directly according to the supplied subtitle text and timeline.

## Authentication

This API supports the following authentication method(s). For details, see [Base URL and authentication](base-url-and-authentication.md).

* API Key authentication. Go to the [API Key Management](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) page. Obtain a long\-lived API key.

---

## Request parameters

### Body parameters

**content** `object[]` `Required`  |  Input content

A list of content passed to the model. The following tasks and input combinations are supported:

**Text\-to\-audio**

* Text

**Multimodal reference\-to\-audio**

* Text + audio

* Text + image

* Text + video

* Text + audio + video

**Audio track separation**

* Text + audio

**Video translation and dubbing**

* Video

> **Note**

* > **Text\-to\-audio, multimodal reference\-to\-audio, audio track separation, and video translation and dubbing are four mutually exclusive tasks and cannot be combined**.

* > **Text prompt**: Up to 1 prompt can be submitted.

* > **Multimodal reference\-to\-audio**: Up to 6 reference audio clips (including voice IDs), 1 reference image, and 1 reference video can be submitted. Images cannot be submitted together with audio or video.

* > **Audio track separation**: Up to 1 audio clip to separate can be submitted. Voice IDs, images, and videos are not supported.

* > **Video translation and dubbing**: Up to 1 video to translate and dub can be submitted. Text, images, and audio are not supported.

Text input `object`

Text input used to specify generated content or audio track separation requirements.

**text** `string` `Required`  |  Text content

`content.text`

The text prompt. Up to 1 prompt can be submitted per request. The maximum length is 10000 characters. Each Chinese character, letter, digit, or symbol counts as one character. Content beyond the limit is automatically truncated.

* This field **is required** for text\-to\-audio, multimodal reference\-to\-audio, and audio track separation tasks.

* Video translation and dubbing tasks **do not support text prompts**.

**type** `string` `Required`  |  Content type

`content.type`

The content type. The value is fixed to `text`.

Audio input `object`

Audio input used to provide reference audio, a reference voice, or audio to separate.

**audio_url** `object` `Required`  |  Audio URL

`content.audio_url`

Audio URL information.

**url** `string` `Required`  |  Audio URL

`content.audio_url.url`

Supports reference audio URLs and voice IDs in the following formats:

* **HTTP(S) URL**: A directly accessible public URL.

* **Base64 encoding**: Convert a local file to a Base64\-encoded string before submitting it to the model. Use the format `data:audio/<audio format>;base64,<Base64 encoding>`, such as `data:audio/wav;base64,{base64_audio}`.

* **speaker ID**: A premium preset voice provided by the platform. Use the format `speaker://<SPEAKER_ID>`.

* **file ID**: A custom voice registered through the Files API. For registration instructions, see [Dola-Seed-Audio-1.5 tutorial](seed-audio-1-5.md). Use the format `file://<FILE_ID>`, such as `file://file-v-20260825114827-6zgrb`.

> **Single audio requirements**

* > **Formats**: `wav`, `mp3`

* > **Duration**:

   * > **Multimodal reference\-to\-audio**: Each audio clip must be `[2, 30]` s. Up to 6 reference audio clips, including voice IDs, can be submitted, with a total duration of no more than 180 seconds.

   * > **Audio track separation**: Each audio clip must be `[2, 360]` seconds. Up to 1 audio clip can be submitted.

* > **Size**:

   * > **Multimodal reference\-to\-audio**: Each audio file must not exceed 15 MB.

   * > **Audio track separation**: Each audio file must not exceed 90 MB.

   * > The overall request body must not exceed 128 MB. Base64 encoding is subject to the request body limit and is suitable only for small files. Use a URL for large audio files.

**role** `string` `Required`  |  Audio purpose

`content.role`

Specifies the purpose of the audio.

* **Multimodal reference\-to\-audio**: Set to `reference_audio`.

* **Audio track separation**: Set to `separate_audio`.

**type** `string` `Required`  |  Content type

`content.type`

The content type. The value is fixed to `audio_url`.

Image input `object`

Image input used to provide a reference image.

**image_url** `object` `Required`  |  Image URL

`content.image_url`

Image URL information.

**url** `string` `Required`  |  Image URL

`content.image_url.url`

The following image URL formats are supported:

* **HTTP(S) URL**: A directly accessible public URL.

* **Base64 encoding**: Convert a local file to a Base64\-encoded string before submitting it to the model. Use the format `data:image/<image format>;base64,<Base64 encoding>`. The `<image format>` value must be lowercase, such as `data:image/png;base64,{base64_image}`.

> **Single image requirements**

* > **Formats**: `jpeg`, `png`, `webp`, `bmp`, `tiff`, `gif`, `heic`, `heif`.

* > **Aspect ratio (width/height)**: `[0.4, 2.5]`.

* > **Width and height (px)**: `[300, 6000]`.

* > **Size**: Each image must not exceed 10 MB. The request body must not exceed 128 MB. Do not use Base64 encoding for large files.

* > **Number of images**: 1.

**role** `string` `Required`  |  Image purpose

`content.role`

Specifies the purpose of the image.

* **Multimodal reference\-to\-audio**: Set to `reference_image`.

**type** `string` `Required`  |  Content type

`content.type`

The content type. The value is fixed to `image_url`.

Video input `object`

Video input used to provide a reference video or a video to translate and dub.

**role** `string` `Required`  |  Video purpose

`content.role`

Specifies the purpose of the video.

* **Multimodal reference\-to\-audio**: Set to `reference_video`.

* **Video translation and dubbing**: Set to `dubbing_video`.

**type** `string` `Required`  |  Content type

`content.type`

The content type. The value is fixed to `video_url`.

**video_url** `object` `Required`  |  Video URL

`content.video_url`

Video URL information.

**url** `string` `Required`  |  Video URL

`content.video_url.url`

Specifies the input video URL. The following formats are supported:

* **HTTP(S) URL**: A directly accessible public URL.

* **TOS URI**: A TOS\-specific resource identifier in the format `tos://<bucket>/<prefix>/<file_name>`. Store the file in an authorized TOS bucket under the same account and project in advance. For authorization instructions, see

   [User TOS authorization](project-configuration.md#4eb1b277).

> **Single video requirements**

* > **Formats**: `mp4`, `mov`.

* > **Resolution**: `360p`, `480p`, `720p`, `1080p`.

* > **Duration**: `[4, 360]` seconds.

* > **Aspect ratio (width/height)**: `[0.4, 2.5]`.

* > **Width and height (px)**: `[300, 6000]`.

* > **Total pixel count**: `[480×360=172800, 2206×946=2086876]`. The product of the width and height must be within `[172800, 2086876]`.

* > **Frame rate (FPS)**: `[12, 60]`.

* > **Size**:

   * > Files submitted through a public HTTP(S) URL must not exceed 200 MB.

   * > TOS objects must not exceed 1 GB.

**model** `string` `Required`  |  Model ID

The ID of the model to invoke. After you [activate the model service](https://ai.byteplus.com/ark/region:ap-southeast-1/openManagement?LLM=%7B%7D&OpenTokenDrawer=false), you can [query the model ID](model-list.md).

You can invoke a model through an endpoint ID to use advanced capabilities such as rate limits, billing types (prepaid or postpaid), status queries, monitoring, and security. For details, see [Obtain an endpoint ID](online-inference-standard.md).

**audio_config** `object`  |  Audio configuration

Output audio configuration.

**loudness_rate** `integer` `Default 0`  |  Volume

`audio_config.loudness_rate`

Adjusts the volume of the generated audio.

**Value range**: `[-50, 100]`. The default value `0` means that the volume is not adjusted. `-50` is approximately 0.5 times the volume, and `100` is approximately 2 times the volume.

> **Note**

> Video translation and dubbing tasks and audio track separation tasks do not support this field. Specifying it returns an error.

**pitch_rate** `integer` `Default 0`  |  Pitch

`audio_config.pitch_rate`

Adjusts the pitch of the generated audio.

**Value range**: `[-12, 12]`. The default value `0` means that the pitch is not adjusted. A larger value indicates a higher pitch.

> **Note**

> Video translation and dubbing tasks and audio track separation tasks do not support this field. Specifying it returns an error.

**sample_rate** `integer`  |  Sample rate

`audio_config.sample_rate`

Specifies the output audio sample rate. The default and valid values depend on the output audio format:

* For `mp3`, `wav`, and `pcm`, the default is `44100`. Valid values are `8000`, `16000`, `24000`, `32000`, `44100`, and `48000`.

* For `ogg_opus`, the default and only supported value is `48000`.

**speech_rate** `integer` `Default 0`  |  Speech rate

`audio_config.speech_rate`

Adjusts the speech rate of the generated audio.

**Value range**: `[-50, 100]`. The default value `0` means that the speech rate is not adjusted. `-50` is approximately 0.5 times the speed, and `100` is approximately 2 times the speed.

> **Note**

> Video translation and dubbing tasks and audio track separation tasks do not support this field. Specifying it returns an error.

**dubbing_config** `object`  |  Video translation and dubbing configuration

Video translation and dubbing configuration.

Video translation and dubbing configuration.

> **Note**

> This field takes effect only when `content` contains a video asset whose `role` is `dubbing_video`, indicating a video translation and dubbing task. Otherwise, configuring this field returns an error.

**target_language** `string` `Required`  |  Target language

`dubbing_config.target_language`

The target language for video translation and dubbing. The following 30 languages are supported:

|Value |Language |Value |Language |
|---|---|---|---|
|`zh` |Chinese |`en` |English |
|`ja` |Japanese |`ko` |Korean |
|`de` |German |`fr` |French |
|`pt-BR` |Portuguese (Brazil) |`th` |Thai |
|`id` |Indonesian |`vi` |Vietnamese |
|`ms` |Malay |`fil` |Filipino |
|`it` |Italian |`ru` |Russian |
|`nl` |Dutch |`pl` |Polish |
|`tr` |Turkish |`sv` |Swedish |
|`es-ES` |Spanish (Spain) |`es-MX` |Spanish (Mexico) |
|`ar` |Arabic |`pt-PT` |Portuguese (Portugal) |
|`fi` |Finnish |`da` |Danish |
|`no` |Norwegian |`cs` |Czech |
|`hu` |Hungarian |`el` |Greek |
|`ro` |Romanian |`hi` |Hindi |

**custom_subtitle** `object`  |  External subtitles

`dubbing_config.custom_subtitle`

External subtitles in the target language used for video translation and dubbing. When this field is specified, the model skips automatic translation and generates dubbing strictly according to the subtitle text and timeline. If this field is omitted, the model automatically translates the speech in the input video.

> **Note**

* > This field and `glossaries` are mutually exclusive and cannot be specified together.

* > The actual language of the subtitle text must match `target_language`.

* > Subtitles must use UTF\-8 encoding. The sequence numbers and timeline must comply with the SRT specification.

* > Subtitle timestamps must be in order. They cannot be negative, have a start time greater than or equal to the end time, overlap with adjacent subtitle entries, or exceed the input video duration.

* > The time window of each subtitle entry, calculated as the end time minus the start time, must not exceed 15 seconds.

* > The model does not rewrite subtitle text, reorder the timeline, or automatically compress or adjust the dubbing speech rate.

**format** `string` `Required`  |  Subtitle format

`dubbing_config.custom_subtitle.format`

The subtitle format. The value is fixed to `srt`.

**url** `string` `Required`  |  Subtitle URL

`dubbing_config.custom_subtitle.url`

Specifies the URL of an SRT subtitle file. The following formats are supported:

* **HTTP(S) URL**: A directly accessible public URL.

* **TOS URI**: A TOS\-specific resource identifier in the format `tos://<bucket>/<prefix>/<file_name>`. Store the file in an authorized TOS bucket under the same account and project in advance. For authorization instructions, see

   [User TOS authorization](project-configuration.md#4eb1b277).

**dialogue_enhancement** `string` `Default off`  |  Voice enhancement

`dubbing_config.dialogue_enhancement`

Specifies the voice enhancement level. Voice enhancement lowers background audio while preserving background music and ambience, making dubbed voices clearer and more prominent relative to the background.

Valid values:

* `off`: Does not apply voice enhancement. The output is the same as when this field is omitted. Suitable for assets with clear voices, such as talking\-head videos and studio recordings.

* `low`: Slightly lowers the background. Voices become more stable while the background listening experience remains mostly unchanged. Suitable for assets with slightly loud background music and a quiet environment.

* `medium`: Automatically lowers the background during speech and restores it during pauses. Voices become noticeably clearer while background music and ambience remain intact. Suitable for assets where voices clearly compete with background music or environmental sound.

* `high`: Significantly lowers the background to make voices most prominent without completely removing the background. Suitable for assets where voices are heavily masked by noise, such as streets, exhibitions, and event venues.

> **Note**

> Voice enhancement incurs no additional charges.

**glossaries** `object[]`  |  List of terms or hot words

`dubbing_config.glossaries`

A list of terms or hot words used for video translation and dubbing. Up to 20 word pairs can be provided.

> **Note**

* > This field and `custom_subtitle` are mutually exclusive and cannot be specified together.

* > **Term**: Guides the model to use a specified translation, with `source` ≠ `target`. Both `source` and `target` must be provided. For example, set `source` to `ModelArk` and `target` to `火山方舟`.

* > **Hot word**: Increases recognition accuracy for a specified word, with `source` = `target`. `source` must be provided, and `target` can be omitted. For example, set `source` to `ModelArk` and either set `target` to the same word or omit it.

**source** `string` `Required`  |  Source word

`dubbing_config.glossaries.source`

A term or hot word in the source language. Each term or hot word must not exceed 50 characters or 5 words.

**target** `string`  |  Target word

`dubbing_config.glossaries.target`

The translation in the target language. Required for a term; can be omitted for a hot word. Each term or hot word must not exceed 50 characters or 5 words.

**include** `string[]`  |  Additional artifacts

Specifies additional artifacts to return in addition to audio.

* `video_url`: Returns a video that contains the generated audio. **The output video format is the same as the input video format. This value is supported only for reference\-video\-to\-audio and video translation and dubbing tasks**.

* `subtitles.srt`: Returns SRT subtitles for the generated audio. **This value is supported only for text\-to\-audio, multimodal reference\-to\-audio, and video translation and dubbing tasks**.

* `subtitles.jsonl`: Returns JSONL subtitles for the generated audio. **This value is supported only for text\-to\-audio, multimodal reference\-to\-audio, and video translation and dubbing tasks**.

* `subtitles_source.srt`: Returns SRT subtitles for the original speech in the input video. **This value is supported only for video translation and dubbing tasks**.

* `subtitles_source.jsonl`: Returns JSONL subtitles for the original speech in the input video. **This value is supported only for video translation and dubbing tasks**.

> **Note**

* > SRT subtitles use sentence\-level timestamps.

* > JSONL subtitles use character\-level timestamps for multimodal reference\-to\-audio tasks and sentence\-level timestamps for video translation and dubbing tasks.

* > When a video translation and dubbing task uses external subtitles (that is, `dubbing_config.custom_subtitle` is configured), no subtitle files are returned. Even if `include` contains `subtitles.srt`, `subtitles.jsonl`, `subtitles_source.srt`, or `subtitles_source.jsonl`, the request does not return an error, but the corresponding subtitle files are not returned.

**output_format** `string` `Default wav`  |  Output audio format

Specifies the output audio format. Valid values:

* `wav`

* `mp3`

* `pcm`

* `ogg_opus`

**watermark** `boolean` `Default false`  |  Audio watermark

Controls whether to add an audio rhythm identifier to the end of generated audio.

* `true`: Add an audio rhythm identifier.

* `false`: Do not add an audio rhythm identifier.

## Response parameters

**created** `integer`  |  Creation time

The Unix timestamp when this request was created, in seconds.

**id** `string`  |  Request ID

The unique request ID for this audio generation request.

**model** `string`  |  Model version

The model version actually used for this request.

**audio_config** `object`  |  Effective audio configuration

The effective output audio configuration.

**loudness_rate** `integer`  |  Effective volume

`audio_config.loudness_rate`

The effective volume adjustment value (`[-50, 100]`).

**pitch_rate** `integer`  |  Effective pitch

`audio_config.pitch_rate`

The effective pitch adjustment value (`[-12, 12]`).

**sample_rate** `integer`  |  Effective sample rate

`audio_config.sample_rate`

The output audio sample rate actually used: `8000`, `16000`, `24000`, `32000`, `44100`, or `48000`.

**speech_rate** `integer`  |  Effective speech rate

`audio_config.speech_rate`

The effective speech rate adjustment value (`[-50, 100]`).

**content** `object`  |  Generated artifacts

The audio, video, and subtitle artifacts generated by this request.

**audios** `object[]`  |  Audio list

`content.audios`

The list of generated audio tracks. Multimodal reference\-to\-audio tasks and video translation and dubbing tasks return up to 1 track. Audio track separation tasks return up to 6 tracks.

**url** `string`  |  Audio download URL

`content.audios.url`

The audio file download URL. The URL is valid for 24 hours and supports up to 100 downloads. Download and transfer the file before it expires.

**description** `string`  |  Track description

`content.audios.description`

A description of a separated track. This field applies only to audio track separation tasks and is generated by the model based on the track content.

**type** `string`  |  Track type

`content.audios.type`

The track type for an audio track separation task:

* `speaker`: Voice.

* `sfx`: Sound effects.

* `bgm`: Background audio.

* `composite`: A composite track that contains multiple merged audio categories.

> **Note**

* > `composite` is returned only when the text prompt explicitly requests merging multiple audio categories into one track.

* > The merged audio categories are described by `description`.

* > A composite track is billed based on the output audio duration, not multiplied by the number of merged audio categories.

**subtitles** `object[]`  |  Generated\-audio subtitles

`content.subtitles`

The list of subtitles for generated audio, returned according to `include`. JSONL subtitles use character\-level timestamps for multimodal reference\-to\-audio tasks and sentence\-level timestamps for video translation and dubbing tasks. This field is not returned when external subtitles are used for video translation and dubbing.

**format** `string`  |  Subtitle format

`content.subtitles.format`

The actual subtitle file format returned: `srt` or `jsonl`.

**url** `string`  |  Subtitle download URL

`content.subtitles.url`

The subtitle file download URL. The URL is valid for 24 hours and supports up to 100 downloads. Download and transfer the file before it expires.

**subtitles_source** `object[]`  |  Original\-speech subtitles

`content.subtitles_source`

The list of subtitles for the original speech in the input video, returned according to `include`. This field applies only to video translation and dubbing tasks. This field is not returned when external subtitles are used for video translation and dubbing.

**format** `string`  |  Subtitle format

`content.subtitles_source.format`

The actual subtitle file format returned: `srt` or `jsonl`.

**url** `string`  |  Subtitle download URL

`content.subtitles_source.url`

The subtitle file download URL. The URL is valid for 24 hours and supports up to 100 downloads. Download and transfer the file before it expires.

**video_url** `string`  |  Video download URL

`content.video_url`

The generated video download URL. This field is returned only when the input contains a video and `include` contains `video_url`. The generated video format is the same as the input video format. The URL is valid for 24 hours and supports up to 100 downloads.

**dubbing_config** `object`  |  Effective video translation and dubbing configuration

The video translation and dubbing configuration. Only the target language actually used is returned.

**target_language** `string`  |  Effective target language

`dubbing_config.target_language`

The target language actually used. The value is one of the 30 languages supported by the request field.

**error** `object`  |  Error information

Error information returned within the request. This field is not returned when the request succeeds. If the HTTP request fails, error information is returned in a separate error response structure.

**code** `string`  |  Error code

`error.code`

The error code.

**message** `string`  |  Error message

`error.message`

The error message.

**output_format** `string`  |  Output audio format

The actual output audio format: `wav`, `mp3`, `pcm`, or `ogg_opus`.

**usage** `object`  |  Usage statistics

Usage statistics for this request.

**duration_ms** `integer`  |  Audio duration

`usage.duration_ms`

The duration of the model's original audio output, in milliseconds. This duration is used as the billable audio usage.

> **Note**

* > For **audio track separation tasks**, the maximum value is 2160000 ms (2160 s = 360 s x 6). For **other tasks**, the maximum value is 360000 ms (360 s).

* > For **video translation and dubbing tasks**, the output audio duration is the same as the input video duration.

**final_duration_ms** `integer`  |  Final audio duration

`usage.final_duration_ms`

The post\-processed audio duration, in milliseconds. This value may differ from `duration_ms`.
