# Seed Audio 1.5 tutorial

Dola\-Seed\-Audio\-1.5 (referred to as Seed\-Audio\-1.5) is a professional\-grade multimodal audio generation model for content creators. From natural\-language prompts, reference audio, reference video, or images, it can generate complete audio containing dialogue, emotion, ambience, sound effects, and background music. It supports text\-to\-audio, reference\-audio\-to\-audio, reference\-video\-to\-audio, reference\-audio\-and\-video\-to\-audio, audio track separation, and video translation and dubbing for scenarios such as audio dramas, audiobooks, podcasts, branded audio, short\-form dramas, and comic drama. This tutorial explains how to use Seed\-Audio\-1.5 through the [Audio generation API](generate-audio-api.md).

> **tip**

> Seed\-Audio\-1.5 is available on ModelArk and uses the Content Generation API, as do video generation and 3D generation models. Seed\-Audio\-1.0 remains available through its original product and uses the OpenSpeech API.

* > If you still use Seed\-Audio\-1.0, see the [Seed\-Audio\-1.0 documentation](https://docs.byteplus.com/en/docs/byteplusvoice/seedaudio-01).

* > To upgrade from 1.0 to 1.5, see [Migrate from Seed\-Audio\-1.0 to 1.5](migrate-from-seed-audio-1-0.md).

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

## Getting started

Follow the instructions below to complete your first audio generation task.

* **Console**: No coding required. Use Model Playground to upload reference assets, enter a prompt, and adjust parameters. This option is ideal for first\-time model evaluation and quick validation of creative ideas, especially for users without a development background.

* **API call**: Suitable for developers who need to integrate audio generation into their products, generate audio in batches, or automate workflows.

**Console**

[video](https://arkdocs-en.tos-ap-southeast-1.volces.com/videos/audio-generation/seed-audio-1-5-tutorial-video.mp4)

**1. Preparation**

1. **Register an account**: Make sure you have a BytePlus account and are [signed in](https://console.byteplus.com/).

2. [Activate the model](https://ai.byteplus.com/ark/region:ap-southeast-1/openManagement?LLM=%7B%7D&advancedActiveKey=model&projectName=default&tab=ComputerVision).

**2. Open Model Playground**

Open [Model Playground](https://ai.byteplus.com/ark/region:ap-southeast-1/experience/audio-generation?model=dola-seed-audio-1-5-261128). Follow the console instructions to try text\-to\-audio, multimodal reference\-to\-audio, audio track separation, or video translation and dubbing.

**API call**

**1. Preparation**

Before you begin, make sure you have completed the following preparations:

1. **Register an account**: Make sure you have a BytePlus account and are [signed in](https://console.byteplus.com/).

2. **Obtain an API key**: Visit the [API key management page](https://ai.byteplus.com/ark/region:ap-southeast-1/apikey), click **Create API Key**, and save your key. Be sure to keep your API key secure and do not disclose it to others.

3. [Activate the model](https://ai.byteplus.com/ark/region:ap-southeast-1/openManagement?LLM=%7B%7D&advancedActiveKey=model&projectName=default&tab=ComputerVision).

**2. Initiate the first call**

Using the text\-to\-audio task as an example, replace `$ARK_API_KEY` and then run the following command:

```Bash
curl https://ark.ap-southeast.bytepluses.com/api/v3/contents/generations \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -d '{
    "model": "dola-seed-audio-1-5-261128",
    "content": [
      {
        "type": "text",
        "text": "A male stand-up comedian in his late twenties or early thirties, a native speaker of American English, has a solid mid-range voice with a faintly husky texture. He sounds self-assured and relaxed. He begins with a small inhale, an even pace, and a cool upward lilt at the ends of phrases, thoughtful but unhurried: [1.4s:7.4s] \"It is such a weird stereotype to have associated with your ethnicity, right? That stereotype of, like, Asian parents wanting their kids to be doctors.\" He lowers his voice, speeds up slightly, and lets the words blur a little: [8.1s:8.4s] \"Right?\" He relaxes into a wry, resigned smile: [8.7s:11.4s] \"It is like such a weird thing to have on your race.\" He raises both pitch and volume, delivering the next line with clear beats and emphatic stress: [12.3s:14.8s] \"Like, what is it? Is that good? Is that bad?\" He returns to a natural volume and easy pace: [15.3s:19.0s] \"I thought it was like a good thing. Apparently, it is like worthy of mockery, right?\" Audience laughter follows. After a short pause, he continues with an emphatic, knowing tone: [20.2s:25.9s] \"Asian parents wanting their kids to be doctors. It is weird because it is true, right? I know because my parents were the same way.\" His pace quickens and his delivery becomes crisp and decisive: [26.6s:31.2s] \"They just wanted us to be doctors. It was like this obsession. They just wanted us to be doctors.\" He lowers his voice and slows down, turning sharp and conspiratorial: [31.8s:35.6s] \"And it is insidious as well, because when Asian parents want their kids to be doctors...\" He lands the punchline with dry irony: [36.3s:39.4s] \"helping people is like on the bottom of the list of reasons.\" Warm audience laughter and applause rise in the background."
      }
    ],
    "output_format": "wav",
    "audio_config": {
      "sample_rate": 44100,
      "speech_rate": 0,
      "loudness_rate": 0,
      "pitch_rate": 0
    },
    "include": [
      "subtitles.srt",
      "subtitles.jsonl"
    ],
    "watermark": true
  }'
```

**3. Retrieve the generated result**

After the request succeeds, download the generated audio file from `content.audios[].url`. The URL is retained for only 24 hours, so transfer the file before it expires.

**4. Next step**

See [Usage examples](seed-audio-1-5.md#basic-usage) for more task examples.

## Key advantages

> For more preview examples, visit the [model details page](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?name=dola-seed-audio-1-5).

**Card**

[Generation duration doubled](https://docs.byteplus.com/en/docs/178/123628#audio-duration-control)

* The maximum audio duration increases from 2 minutes to 6 minutes. Generate chapter\-length content in one request without stitching segments, while maintaining a consistent voice.

**Card**

[Multilingual generation and dubbing](https://docs.byteplus.com/en/docs/178/123628#language-support)

* Generation scenarios support 29 languages, and video translation and dubbing covers 30 languages; core languages retain accent controls such as British English / American English / Indian English.

**Card**

[Expanded multimodal reference capacity](https://docs.byteplus.com/en/docs/178/123628#omni-reference-to-audio)

* Reference assets are upgraded from "1 image + 3 audio clips” to “1 image + 1 video clip + 6 audio clips" (images cannot be uploaded together with audio/video).

* New audio and video reference (TAV2A): combines a reference video's visuals with a reference audio's voice to dub the video with that voice.

**Card**

[Full-element time control](seed-audio-1-5-prompt-guide.md)

* Vocals + sound effects + BGM are controllable across the entire timeline. Use a prompt to precisely arrange when each element appears, how long it lasts, and the transition rhythm.

**Card**

[Audio track separation](https://docs.byteplus.com/en/docs/178/123628#separate-audio)

* A single audio segment can be split into multiple tracks such as vocals, sound effects, and background audio, making further editing and post\-production easier.

**Card**

[Video translation and dubbing](https://docs.byteplus.com/en/docs/178/123628#dubbing-video)

* Supports automatic translation and dubbing for 30 languages while keeping the video unchanged and replacing its audio track.

* Simultaneously generates translated and original subtitles (srt / jsonl).

* Can be directly integrated with videos generated by Seedance, completing video generation and translation/dubbing in one stop.

## Model capabilities

For the specific features supported by the Seed\-Audio\-1.5 model, see the table below.

> **tip**

> Seed\-Audio\-1.5 is a **non\-streaming** model and **is not suitable for real\-time conversations**.

> For real\-time conversations, use the TTS 2.0 model in BytePlus Seed Speech. See [Bidirectional Streaming Speech Synthesis WebSocket](https://docs.byteplus.com/en/docs/byteplusvoice/streaming_tts) for details.

|Model name | |Seed\-Audio\-1.5 |
|---|---|---|
|Model ID | |dola\-seed\-audio\-1\-5\-261128 |
|**Task type** |[Text-to-audio](seed-audio-1-5.md#text-to-audio) |● |
||[Multimodal reference-to-audio](seed-audio-1-5.md#omni-reference-to-audio) |\* Audio reference (**TA2A**): text + audio<br><br>\* Image reference (**TI2A**): text + image<br><br>\* Video reference (**TV2A**): text + video<br><br>\* Audio\-video reference (**TAV2A**): text + audio + video |
||[Audio track separation](seed-audio-1-5.md#separate-audio) |● |
||[Video translation and dubbing](seed-audio-1-5.md#dubbing-video) |● |
|**Languages and voices** |Languages supported for generation |29 languages (including Chinese, English, Japanese, Korean, Thai, and Arabic) |
||Languages for video translation and dubbing |30 languages (source languages: Chinese and English) |
||Dialects and accents |Supports mainstream accents such as British English / American English / Indian English; pure dialects are not supported |
||Multi\-role dialogue |Supports defining multiple roles with a single prompt; the model automatically completes timeline arrangement |
||Paralinguistic cue insertion |Supports inserting paralinguistic cues such as laughter, sighs, and pauses into speech |
||[Long-duration voice consistency](seed-audio-1-5.md#speaker-preset) |Supports voice enrollment and maintains a consistent voice across requests and long audio |
|**Timestamp control** |Full\-element time control |Supports controllable timelines for vocals, sound effects, and BGM. You can precisely set the total audio duration, speech start and end times, as well as the timing, duration, and transition rhythm of sound effects / BGM through prompts. |
|**Output specifications** |Output audio duration |Single request ≤ 6 min<br><br>(audio track separation: a single audio track ≤ 6 min, multiple audio tracks totaling ≤ 36 min) |
||[Output audio format](seed-audio-1-5.md#output-config) |wav / mp3 / pcm / ogg_opus |
||[Subtitle output](seed-audio-1-5.md#subtitles) |srt / jsonl |
||[Watermark](seed-audio-1-5.md#watermark) |● |
|**Maximum number of reference assets** | |Up to 1 image, 1 video clip, and 6 audio clips |

## Task type quick reference

The following table summarizes the determination rules and input/output for the 4 task types. For descriptions, output previews, code samples, and notes for each task, see [Usage examples](seed-audio-1-5.md#basic-usage).

> **warning**

> Seed\-Audio\-1.5 distinguishes task types by **the****`role`****field of assets in the****`content`****array**. Explicitly specify `role` for each asset because it has no default value. Each request can perform only one task. Mixing `role` values from different tasks returns a parameter error.

|Task type |Determination rule (`content[].role`) |Input |Output |
|---|---|---|---|
|[Text-to-audio](https://docs.byteplus.com/en/docs/178/123628#text-to-audio) |Only pass a prompt (`type=text`), do not pass reference assets, and `role` is not involved |Prompt |1 audio clip<br><br>Optional: subtitles (srt sentence\-level / jsonl character\-level) |
|[Multimodal reference-to-audio](https://docs.byteplus.com/en/docs/178/123628#omni-reference-to-audio) |Set the reference asset `role` to `reference_audio` / `reference_image` / `reference_video` by type |Prompt + one of the following 4 reference asset combinations:<br><br>\* 1 image<br><br>\* 1 video<br><br>\* Up to 6 audio clips<br><br>\* 1 video + up to 6 audio clips |1 audio clip<br><br>Optional: subtitles (srt sentence\-level / jsonl character\-level)<br><br>Optional: dubbed video (TV2A / TAV2A only) |
|[Audio track separation](https://docs.byteplus.com/en/docs/178/123628#separate-audio) |Set the audio `role` to `separate_audio` |Prompt + 1 audio clip |Multiple audio tracks (up to 6) |
|[Video translation and dubbing](https://docs.byteplus.com/en/docs/178/123628#dubbing-video) |Set the video `role` to `dubbing_video` |1 video (+ `dubbing_config` specifies the target language) |1 audio clip<br><br>Optional: source\-language and target\-language subtitles (both srt and jsonl are sentence\-level)<br><br>Optional: translated and dubbed video |

## Usage examples

### Text\-to\-audio

> **warning**

* > Standalone instrumental music generation is not currently supported. Include the exact dialogue in the prompt; otherwise, the request returns an error.

* > The model generates speech only from the dialogue specified in the prompt. It does not automatically add or complete dialogue.

Describe the target content through a prompt to generate a complete audio clip containing voice, background music, sound effects, and ambient sound. Suitable for from\-scratch creation scenarios such as narration, advertisements, and radio dramas.

* Prompts support multiple languages. For the complete list, see [Multilingual support](seed-audio-1-5.md#language-support).

* For key points on writing prompts, see [Prompt tips](seed-audio-1-5.md#prompt-tips).

|Input: text |Output: audio |
|---|---|
|A male stand\-up comedian in his late twenties or early thirties, a native speaker of American English, has a solid mid\-range voice with a faintly husky texture. (See the code below for the full prompt.) |[audio](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/audio-generation/seed-audio-1-5-t2a-bp.wav)<br> |

**cURL**

```Bash
curl https://ark.ap-southeast.bytepluses.com/api/v3/contents/generations \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -d '{
    "model": "dola-seed-audio-1-5-261128",
    "content": [
      {
        "type": "text",
        "text": "A male stand-up comedian in his late twenties or early thirties, a native speaker of American English, has a solid mid-range voice with a faintly husky texture. He sounds self-assured and relaxed. He begins with a small inhale, an even pace, and a cool upward lilt at the ends of phrases, thoughtful but unhurried: [1.4s:7.4s] \"It is such a weird stereotype to have associated with your ethnicity, right? That stereotype of, like, Asian parents wanting their kids to be doctors.\" He lowers his voice, speeds up slightly, and lets the words blur a little: [8.1s:8.4s] \"Right?\" He relaxes into a wry, resigned smile: [8.7s:11.4s] \"It is like such a weird thing to have on your race.\" He raises both pitch and volume, delivering the next line with clear beats and emphatic stress: [12.3s:14.8s] \"Like, what is it? Is that good? Is that bad?\" He returns to a natural volume and easy pace: [15.3s:19.0s] \"I thought it was like a good thing. Apparently, it is like worthy of mockery, right?\" Audience laughter follows. After a short pause, he continues with an emphatic, knowing tone: [20.2s:25.9s] \"Asian parents wanting their kids to be doctors. It is weird because it is true, right? I know because my parents were the same way.\" His pace quickens and his delivery becomes crisp and decisive: [26.6s:31.2s] \"They just wanted us to be doctors. It was like this obsession. They just wanted us to be doctors.\" He lowers his voice and slows down, turning sharp and conspiratorial: [31.8s:35.6s] \"And it is insidious as well, because when Asian parents want their kids to be doctors...\" He lands the punchline with dry irony: [36.3s:39.4s] \"helping people is like on the bottom of the list of reasons.\" Warm audience laughter and applause rise in the background."
      }
    ],
    "output_format": "wav",
    "audio_config": {
      "sample_rate": 44100,
      "speech_rate": 0,
      "loudness_rate": 0,
      "pitch_rate": 0
    },
    "include": [
      "subtitles.srt",
      "subtitles.jsonl"
    ],
    "watermark": true
  }'
```

### Multimodal reference\-to\-audio

> **warning**

* > Standalone instrumental music generation is not currently supported. Include the exact dialogue in the prompt; otherwise, the request returns an error.

* > The model generates speech only from the dialogue specified in the prompt. It does not automatically add or complete dialogue.

Add images, videos, or audio as reference assets so the generated audio follows their voice, visual content, or rhythm. The supported asset combinations define the following 4 subtasks:

|Subtask |Input |Description |
|---|---|---|
|**Audio reference (TA2A)**  |Text + up to 6 reference audio clips |The model clones the voice in the reference audio and generates the requested content. It supports multi\-character dialogue and control over emotion, speaking rate, and rhythm. |
|**Video reference (TV2A)**  |Text + 1 video (with or without an audio track) |The model uses the video content, character actions, scene rhythm, and prompt to generate complete audio containing voice\-over, sound effects, and music. |
|**Audio and video reference (TAV2A)**  |Text + 1 video + up to 6 reference audio clips |The model adds reference audio to TV2A and uses the specified voice to generate voice\-over and music for the video. It clones the voice and paralinguistic features of the reference audio. |
|**Image reference (TI2A)**  |Text + 1 character image |The model extracts character features from the image, matches a voice, and generates audio according to the prompt. |

* For key points on writing prompts, see [Prompt tips](seed-audio-1-5.md#prompt-tips).

* Prompts support multiple languages. For the complete list, see [Multilingual support](seed-audio-1-5.md#language-support).

* For input requirements of each modality, see [Multimodal input](seed-audio-1-5.md#input-material-limits).

**Typical TV2A / TAV2A usage**

* **Use case 1 \- Generate voice\-over from a video reference**: The model generates complete audio from the video's content, character actions, scene rhythm, and prompt.

* **Use case 2 \- Improve audio for AIGC videos**: Regenerate voice\-over, sound effects, and music that better match the visual rhythm of an AIGC\-generated video.

* **Use case 3 \- Replace the voice using reference audio**: Add reference audio to a reference video and re\-dub the video with the specified voice. Both same\-language and cross\-language references are supported, such as English to Mexican Spanish.

#### Audio and video reference (video dubbing)

The following TAV2A example uses a prompt, reference video, and reference audio to dub the video with the voice from the reference audio.

|Input: text |Input: video, audio |Output: video, audio |
|---|---|---|
|Maintain the ambience of a vessel at sea throughout, with a male narrator and a little girl discussing Columbus's voyage... (See the code below for the full prompt.) |**Reference video**<br><br>[video](https://arkdocs-en.tos-ap-southeast-1.volces.com/videos/audio-generation/seed-audio-1-5-tav2a-reference-video.mp4)<br><br><br> <br><br>**Reference audio 1: Girl**<br><br>[Reference audio 1: Girl](https://arkdocs-en.tos-ap-southeast-1.volces.com/files/audio-generation/seed-audio-1-5-tav2a-reference-audio-1.wav)<br><br><br> <br><br>**Reference audio 2: Male narrator**<br><br>[Reference audio 2: Male narrator](https://arkdocs-en.tos-ap-southeast-1.volces.com/files/audio-generation/seed-audio-1-5-tav2a-reference-audio-2-30s.wav)<br> |**Generated video**<br><br>[video](https://arkdocs-en.tos-ap-southeast-1.volces.com/videos/audio-generation/seed-audio-1-5-tav2a-output-video.mp4)<br><br><br> <br><br>**Generated audio**<br><br>[Generated Columbus voyage audio](https://arkdocs-en.tos-ap-southeast-1.volces.com/files/audio-generation/seed-audio-1-5-tav2a-output-audio.wav)<br> |

**cURL**

```Bash
curl https://ark.ap-southeast.bytepluses.com/api/v3/contents/generations \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -d '{
    "model": "dola-seed-audio-1-5-261128",
    "content": [
      {
        "type": "text",
        "text": "Maintain the ambience of a vessel at sea throughout: gentle waves continuously lapping against the hull, subtle creaks from the wooden ship, and ropes rubbing together. Keep these sounds soft and steady, with an open sense of space across the sea. A low ship-engine hum and a clear ship'"'"'s bell are also heard during the sequence. At the opening, intermittent slow footsteps scuff and press against wooden deck planks, close to the listener in an outdoor setting. Soft woodwinds introduce a short motif of exploration, with barely audible sustained strings underneath.\n\nMale narrator (@Audio 2), steady and composed, speaks with the unhurried storytelling rhythm of a documentary: “Columbus wasn'"'"'t looking for a new continent.”\n\nLittle girl (@Audio 1), responding to the preceding statement with innocent curiosity and a rising questioning intonation, asks: “Then what was he looking for?”\n\nAfter the little girl (@Audio 1) asks her question, the same musical cue continues without a break. The strings develop a slow flowing movement, and the woodwind melody opens out, remaining an atmospheric bed beneath the narration. Meanwhile, the low rumble of a distant ship'"'"'s engine gradually grows, carrying a continuous sense of mechanical vibration.\n\nMale narrator (@Audio 2), assured and composed, answers at a moderate pace, stressing “western sea route”: “A western sea route to Asia.”\n\nSeveral ropes then strain and tighten, producing dry, coarse creaks and friction. Male narrator (@Audio 2), maintaining his steady, relaxed documentary delivery, continues: “They navigated by wind, compass, stars at night. And rough estimates.”\n\nContinuous waves against the hull mingle with the sea breeze, followed by a single short, clear gull call in the distance. Coarse hemp ropes rub under tension; clothing pulls taut, and feet shift on damp wooden planks. The sail catches the wind, producing the heavy flutter of canvas.\n\nThe music retains its exploratory character. The woodwind melody lifts slightly, then rests on a harmony that seems to await an answer.\n\nLittle girl (@Audio 1), following the historical explanation with tentative curiosity and an upward inflection, asks: “So land meant success?”\n\nAs the little girl (@Audio 1) asks, a continuous wash of waves spreads across a wide outdoor seaside sound field. When land comes into view, the strings gently broaden.\n\nMale narrator (@Audio 2), answering the little girl (@Audio 1), moves from composed explanation toward a more reflective tone, ending in a way that invites thought: “For sailors, arrival. For people already living there, strangers.”\n\nWhile the male narrator (@Audio 2) speaks, a single sheet of paper turns with a delicate, soft rustle, close to the listener in an indoor setting. Continue the same melody, reducing the plucked-string texture and retaining soft sustained strings with a trace of woodwind.\n\nLittle girl (@Audio 1), thoughtfully considering the answer, lets her voice rise gently at the end. Place a thoughtful pause between “who gets” and “to call it discovery” as she says: “So who gets to call it discovery?”\n\nAfter the final question, the woodwind leaves a short, unresolved melodic phrase, supported by the lingering warmth of the strings. The score continues to the end and closes naturally together with the quiet classroom ambience."
      },
      {
        "type": "video_url",
        "video_url": {
          "url": "https://arkdocs-en.tos-ap-southeast-1.volces.com/videos/audio-generation/seed-audio-1-5-tav2a-reference-video.mp4"
        },
        "role": "reference_video"
      },
      {
        "type": "audio_url",
        "audio_url": {
          "url": "https://arkdocs-en.tos-ap-southeast-1.volces.com/files/audio-generation/seed-audio-1-5-tav2a-reference-audio-1.wav"
        },
        "role": "reference_audio"
      },
      {
        "type": "audio_url",
        "audio_url": {
          "url": "https://arkdocs-en.tos-ap-southeast-1.volces.com/files/audio-generation/seed-audio-1-5-tav2a-reference-audio-2-30s.wav"
        },
        "role": "reference_audio"
      }
    ],
    "output_format": "wav",
    "audio_config": {
      "sample_rate": 44100,
      "speech_rate": 0,
      "loudness_rate": 0,
      "pitch_rate": 0
    },
    "include": [
      "video_url",
      "subtitles.srt",
      "subtitles.jsonl"
    ],
    "watermark": true
  }'
```

### Audio track separation

Input an audio clip and use a prompt to specify the splitting strategy. The model outputs up to 6 audio tracks, such as vocals, sound effects, and background music. This is suitable for further editing, remixing, or post\-production.

> **tip**

* > Output tracks are classified by `type`: `speaker` (vocals), `sfx` (sound effects), `bgm` (background music), or `composite` (composite track). Each separated track includes a `description` field.

* > When the prompt explicitly requests merging multiple audio categories, the model merges them into one `composite` track. If merging is not specified, each returned track contains one category. For example, for the prompt "Split the audio into two tracks: vocals in one track, and music and sound effects in the other", the first track returns `speaker` for `type`, and the second returns `composite`.

* > The platform charges based on the total duration of the actually output audio, and does not charge repeatedly based on the number of categories included in a composite track.

* > Audio track separation accepts only one audio clip. The following are not supported:

   * > Voice IDs, images, or videos as input.

   * > Subtitle file output.

   * > Speech rate, volume, or pitch adjustments.

|Input: text |Input: audio |Output: multiple audio tracks |
|---|---|---|
|Split this audio into three tracks: all speech in one track, background music in one track, and all sound effects in one track. |[audio](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/audio-generation/seed-audio-1-5-separate-input.mp3)<br> |**Speech**<br><br>[audio](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/audio-generation/seed-audio-1-5-separate-speaker.wav)<br><br><br> <br><br>**Background music**<br><br>[audio](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/audio-generation/seed-audio-1-5-separate-bgm.wav)<br><br><br> <br><br>**Sound effects**<br><br>[audio](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/audio-generation/seed-audio-1-5-separate-sfx.wav)<br> |

**cURL**

```Bash
curl https://ark.ap-southeast.bytepluses.com/api/v3/contents/generations \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -d '{
    "model": "dola-seed-audio-1-5-261128",
    "content": [
      {
        "type": "text",
        "text": "Split this audio into three tracks: all speech in one track, background music in one track, and all sound effects in one track."
      },
      {
        "type": "audio_url",
        "audio_url": {
          "url": "https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/audio-generation/seed-audio-1-5-separate-input.mp3"
        },
        "role": "separate_audio"
      }
    ],
    "output_format": "wav",
    "audio_config": {
      "sample_rate": 44100
    },
    "watermark": true
  }'
```

### Video translation and dubbing

Input a video with an audio track. The model detects Chinese or English speech, translates it into the specified target language, and clones the original speaker's voice, emotion, and paralinguistic features to generate the translated speech. The generated speech follows the video timeline. The process replaces only the audio track and does not modify the video. It can also return source\-language and target\-language subtitles.

This feature is suitable for localizing videos for international audiences and other multilingual scenarios.

* **Supported languages**: Supports dubbing Chinese or English source videos into 30 target languages. During dubbing, specify the target language through `dubbing_config.target_language`. For the full list, see [Multilingual support](seed-audio-1-5.md#language-support).

* **One\-click translation and dubbing for Seedance videos**: Supports directly translating and dubbing videos generated by [Dreamina-Seedance-2.5 series tutorial](seedance-2-5.md) series models. Reuse the same ModelArk API key to quickly generate multilingual versions.

> **tip**

* > We recommend passing a video with an audio track. A video without an audio track provides no voice reference and may affect output quality.

* > Video translation and dubbing tasks typically take around 10 minutes. Set the request timeout accordingly to avoid interrupting the task.

* > Dubbed subtitles cannot be merged back into the original video.

* > Video is the only supported primary input asset. The video translation and dubbing task does not support prompts, images, or audio as primary inputs, nor does it support adjusting speech rate, volume, or pitch.

Choose one of the following translation and dubbing methods based on whether you already have translated subtitles in the target language:

* **No target\-language subtitles**: Use [automatic translation dubbing](https://docs.byteplus.com/en/docs/178/123628#translate-and-dub). The model first translates the speech in the source video, then dubs according to the translation.

* **Target\-language subtitles already available**: Use [dubbing from target-language subtitles](https://docs.byteplus.com/en/docs/178/123628#dub-with-custom-subtitle). The model skips translation and dubs directly according to the subtitle text and timeline.

#### Automatic translation and dubbing

The model automatically recognizes Chinese or English speech in the source video, translates the original text into the specified target language, and then dubs according to the translation. This method supports passing in a list of terminology or hot words through `dubbing_config.glossaries` (up to 20 word pairs) to ensure accurate translation and recognition of proper nouns such as brand names and personal names.

* **Term** (`source ≠ target`): Specify a translation mapping. For example, `Ark` → `方舟` improves translation consistency.

* **Hot word** (`source = target`): Increase recognition weight for a word. For example, `Ark` → `Ark` improves recognition accuracy.

|Input: source video |Output: translated and dubbed video, audio |
|---|---|
|[video](https://arkdocs-en.tos-ap-southeast-1.volces.com/videos/audio-generation/seed-audio-1-5-dubbing-input-en.mp4)<br> |[video](https://arkdocs-en.tos-ap-southeast-1.volces.com/videos/audio-generation/seed-audio-1-5-dubbing-output-fr.mp4)<br><br><br> <br><br>[audio](https://arkdocs-en.tos-ap-southeast-1.volces.com/audio/audio-generation/seed-audio-1-5-dubbing-output-fr.wav)<br> |

The following cURL example automatically translates and dubs an English video into French.

**cURL**

```Bash
curl https://ark.ap-southeast.bytepluses.com/api/v3/contents/generations \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -d '{
    "model": "dola-seed-audio-1-5-261128",
    "content": [
      {
        "type": "video_url",
        "video_url": {
          "url": "https://arkdocs-en.tos-ap-southeast-1.volces.com/videos/audio-generation/seed-audio-1-5-dubbing-input-en.mp4"
        },
        "role": "dubbing_video"
      }
    ],
    "dubbing_config": {
      "target_language": "fr"
    },
    "output_format": "wav",
    "audio_config": {
      "sample_rate": 44100
    },
    "include": [
      "video_url",
      "subtitles.srt",
      "subtitles.jsonl",
      "subtitles_source.srt",
      "subtitles_source.jsonl"
    ],
    "watermark": true
  }'
```

#### Dub from target\-language subtitles

Pass in a target\-language subtitle file through `dubbing_config.custom_subtitle`. The model skips translation and dubs strictly according to the subtitle text and timeline, without rewriting the text, reordering the timeline, or automatically compressing or adjusting the speech rate.

> **tip**

* > **Subtitle format**: Only UTF\-8 encoded SRT files are supported. Pass them in through a URL or TOS URI. Base64 string is not supported.

* > **Subtitle content**: The language of the subtitle text must be consistent with `dubbing_config.target_language`; the difference between the end time and start time of each subtitle must not exceed 15 seconds.

* > **Timeline**: Subtitle timestamps cannot be negative, out of order, overlapping, or exceed the video duration, and the start time of each sentence must be earlier than its end time.

* > **Mutually exclusive configuration**: `custom_subtitle` and `glossaries` cannot be passed in at the same time. When using custom subtitles, the model no longer performs translation, so terminology and hot words are not supported.

```JSON
{
    "dubbing_config": {
        "target_language": "en",
        "custom_subtitle": {
            "format": "srt",
            "url": "https://example.com/target.srt"
        },
        "dialogue_enhancement": "medium"
    }
}
```

#### Configure vocal enhancement

Both methods above support enabling vocal enhancement through `dubbing_config.dialogue_enhancement` (no additional charge). Vocal enhancement lowers the background audio while preserving background music and ambience, making the voice\-over clearer and more prominent relative to the background.

```JSON
{
    "dubbing_config": {
        "target_language": "en",
        "dialogue_enhancement": "medium"
    }
}
```

This parameter supports the following levels:

|Level |Effect |Applicable asset |
|---|---|---|
|`off` |No vocal enhancement; this is the default value |Assets with clear vocals, such as talking\-head videos and studio shoots |
|`low` |Slightly lowers the background; the background listening experience is basically unchanged |Assets where the background music is slightly loud and the environment is quiet |
|`medium` |Weakens the background when there is speech, and restores the background during pauses |Assets where the voice clearly competes with background music or environmental sound |
|`high` |Significantly lowers the background to make the voice most prominent, but does not completely remove the background |Assets where speech is severely masked by noise, such as on streets, at exhibitions, or at live events |

### Referencing a fixed voice

In multimodal reference audio generation tasks, Seed\-Audio\-1.5 supports referencing a fixed voice by voice ID.

* **Avoid repeatedly uploading original audio**: Configure once and reuse multiple times, reducing the asset transfer overhead for each request.

* **Ensure voice consistency**: The same ID corresponds to the same voice characteristics, remaining stable across requests and scenarios, and avoiding voice drift in long audio or multi\-segment stitching.

Seed\-Audio\-1.5 supports two types of voices:

* **Preset voices**: Premium voices preset by the platform, uniquely identified by speaker ID. The reference format is `speaker://<SPEAKER_ID>`.

* **Custom voices**: Voices enrolled through the Files API, uniquely identified by file ID. The reference format is `file://<FILE_ID>`.

#### Use a preset voice

Use a premium voice provided by the platform.

For speaker IDs and audio previews, see the [BytePlus Seed Speech TTS 2.0 Voice List](https://docs.byteplus.com/en/docs/byteplusvoice/tts-voice-list).

**Usage**: Append the selected `speaker_id` to the `speaker://` prefix, and pass it to the `content.audio_url.url` field of the audio generation API:

```JSON
{
  "type": "audio_url",
  "audio_url": { "url": "speaker://zh_female_vv_uranus_bigtts" },
  "role": "reference_audio"
}
```

#### Use a custom voice

Enroll custom voices through the Files API, and then reference them in audio generation API requests.

**Step 1: Voice enrollment through the Files API**

Call the Files API to upload a custom audio file, and pass in `purpose=voice` to mark the file for voice enrollment.

**cURL**

```Bash
curl https://ark.ap-southeast.bytepluses.com/api/v3/files \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -F 'purpose=voice' \
  -F 'model=dola-seed-audio-1-5-261128' \
  -F 'file=@/Users/xxx/demo/voice_sample.wav' \
  -F 'description=Young Chinese woman with a sweet voice' \
  -F 'expire_at=-1'
```

> **tip**

* > An account supports enrollment of up to 1000 voice files by default, while also being subject to a global total capacity limit of 20 GB.

* > When `purpose=voice`, files can only be stored in the default hosted storage space of the ModelArk platform; user\-specified BytePlus TOS buckets are not supported.

Key fields:

* `purpose=voice`: A fixed value that marks the file for voice enrollment.

* `model`: Required. The value must be consistent with the Model ID of Seed\-Audio\-1.5 (`dola-seed-audio-1-5-261128`).

* `file`: A local audio file. Supported formats: wav / mp3; single file ≤ 15 MB, duration [2, 30] s.

After the call succeeds, a standard file object is returned. `id` uses the `file-v-` prefix and serves as the voice reference for subsequent generation requests:

```JSON
{
    "object": "file",
    "id": "file-v-20260825114827-6****",
    "purpose": "voice",
    "model": "dola-seed-audio-1-5-261128",
    "description": "Young Chinese woman with a sweet voice",
    "filename": "voice_sample.wav",
    "bytes": 695110,
    "mime_type": "audio/wav",
    "created_at": 1787629707,
    "expire_at": -1,
    "status": "active"
}
```

Keep the returned `id`; subsequent query, deletion, and generation requests all use the same `id`. For details about the Files API, see [Upload file](upload-files-api.md).

**Step 2: Reference it in the audio generation API**

Append the `id` obtained in the previous step to the `file://` prefix, and pass it in the `content.audio_url.url` field:

```JSON
{
  "type": "audio_url",
  "audio_url": { "url": "file://file-v-20260825114827-6****" },
  "role": "reference_audio"
}
```

> **tip**

* > After the voice file is deleted or expires, the corresponding `id` immediately becomes invalid, and referencing it in a generation request will return an error.

* > In a single request, you can use preset voices and custom voices at the same time. Note that voices also consume the reference audio quota (audio + voices ≤ 6 segments).

### Output configuration

Use API fields to control the output audio format, sampling rate, speech characteristics, and whether to return a finished video, subtitle files, and watermarks.

```JSON
{
    "output_format": "wav",
    "audio_config": {
        "sample_rate": 44100,
        "speech_rate": 0,
        "loudness_rate": 0,
        "pitch_rate": 0
    },
    "include": [
        "video_url",
        "subtitles.srt",
        "subtitles.jsonl",
        "subtitles_source.srt",
        "subtitles_source.jsonl"
    ],
    "watermark": true
}
```

#### Audio format and sampling rate

Use the following fields to control the output audio format and sampling rate.

* **output_format**: Output audio format. Options: `wav` / `mp3` / `pcm` / `ogg_opus`. Default: `wav`.

* **audio_config.sample_rate**: Output sampling rate (Hz).

   * `wav` / `mp3` / `pcm` support 8000 / 16000 / 24000 / 32000 / 44100 / 48000. Default: 44100.

   * `ogg_opus` only supports 48000.

   ```JSON
   {
       "output_format": "wav",
       "audio_config": {
           "sample_rate": 44100
       }
   }
   ```

#### Speech rate, volume, and pitch

For **text\-to\-audio** and **multimodal reference\-to\-audio** tasks, pass the following fields in `audio_config` to control the speech rate, volume, and pitch.

* **speech_rate**: Speech rate. The larger the value, the faster the speech rate. Value range: [\-50, 100]. `100` is about 2x speed, `-50` is about 0.5x speed, and the default is `0` (no adjustment).

* **loudness_rate**: Volume. The larger the value, the higher the volume. Value range: [\-50, 100]. `100` is about 2x volume, `-50` is about 0.5x volume, and the default is `0`.

* **pitch_rate**: Pitch. The larger the value, the higher the pitch. Value range: [\-12, 12]. Default: `0`.

```JSON
{
    "audio_config": {
        "speech_rate": 0,
        "loudness_rate": 0,
        "pitch_rate": 0
    }
}
```

#### Output a finished video

For **video translation and dubbing** and **multimodal reference\-to\-audio (TV2A / TAV2A)**  tasks that include a video reference, add `video_url` to `include` to return the finished video. If you omit it, the API returns only audio. The output video format matches the input format.

> **warning**

> When returning a finished video, do not pass `audio_config.speech_rate`. The field changes only the audio speed while the video remains at its original speed, causing audio and video to become unsynchronized.

```JSON
{
    "include": ["video_url"]
}
```

#### Subtitle artifacts

**Text\-to\-audio**, **multimodal reference\-to\-audio**, and **video translation and dubbing** tasks support specifying output subtitle files through `include`.

* **subtitles.srt** / **subtitles.jsonl**: Subtitles in the target language.

   * Generation scenarios (text\-to\-audio, multimodal reference\-to\-audio): SRT uses sentence\-level timestamps, and JSONL uses character\-level timestamps.

   * Video translation and dubbing scenarios: Both SRT and JSONL use sentence\-level timestamps.

* **subtitles_source.srt** / **subtitles_source.jsonl**: Source\-language subtitles (both SRT and JSONL use sentence\-level timestamps), supported only for video translation and dubbing tasks.

```JSON
{
    "include": [
        "subtitles.srt",
        "subtitles.jsonl",
        "subtitles_source.srt",
        "subtitles_source.jsonl"
    ]
}
```

#### Watermark

Use `watermark` to control whether to add a watermark to the generated audio.

* true: Add an audio rhythm identifier to the end of the audio.

* false (default): Do not add a watermark.

```JSON
{
    "watermark": true
}
```

## Prompt tips

For **generation scenarios** (text\-to\-audio, multimodal reference\-to\-audio generation), make sure to clearly specify the following information in the prompt:

* **Dialogue content**: Write the complete lines for each character into the prompt. The model generates voices based on this.

* **Language and speaker**: Specify the language and speaker characteristics, such as gender, age, and voice.

* **Emotion and speech rate**: Describe the overall or sentence\-level emotional tone and reading rhythm.

* **Music and sound effects**: If background music or sound effects are required, add the style, emotion, and timing.

* **Multiple speakers**: For multiple reference audio clips, keep their order fixed and use labels such as "@Audio 1" and "@Audio 2" in the prompt to identify the voice for each character.

* **Video reference**: In TV2A / TAV2A scenarios, directly describe the audio content to be generated in the prompt. Referencing videos in the prompt using methods such as "@Video" is not supported. The model automatically reads the input video frames.

For the complete prompt writing guide and examples, see [Dola-Seed-Audio-1.5 prompt guide](seed-audio-1-5-prompt-guide.md).

## Multilingual support

Seed\-Audio\-1.5 supports multilingual generation and video translation and dubbing. The languages supported for **generation scenarios** (text\-to\-audio, multimodal reference\-to\-audio generation) differ from those supported for **video translation and dubbing scenarios**.

### Generation scenarios

Applicable to text\-to\-audio and multimodal reference\-to\-audio generation.

The following **29** languages are supported:

Chinese `zh`, English `en`, Japanese `ja`, Korean `ko`, Mexican Spanish `es-MX`, German `de`, French `fr`, Brazilian Portuguese `pt-BR`, Thai `th`, Indonesian `id`, Vietnamese `vi`, Malay `ms`, Arabic `ar`, Spain Spanish `es-ES`, European Portuguese `pt-PT`, Filipino `fil`, Italian `it`, Russian `ru`, Dutch `nl`, Polish `pl`, Turkish `tr`, Finnish `fi`, Danish `da`, Norwegian `no`, Czech `cs`, Hungarian `hu`, Greek `el`, Romanian `ro`, Hindi `hi`

### Video translation and dubbing scenarios

Supports dubbing **Chinese ** **`zh`** or **English ** **`en`** source videos into the following 30 target languages:

Chinese `zh`, English `en`, Japanese `ja`, Korean `ko`, German `de`, French `fr`, Brazilian Portuguese `pt-BR`, Thai `th`, Indonesian `id`, Vietnamese `vi`, Malay `ms`, Filipino `fil`, Italian `it`, Russian `ru`, Dutch `nl`, Polish `pl`, Turkish `tr`, Swedish `sv`, Spain Spanish `es-ES`, Mexican Spanish `es-MX`, Arabic `ar`, European Portuguese `pt-PT`, Finnish `fi`, Danish `da`, Norwegian `no`, Czech `cs`, Hungarian `hu`, Greek `el`, Romanian `ro`, Hindi `hi`

## Usage limits

### Multimodal input

**Text prompt**

* Supports up to 10,000 characters. Each Chinese character, letter, digit, or symbol counts as one character. Any excess is automatically truncated.

* Up to 1 item can be passed in per request.

> **warning**

* > Standalone instrumental music generation is not currently supported. Include the exact dialogue in the prompt; otherwise, the request returns an error.

* > The model generates speech only from the dialogue specified in the prompt. It does not automatically add or complete dialogue.

**Audio requirements**

* Submission methods:

   * **Reference audio**: audio URL, audio Base64 string.

   * **Reference voice**: speaker ID (referencing `speaker://<SPEAKER_ID>`), file ID (referencing `file://<FILE_ID>` after voice enrollment through the Files API).

* Formats: wav, mp3.

* Reference generation scenarios:

   * A single audio file must not exceed 15 MB; Base64 is limited by the 128 MB request body limit and is suitable only for small files. For large audio files, we recommend submitting via URL.

   * A single audio file duration must be [2, 30] seconds. Up to 6 reference audio segments (including voice IDs) can be submitted, and the total duration of all audio must not exceed 180 seconds.

* Audio track separation scenarios:

   * A single audio file must not exceed 90 MB; Base64 is limited by the 128 MB request body limit and is suitable only for small files. For large audio files, we recommend submitting via URL.

   * A single audio file duration must be [2, 360] seconds. Only 1 audio segment is supported.

**Image requirements**

* Submission methods: image URL, image Base64 string.

* Formats: jpeg, png, webp, bmp, tiff, gif, heic, heif.

* Single image dimensions:

   * Aspect ratio (width/height): [0.4, 2.5]

   * Width and height: [300, 6000] px

* Size: a single image must not exceed 10 MB; Base64 is limited by the 128 MB request body limit and is suitable only for small files. For large images, we recommend submitting via URL.

* Number of images: up to 1.

* Images cannot be submitted together with audio/video.

**Video requirements**

* Submission method: video URL (HTTP/HTTPS or TOS URI).

* Formats: mp4, mov.

* Resolution: 360p / 480p / 720p / 1080p.

* Duration: a single video duration must be [4, 360] s.

* Single video dimensions:

   * Aspect ratio (width/height): [0.4, 2.5]

   * Width and height: [300, 6000] px

   * Total pixel count: [480×360=172800, 2206×946=2086876], meaning the product of width and height must meet the range requirement of [172800, 2086876].

* Size:

   * HTTP/HTTPS URL: a single video must not exceed 200 MB.

   * TOS URI: a single video must not exceed 1 GB. Store the file in an authorized TOS bucket under the same account and project as the model inference endpoint. For details, see [Authorize Torch Object Storage (TOS)](project-configuration.md#4eb1b277).

* Frame rate: [12, 60] FPS.

* Number of videos: up to 1.

### Retention period

Generated audio, video, and subtitle URLs are retained for 24 hours and can be downloaded up to 100 times. Download or transfer the files before the URLs expire.

### Rate limits

Under the same primary account, requests using the same model (regardless of version) are subject to the following limits:

* **Synchronous API**: maximum RPM 120; maximum concurrency 5

### FAQ

#### How do I control the duration of the generated audio?

The control methods for different task types are as follows:

* **Generation scenarios (text\-to\-audio and multimodal reference\-to\-audio)** : describe the total audio duration in the prompt, and you can specify the exact time period when the voice speaks.

* **Audio track separation**: the output audio duration is determined by the input audio duration.

* **Video translation and dubbing**: the output audio duration is determined by the input video duration.

Maximum output audio duration:

* Text\-to\-audio / multimodal reference\-to\-audio / video translation and dubbing: ≤ 6 min per request (`usage.duration_ms` ≤ 360000).

* Audio track separation: ≤ 6 min per audio track, cumulative total of multiple audio tracks ≤ 36 min (`usage.duration_ms` ≤ 2160000).
