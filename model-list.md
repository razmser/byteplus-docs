# Model list

ModelArk provides models for text and code, video, image, audio, 3D, and embedding workloads. Compare the capabilities and limits in each section to select a model.

## Featured models

**Dola\-Seed\-2.1\-turbo**

![](https://asset.ark-doc-resources.com/images/get-started/banner_thinking.png)* **Best for:**  General\-purpose agentic workloads

* **Key capabilities:**  Deep reasoning, multimodal understanding, tool use, and structured output

* **Key limits:**  256K context, 256K max output (incl. CoT), and 0.5K max RPM

**Dreamina\-Seedance\-2.6**

![](https://asset.ark-doc-resources.com/images/get-started/banner_video_generation.png)* **Best for:**  Video generation and editing

* **Key capabilities:**  Reference\-to\-video, video editing, video extension, image\-to\-video, and text\-to\-video; Up to 4K (10\-bit) output

* **Key limits:**  4\-30 seconds, and 0.6K default max RPM for enterprise users

**Dola\-Seedream\-5.5**

![](https://asset.ark-doc-resources.com/images/get-started/banner_image_generation.png)* **Best for:**  Precise multi\-round image editing and layer decomposition

* **Key capabilities:**  Native RGBA image generation, rich text OCR, and up to 99 output layers

* **Key limit:**  50 max IPM

> **Tip**

* > **Region availability**:

   * > Currently, all the models listed in [Model catalog](model-list.md) are supported in the `ap-southeast-1` region.

   * > The seed\-2\-0 and seedream\-5\-0\-lite models are also supported in the `eu-west-1` region.

* > Base URL by region:

   * > `ap-southeast-1`: `https://ark.ap-southeast.bytepluses.com/api/v3`

   * > `eu-west-1`: `https://ark.eu-west.bytepluses.com/api/v3`

> For more information, see [Region availability](region-availability.md).

> **Rate limits**

> The rate limits in this document are theoretical maximum values. Actual limits depend on platform load and the invocation method. For details, see [Best practices for handling burst traffic](traffic-burst-handling-best-practices.md).

> **Legend**

> ◉ Supported ◯ Not supported

## Text and code generation

Tutorials: [Text generation](text-generation.md) | [Image understanding](image-understanding.md) | [Video understanding](video-understanding.md) | [Document understanding](document-understanding.md) | [Audio understanding](audio-understanding.md) | [Structured output (beta)](structured-output-beta.md)

API documentation: [Chat API](chat-api.md) | [Responses API](create-model-responses-api.md) | [Messages API](messages-api.md)

### Capabilities

|Provider |Model ID |Deep<br><br>reasoning |Visual<br><br>understanding |Audio<br><br>understanding |Structured<br><br>output |
|---|---|---|---|---|---|
|ByteDance |[dola-seed-2-1-turbo-260628](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dola-seed-2-1-turbo) |◉ |◉ |◯ |◉ |
||[seed-2-0-lite-260428](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=seed-2-0-lite) [LTS](lts-mechanism.md#lts-model-list) |◉ |◉ |◉ |`json_schema` recommended |
||[seed-2-0-mini-260428](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=seed-2-0-mini) [LTS](lts-mechanism.md#lts-model-list) |◉ |◉ |◉ |`json_schema` recommended |
||[seed-2-0-code-preview-260328](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=seed-2-0-code) |◉ |◉ |◯ |◯ |
||[seed-2-0-pro-260328](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=seed-2-0-pro) |◉ |◉ |◯ |◯ |
|DeepSeek |[deepseek-v4-1-flash-economy-261214](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-1-flash-economy) |◉ |◉ |◯ |◉ |
||[deepseek-v4-1-flash-261214](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-1-flash) |◉ |◉ |◯ |◉ |
||[deepseek-v4-1-flash-economy-261017](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-1-flash-economy) |◉ |◉ |◯ |◉ |
||[deepseek-v4-1-flash-261017](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-1-flash) |◉ |◉ |◯ |◉ |
||[deepseek-v4-1-flash-260910](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-1-flash) |◉ |◉ |◯ |◉ |
||[deepseek-v4-pro-ga-260813](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-pro-ga) |◉ |◯ |◯ |◉ |
||[deepseek-v4-flash-ga-260731](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-flash-ga) |◉ |◯ |◯ |◉ |
||[deepseek-v4-flash-260425](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-flash) |◉ |◯ |◯ |◯ |
||[deepseek-v4-pro-260425](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-pro) |◉ |◯ |◯ |◯ |
|Z.ai |[glm-5-4-261123](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=glm-5-4) |◉ |◉ |◯ |◉ |
||[glm-5-3-flash-260828](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=glm-5-3-flash) |◉ |◉ |◯ |◯ |
||[glm-5-2-260617](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=glm-5-2) |◉ |◯ |◯ |◉ |

### Limits

The default output is 4K for all models unless otherwise specified. Max output includes CoT.

|Provider |Model ID |Context |Max input |Max output |Max CoT |Max RPM |Max TPM |
|---|---|---|---|---|---|---|---|
|ByteDance |[dola-seed-2-1-turbo-260628](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dola-seed-2-1-turbo) |256K |256K |256K |256K |0.5K |1000K |
||[seed-2-0-lite-260428](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=seed-2-0-lite) [LTS](lts-mechanism.md#lts-model-list) |256K |224K |128K |128K |30K |1500K |
||[seed-2-0-mini-260428](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=seed-2-0-mini) [LTS](lts-mechanism.md#lts-model-list) |256K |224K |128K |128K |30K |1500K |
||[seed-2-0-code-preview-260328](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=seed-2-0-code) |256K |224K |128K |128K |30K |1500K |
||[seed-2-0-pro-260328](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=seed-2-0-pro) |256K |224K |128K |128K |30K |1500K |
|DeepSeek |[deepseek-v4-1-flash-economy-261214](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-1-flash-economy) |1024K |1024K |384K |128K |3K |5000K |
||[deepseek-v4-1-flash-261214](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-1-flash) |1024K |1024K |384K |128K |3K |5000K |
||[deepseek-v4-1-flash-economy-261017](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-1-flash-economy) |1024K |1024K |384K |128K |3K |5000K |
||[deepseek-v4-1-flash-261017](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-1-flash) |1024K |1024K |384K |128K |3K |5000K |
||[deepseek-v4-1-flash-260910](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-1-flash) |1024K |1024K |384K |128K |3K |5000K |
||[deepseek-v4-pro-ga-260813](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-pro-ga) |1024K |1024K |384K |128K |0.5K |1000K |
||[deepseek-v4-flash-ga-260731](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-flash-ga) |1024K |1024K |384K |128K |0.5K |1000K |
||[deepseek-v4-flash-260425](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-flash) |1024K |1024K |384K |128K |15K |1500K |
||[deepseek-v4-pro-260425](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-pro) |1024K |1024K |384K |128K |15K |1500K |
|Z.ai |[glm-5-4-261123](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=glm-5-4) |1024K |1024K |128K |128K |3K |3000K |
||[glm-5-3-flash-260828](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=glm-5-3-flash) |1024K |1024K |128K |128K |0.5K |1000K |
||[glm-5-2-260617](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=glm-5-2) |1024K |1024K |128K |128K |0.5K |1000K |

> **Tip**

> `deepseek-v4-1-flash-economy-261214` has a maximum concurrency of 15 per 1M TPM.

> `deepseek-v4-1-flash-261214` has a maximum concurrency of 5 per 1M TPM.

### Tool use

Tutorials: [Function call](function-calling.md) | [Cloud-deployed MCP / remote MCP](mcp-remote-mcp.md)

|Provider |Model ID |Function calling |MCP |
|---|---|---|---|
|ByteDance |[dola-seed-2-1-turbo-260628](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dola-seed-2-1-turbo) |◉ |◉ |
||[seed-2-0-lite-260428](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=seed-2-0-lite) [LTS](lts-mechanism.md#lts-model-list) |◉ |◉ |
||[seed-2-0-mini-260428](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=seed-2-0-mini) [LTS](lts-mechanism.md#lts-model-list) |◉ |◉ |
||[seed-2-0-code-preview-260328](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=seed-2-0-code) |◉ |◯ |
||[seed-2-0-pro-260328](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=seed-2-0-pro) |◉ |◉ |
|DeepSeek |[deepseek-v4-1-flash-economy-261214](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-1-flash-economy) |◉ |◉ |
||[deepseek-v4-1-flash-261214](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-1-flash) |◉ |◉ |
||[deepseek-v4-1-flash-economy-261017](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-1-flash-economy) |◉ |◉ |
||[deepseek-v4-1-flash-261017](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-1-flash) |◉ |◉ |
||[deepseek-v4-1-flash-260910](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-1-flash) |◉ |◉ |
||[deepseek-v4-pro-ga-260813](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-pro-ga) |◉ |◉ |
||[deepseek-v4-flash-ga-260731](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-flash-ga) |◉ |◉ |
||[deepseek-v4-flash-260425](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-flash) |◉ |◉ |
||[deepseek-v4-pro-260425](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-pro) |◉ |◉ |
|Z.ai |[glm-5-4-261123](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=glm-5-4) |◉ |◉ |
||[glm-5-3-flash-260828](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=glm-5-3-flash) |◉ |◉ |
||[glm-5-2-260617](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=glm-5-2) |◉ |◉ |

### Context caching

Tutorials: [Context cache](context-cache.md)

API documentation: [Chat API](chat-api.md) | [Responses API](create-model-responses-api.md) | [Messages API](messages-api.md) | [Batch API](https://ai.byteplus.com/ark/region:ap-southeast-1/docs/batch-chat-api)

> **Tip**

> For available models, implicit caching can be used with the [Chat API](chat-api.md), [Responses API](create-model-responses-api.md), [Messages API](messages-api.md), or [Batch API](https://ai.byteplus.com/ark/region:ap-southeast-1/docs/batch-chat-api), depending on the model. Explicit caching uses the [Responses API](create-model-responses-api.md), and every model that supports explicit caching supports both prefix caching and session caching.

|Provider |Model ID |Implicit caching ||||Explicit caching |
|---|---|---|---|---|---|---|
|Supported API ||Chat |Responses |Messages |Batch |Responses |
|ByteDance |[dola-seed-2-1-turbo-260628](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dola-seed-2-1-turbo) |◉ |◉ |◯ |◉ |◉ |
||[seed-2-0-lite-260428](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=seed-2-0-lite) [LTS](lts-mechanism.md#lts-model-list) |◉ |◉ |◯ |◯ |◉ |
||[seed-2-0-mini-260428](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=seed-2-0-mini) [LTS](lts-mechanism.md#lts-model-list) |◉ |◉ |◯ |◯ |◉ |
||[seed-2-0-code-preview-260328](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=seed-2-0-code) |◯ |◯ |◯ |◯ |◉ |
||[seed-2-0-pro-260328](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=seed-2-0-pro) |◯ |◯ |◯ |◯ |◉ |
|DeepSeek |[deepseek-v4-1-flash-economy-261214](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-1-flash-economy) |◉ |◉ |◯ |◯ |◉ |
||[deepseek-v4-1-flash-261214](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-1-flash) |◉ |◉ |◯ |◯ |◉ |
||[deepseek-v4-1-flash-economy-261017](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-1-flash-economy) |◉ |◉ |◯ |◯ |◉ |
||[deepseek-v4-1-flash-261017](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-1-flash) |◉ |◉ |◯ |◯ |◉ |
||[deepseek-v4-1-flash-260910](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-1-flash) |◉ |◉ |◯ |◯ |◉ |
||[deepseek-v4-pro-ga-260813](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-pro-ga) |◉ |◉ |◯ |◯ |◉ |
||[deepseek-v4-flash-ga-260731](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-flash-ga) |◉ |◉ |◯ |◯ |◉ |
||[deepseek-v4-flash-260425](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-flash) |◉ |◯ |◯ |◯ |◉ |
||[deepseek-v4-pro-260425](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=deepseek-v4-pro) |◉ |◯ |◯ |◯ |◉ |
|Z.ai |[glm-5-4-261123](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=glm-5-4) |◉ |◉ |◉ |◯ |◯ |
||[glm-5-3-flash-260828](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=glm-5-3-flash) |◉ |◉ |◉ |◯ |◉ |
||[glm-5-2-260617](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=glm-5-2) |◉ |◉ |◯ |◯ |◉ |

## Video generation

Tutorials: [Video generation tutorial](video-generation-tutorial.md) | [Dreamina-Seedance-2.6 and 2.5 series tutorial](https://ai.byteplus.com/ark/region:ap-southeast-1/docs/seedance-2-5-and-2-6) | [Dreamina-Seedance-2.5 series prompt guide](seedance-2-5-prompt-guide.md)

API documentation: [Create task](create-video-generation-task-api.md) | [List tasks](list-video-generation-tasks-api.md) | [Get task](get-video-generation-task-api.md) | [Cancel or delete task](cancel-or-delete-video-generation-tasks-api.md)

### Capabilities

|Model ID |Text\-to\-video |First\-frame\-to\-video |First\-last\-frame\-to\-video |Reference\-to\-video |Video editing |Video extension |
|---|---|---|---|---|---|---|
|[dreamina-seedance-2-6-261215](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dreamina-seedance-2-6) |◉ |◉ |◉ |◉ |◉ |◉ |
|[dreamina-seedance-2-5-flash-261115](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dreamina-seedance-2-5-flash) |◉ |◉ |◉ |◉ |◉ |◉ |
|[dreamina-seedance-2-5-260628](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dreamina-seedance-2-5) |◉ |◉ |◉ |◉ |◉ |◉ |
|[dreamina-seedance-2-0-mini-260615](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dreamina-seedance-2-0-mini) |◉ |◉ |◉ |◉ |◉ |◉ |
|[dreamina-seedance-2-0-fast-260128](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dreamina-seedance-2-0-fast) |◉ |◉ |◉ |◉ |◉ |◉ |
|[dreamina-seedance-2-0-260128](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dreamina-seedance-2-0) |◉ |◉ |◉ |◉ |◉ |◉ |
|[seedance-1-0-pro-fast-251015](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=seedance-1-0-pro-fast) |◉ |◉ |◯ |◯ |◯ |◯ |
|[seedance-1-0-pro-250528](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=seedance-1-0-pro) |◉ |◉ |◉ |◯ |◯ |◯ |

### Output

|Model ID |Format |Resolution |Frame rate |Duration |
|---|---|---|---|---|
|[dreamina-seedance-2-6-261215](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dreamina-seedance-2-6) |`.mp4`<br><br>`.mov` |720p (8\-bit)<br><br>1080p (10\-bit)<br><br>4K (10\-bit) |24 fps |4\-30 seconds |
|[dreamina-seedance-2-5-flash-261115](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dreamina-seedance-2-5-flash) |`.mp4`<br><br>`.mov` |480p (8\-bit)<br><br>720p (8\-bit) |24 fps |4\-30 seconds |
|[dreamina-seedance-2-5-260628](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dreamina-seedance-2-5) |`.mp4`<br><br>`.mov` |480p (8\-bit)<br><br>720p (8\-bit)<br><br>1080p (10\-bit)<br><br>4K (10\-bit) |24 fps |4\-30 seconds |
|[dreamina-seedance-2-0-mini-260615](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dreamina-seedance-2-0-mini) |`.mp4` |480p (8\-bit)<br><br>720p (8\-bit) |24 fps |4\-15 seconds |
|[dreamina-seedance-2-0-fast-260128](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dreamina-seedance-2-0-fast) |`.mp4` |480p (8\-bit)<br><br>720p (8\-bit) |24 fps |4\-15 seconds |
|[dreamina-seedance-2-0-260128](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dreamina-seedance-2-0) |`.mp4` |480p (8\-bit)<br><br>720p (8\-bit)<br><br>1080p (8\-bit)<br><br>4K (10\-bit) |24 fps |4\-15 seconds |
|[seedance-1-0-pro-fast-251015](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=seedance-1-0-pro-fast) |`.mp4` |480p<br><br>720p<br><br>1080p |24 fps |2\-12 seconds |
|[seedance-1-0-pro-250528](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=seedance-1-0-pro) |`.mp4` |480p<br><br>720p<br><br>1080p |24 fps |2\-12 seconds |

### Limits

|Model ID |Default ||Flex |
|---|---|---|---|
| |Max RPM |Max concurrency | |
|[dreamina-seedance-2-6-261215](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dreamina-seedance-2-6) |Non\-4K enterprise: 600<br><br>Non\-4K individual: 180<br><br>4K, all users: 15 |Non\-4K enterprise: 10<br><br>Non\-4K individual: 3<br><br>4K, all users: 1 |◯ |
|[dreamina-seedance-2-5-flash-261115](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dreamina-seedance-2-5-flash) |Enterprise: 600<br><br>Individual: 180 |Enterprise: 10<br><br>Individual: 3 |◯ |
|[dreamina-seedance-2-5-260628](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dreamina-seedance-2-5) |Non\-4K enterprise: 600<br><br>Non\-4K individual: 180<br><br>4K, all users: 15 |Non\-4K enterprise: 10<br><br>Non\-4K individual: 3<br><br>4K, all users: 1 |◯ |
|[dreamina-seedance-2-0-mini-260615](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dreamina-seedance-2-0-mini) |Enterprise: 600<br><br>Individual: 180 |Enterprise: 10<br><br>Individual: 3 |◯ |
|[dreamina-seedance-2-0-fast-260128](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dreamina-seedance-2-0-fast) |Enterprise: 600<br><br>Individual: 180 |Enterprise: 10<br><br>Individual: 3 |◯ |
|[dreamina-seedance-2-0-260128](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dreamina-seedance-2-0) |Non\-4K enterprise: 600<br><br>Non\-4K individual: 180<br><br>4K, all users: 15 |Non\-4K enterprise: 10<br><br>Non\-4K individual: 3<br><br>4K, all users: 1 |◯ |
|[seedance-1-0-pro-fast-251015](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=seedance-1-0-pro-fast) |600 |10 |TPD 500B |
|[seedance-1-0-pro-250528](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=seedance-1-0-pro) |600 |10 |TPD 500B |

## Image generation

Tutorials: [Image generation tutorial](image-generation-tutorial.md) | [Dola-Seedream-5.0-pro / flash tutorial](seedream-5-0-pro.md)

API documentation: [Generate images](image-generation-api.md)

### Capabilities

|Model ID |Interactive editing |Layer decomposition |Single\-image generation |Batch\-image generation |
|---|---|---|---|---|
|[dola-seedream-5-5-261028](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dola-seedream-5-5) |◉ |1 base image + up to 99 layers (rich\-text OCR supported) |Text\-to\-image<br><br>Single\-reference image\-to\-image<br><br>Multi\-reference image\-to\-image<br><br>Native RGBA images are supported for all three task types. |◯ |
|[dola-seedream-5-0-flash-260915](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dola-seedream-5-0-flash) |◉ |1 base image + up to 16 layers |Text\-to\-image<br><br>Single\-reference image\-to\-image<br><br>Multi\-reference image\-to\-image<br><br>Native RGBA images are supported only for single\-reference image\-to\-image. |◯ |
|[dola-seedream-5-0-pro-260628](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dola-seedream-5-0-pro) |◉ |1 base image + up to 16 layers |Text\-to\-image<br><br>Single\-reference image\-to\-image<br><br>Multi\-reference image\-to\-image<br><br>Native RGBA images are supported only for single\-reference image\-to\-image. |◯ |
|[seedream-5-0-260128](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=seedream-5-0)<br><br>Also supports `seedream-5-0-lite-260128` |◯ |◯ |Text\-to\-image<br><br>Single\-reference image\-to\-image<br><br>Multi\-reference image\-to\-image<br><br>Web search supported. |Text\-to\-multiple images<br><br>Single\-reference image\-to\-multiple images<br><br>Multi\-reference image\-to\-multiple images |
|[seedream-4-5-251128](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=seedream-4-5) |◯ |◯ |Text\-to\-image<br><br>Single\-reference image\-to\-image<br><br>Multi\-reference image\-to\-image |Text\-to\-multiple images<br><br>Single\-reference image\-to\-multiple images<br><br>Multi\-reference image\-to\-multiple images |
|[seedream-4-0-250828](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=seedream-4-0) |◯ |◯ |Text\-to\-image<br><br>Single\-reference image\-to\-image<br><br>Multi\-reference image\-to\-image |Text\-to\-multiple images<br><br>Single\-reference image\-to\-multiple images<br><br>Multi\-reference image\-to\-multiple images |

### Limits

|Model ID |Max IPM |
|---|---|
|[dola-seedream-5-5-261028](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dola-seedream-5-5) |50<br><br>> **Rate limit adjustment**<br><br><br>> All times below are in UTC+8.<br><br><br>> **Accounts with this model enabled at or after 21:00 on November 30, 2026** have a default rate limit of 50 IPM.<br><br><br>> **Accounts with this model enabled before that time** retain their existing rate limit through December 4, 2026 (inclusive). Starting December 5, 2026, the rate limit is adjusted to 50 IPM.<br> |
|[dola-seedream-5-0-flash-260915](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dola-seedream-5-0-flash) |500 |
|[dola-seedream-5-0-pro-260628](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dola-seedream-5-0-pro) |500 |
|[seedream-5-0-260128](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=seedream-5-0)<br><br>Also supports `seedream-5-0-lite-260128` |500 |
|[seedream-4-5-251128](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=seedream-4-5) |500 |
|[seedream-4-0-250828](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=seedream-4-0) |500 |

## Audio generation

Tutorials: [Seed-Audio-1.5 tutorial](seed-audio-1-5.md) | [Seed-Audio-1.5 prompt guide](seed-audio-1-5-prompt-guide.md)

API documentation: [Audio generation API](generate-audio-api.md)

### Capabilities

|Model ID |Input |Tasks |Output |
|---|---|---|---|
|[dola-seed-audio-1-5-261128](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dola-seed-audio-1-5) |Video<br><br>Image<br><br>Audio<br><br>Text |Text\-to\-audio<br><br>Multimodal reference\-to\-audio<br><br>Audio track separation<br><br>Video translation and dubbing |Audio<br><br>Video |

Input and output combinations depend on the task. See the audio generation API for supported combinations.

### Output

|Model ID |Audio format |Sample rates (kHz) |Default sample rate (kHz) |Subtitle formats |
|---|---|---|---|---|
|[dola-seed-audio-1-5-261128](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dola-seed-audio-1-5) |.mp3 |8, 16, 24, 32, 44.1, 48 |44.1 |.srt<br><br>.jsonl |
||.wav |8, 16, 24, 32, 44.1, 48 |44.1 ||
||.pcm |8, 16, 24, 32, 44.1, 48 |44.1 ||
||.ogg (Opus) |48 (fixed) |48 ||

Subtitle output is optional for text\-to\-audio, multimodal reference\-to\-audio, and video translation and dubbing. Audio track separation does not support subtitle output.

### Limits

|Model ID |Max RPM |Max Concurrency |Maximum output duration |
|---|---|---|---|
|[dola-seed-audio-1-5-261128](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=dola-seed-audio-1-5) |120 |5 |Audio: 6 min<br><br>Video (optional): 6 min |

## 3D generation

### Capabilities

|Provider |Model ID |Input |Output types |File formats |
|---|---|---|---|---|
|Deemos |[hyper3d-gen2-260112](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=hyper3d-gen2) |Text<br><br>Images |White model<br><br>Textured model<br><br>PBR material model<br><br>Textured PBR material model |`.glb`<br><br>`.obj`<br><br>`.stl`<br><br>`.fbx`<br><br>`.usdz` |
|Hitem3D |[hitem3d-2-0-251223](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=hitem3d-2-0) |Images |Standard white model<br><br>Standard textured model<br><br>High\-precision white model<br><br>High\-precision textured model |`.glb`<br><br>`.obj`<br><br>`.stl`<br><br>`.fbx`<br><br>`.usdz` |

### Limits

|Provider |Model ID |Output limits ||Rate limits ||Free quota |
|---|---|---|---|---|---|---|
| | |Polygon count |Resolution |Max RPM |Max concurrency | |
|Deemos |[hyper3d-gen2-260112](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=hyper3d-gen2) |Triangular mesh: 0.5K\-1000K<br><br>Quad mesh: 1K\-200K |◯ |0.06K |3 |150K |
|Hitem3D |[hitem3d-2-0-251223](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=hitem3d-2-0) |100K\-2000K |1536<br><br>1536pro |0.6K |30 |500K |

## Embedding

Tutorials: [Multimodal embedding](vectorization.md)

API documentation: [Embeddings Multimodal API](multimodal-vectorization-api.md)

### Capabilities

|Model ID |Input |Languages |
|---|---|---|
|[skylark-embedding-vision-251215](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=skylark-embedding-vision) |Video<br><br>Image<br><br>Text |Chinese<br><br>English |

### Limits

|Model ID |Context |Max vector dimension |Max RPM |Max TPM |
|---|---|---|---|---|
|[skylark-embedding-vision-251215](https://ai.byteplus.com/ark/region:ap-southeast-1/model/detail?Id=skylark-embedding-vision) |128K |2048 |1.2K |1200K |
