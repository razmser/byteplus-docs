# Migrate from Seed Audio 1.0 to 1.5

Dola\-Seed\-Audio\-1.5 (referred to as Seed\-Audio\-1.5) improves generation duration, language support, and the number of reference assets. It also adds reference\-video\-to\-audio, audio track separation, and video translation and dubbing.

Seed\-Audio\-1.5 uses the ModelArk Content Generation API, which differs from the OpenSpeech API used by Seed\-Audio\-1.0. This guide is for users upgrading from Seed\-Audio\-1.0 to Seed\-Audio\-1.5 and explains the API, authentication, request field, and response field changes required for migration.

## Key advantages of Seed\-Audio\-1.5

Compared with Seed\-Audio\-1.0, Seed\-Audio\-1.5 improves long\-audio, multilingual, and multi\-reference\-asset generation capabilities. It also adds capabilities such as video reference, audio track separation, and video translation and dubbing.

|Model capability | |Seed\-Audio\-1.0 |Seed\-Audio\-1.5 |
|---|---|---|---|
|Text\-to\-audio ||● |● |
|Multimodal reference\-to\-audio |Text + audio |● |● |
||Text + image |● |● |
||Text + video |\- |● |
||Text + audio + video |\- |● |
|Audio track separation ||\- |●, outputs up to 6 audio tracks; supports vocals, sound effects, background music, and composite tracks |
|Video translation and dubbing ||\- |●, supports automatic translation and dubbing or dubbing from target\-language subtitles; optionally outputs the translated and dubbed video, source\-language subtitles, and target\-language subtitles |
|Maximum number of reference assets ||1 image or 3 audio clips |1 image, up to 6 audio clips (total duration no more than 180 seconds), 1 video; note that image cannot be passed in together with audio or video |
|Maximum prompt length ||3000 characters |10000 characters |
|Output audio duration ||Up to 2 minutes |Up to 6 minutes |
|Supported languages ||20 languages |29 languages for generation scenarios; the video translation and dubbing task supports Chinese and English source videos and 30 target languages |
|Subtitle output |Return format |Embedded subtitle object |SRT or JSONL subtitle files; video translation and dubbing can return source\-language and target\-language subtitles |
||Timestamp granularity |Sentence\-level and character/word\-level timestamps |SRT provides subtitle\-entry\-level or sentence\-level timelines. JSONL provides character\-level timestamps in generation scenarios and sentence\-level timestamps in video translation and dubbing scenarios. |

## Examples for comparison

This section uses text\-to\-audio and reference\-audio\-to\-audio scenarios as examples to compare the differences in request and response structures between Seed\-Audio\-1.5 and Seed\-Audio\-1.0. For more usage examples of Seed\-Audio\-1.5, see [Dola-Seed-Audio-1.5 tutorial](seed-audio-1-5.md).

**Text\-to\-audio**

|Seed\-Audio\-1.0 |Seed\-Audio\-1.5 |
|---|---|
|Request example<br><br>```Bash```<br>```curl https://voice.ap-southeast-1.bytepluses.com/api/v3/tts/create \```<br>```  -H "Content-Type: application/json" \```<br>```  -H "X-Api-Key: $SEED_AUDIO_1_0_API_KEY" \```<br>```  -d '{```<br>```  "model": "seed-audio-1.0",```<br>```  "text_prompt": "A female voice says clearly and naturally: Welcome to audio generation. Duration: about 5 seconds. No background music.",```<br>```  "audio_config": {```<br>```    "format": "wav",```<br>```    "sample_rate": 44100```<br>```  },```<br>```  "watermark": {```<br>```    "aigc_watermark": true```<br>```  }```<br>```}'```<br>``````<br>``````<br>``````<br> |Request example<br><br>```Bash```<br>```curl https://ark.ap-southeast.bytepluses.com/api/v3/contents/generations \```<br>```  -H "Content-Type: application/json" \```<br>```  -H "Authorization: Bearer $ARK_API_KEY" \```<br>```  -d '{```<br>```  "model": "dola-seed-audio-1-5-261128",```<br>```  "content": [```<br>```    {```<br>```      "type": "text",```<br>```      "text": "A female voice says clearly and naturally: Welcome to audio generation. Duration: about 5 seconds. No background music."```<br>```    }```<br>```  ],```<br>```  "output_format": "wav",```<br>```  "audio_config": {```<br>```    "sample_rate": 44100```<br>```  },```<br>```  "watermark": true```<br>```}'```<br> |
|Response example<br><br>```HTTP```<br>```status: 200```<br>```X-Tt-Logid: 2026070219553428A01BE5CBAB2D831E92```<br>``````<br>```{```<br>```  "audio": "<BASE64_AUDIO>",```<br>```  "duration": 5.0,```<br>```  "original_duration": 5.0,```<br>```  "url": "https://example.com/generated/audio.wav"```<br>```}```<br>``````<br>``````<br>``````<br>``````<br>``````<br>``````<br>``````<br>``````<br>``````<br>``````<br>``````<br>``````<br>``````<br>``````<br> |Response example<br><br>```JSON```<br>``````<br>``````<br>``````<br>```{```<br>```  "id": "<REQUEST_ID>",```<br>```  "model": "<ACTUAL_MODEL_VERSION>",```<br>```  "content": {```<br>```    "audios": [```<br>```      {```<br>```        "url": "https://example.com/generated/audio.wav"```<br>```      }```<br>```    ]```<br>```  },```<br>```  "output_format": "wav",```<br>```  "audio_config": {```<br>```    "sample_rate": 44100```<br>```  },```<br>```  "created": 1779348818,```<br>```  "usage": {```<br>```    "duration_ms": 5000,```<br>```    "final_duration_ms": 5000```<br>```  }```<br>```}```<br> |

