# Prefill-based response

Prefill\-based response (assistant prefill) lets the model continue generating after the prefilled content, making it suitable for JSON guidance, long segmented content, and role\-playing. The API returns only the newly generated response chunk, and the client is responsible for validating it and appending it to the prefilled content. This topic uses minimal code samples of cURL, Python, Go, and Java, describes the configuration differences and result validation for the Chat, Responses, and Messages APIs, identifies the model applicability scope of the Messages API, and finally provides three typical scenarios: JSON, very long output, and role\-playing.

## Quick start

> **Tip**

> If you're new to ModelArk, see [Quick start](quick-start.md) to get up and running quickly.

The following examples in four languages all use the Chat API: They send a calculation question, then set the last message to `assistant` and set the prefilled content to an equals sign. The model continues generating after the equals sign. For how to use other APIs, see [supported models and APIs](https://docs.byteplus.com/en/docs/178/121405#supported-models).

|Call method |Last message |Response example |Description |
|---|---|---|---|
|Standard Chat call |`user` message: "Calculate: 1 + 1" |Expected response: The complete answer "1 + 1 equals 2." |The model generates the complete response on its own, and the client does not need to add the beginning of the answer back. |
|Chat assistant prefill |`assistant` prefill `=` |Expected response chunk: `2`. The client appends it as `=2`. |The API returns only the newly generated chunk after the equals sign. It does not automatically include the prefilled content. |

**cURL**

```Bash
curl https://ark.ap-southeast.bytepluses.com/api/v3/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -d $'{
    "messages": [
        {
            "content": "You are a calculator. Please calculate: 1 + 1",
            "role": "user"
        },
        {
            "content": "=",
            "role": "assistant"
        }
    ],
    "model": "dola-seed-2-1-turbo-260628"
}'
```

**Python**

```Python
import os

from arkruntime import Ark

client = Ark(
    api_key=os.environ.get("ARK_API_KEY"),
    base_url="https://ark.ap-southeast.bytepluses.com/api/v3",
)

if __name__ == "__main__":
    resp = client.chat.completions.create(
        model="dola-seed-2-1-turbo-260628",
        messages=[{"content":"You are a calculator. Please calculate: 1 + 1","role":"user"},{"content":"=","role":"assistant"}],
    )
    print(resp.choices[0].message.content)
```

**Go**

```Go
package main

import (
    "context"
    "fmt"
    "os"

    "github.com/volcengine/ark-runtime-go/arkruntime"
    "github.com/volcengine/ark-runtime-go/arkruntime/model/chat"
)

func main() {
    client := arkruntime.NewClientWithApiKey(
        os.Getenv("ARK_API_KEY"),
        arkruntime.WithBaseUrl("https://ark.ap-southeast.bytepluses.com/api/v3"),
    )
    ctx := context.Background()
    req := &chat.ChatCompletionRequest{
        Model: "dola-seed-2-1-turbo-260628",
        Messages: []chat.ChatCompletionRequestMessage{
            userMessage("You are a calculator. Please calculate: 1 + 1"),
            assistantMessage("="),
        },
    }
    fmt.Println("----- standard request -----")
    resp, err := client.CreateChatCompletion(ctx, req)
    if err != nil {
        fmt.Printf("standard chat error: %v\n", err)
        return
    }
    fmt.Println(resp.Choices[0].Message.Content)
}

func userMessage(content string) chat.ChatCompletionRequestMessage {
    return chat.ChatCompletionRequestMessage{
        OneOf: chat.NewChatCompletionRequestUserMessageChatCompletionRequestMessageSum(
            chat.ChatCompletionRequestUserMessage{
                Role:    chat.ChatCompletionRequestUserMessageRoleUser,
                Content: chat.NewOptNilChatCompletionMessageContent(chat.NewStringChatCompletionMessageContent(content)),
            },
        ),
    }
}

func assistantMessage(content string) chat.ChatCompletionRequestMessage {
    return chat.ChatCompletionRequestMessage{
        OneOf: chat.NewChatCompletionRequestAssistantMessageChatCompletionRequestMessageSum(
            chat.ChatCompletionRequestAssistantMessage{
                Role: chat.ChatCompletionRequestAssistantMessageRoleAssistant,
                Content: chat.NewOptNilChatCompletionMessageContent(chat.NewStringChatCompletionMessageContent(content)),
            },
        ),
    }
}
```

**Java**

```Java
package com.volcengine.sample;

import com.fasterxml.jackson.core.JsonProcessingException;
import com.volcengine.ark.runtime.models.chat.*;
import com.volcengine.ark.runtime.models.chat.ChatCompletionRequest.*;
import com.volcengine.ark.runtime.service.ArkService;
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.TimeUnit;
import okhttp3.ConnectionPool;
import okhttp3.Dispatcher;

/* Maven dependency for pom.xml:
<dependency>
  <groupId>com.volcengine</groupId>
  <artifactId>ark-runtime</artifactId>
  <version>0.9.0</version>
</dependency>
*/

public class Sample {

    static String apiKey = System.getenv("ARK_API_KEY");

    static ConnectionPool connectionPool = new ConnectionPool(5, 1, TimeUnit.SECONDS);
    static Dispatcher dispatcher = new Dispatcher();
    static ArkService service =
            ArkService.builder()
                    .dispatcher(dispatcher)
                    .connectionPool(connectionPool)
                    .apiKey(apiKey)
                    .baseUrl("https://ark.ap-southeast.bytepluses.com/api/v3")
                    .build();

    public static void main(String[] args) throws JsonProcessingException {

        List<ChatCompletionRequestMessage> messagesForReqList = new ArrayList<>();

        ChatCompletionRequestMessage elementForMessagesForReqList0 =
                ChatCompletionRequestUserMessage.builder()
                        .role(ChatCompletionRequestMessageType.USER)
.content(ChatCompletionMessageContent.ofString("You are a calculator. Please calculate: 1 + 1"))
                        .build();

        ChatCompletionRequestMessage elementForMessagesForReqList1 =
                ChatCompletionRequestAssistantMessage.builder().role(ChatCompletionRequestMessageType.ASSISTANT).content(ChatCompletionMessageContent.ofString("=")).build();

        messagesForReqList.add(elementForMessagesForReqList0);
        messagesForReqList.add(elementForMessagesForReqList1);

        ChatCompletionRequest req =
                ChatCompletionRequest.builder()
                        .model("dola-seed-2-1-turbo-260628")
                        .messages(messagesForReqList)
                        .build();

        service.createChatCompletion(req)
                .getChoices()
                .forEach(choice -> System.out.println(choice.getMessage().getContent()));
        // shutdown service after all requests is finished
        service.shutdownExecutor();
    }
}
```

After the call is complete, validate the result based on the signals in [Check the response and stop conditions](https://docs.byteplus.com/en/docs/178/121405#observability). If the request fails, first check the supported model scope and message order. If the format does not meet your requirements, adjust the prefilled content or use structured output capabilities instead. Do not retry indefinitely.

## Supported models and APIs

The Chat, Responses, and Messages APIs all continue generation by using the last `assistant` message as the beginning. Whether assistant prefill takes effect in Messages API depends on the model:

* **Chat API**: Prefill directly. Some models also require `prefix=true`; `prefix` must be specified in the last assistant message object.

* **Responses API**: Select direct prefill according to the following table, or set `partial=true` in the last `assistant` message.

* **Messages API**: No additional switch is required. Dola models and Kimi\-K3.1\-Pro support prefill\-based response. The DeepSeek\-V4.1\-Flash series and GLM\-5.3\-Flash ignore the prefill and return a complete answer. Do not rely on this behavior for unverified models.

For the entry points and complete parameters of each API, see [Chat API](chat-api.md), [Responses API](create-model-responses-api.md), and [Messages API](messages-api.md). The following table lists the configuration for the three APIs by model.

|Models |Chat API |Responses API |Messages API |
|---|---|---|---|
|Text models that do not support deep reasoning |Direct prefill |Direct prefill + `partial=true` |Depends on the model |
|`dola-seed-2-1-turbo-260628` |Direct prefill |Direct prefill + `partial=true` |Direct prefill |
|`seed-2-0-lite-260428` |Direct prefill |Direct prefill + `partial=true` |Direct prefill |
|`seed-2-0-mini-260428` |Direct prefill |Direct prefill + `partial=true` |Direct prefill |
|`seed-2-0-pro-260328` |Direct prefill |Direct prefill + `partial=true` |Direct prefill |
|`glm-5-3-flash-260828` |Direct prefill |Direct prefill + `partial=true` |Not supported |
|`deepseek-v4-1-flash-261017` |Direct prefill + `prefix=true` |Direct prefill + `partial=true` |Not supported |
|`deepseek-v4-1-flash-260910` |Direct prefill + `prefix=true` |Direct prefill + `partial=true` |Not supported |
|`deepseek-v4-1-flash-economy-261017` |Direct prefill + `prefix=true` |Direct prefill + `partial=true` |Not supported |
|`deepseek-v4-1-flash-261214` |Direct prefill + `prefix=true` |Direct prefill + `partial=true` |Not supported |
|`deepseek-v4-1-flash-economy-261214` |Direct prefill + `prefix=true` |Direct prefill + `partial=true` |Not supported |

For other deep reasoning models not listed in the table, if the request ends with only an assistant message, the `thinking` setting becomes ineffective and the model keeps its default reasoning behavior.

For all commercially available models, see [model catalog](model-list.md#text-and-code).

## Check the response and stop conditions

A successful request does not mean the result meets expectations. You need to check the returned fragment, format, and stop conditions separately.

### How to evaluate the result

|Check item |What to check |Expected |Exception or handling method |
|---|---|---|---|
|Chat: whether the returned chunk is complete |Compare `messages[-1].content` with `choices[0].message.content`. |The response contains the new chunk after the prefill and does not include the prefill prefix. Concatenate the two when you need the complete text. |If the content is incorrect, adjust the prefill or use a stricter capability. |
|Responses: whether the returned chunk is complete |`output_text` in the `content` of `type=message` in `output` |The response contains the new chunk after the prefill. Concatenate it with the prefilled content to form the complete text. |If continuation does not occur, first check whether `partial=true` is required in the [supported models](https://docs.byteplus.com/en/docs/178/121405#supported-models). If the content is incorrect, adjust the prefill or use structured output instead. |
|Messages: whether continuation is supported |Whether the returned `content[]` continues after the prefill |Dola and Kimi return new chunks. DeepSeek\-V4.1\-Flash and GLM return complete answers. |If a complete answer is returned, the prefill was ignored. Use the Chat API or Responses API instead. |
|Whether JSON can be parsed |Parsing result from the JSON parser or `json_repair` |The concatenated result is valid JSON. |If parsing fails, apply limited repair. If it still fails, use structured output instead. |
|Whether to stop overly long output |The `finish_reason`, `usage`, concatenated text, and loop count for each round |Continue when `finish_reason="length"`. Stop when the completion condition, token/length budget, or maximum number of rounds is reached. |Save the existing result. If it is not complete, adjust the limits and do not loop indefinitely. |

A 200 response does not mean the result meets your requirements. Returning text also does not mean it is valid JSON. Continuation does not have a separate usage parameter.

## How it works

Continuation is performed jointly by the client and the model service. The following three\-stage sequence describes only the request, response, and client\-side processing. It does not cover server\-side sampling details.

The following diagram shows the order of requests, responses, and concatenation between the client and the ModelArk model service.

![图片](https://arkdocs-en.tos-ap-southeast-1.volces.com/flowcharts/advanced-usage/continuation-mode-sequence-v1.svg)

1. **The client prepares the request**

   The client combines the user message, assistant prefilled content, and current model, and makes the last message `assistant`. Chat API and Messages API use `messages`; Responses API uses `input`. Set the required continuation parameters according to the [supported models](https://docs.byteplus.com/en/docs/178/121405#supported-models). After the request body passes local validation, it is sent. Each request uses its own message array.

2. **The model service generates a continuation chunk**

   The model service reads the complete conversation and the trailing prefilled content, and generates the new chunk after the prefill. This stage ends with either a normal response or an error response. For response semantics, see [Check return results and stop conditions](https://docs.byteplus.com/en/docs/178/121405#observability).

3. **The client validates and concatenates**

   The client enters the validation and concatenation stage. For specific response checks and handling actions, see [Check return results and stop conditions](https://docs.byteplus.com/en/docs/178/121405#observability). The process ends when a business condition is met, the limited retry cap is reached, or an alternative path is used.

## Usage notes and limits

This section summarizes continuation\-related parameter combinations, configuration effects, and failure consequences. For complete parameter types, required rules, and general constraints, see [Chat API](chat-api.md), [Responses API](create-model-responses-api.md), and [Messages API](messages-api.md).

### Parameter configuration and effects

|Parameter/combination |Configuration method |Configuration effect |Not applicable or limited |
|---|---|---|---|
|Chat: direct prefill |The parameter is in the request body. Set the last message to `assistant` and provide non\-empty `content`. |No additional parameters are required. The model treats `content` as the prefix for continued generation. |If the last message is not assistant, the request generates a complete response as a normal conversation. |
|Chat: models that require `prefix=true` |Set `prefix=true` (boolean) in the last assistant message. |The default is `false`. After it is set to `true`, the message is treated as the prefix to continue from. The DeepSeek\-V4.1\-Flash series and Kimi\-K3.1\-Pro on ModelArk require this configuration. |This cannot replace `role=assistant` and non\-empty `content`. If it is omitted, do not assume that the model will still continue from the prefill. |
|Responses: prefill |Set the last message in `input` to `assistant` and provide the starting content in `content`. Set `partial` according to the [supported models](https://docs.byteplus.com/en/docs/178/121405#supported-models). |After continuation succeeds, `output_text` in `output` is the new chunk after the prefill. |For models that require `partial=true`, omitting this parameter may cause `MissingParameter` or fail to trigger continuation. |
|Messages: direct prefill |Set the last message to `assistant` and put the prefix content in `content`. `prefix` is not required. |Models that support continuation return new chunks in `content[]`, which must be concatenated with the prefilled `content`. |Whether it takes effect depends on the model: Dola and Kimi support it, while DeepSeek\-V4.1\-Flash and GLM do not. |
|`content="{"` |Prefill a left curly brace. After receiving the returned chunk, concatenate it on the client and run JSON validation. |Guide the model to continue directly with the body of the JSON object, reducing leading explanatory text. |This cannot guarantee valid JSON. If you need a strict format, use [structured output](structured-output-beta.md). |

The following Chat API Python example shows that `prefix=true`, `role`, and non\-empty `content` are in the same assistant message object:

```Python
import os

# Install SDK: python -m pip install --upgrade arkruntime
from arkruntime import Ark

client = Ark(
    # The base URL for model invocation
    base_url="https://ark.ap-southeast.bytepluses.com/api/v3",
    # Get API Key: https://ai.byteplus.com/ark/region:ap-southeast-1/apikey
    api_key=os.getenv("ARK_API_KEY"),
)

messages = [
    {"role": "user", "content": "You are a calculator, please calculate: 1 + 1"},
    # Place prefix in the same assistant message as role and non-empty content.
    {"role": "assistant", "content": "=", "prefix": True},
]

completion = client.chat.completions.create(
    # This model is listed in the document as requiring prefix=true.
    model="deepseek-v4-1-flash-261017",
    messages=messages,
)
print(messages[-1]["content"] + completion.choices[0].message.content)
```

### Limits and unsupported items

* **Unsupported model**: For deep reasoning models outside the support table, when the request ends with an assistant message, the `thinking` parameter becomes invalid and the model keeps its default reasoning behavior. Use a model that supports continuation instead, and choose the configuration according to [Supported models](https://docs.byteplus.com/en/docs/178/121405#supported-models).

* **Unsupported value**: If only `prefix=true` is set, but the last message is not set to `assistant` or `content` is empty, the request does not meet the continuation configuration requirements. Set the last message to `assistant` and provide non\-empty `content` at the same time.

* **Unsupported combination**: Treating continuation as strict structured output, or generating overly long content in an unbounded loop, may make the format unstable or cause unexpected token usage. Validate the format, and set completion conditions and a maximum number of turns for multi\-turn tasks.

* **Invalid parameter**: If `thinking` is set for a deep reasoning model outside the support table, this parameter becomes invalid and the model keeps its default reasoning behavior. Check the model scope first. Do not assume that a model supports continuation just because the request ends with an assistant message.

* **Messages API model differences**: The Messages API does not require an additional switch, but whether assistant prefill takes effect depends on the model. The DeepSeek\-V4.1\-Flash series and GLM\-5.3\-Flash ignore the prefill and return complete answers. Do not rely on unverified models.

* **Scenario boundary**: Continuation cannot guarantee strict syntax such as JSON/XML, and downstream parsing may fail. If you need a strict format, use structured output and keep client\-side validation.

## Typical scenario

### JSON format guidance

After prefilling a left curly brace, concatenate the prefilled content with the returned chunk, and then perform JSON parsing and business parameter validation. If any validation fails, stop consuming the result. If parsing fails, you can use `json_repair` in a limited way. If the repaired result still does not pass, use structured output instead.

**cURL**

```Bash
PREFILL_PREFIX="{"

# Requires jq to read the response and validate the assembled JSON.
response=$(curl -sS https://ark.ap-southeast.bytepluses.com/api/v3/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -d '{
    "model": "dola-seed-2-1-turbo-260628",
    "messages": [
        {
            "role": "user",
            "content": "Use JSON to describe the name and function of the Dola model."
        },
        {
            "role": "assistant",
            "content": "{"
        }
    ]
}')

json_string="\\${PREFILL_PREFIX}$(printf '%s' "$response" | jq -r '.choices[0].message.content // ""')"

# The prefill is only a soft guide. Validate the assembled JSON before use.
# On parse failure, apply a bounded repair or switch to structured output mode.
if ! printf '%s' "$json_string" | jq .; then
  echo "invalid JSON: $json_string" >&2
  exit 1
fi
```

**Python**

```Python
import json

# Install json-repair: pip install json-repair
import json_repair
import os
# Install SDK: python -m pip install --upgrade arkruntime
from arkruntime import Ark

PREFILL_PREFIX = "{"
client = Ark(
    # The base URL for model invocation
    base_url="https://ark.ap-southeast.bytepluses.com/api/v3",
    # Get API Key: https://ai.byteplus.com/ark/region:ap-southeast-1/apikey
    api_key=os.getenv('ARK_API_KEY'),
)
completion = client.chat.completions.create(
    # Replace with Model ID
    model="dola-seed-2-1-turbo-260628",
    messages=[
        {"role": "user", "content": "Use JSON to describe the name and function of the Dola model"},
        {"role": "assistant", "content": PREFILL_PREFIX},
    ]
)
# Reconstruct the complete candidate JSON before parsing it.
json_string = PREFILL_PREFIX + completion.choices[0].message.content
try:
    obj = json.loads(json_string)
except json.JSONDecodeError:
    # Use bounded repair for low-risk data; validate business fields afterwards.
    obj = json_repair.loads(json_string)

print(obj)
```

**Go**

```Go
package main

import (
    "context"
    "encoding/json"
    "fmt"
    "os"

    "github.com/volcengine/ark-runtime-go/arkruntime"
    "github.com/volcengine/ark-runtime-go/arkruntime/model/chat"
)

const prefillPrefix = "{"

func main() {
    client := arkruntime.NewClientWithApiKey(
        os.Getenv("ARK_API_KEY"),
        arkruntime.WithBaseUrl("https://ark.ap-southeast.bytepluses.com/api/v3"),
    )
    ctx := context.Background()
    req := &chat.ChatCompletionRequest{
        Model: "dola-seed-2-1-turbo-260628",
        Messages: []chat.ChatCompletionRequestMessage{
            userMessage("Use JSON to describe the name and function of the Dola model."),
            assistantMessage(prefillPrefix),
        },
    }
    resp, err := client.CreateChatCompletion(ctx, req)
    if err != nil {
        fmt.Printf("chat error: %v\n", err)
        return
    }

    // The prefill is only a soft guide; validate the assembled JSON before use.
    jsonString := prefillPrefix + resp.Choices[0].Message.Content
    var obj map[string]interface{}
    if err := json.Unmarshal([]byte(jsonString), &obj); err != nil {
        // Apply bounded repair for low-risk data, or switch to structured output
        // mode (response_format) when the payload must always be valid JSON.
        fmt.Printf("invalid JSON: %v\nraw content: %s\n", err, jsonString)
        return
    }

    pretty, err := json.MarshalIndent(obj, "", "  ")
    if err != nil {
        fmt.Printf("marshal error: %v\n", err)
        return
    }
    fmt.Println(string(pretty))
}

func userMessage(content string) chat.ChatCompletionRequestMessage {
    return chat.ChatCompletionRequestMessage{
        OneOf: chat.NewChatCompletionRequestUserMessageChatCompletionRequestMessageSum(
            chat.ChatCompletionRequestUserMessage{
                Role:    chat.ChatCompletionRequestUserMessageRoleUser,
                Content: chat.NewOptNilChatCompletionMessageContent(chat.NewStringChatCompletionMessageContent(content)),
            },
        ),
    }
}

func assistantMessage(content string) chat.ChatCompletionRequestMessage {
    return chat.ChatCompletionRequestMessage{
        OneOf: chat.NewChatCompletionRequestAssistantMessageChatCompletionRequestMessageSum(
            chat.ChatCompletionRequestAssistantMessage{
                Role:    chat.ChatCompletionRequestAssistantMessageRoleAssistant,
                Content: chat.NewOptNilChatCompletionMessageContent(chat.NewStringChatCompletionMessageContent(content)),
            },
        ),
    }
}
```

**Java**

```Java
package com.volcengine.sample;

import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.volcengine.ark.runtime.models.chat.*;
import com.volcengine.ark.runtime.models.chat.ChatCompletionRequest.*;
import com.volcengine.ark.runtime.service.ArkService;
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.TimeUnit;
import okhttp3.ConnectionPool;
import okhttp3.Dispatcher;

/* Maven dependency for pom.xml:
<dependency>
  <groupId>com.volcengine</groupId>
  <artifactId>ark-runtime</artifactId>
  <version>0.9.0</version>
</dependency>
*/

public class Sample {

    static final String PREFILL_PREFIX = "{";

    static String apiKey = System.getenv("ARK_API_KEY");

    static ConnectionPool connectionPool = new ConnectionPool(5, 1, TimeUnit.SECONDS);
    static Dispatcher dispatcher = new Dispatcher();
    static ArkService service =
            ArkService.builder()
                    .dispatcher(dispatcher)
                    .connectionPool(connectionPool)
                    .apiKey(apiKey)
                    .baseUrl("https://ark.ap-southeast.bytepluses.com/api/v3")
                    .build();

    public static void main(String[] args) {

        List<ChatCompletionRequestMessage> messages = new ArrayList<>();

        messages.add(
                ChatCompletionRequestUserMessage.builder()
                        .role(ChatCompletionRequestMessageType.USER)
                        .content(ChatCompletionMessageContent.ofString("Use JSON to describe the name and function of the Dola model."))
                        .build());

        messages.add(
                ChatCompletionRequestAssistantMessage.builder()
                        .role(ChatCompletionRequestMessageType.ASSISTANT)
                        .content(ChatCompletionMessageContent.ofString(PREFILL_PREFIX))
                        .build());

        ChatCompletionRequest req =
                ChatCompletionRequest.builder()
                        .model("dola-seed-2-1-turbo-260628")
                        .messages(messages)
                        .build();

        String content = service.createChatCompletion(req)
                .getChoices().get(0).getMessage().getContent();

        // The prefill is only a soft guide. Validate the assembled JSON before use.
        String jsonString = PREFILL_PREFIX + content;
        ObjectMapper mapper = new ObjectMapper();
        try {
            JsonNode obj = mapper.readTree(jsonString);
            System.out.println(mapper.writerWithDefaultPrettyPrinter().writeValueAsString(obj));
        } catch (JsonProcessingException e) {
            // Apply bounded repair for low-risk data, or switch to structured output
            // mode (response_format) when the payload must always be valid JSON.
            System.out.println("invalid JSON: " + e.getMessage());
            System.out.println("raw content: " + jsonString);
        } finally {
            // shutdown service after all requests is finished
            service.shutdownExecutor();
        }
    }
}
```

### Segmented continuation for long content

The client saves and concatenates the output from each turn, includes the existing result in subsequent requests, and sets business completion conditions and the maximum number of loops. Losing existing text causes content breaks. Passing content back over multiple turns increases input and output token usage.

**cURL**

```Bash
# Requires jq for request construction and response parsing.
MODEL="dola-seed-2-1-turbo-260628"
BASE_URL="https://ark.ap-southeast.bytepluses.com/api/v3"
USER_CONTENT="Please translate the following text into English: <TEXT_TO_BE_TRANSLATED>"

MAX_LOOPS=3
MAX_TOTAL_TOKENS=100000
MAX_TOTAL_CHARACTERS=200000

is_business_complete() {
  # Replace this placeholder with your own task-specific acceptance check.
  return 1
}

loop_count=0
total_tokens=0
combined_text=""
finish_reason=""

while true; do
  request_body=$(jq -n \
    --arg model "$MODEL" \
    --arg user "$USER_CONTENT" \
    --arg prefill "$combined_text" \
    '{
      model: $model,
      messages: (
        if $prefill == ""
        then [{role: "user", content: $user}]
        else [{role: "user", content: $user}, {role: "assistant", content: $prefill}]
        end
      )
    }')

  response=$(curl -sS "$BASE_URL/chat/completions" \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer $ARK_API_KEY" \
    -d "$request_body")

  error_message=$(printf '%s' "$response" | jq -r '.error.message // ""')
  if [ -n "$error_message" ]; then
    echo "chat error: $error_message" >&2
    exit 1
  fi

  content=$(printf '%s' "$response" | jq -r '.choices[0].message.content // ""')
  finish_reason=$(printf '%s' "$response" | jq -r '.choices[0].finish_reason // ""')
  round_tokens=$(printf '%s' "$response" | jq -r '.usage.total_tokens // 0')
  total_tokens=$((total_tokens + round_tokens))
  combined_text="\\${combined_text}\\${content}"

  if [ -z "$content" ]; then
    echo "Warning: empty content returned; stopping." >&2
    break
  fi

  # Continue only when the current response is truncated by the output length limit.
  if [ "$finish_reason" != "length" ]; then
    break
  fi
  if is_business_complete "$combined_text"; then
    break
  fi
  if [ "$loop_count" -ge "$MAX_LOOPS" ] ||
     [ "$total_tokens" -ge "$MAX_TOTAL_TOKENS" ] ||
     [ "\\${#combined_text}" -ge "$MAX_TOTAL_CHARACTERS" ]; then
    break
  fi

  # Reuse the non-empty accumulated text as the assistant prefill in the next round.
  loop_count=$((loop_count + 1))
done

if [ "$finish_reason" = "length" ]; then
  echo "Warning: a loop, token, or character budget was reached; returning partial content." >&2
fi

printf '%s\n' "$combined_text"
```

**Python**

```Python
import os
# Install SDK: python -m pip install --upgrade arkruntime
from arkruntime import Ark

messages = [
    {
        "role": "user",
        "content": "Please translate the following text into English: <TEXT_TO_BE_TRANSLATED>",
    },
]

# Replace with Model ID
ark_model = "dola-seed-2-1-turbo-260628"

client = Ark(
    # The base URL for model invocation
    base_url="https://ark.ap-southeast.bytepluses.com/api/v3",
    # Get API Key: https://ai.byteplus.com/ark/region:ap-southeast-1/apikey
    api_key=os.getenv('ARK_API_KEY'),
)

completion = client.chat.completions.create(
    model=ark_model,
    messages=messages
)

combined_text = completion.choices[0].message.content or ""
loop_count = 0
max_loops = 20
max_total_tokens = 100_000
max_total_characters = 200_000
# Round usage includes re-sent history, so this token budget is conservative.
total_tokens = completion.usage.total_tokens if completion.usage else 0

# Continue only when the current response is truncated by the output length limit.
while (
    completion.choices[0].finish_reason == "length"
    and loop_count < max_loops
    and total_tokens < max_total_tokens
    and len(combined_text) < max_total_characters
):
    # Reuse the non-empty accumulated text as the assistant prefill for the next round.
    continuation_messages = [
        messages[0],
        {"role": "assistant", "content": combined_text},
    ]
    completion = client.chat.completions.create(
        model=ark_model,
        messages=continuation_messages,
    )
    combined_text += completion.choices[0].message.content or ""
    if completion.usage:
        total_tokens += completion.usage.total_tokens
    loop_count += 1

if completion.choices[0].finish_reason == "length":
    print(
        "Warning: a loop, token, or character budget was reached; "
        "returning partial content."
    )

print(combined_text)
```

**Go**

```Go
package main

import (
    "context"
    "fmt"
    "os"

    "github.com/volcengine/ark-runtime-go/arkruntime"
    "github.com/volcengine/ark-runtime-go/arkruntime/model/chat"
)

const (
    maxLoops           = 3
    maxTotalTokens     = 100000
    maxTotalCharacters = 200000
)

func main() {
    client := arkruntime.NewClientWithApiKey(
        os.Getenv("ARK_API_KEY"),
        arkruntime.WithBaseUrl("https://ark.ap-southeast.bytepluses.com/api/v3"),
    )
    ctx := context.Background()
    prompt := "Please translate the following text into English: <TEXT_TO_BE_TRANSLATED>"

    combinedText := ""
    totalTokens := 0
    loopCount := 0
    var finishReason chat.FinishReason

    for {
        messages := []chat.ChatCompletionRequestMessage{userMessage(prompt)}
        if combinedText != "" {
            // Reuse the non-empty accumulated text as the assistant prefill for the next round.
            messages = append(messages, assistantMessage(combinedText))
        }

        req := &chat.ChatCompletionRequest{
            Model:    "dola-seed-2-1-turbo-260628",
            Messages: messages,
        }
        resp, err := client.CreateChatCompletion(ctx, req)
        if err != nil {
            fmt.Printf("chat error: %v\n", err)
            return
        }
        if len(resp.Choices) == 0 {
            fmt.Println("chat error: empty choices")
            return
        }

        choice := resp.Choices[0]
        finishReason = choice.FinishReason
        combinedText += choice.Message.Content
        if usage, ok := resp.Usage.Get(); ok {
            totalTokens += int(usage.TotalTokens)
        }

        if finishReason != chat.FinishReasonLength ||
            isBusinessComplete(combinedText) ||
            totalTokens >= maxTotalTokens ||
            len(combinedText) >= maxTotalCharacters {
            break
        }
        if loopCount >= maxLoops {
            break
        }
        loopCount++
    }

    if finishReason == chat.FinishReasonLength {
        fmt.Println("Warning: a loop, token, or character budget was reached; returning partial content.")
    }
    fmt.Println(combinedText)
}

// isBusinessComplete is a task-specific acceptance check. Replace the body
// with your own validation; this sample relies on finish_reason and budgets.
func isBusinessComplete(text string) bool {
    return false
}

func userMessage(content string) chat.ChatCompletionRequestMessage {
    return chat.ChatCompletionRequestMessage{
        OneOf: chat.NewChatCompletionRequestUserMessageChatCompletionRequestMessageSum(
            chat.ChatCompletionRequestUserMessage{
                Role:    chat.ChatCompletionRequestUserMessageRoleUser,
                Content: chat.NewOptNilChatCompletionMessageContent(chat.NewStringChatCompletionMessageContent(content)),
            },
        ),
    }
}

func assistantMessage(content string) chat.ChatCompletionRequestMessage {
    return chat.ChatCompletionRequestMessage{
        OneOf: chat.NewChatCompletionRequestAssistantMessageChatCompletionRequestMessageSum(
            chat.ChatCompletionRequestAssistantMessage{
                Role:    chat.ChatCompletionRequestAssistantMessageRoleAssistant,
                Content: chat.NewOptNilChatCompletionMessageContent(chat.NewStringChatCompletionMessageContent(content)),
            },
        ),
    }
}
```

**Java**

```Java
package com.volcengine.sample;

import com.volcengine.ark.runtime.models.chat.*;
import com.volcengine.ark.runtime.models.chat.ChatCompletionRequest.*;
import com.volcengine.ark.runtime.service.ArkService;
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.TimeUnit;
import okhttp3.ConnectionPool;
import okhttp3.Dispatcher;

/* Maven dependency for pom.xml:
<dependency>
  <groupId>com.volcengine</groupId>
  <artifactId>ark-runtime</artifactId>
  <version>0.9.0</version>
</dependency>
*/

public class Sample {

    static final int MAX_LOOPS = 3;
    static final int MAX_TOTAL_TOKENS = 100_000;
    static final int MAX_TOTAL_CHARACTERS = 200_000;

    static String apiKey = System.getenv("ARK_API_KEY");

    static ConnectionPool connectionPool = new ConnectionPool(5, 1, TimeUnit.SECONDS);
    static Dispatcher dispatcher = new Dispatcher();
    static ArkService service =
            ArkService.builder()
                    .dispatcher(dispatcher)
                    .connectionPool(connectionPool)
                    .apiKey(apiKey)
                    .baseUrl("https://ark.ap-southeast.bytepluses.com/api/v3")
                    .build();

    public static void main(String[] args) {

        String prompt = "Please translate the following text into English: <TEXT_TO_BE_TRANSLATED>";

        StringBuilder combinedText = new StringBuilder();
        int totalTokens = 0;
        int loopCount = 0;
        FinishReason finishReason = null;

        while (true) {
            List<ChatCompletionRequestMessage> messages = new ArrayList<>();
            messages.add(
                    ChatCompletionRequestUserMessage.builder()
                            .role(ChatCompletionRequestMessageType.USER)
                            .content(ChatCompletionMessageContent.ofString(prompt))
                            .build());

            if (combinedText.length() > 0) {
                // Reuse the non-empty accumulated text as the assistant prefill for the next round.
                messages.add(
                        ChatCompletionRequestAssistantMessage.builder()
                                .role(ChatCompletionRequestMessageType.ASSISTANT)
                                .content(ChatCompletionMessageContent.ofString(combinedText.toString()))
                                .build());
            }

            ChatCompletionRequest req =
                    ChatCompletionRequest.builder()
                            .model("dola-seed-2-1-turbo-260628")
                            .messages(messages)
                            .build();

            ChatCompletionResponse response = service.createChatCompletion(req);
            ChatCompletionResponseChoice choice = response.getChoices().get(0);

            finishReason = choice.getFinishReason();
            String content = choice.getMessage().getContent();
            if (content != null) {
                combinedText.append(content);
            }
            if (response.getUsage() != null && response.getUsage().getTotalTokens() != null) {
                totalTokens += response.getUsage().getTotalTokens();
            }

            if (finishReason != FinishReason.LENGTH
                    || isBusinessComplete(combinedText.toString())
                    || totalTokens >= MAX_TOTAL_TOKENS
                    || combinedText.length() >= MAX_TOTAL_CHARACTERS) {
                break;
            }
            if (loopCount >= MAX_LOOPS) {
                break;
            }
            loopCount++;
        }

        if (finishReason == FinishReason.LENGTH) {
            System.out.println("Warning: a loop, token, or character budget was reached; returning partial content.");
        }
        System.out.println(combinedText);

        // shutdown service after all requests is finished
        service.shutdownExecutor();
    }

    // isBusinessComplete is a task-specific acceptance check. Replace the body
    // with your own validation; this sample relies on finish_reason and budgets.
    static boolean isBusinessComplete(String text) {
        return false;
    }
}
```

### Role\-playing consistency

The system message defines the role, and the trailing assistant prefill provides the opening words for the role in the current turn. When you need to switch roles, replace the prefilled content for the current turn. If the role drifts, first adjust the system instruction and the current prefill. If instability persists, shorten the context or escalate to manual handling.

**cURL**

```Bash
PREFILL="Wukong said:"

# Requires jq to combine the prefill with the returned continuation.
response=$(curl -sS https://ark.ap-southeast.bytepluses.com/api/v3/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ARK_API_KEY" \
  -d '{
    "model": "dola-seed-2-1-turbo-260628",
    "messages": [
        {
            "role": "system",
            "content": "The following is a scene from Journey to the West. Please converse according to the specified role. For each round of dialogue, only reply with the content of the current role; do not add any additional content.\n\nAfter leaving Wuzhuang Guan, Tang Seng and his disciples traveled for more than a month and arrived at the foot of a great mountain. Wukong looked around and saw lofty mountains, steep ridges, overgrown weeds, and extremely dangerous terrain."
        },
        {
            "role": "assistant",
            "content": "Wukong said:"
        }
    ]
}')

# To switch the speaking role, change PREFILL and the assistant content to "Tang Seng said:".
printf '%s%s\n' "$PREFILL" "$(printf '%s' "$response" | jq -r '.choices[0].message.content // ""')"
```

**Python**

```Python
import os
# Install SDK: python -m pip install --upgrade arkruntime
from arkruntime import Ark

client = Ark(
# The base URL for model invocation
    base_url="https://ark.ap-southeast.bytepluses.com/api/v3",
# Get API Key: https://ai.byteplus.com/ark/region:ap-southeast-1/apikey
    api_key=os.getenv('ARK_API_KEY'),
)
# Replace with Model ID
ark_model="dola-seed-2-1-turbo-260628"

messages = [
    {"role": "system", "content": "The following is a scene from Journey to the West. Please converse according to the specified role. For each round of dialogue, only reply with the content of the current role; do not add any additional content.\n\nAfter leaving Wuzhuang Guan, Tang Seng and his disciples traveled for more than a month and arrived at the foot of a great mountain. Wukong looked around and saw lofty mountains, steep ridges, overgrown weeds, and extremely dangerous terrain."},
    {"role": "assistant", "content": "Wukong said:"}
]

completion = client.chat.completions.create(
    model=ark_model,
    messages=messages
)
print(messages[-1]['content']+completion.choices[0].message.content)
```

Switch the role for the current turn:

```Python
import os

# Install SDK: python -m pip install --upgrade arkruntime
from arkruntime import Ark

client = Ark(
    # The base URL for model invocation
    base_url="https://ark.ap-southeast.bytepluses.com/api/v3",
    # Get API Key: https://ai.byteplus.com/ark/region:ap-southeast-1/apikey
    api_key=os.getenv("ARK_API_KEY"),
)

# Replace with Model ID
ark_model = "dola-seed-2-1-turbo-260628"

messages = [
    {
        "role": "system",
        "content": "Continue the scene using only the speaking character's dialogue.",
    },
    {
        "role": "user",
        "content": "Wukong asks whether the group should continue across the mountain.",
    },
]

# Change the assistant prefill to switch the speaking character for this round.
messages.append({"role": "assistant", "content": "Tang Seng said:"})
completion = client.chat.completions.create(
    model=ark_model,
    messages=messages,
)
print(messages[-1]["content"] + completion.choices[0].message.content)
```

**Go**

```Go
package main

import (
    "context"
    "fmt"
    "os"

    "github.com/volcengine/ark-runtime-go/arkruntime"
    "github.com/volcengine/ark-runtime-go/arkruntime/model/chat"
)

const (
    systemPrompt = "The following is a scene from Journey to the West. Please converse according to the specified role. For each round of dialogue, only reply with the content of the current role; do not add any additional content.\n\nAfter leaving Wuzhuang Guan, Tang Seng and his disciples traveled for more than a month and arrived at the foot of a great mountain. Wukong looked around and saw lofty mountains, steep ridges, overgrown weeds, and extremely dangerous terrain."
    prefill      = "Wukong said:"
)

func main() {
    client := arkruntime.NewClientWithApiKey(
        os.Getenv("ARK_API_KEY"),
        arkruntime.WithBaseUrl("https://ark.ap-southeast.bytepluses.com/api/v3"),
    )
    ctx := context.Background()
    req := &chat.ChatCompletionRequest{
        Model: "dola-seed-2-1-turbo-260628",
        Messages: []chat.ChatCompletionRequestMessage{
            systemMessage(systemPrompt),
            assistantMessage(prefill),
        },
    }
    resp, err := client.CreateChatCompletion(ctx, req)
    if err != nil {
        fmt.Printf("chat error: %v\n", err)
        return
    }

    // To switch the speaking role, change prefill to "Tang Seng said:".
    fmt.Println(prefill + resp.Choices[0].Message.Content)
}

func systemMessage(content string) chat.ChatCompletionRequestMessage {
    return chat.ChatCompletionRequestMessage{
        OneOf: chat.NewChatCompletionRequestSystemMessageChatCompletionRequestMessageSum(
            chat.ChatCompletionRequestSystemMessage{
                Role:    chat.ChatCompletionRequestSystemMessageRoleSystem,
                Content: chat.NewStringChatCompletionMessageContent(content),
            },
        ),
    }
}

func assistantMessage(content string) chat.ChatCompletionRequestMessage {
    return chat.ChatCompletionRequestMessage{
        OneOf: chat.NewChatCompletionRequestAssistantMessageChatCompletionRequestMessageSum(
            chat.ChatCompletionRequestAssistantMessage{
                Role:    chat.ChatCompletionRequestAssistantMessageRoleAssistant,
                Content: chat.NewOptNilChatCompletionMessageContent(chat.NewStringChatCompletionMessageContent(content)),
            },
        ),
    }
}
```

**Java**

```Java
package com.volcengine.sample;

import com.volcengine.ark.runtime.models.chat.*;
import com.volcengine.ark.runtime.models.chat.ChatCompletionRequest.*;
import com.volcengine.ark.runtime.service.ArkService;
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.TimeUnit;
import okhttp3.ConnectionPool;
import okhttp3.Dispatcher;

/* Maven dependency for pom.xml:
<dependency>
  <groupId>com.volcengine</groupId>
  <artifactId>ark-runtime</artifactId>
  <version>0.9.0</version>
</dependency>
*/

public class Sample {

    static final String SYSTEM_PROMPT =
            "The following is a scene from Journey to the West. Please converse according to the specified role. "
                    + "For each round of dialogue, only reply with the content of the current role; do not add any additional content.\n\n"
                    + "After leaving Wuzhuang Guan, Tang Seng and his disciples traveled for more than a month and arrived at the foot of a great mountain. "
                    + "Wukong looked around and saw lofty mountains, steep ridges, overgrown weeds, and extremely dangerous terrain.";
    static final String PREFILL = "Wukong said:";

    static String apiKey = System.getenv("ARK_API_KEY");

    static ConnectionPool connectionPool = new ConnectionPool(5, 1, TimeUnit.SECONDS);
    static Dispatcher dispatcher = new Dispatcher();
    static ArkService service =
            ArkService.builder()
                    .dispatcher(dispatcher)
                    .connectionPool(connectionPool)
                    .apiKey(apiKey)
                    .baseUrl("https://ark.ap-southeast.bytepluses.com/api/v3")
                    .build();

    public static void main(String[] args) {

        List<ChatCompletionRequestMessage> messages = new ArrayList<>();

        messages.add(
                ChatCompletionRequestSystemMessage.builder()
                        .role(ChatCompletionRequestMessageType.SYSTEM)
                        .content(ChatCompletionMessageContent.ofString(SYSTEM_PROMPT))
                        .build());

        // To switch the speaking role, change PREFILL to "Tang Seng said:".
        messages.add(
                ChatCompletionRequestAssistantMessage.builder()
                        .role(ChatCompletionRequestMessageType.ASSISTANT)
                        .content(ChatCompletionMessageContent.ofString(PREFILL))
                        .build());

        ChatCompletionRequest req =
                ChatCompletionRequest.builder()
                        .model("dola-seed-2-1-turbo-260628")
                        .messages(messages)
                        .build();

        String content = service.createChatCompletion(req)
                .getChoices().get(0).getMessage().getContent();
        System.out.println(PREFILL + content);

        // shutdown service after all requests is finished
        service.shutdownExecutor();
    }
}
```

## FAQs

### Why doesn't the returned content include the prefilled equals sign or left curly brace?

The API only returns the newly generated chunk after the prefill; see [check returned results and stop conditions](https://docs.byteplus.com/en/docs/178/121405#observability) for complete checks and handling actions.

### Can prefilling a left curly brace guarantee valid JSON?

No. It only guides the beginning of the output; you should perform JSON validation or use [structured output](structured-output-beta.md) instead.

### Does the current model require additional settings for different APIs?

See the [supported models](https://docs.byteplus.com/en/docs/178/121405#supported-models). Whether `prefix=true` for Chat API and `partial=true` for Responses API need to be set depends on the model. Messages API does not require an additional toggle; whether prefill takes effect depends on the model.

### How can I avoid unexpected costs when using continuation to generate very long content?

Set a maximum loop count and business completion conditions for the loop, check `usage` in each round, and stop when any condition is met. For configuration, see [typical scenarios](https://docs.byteplus.com/en/docs/178/121405#long-output-continuation).

## Related documents

* **Quick start**: Follow the instructions of [quick start](quick-start.md) to obtain an API key and complete a standard model call first.

* **Model catalog**: See [model catalog](model-list.md#text-and-code) to check the current models and their capability tags.

* **Chat API**: Use [Chat API](chat-api.md) to check the complete definitions of the `messages`, `role`, `content`, and `prefix` parameters.

* **Responses API**: Use [Responses API](create-model-responses-api.md) to check the current request and response definitions.

* **Structured output**: When you need a strict JSON structure, use [structured output](structured-output-beta.md) instead.