**Reference audio\-to\-audio**

|Seed\-Audio\-1.0 |Seed\-Audio\-1.5 |
|---|---|
|Request example<br><br>```Bash```<br>```curl https://voice.ap-southeast-1.bytepluses.com/api/v3/tts/create \```<br>```  -H "Content-Type: application/json" \```<br>```  -H "X-Api-Key: $SEED_AUDIO_1_0_API_KEY" \```<br>```  -d '{```<br>```  "model": "seed-audio-1.0",```<br>```  "text_prompt": "Use the voice from @Audio 1 to say: Welcome to audio generation",```<br>```  "references": [```<br>```    {```<br>```      "audio_url": "https://example.com/reference.wav"```<br>```    }```<br>```  ],```<br>```  "audio_config": {```<br>```    "format": "wav",```<br>```    "sample_rate": 44100```<br>```  }```<br>```}'```<br>``````<br>``````<br>``````<br>``````<br>``````<br>``````<br>``````<br> |Request example<br><br>```Bash```<br>```curl https://ark.ap-southeast.bytepluses.com/api/v3/contents/generations \```<br>```  -H "Content-Type: application/json" \```<br>```  -H "Authorization: Bearer $ARK_API_KEY" \```<br>```  -d '{```<br>```  "model": "dola-seed-audio-1-5-261128",```<br>```  "content": [```<br>```    {```<br>```      "type": "audio_url",```<br>```      "audio_url": {```<br>```        "url": "https://example.com/reference.wav"```<br>```      },```<br>```      "role": "reference_audio"```<br>```    },```<br>```    {```<br>```      "type": "text",```<br>```      "text": "Use the voice from @Audio 1 to say: Welcome to audio generation"```<br>```    }```<br>```  ],```<br>```  "output_format": "wav",```<br>```  "audio_config": {```<br>```    "sample_rate": 44100```<br>```  }```<br>```}'```<br> |
|Response example<br><br>```HTTP```<br>```status: 200```<br>```X-Tt-Logid: 2026070219553428A01BE5CBAB2D831E92```<br>``````<br>```{```<br>```  "audio": "<BASE64_AUDIO>",```<br>```  "duration": 3.2,```<br>```  "original_duration": 3.2,```<br>```  "url": "https://example.com/generated/audio.wav"```<br>```}```<br>``````<br>``````<br>``````<br>``````<br>``````<br>``````<br>``````<br>``````<br>``````<br>``````<br>``````<br>``````<br>``````<br>``````<br> |Response example<br><br>```JSON```<br>``````<br>``````<br>``````<br>```{```<br>```  "id": "<REQUEST_ID>",```<br>```  "model": "<ACTUAL_MODEL_VERSION>",```<br>```  "content": {```<br>```    "audios": [```<br>```      {```<br>```        "url": "https://example.com/generated/audio.wav"```<br>```      }```<br>```    ]```<br>```  },```<br>```  "output_format": "wav",```<br>```  "audio_config": {```<br>```    "sample_rate": 44100```<br>```  },```<br>```  "created": 1779348818,```<br>```  "usage": {```<br>```    "duration_ms": 3200,```<br>```    "final_duration_ms": 3200```<br>```  }```<br>```}```<br> |

## Key changes

### Endpoint and authentication

Seed\-Audio\-1.5 and Seed\-Audio\-1.0 use different APIs, request URLs, and authentication methods.

|Item |Seed\-Audio\-1.0 |Seed\-Audio\-1.5 |
|---|---|---|
|Request URL |`POST https://voice.ap-southeast-1.bytepluses.com/api/v3/tts/create` |`POST https://ark.ap-southeast.bytepluses.com/api/v3/contents/generations` |
|Authentication |* Current: `X-Api-Key: <API_KEY>`<br><br>* Legacy: `X-Api-App-Id` and `X-Api-Access-Key` |`Authorization: Bearer $ARK_API_KEY`<br><br>> Visit the [API Key management page](https://ai.byteplus.com/ark/region:ap-southeast-1/apikey) to obtain an API key. |

### Billing and usage

This section describes the changes in billing and usage for Seed\-Audio\-1.5 and Seed\-Audio\-1.0.

* Seed\-Audio\-1.0 uses `original_duration` to record billable usage, with the unit in seconds. Seed\-Audio\-1.5 uses `usage.duration_ms` to record billable usage duration, with the unit in milliseconds.

* Seed\-Audio\-1.0 and Seed\-Audio\-1.5 belong to different services. The resource pack balance, free quota, and rate limiting configuration of Seed\-Audio\-1.0 will not be automatically migrated to Seed\-Audio\-1.5. The final billing method, pricing, and free quota of Seed\-Audio\-1.5 are subject to the official billing documentation and the console display.

### Field mapping

The following tables list request and response fields that changed, were added, or were removed between Seed\-Audio\-1.0 and Seed\-Audio\-1.5. For complete field descriptions, see the [Seed-Audio-1.0 API documentation](https://docs.byteplus.com/en/docs/byteplusvoice/seedaudio-01) and [Audio generation API](generate-audio-api.md).

**Request fields**

|Seed\-Audio\-1.0 |Seed\-Audio\-1.5 |Change type |Description |
|---|---|---|---|
|`model` |`model` |Value adjustment |* 1.0: Use `seed-audio-1.0`.<br><br>* 1.5: Use `dola-seed-audio-1-5-261128`. |
|`references` |`content` |Structural adjustment |* 1.0: Use the optional `references` array to pass reference assets, and use `@Audio N` in `text_prompt` to reference audio in array order.<br><br>* 1.5: Use the required `content` array to uniformly pass in text and reference assets, and distinguish content types through `type`. |
|`text_prompt` |`content[].text` |Structural adjustment |* 1.0: Use the top\-level `text_prompt` to pass in the prompt, with a maximum length of 3000 characters.<br><br>* 1.5: Use text elements in the `content` array to pass in the prompt, with the maximum length increased to 10000 characters; no text is passed in video translation and dubbing scenarios. |
|N/A |`content[].type` |Added field |1.5 adds the `type` field to declare the input content type. Supported values are `text`, `image_url`, `video_url`, and `audio_url`. |
|N/A |`content[].role` |Added field |1.5 adds the `role` field. Except for text elements in text\-to\-audio tasks, each asset must explicitly specify `role`: multimodal reference\-to\-audio uses `reference_audio`, `reference_image`, or `reference_video` according to the asset type; audio track separation and video translation and dubbing use `separate_audio` and `dubbing_video`, respectively. |
|`references[].audio_url` |`content[].audio_url.url` |Structural adjustment |* 1.0: Pass in the audio URL in `references[].audio_url`. WAV, MP3, PCM, and OGG_OPUS are supported; each segment must be no longer than 30 seconds and no larger than 10 MB, with up to 3 segments allowed.<br><br>* 1.5: Pass in the audio URL in `content[].audio_url.url`. Only WAV and MP3 are supported; each segment must be 2–30 seconds and no larger than 15 MB, with up to 6 segments allowed and a total duration of no more than 180 seconds. |
|`references[].audio_data` |`content[].audio_url.url` |Structural adjustment |* 1.0: Use the separate `audio_data` field to pass Base64 audio; the audio restrictions are the same as `references[].audio_url`.<br><br>* 1.5: Pass in Base64 audio in `content[].audio_url.url`. The audio restrictions are the same as the URL method. |
|`references[].speaker` |`content[].audio_url.url` |Value adjustment |* 1.0: Directly pass in the voice ID, and `speaker`, `audio_data`, and `audio_url` are mutually exclusive.<br><br>* 1.5: Platform preset premium voices are passed in using the `speaker://<SPEAKER_ID>` URI; custom voices can be uploaded through the Files API and passed in using the `file://<FILE_ID>` URI; voice IDs and audio URLs jointly occupy the quota of up to 6 reference audio segments. |
|`references[].image_url` |`content[].image_url.url` |Structural adjustment |* 1.0: Pass in the image URL in `references[].image_url`. JPEG, PNG, and WebP are supported; at most 1 image can be passed in, with a size no larger than 10 MB, and it cannot be mixed with reference audio.<br><br>* 1.5: Pass in the image URL in `content[].image_url.url`. JPEG, PNG, WebP, BMP, TIFF, GIF, HEIC, and HEIF are supported; at most 1 image can be passed in, with a size no larger than 10 MB. Base64 input is subject to the 128 MB request body limit, and images cannot be passed in together with audio or video. |
|`references[].image_data` |`content[].image_url.url` |Structural adjustment |* 1.0: Use the separate `image_data` field to pass Base64 images; the image restrictions are the same as `references[].image_url`.<br><br>* 1.5: Pass in Base64 images in `content[].image_url.url`; the image restrictions are the same as the URL method. |
|N/A |`content[].video_url.url` |Added field |1.5 adds video input. Pass 1 MP4 or MOV video through an HTTP/HTTPS URL or TOS URI, and use `content[].role` to distinguish video reference and video translation and dubbing tasks. The video duration must be 4–360 seconds. |
|`audio_config.format` |`output_format` |Structural adjustment |* **Seed\-Audio\-1.0**: Set `audio_config.format`.<br><br>* **Seed\-Audio\-1.5**: Set the top\-level `output_format`. |
|`audio_config` |`audio_config` |Requiredness adjustment |* 1.0: Configure output fields through `audio_config`.<br><br>* 1.5: `audio_config` and its child fields can be omitted; default values are used when omitted. |
|`audio_config.sample_rate` |`audio_config.sample_rate` |Value adjustment |* 1.0: The field name and type remain unchanged; the default value for WAV and PCM is `40000`.<br><br>* 1.5: The field name and type remain unchanged; the default value for WAV and PCM is `44100`, and `40000` is no longer supported. |
|`audio_config.speech_rate` |`audio_config.speech_rate` |Applicable scenario adjustment |* The field name, type, and value range are consistent between 1.0 and 1.5.<br><br>* 1.5: Text\-to\-audio and multimodal reference\-to\-audio support this field; audio track separation and video translation and dubbing do not support it. |
|`audio_config.loudness_rate` |`audio_config.loudness_rate` |Applicable scenario adjustment |* The field name, type, and value range are consistent between 1.0 and 1.5.<br><br>* 1.5: Text\-to\-audio and multimodal reference\-to\-audio support this field; audio track separation and video translation and dubbing do not support it. |
|`audio_config.pitch_rate` |`audio_config.pitch_rate` |Applicable scenario adjustment |* The field name, type, and value range are consistent between 1.0 and 1.5.<br><br>* 1.5: Text\-to\-audio and multimodal reference\-to\-audio support this field; audio track separation and video translation and dubbing do not support it. |
|`audio_config.enable_subtitle` |`include` |Type adjustment |* 1.0: Use the `audio_config.enable_subtitle` Boolean switch to control subtitle return.<br><br>* 1.5: Use the `include` string array to declare returning SRT or JSONL subtitle files. |
|N/A |`include` |Added field |1.5 adds the `include` field for additional artifacts. Text\-to\-audio, multimodal reference\-to\-audio, and video translation and dubbing tasks support `subtitles.srt` and `subtitles.jsonl`; reference\-video\-to\-audio and video translation and dubbing tasks support `video_url`; video translation and dubbing tasks also support `subtitles_source.srt` and `subtitles_source.jsonl`. |
|N/A |`dubbing_config` |Added field |1.5 adds video translation and dubbing configuration: use `target_language` to specify the target language, `glossaries` to configure terms or hot words for automatic translation and dubbing, `custom_subtitle` to pass UTF\-8 SRT target\-language subtitles, and `dialogue_enhancement` to configure vocal enhancement. `custom_subtitle` and `glossaries` are mutually exclusive. |
|`watermark.aigc_watermark` |`watermark` |Type adjustment |1.0 uses `watermark.aigc_watermark` to control the visible watermark. 1.5 uses the top\-level `watermark` field to control whether an audio rhythm identifier is added at the end of generated audio. |
|`watermark.aigc_metadata` |N/A |Removed field |1.5 no longer supports client\-defined invisible watermark metadata; the platform handles invisible watermarks. |

**Response fields**

|Seed\-Audio\-1.0 |Seed\-Audio\-1.5 |Change type |Description |
|---|---|---|---|
|`code`, `message` |`error` |Structural adjustment |* 1.0: Use the top\-level `code` and `message` to return error information.<br><br>* 1.5: Use the `error` object to return error information. This field is not returned on success. The HTTP status code also indicates the request result. |
|`audio` |N/A |Removed field |1.5 no longer returns Base64 audio; download generated audio through its URL. |
|`url` |`content.audios[].url` |Structural adjustment |* 1.0: Return a single top\-level audio URL, valid for 2 hours.<br><br>* 1.5: Return an array of audio objects in `content.audios[]`. Audio track separation tasks can return up to 6 tracks. Each URL is valid for 24 hours and supports up to 100 downloads. |
|N/A |`content.audios[].type` |Added field |1.5 identifies each separated track through `type`: `speaker` (vocals), `sfx` (sound effects), `bgm` (background music), or `composite` (composite track). |
|N/A |`content.audios[].description` |Added field |1.5 returns a track description for audio track separation. For a composite track, this field describes the merged audio categories. |
|N/A |`content.video_url` |Added field |1.5 returns the video URL for video translation and dubbing or reference\-video generation. |
|`subtitle` |`content.subtitles[]`, `content.subtitles_source[]` |Structural adjustment |* 1.0: Return embedded subtitle objects, including `text`, `sentences[]`, `sentences[].words[]`, and millisecond\-level timestamps.<br><br>* 1.5: Return arrays of SRT or JSONL subtitle files. Generated\-language subtitles are returned in `content.subtitles[]`, and source\-language subtitles for video translation and dubbing are returned in `content.subtitles_source[]`. |
|`duration` |`usage.final_duration_ms` |Type adjustment |* 1.0: Use a Float in seconds to return the duration of the processed audio.<br><br>* 1.5: Use an Integer in milliseconds to return the duration of the processed audio. |
|`original_duration` |`usage.duration_ms` |Type adjustment |* 1.0: Use a Float in seconds to return the duration of the original audio, which can be used as the basis for billable usage.<br><br>* 1.5: Use an Integer in milliseconds to return the duration of the original audio, which can be used as the basis for billable usage. |
|N/A |`id`, `model`, `created` |Added field |1.5 returns the request ID, actual model version, and Unix timestamp in seconds. |
|N/A |`output_format`, `audio_config`, `dubbing_config` |Added field |1.5 returns the effective output format, audio configuration, and video translation and dubbing configuration. |

## Migration checklist

Before migrating, complete the prerequisites, implementation changes, and validation steps in the following checklist.

1. Activate Seed\-Audio\-1.5 on the [ModelArk activation management page](https://ai.byteplus.com/ark/region:ap-southeast-1/openManagement?LLM=%7B%7D&OpenTokenDrawer=false), and confirm the available `dola-seed-audio-1-5-261128` Model ID or Endpoint ID.

2. Prepare an [API key](https://ai.byteplus.com/ark/region:ap-southeast-1/apiKey) for the current account.

3. Confirm that the target account's invocation quota, concurrency, timeout, and retry policies can support the expected traffic after migration.

4. Complete capability mapping and update request construction, response parsing, result storage, usage statistics, log monitoring, and error handling. Explicitly set the correct `content[].role` for each input asset. For field differences, see [Field mapping](migrate-from-seed-audio-1-0.md#migration-mapping). For complete field descriptions, see [Audio generation API](generate-audio-api.md). For more examples, see [Dola-Seed-Audio-1.5 tutorial](seed-audio-1-5.md).

5. Run migration regression tests with real workloads. Confirm that the primary workflow, key input combinations, additional artifacts, result downloads, and error handling meet your requirements.

6. Confirm that logging, monitoring, alerting, and request tracing work after migration.

7. Prepare cutover and rollback plans, and verify that you can restore the Seed\-Audio\-1.0 call path if an error occurs.

8. Retain the Seed\-Audio\-1.0 invocation configuration and required resources until Seed\-Audio\-1.5 runs stably.

## FAQ

**When will Seed\-Audio\-1.0 be retired?**

Refer to official announcements for the retirement date of Seed\-Audio\-1.0. Plan and complete the migration based on your business requirements before the model is retired.

**Can the resource pack balance and quota of Seed\-Audio\-1.0 be migrated to 1.5?**

Seed\-Audio\-1.0 and Seed\-Audio\-1.5 belong to different billing systems. The resource pack balance, free quota, and rate\-limiting configuration of Seed\-Audio\-1.0 will not be automatically migrated to Seed\-Audio\-1.5.
