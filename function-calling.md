# Function call

Function calling is a key feature that connects large language models (LLMs) with external tools and APIs. Acting as a "translator" between natural language and information interfaces, it can intelligently convert users' natural language requests into calls to specific tools or APIs, so as to efficiently meet users' specific needs.

---

# Function overview

* **Core value**: Enables seamless connection between LLMs and external tools, allowing LLMs to handle complex tasks such as real\-time data query and task execution with the help of external tools, and to create value in real production.

* **How it works**: Developers describe the function and definition of tools to the model in natural language, and the model independently judges whether a function call is required during the conversation. When a call is required, the model will return the eligible tool function and input parameters. The developer is responsible for actually calling the function and feeding the result back to the model, which then summarizes based on the result or continues to plan subtasks.

# Supported use cases

Function calling is helpful under the following cases that require collaboration between LLMs and external tools:

|**Scenarios** |**Core features** |**Core values** |**Typical applications** |
|---|---|---|---|
|Real\-time data interaction |Requires LLMs and external tools to collaboratively process dynamic information |Meets dynamic information query requirements |Queries real\-time data of weather, stocks, flights, database, and API. |
|Task automation |Operation completed with a single function call |Improves operation efficiency. |Automatic sends emails/messages, or executes device control commands (such as smart home switch control). |
|Complex orchestration |Sequential and parallel calls of multiple tools |Transfers parameters among tools, and manages subtask dependencies. |Queries the weather forecast and then sends messages. |
|Smart system integration |Deeply coupled with business systems |Implements intelligent system linkage |Multidevice linkage control for smart cockpits, enterprise\-level Bot workflows (such as Lark meeting creation → group management → task generation) |

## Working principle diagram

![图片](https://arkdocs-en.tos-ap-southeast-1.volces.com/flowcharts/tool-calling/function-calling-01.svg)

## Typical example

* User: What's the weather like in London today? What clothes should I wear?

* Model reasoning:

   1. I need to call the weather query tool to get real\-time data (location=London, unit=Celsius).

   2. Weather information includes temperature and weather conditions (sunny/rainy, etc.), and clothing suggestions need to be given based on the data.

* Function calling result: Today in London it is sunny, with a temperature of 18\-25℃, north wind of level 3, and humidity of 45%.

* Model response: Today in London it is sunny, with a temperature of 18\-25℃. It is recommended to wear a thin long\-sleeved shirt or short\-sleeved T\-shirt, paired with a light jacket to cope with the temperature difference between morning and evening.

---

# Supported models

For the complete list of models that support function call, see [Tool use](model-list.md#text-code-tool-use).

---

# Procedure

## Basic procedure

> **Tip**

> If you're new to ModelArk, see [Quick start](quick-start.md) to get up and running quickly.

### Step 1: Define functions

Describe available functions to the model through the `tools` parameter. JSON format is supported, including information such as function name, description, and parameter definition.

#### **Define tool functions**

```Python
def get_current_weather(location, unit="Celsius"):
    # Logic for actually calling the weather query API
    # This is an example that returns simulated weather data
    return f"{location} is sunny today, with a temperature of 25 {unit}."
```

* A tool function named `get_current_weather` is defined, which is used to get weather information for a specified location.

   * `location`: Required parameter, indicating the location.

   * `unit`: Optional parameter, default value is `Celsius`, indicating the temperature unit.

* The function currently only returns simulated weather data. In actual applications, you need to call a real weather query API.

#### **Define tools**

```Python
{
  "type": "function",
  "function": {
    "name": "get_current_weather",
    "description": "Gets weather information for a specified location. It supports two units: Celsius and Fahrenheit",
    "parameters": {
      "type": "object",
      "properties": {
        "location": {
          "type": "string",
          "description": "Location information, such as London, New York"
        },
        "unit": {
          "type": "string",
          "enum": ["Celsius", "Fahrenheit"],
          "description": "Temperature unit. Valid values are Celsius or Fahrenheit."
        }
      },
      "required": ["location"]
    }
  }
}
```

For more specifications and notes on function construction, see[Appendix 1: Tool function parameter construction specification](https://docs.byteplus.com/en/docs/178/121401#4d571c97).

### Step 2: Send a request to the model

Include the user's question and function definition in the request, and the model will return the function that needs to be called and its parameters according to the requirements.

```Python
import os
from arkruntime import Ark

api_key = os.getenv('ARK_API_KEY')
# Initialize Ark client
client = Ark(
    api_key = api_key,
    base_url="https://ark.ap-southeast.bytepluses.com/api/v3"
)

# User question
messages = [
    {"role":"user","content":"What's the weather like today in London?"}
]
tools = [
    {
        "type": "function",
        "function": {
            "name": "get_current_weather",
            "description": "Get the current weather for a city",
            "parameters": {
                "type": "object",
                "properties": {
                    "location": {
                        "type": "string",
                        "description": "City name, for example London",
                    }
                },
                "required": ["location"],
            },
        },
    }
]
# Send model request
completion = client.chat.completions.create(
    model="dola-seed-2-1-turbo-260628",
    messages=messages,
    tools=tools
)
```

### Step 3: Call external functions

According to the function name and parameters returned by the model, call the corresponding external function or API to get the function execution result.

```Python
import json

# Parse the function calling information returned by the model
tool_call = completion.choices[0].message.tool_calls[0]
# Function name
tool_name = tool_call.function.name
# If it is determined that the weather query function needs to be called, run the weather query function
if tool_name == "get_current_weather":
#     Extracted user parameters
    arguments = json.loads(tool_call.function.arguments)
#     Call the function
    tool_result = get_current_weather(**arguments)
```

* `tool_calls`: Gets the list of tools called by the model.

* If the tool function name is `get_current_weather`, parse the parameters of the function and call the `get_current_weather` function to get the tool execution result.

### Step 4: Feed back the result and get the final reply

Feed the tool execution result back to the model in the form of a message with `role=tool`, and the model generates the final reply based on the result.

```Python
messages.append(completion.choices[0].message.model_dump())
messages.append({
    "role": "tool",
    "tool_call_id": tool_call.id,
    "content": tool_result
})

# Call the model again to get the final reply
final_completion = client.chat.completions.create(
    model="dola-seed-2-1-turbo-260628",
    messages=messages
)

print(final_completion.choices[0].message.content)
```

## Complete code sample

**Python - Ark SDK**

**ModelArk Basic SDK**

```Python
from arkruntime import Ark
from arkruntime.types.chat import ChatCompletion
import json
client = Ark(
    base_url="https://ark.ap-southeast.bytepluses.com/api/v3",
)
messages = [
    {"role":"user","content":"What's the weather like today in London and New York?"}
]
# Step 1: Define tools
tools = [{
  "type": "function",
  "function": {
    "name": "get_current_weather",
    "description": "Get weather information for the specified location",
    "parameters": {
      "type": "object",
      "properties": {
        "location": {
          "type": "string",
          "description": "Location information, such as London, New York"
        },
        "unit": {
          "type": "string",
          "enum": ["Celsius", "Fahrenheit"],
          "description": "Temperature unit"
        }
      },
      "required": ["location"]
    }
  }
}]
def get_current_weather(location: str, unit="Celsius"):
# Logic for actually calling the weather query API
# This is an example which returns simulated weather data
    return f"{location} is sunny today, with a temperature of 25 {unit}."
while True:
# Step 2: Send requests to the model. Since the model may still want to make a function call after receiving the tool execution result, multiple requests are required.
    completion: ChatCompletion = client.chat.completions.create(
    model="dola-seed-2-1-turbo-260628",
    messages=messages,
    tools=tools
    )
    resp_msg = completion.choices[0].message
# Display the model's intermediate response
    print(resp_msg.content)
    if completion.choices[0].finish_reason != "tool_calls":
# The model generates the final summary and has no intention to call tools
        break
    messages.append(completion.choices[0].message.model_dump())
    tool_calls = completion.choices[0].message.tool_calls
    for tool_call in tool_calls:
        tool_name = tool_call.function.name
        if tool_name == "get_current_weather":
# Step 3: Call external tool
            args = json.loads(tool_call.function.arguments)
            tool_result = get_current_weather(**args)
# Step 4: Feed back the tool result and get the model summary response
            messages.append(
                {"role": "tool", "content": tool_result, "tool_call_id": tool_call.id}
            )
```

**Python - Arkitect SDK**

**Use ModelArk Agent SDK Arkitect**

```Python
from arkitect.core.component.context.context import Context
from enum import Enum
import asyncio
from pydantic import Field
def get_current_weather(location: str = Field(description="Location information, e.g. London, New York"), unit: str=Field(description="Temperature unit. Valid values are Celsius or Fahrenheit")):
    """
    Get weather information for the specified location
    """
    return f"{location} is sunny today, with a temperature of 25 {unit}."
async def chat_with_tool():
    ctx = Context(
            model="dola-seed-2-1-turbo-260628",
            tools=[
                get_current_weather
            ],  # Pass all your Python methods as tools directly in this list. The tool descriptions will be automatically sent to the model for inference, and tool execution will be performed automatically in ctx.completions.create
        )
    await ctx.init()
    completion = await ctx.completions.create(messages=[
        {"role":"user","content":"What's the weather like today in London and New York?"}
    ],stream =False)
    return completion
completion = asyncio.run(chat_with_tool())
print(completion.choices[0].message.content)
```

**Java**

```Java
package com.ark.sample;

import com.fasterxml.jackson.annotation.JsonProperty;
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.volcengine.ark.runtime.models.chat.*;
import com.volcengine.ark.runtime.service.ArkService;

import java.util.*;

public class VolcEngineFunctionCallChat {

    // Class for parsing parameters of the get_current_weather function
    public static class WeatherArgs {
        @JsonProperty("location")
        private String location;

        @JsonProperty("unit")
        private String unit;

        // Jackson requires a default constructor
        public WeatherArgs() {
        }

        public String getLocation() {
            return location;
        }

        public void setLocation(String location) {
            this.location = location;
        }

        public String getUnit() {
            return unit;
        }

        public void setUnit(String unit) {
            this.unit = unit;
        }
    }

    // Class for defining the parameter schema of tool functions (similar to the parameters dictionary structure in Python)
    public static class FunctionParameterSchema {
        public String type;
        public Map<String, Object> properties;
        public List<String> required;

        public FunctionParameterSchema(String type, Map<String, Object> properties, List<String> required) {
            this.type = type;
            this.properties = properties;
            this.required = required;
        }

        public String getType() {
            return type;
        }

        public Map<String, Object> getProperties() {
            return properties;
        }

        public List<String> getRequired() {
            return required;
        }
    }

    private static final ObjectMapper objectMapper = new ObjectMapper();

    // Tool function implementation: get_current_weather
    public static String getCurrentWeather(String location, String unit) {
        // This should be the logic for actually calling the weather query API
        // This is an example that returns simulated weather data
        String currentUnit = (unit == null || unit.isEmpty()) ? "Celsius" : unit;
        System.out.println(String.format("Calling tool get_current_weather: location=%s, unit=%s", location, currentUnit));
        return String.format("The weather in %s is sunny today, with a temperature of 25 %s.", location, currentUnit);
    }

    public static void main(String[] args) {
        String apiKey = System.getenv("ARK_API_KEY");

        if (apiKey == null || apiKey.isEmpty()) {
            System.err.println("Error: ARK_API_KEY environment variable is not set.");
            return;
        }

        ArkService service = ArkService.builder()
                .apiKey(apiKey)
                .baseUrl("https://ark.ap-southeast.bytepluses.com/api/v3")
                .build();

        List<ChatCompletionRequestMessage> messages = new ArrayList<>();
        messages.add(ChatCompletionRequestUserMessage.builder().role(ChatCompletionRequestMessageType.USER).content(ChatCompletionMessageContent.ofString("What is the weather like in Beijing and Shanghai today?")).build());

        // Step 1: Define tools
        Map<String, Object> locationProperty = new HashMap<>();
        locationProperty.put("type", "string");
        locationProperty.put("description", "Location information of the place, e.g. London, New York");

        Map<String, Object> unitProperty = new HashMap<>();
        unitProperty.put("type", "string");
        unitProperty.put("enum", Arrays.asList("Celsius", "Fahrenheit"));
        unitProperty.put("description", "Temperature unit");

        Map<String, Object> schemaProperties = new HashMap<>();
        schemaProperties.put("location", locationProperty);
        schemaProperties.put("unit", unitProperty);

        FunctionParameterSchema functionParams = new FunctionParameterSchema(
                "object",
                schemaProperties,
                Collections.singletonList("location") // 'location' is a required parameter
        );

        List<ChatCompletionTool> tools = Collections.singletonList(
                ChatCompletionTool.builder().type(ToolType.FUNCTION).function(// Tool type
                        FunctionObject.builder()
                                .name("get_current_weather")
.description("Get weather information for the specified location")
                                .parameters(objectMapper.convertValue(functionParams, Map.class)) // Parameter schema of the tool function
                                .build()).build());

        String modelId = "dola-seed-2-1-turbo-260628";

        while (true) {
            // Step 2: Send a request to the model
            ChatCompletionRequest request = ChatCompletionRequest.builder()
                    .model(modelId)
                    .messages(messages)
                    .tools(tools)
                    .build();

            ChatCompletionResponse completionResult;
            try {
                completionResult = service.createChatCompletion(request);
            } catch (Exception e) {
                System.err.println("An error occurred while calling the Ark API: " + e.getMessage());
                e.printStackTrace();
                break;
            }

            if (completionResult == null || completionResult.getChoices() == null
                    || completionResult.getChoices().isEmpty()) {
                System.err.println("Empty or invalid response received from the model.");
                break;
            }

            ChatCompletionResponseChoice choice = completionResult.getChoices().get(0);
            ChatCompletionResponseMessage responseMessage = choice.getMessage();

            // Display the model's intermediate response
            System.out.println("Model response: " + responseMessage.getContent());

            // Add the model's response (including function calling requests) to the message history
            messages.add(ChatCompletionRequestAssistantMessage.builder().role(ChatCompletionRequestMessageType.ASSISTANT).content(ChatCompletionMessageContent.ofString(responseMessage.getContent())).toolCalls(toRequestToolCalls(responseMessage.getToolCalls())).build());
            if (choice.getFinishReason() == null || choice.getFinishReason() != FinishReason.TOOL_CALLS) {
                // Final summary from the model, no intention to call tools, or other termination reasons such as an error occurred
                break;
            }

            List<ChatCompletionMessageToolCall> toolCalls = responseMessage.getToolCalls();
            if (toolCalls == null || toolCalls.isEmpty()) {
                // If finish_reason is "tool_calls" but toolCalls is empty, this may be abnormal.
                System.err.println("Warning: Finish reason is 'tool_calls' but no tool_calls found in the message.");
                break;
            }

            for (ChatCompletionMessageToolCall toolCall : toolCalls) {
                String toolName = toolCall.getFunction().getName();
                if ("get_current_weather".equals(toolName)) {
                    // Step 3: Call external tool
                    String argumentsJson = toolCall.getFunction().getArguments();
                    WeatherArgs tool_args;
                    try {
                        tool_args = objectMapper.readValue(argumentsJson, WeatherArgs.class);
                    } catch (JsonProcessingException e) {
                        System.err.println("Error parsing get_current_weather parameters: " + argumentsJson + " - " + e.getMessage());
                        // Feed back the error message as the tool result
                        messages.add(ChatCompletionRequestToolMessage.builder()
                                .role(ChatCompletionRequestMessageType.TOOL)
.content(ChatCompletionMessageContent.ofString("Error parsing parameters: " + e.getMessage()))
                                .toolCallId(toolCall.getId())
                                .build());
                        continue;
                    }

                    String toolResult = getCurrentWeather(tool_args.getLocation(), tool_args.getUnit());
                    System.out.println("Tool execution result (" + toolCall.getId() + "): " + toolResult);

                    // Step 4: Feed back the tool result and get the model summary response
                    messages.add(ChatCompletionRequestToolMessage.builder()
                            .role(ChatCompletionRequestMessageType.TOOL)
                            .content(ChatCompletionMessageContent.ofString(toolResult))
                            .toolCallId(toolCall.getId()) // Associate function calling ID
                            .build());
                }
            }
        }

        service.shutdownExecutor();
        System.out.println("Session ended.");
    }

    private static java.util.List<ChatCompletionRequestMessageToolCall> toRequestToolCalls(
            java.util.List<ChatCompletionMessageToolCall> toolCalls) {
        if (toolCalls == null) {
            return java.util.Collections.emptyList();
        }
        java.util.List<ChatCompletionRequestMessageToolCall> requestToolCalls =
                new java.util.ArrayList<>();
        for (ChatCompletionMessageToolCall toolCall : toolCalls) {
            requestToolCalls.add(
                    ChatCompletionRequestMessageToolCall.builder()
                            .id(toolCall.getId())
                            .type(toolCall.getType())
                            .function(
                                    ChatCompletionRequestMessageToolCallFunction.builder()
                                            .name(toolCall.getFunction().getName())
                                            .arguments(toolCall.getFunction().getArguments())
                                            .build())
                            .build());
        }
        return requestToolCalls;
    }

}
```

**Golang**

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

type WeatherArgs struct {
    Location string `json:"location"`
    Unit     string `json:"unit,omitempty"` // omitempty allows unit to be optional
}

// Target tool
func getCurrentWeather(location string, unit string) string {
    if unit == "" {
        unit = "Celsius" // Default unit
    }
    // This is an example which returns simulated weather data
    return fmt.Sprintf("The weather in %s is sunny today, temperature is 25 %s.", location, unit)
}

func main() {
    // Get API Key from environment variables. Please make sure ARK_API_KEY is set.
    apiKey := os.Getenv("ARK_API_KEY")
    if apiKey == "" {
        fmt.Println("Error: Please set the ARK_API_KEY environment variable.")
        return
    }

    client := arkruntime.NewClientWithApiKey(
        apiKey,
        arkruntime.WithBaseUrl("https://ark.ap-southeast.bytepluses.com/api/v3"),
    )

    ctx := context.Background()

    // Initialize message list
    messages := []chat.ChatCompletionRequestMessage{
userMessage("What's the weather like in Beijing and Shanghai today?"),
    }

    // Step 1: Define tools
    tools := []chat.ChatCompletionTool{
        {
            Type: chat.ToolTypeFunction,
            Function: chat.FunctionObject{
                Name:        "get_current_weather",
                Description: chat.NewOptString("Get weather information for a specified location"),
                Parameters: functionParameters(map[string]interface{}{
                    "type": "object",
                    "properties": map[string]interface{}{
                        "location": map[string]interface{}{
                            "type":        "string",
                            "description": "Location information of the place, such as London, New York",
                        },
                        "unit": map[string]interface{}{
                            "type": "string",
                            "enum": []string{
                                "Celsius",
                                "Fahrenheit",
                            },
                            "description": "Temperature unit",
                        },
                    },
                    "required": []string{"location"},
                }),
            },
        },
    }

    for {
        // Step 2: Send a request to the model
        req := &chat.ChatCompletionRequest{
            Model:    "dola-seed-2-1-turbo-260628", // Model consistent with the Python code sample
            Messages: messages,
            Tools:    tools,
        }

        resp, err := client.CreateChatCompletion(ctx, req)
        if err != nil {
            fmt.Printf("Model request error: %v\n", err)
            return
        }

        if len(resp.Choices) == 0 {
            fmt.Println("The model did not return any choice.")
            return
        }

        respMsg := resp.Choices[0].Message

        // Display the model's intermediate response (if any)
        if respMsg.Content != "" {
            fmt.Println("Model response:", respMsg.Content)
        }

        if resp.Choices[0].FinishReason != chat.FinishReasonToolCalls || len(respMsg.ToolCalls) == 0 {
            break
        }

        // Add the model's response (including function calling requests) to the message history
        messages = append(messages, assistantToolCallMessage(respMsg))

        for _, toolCall := range respMsg.ToolCalls {
            fmt.Printf("Model attempts to call tool: %s, ID: %s\n", toolCall.Function.Name, toolCall.ID)
            fmt.Println("  Parameters:", toolCall.Function.Arguments)

            var toolResult string
            if toolCall.Function.Name == "get_current_weather" {
                // Step 3: Call external tool
                var args WeatherArgs
                err := json.Unmarshal([]byte(toolCall.Function.Arguments), &args)
                if err != nil {
                    fmt.Printf("Error parsing tool parameters (%s): %v\n", toolCall.Function.Name, err)
                    toolResult = fmt.Sprintf("Failed to parse parameters: %v", err)
                } else {
                    toolResult = getCurrentWeather(args.Location, args.Unit)
                    fmt.Println("  Tool execution result:", toolResult)
                }

                // Step 4: Feed back the tool result
                messages = append(messages, toolMessage(toolCall.ID, toolResult))
            }
        }
        fmt.Println("--- Next round of conversation ---")
    }
}

func toolMessage(toolCallID, content string) chat.ChatCompletionRequestMessage {
    return chat.ChatCompletionRequestMessage{
        OneOf: chat.NewChatCompletionRequestToolMessageChatCompletionRequestMessageSum(
            chat.ChatCompletionRequestToolMessage{
                Role: chat.ChatCompletionRequestToolMessageRoleTool,
                ToolCallID: chat.NewOptNilString(toolCallID),
                Content: chat.NewOptNilChatCompletionMessageContent(chat.NewStringChatCompletionMessageContent(content)),
            },
        ),
    }
}

func userMessage(content string) chat.ChatCompletionRequestMessage {
    return chat.ChatCompletionRequestMessage{
        OneOf: chat.NewChatCompletionRequestUserMessageChatCompletionRequestMessageSum(
            chat.ChatCompletionRequestUserMessage{
                Role: chat.ChatCompletionRequestUserMessageRoleUser,
                Content: chat.NewOptNilChatCompletionMessageContent(chat.NewStringChatCompletionMessageContent(content)),
            },
        ),
    }
}

func functionParameters(value map[string]interface{}) chat.OptFunctionObjectParameters {
    encoded, err := json.Marshal(value)
    if err != nil {
        panic(err)
    }
    var parameters chat.FunctionObjectParameters
    if err := json.Unmarshal(encoded, &parameters); err != nil {
        panic(err)
    }
    return chat.NewOptFunctionObjectParameters(parameters)
}


func assistantToolCallMessage(message chat.ChatCompletionResponseMessage) chat.ChatCompletionRequestMessage {
    return chat.ChatCompletionRequestMessage{
        OneOf: chat.NewChatCompletionRequestAssistantMessageChatCompletionRequestMessageSum(
            chat.ChatCompletionRequestAssistantMessage{
                Role: chat.ChatCompletionRequestAssistantMessageRoleAssistant,
                Content: chat.NewOptNilChatCompletionMessageContent(chat.NewStringChatCompletionMessageContent(message.Content)),
                ToolCalls: toRequestToolCalls(message.ToolCalls),
            },
        ),
    }
}

func toRequestToolCalls(
    toolCalls []chat.ChatCompletionMessageToolCall,
) []chat.ChatCompletionRequestMessageToolCall {
    requestToolCalls := make([]chat.ChatCompletionRequestMessageToolCall, 0, len(toolCalls))
    for _, toolCall := range toolCalls {
        requestToolCalls = append(requestToolCalls, chat.ChatCompletionRequestMessageToolCall{
            ID:   chat.NewOptNilString(toolCall.ID),
            Type: toolCall.Type,
            Function: chat.ChatCompletionRequestMessageToolCallFunction{
                Name:      toolCall.Function.Name,
                Arguments: chat.NewOptString(toolCall.Function.Arguments),
            },
        })
    }
    return requestToolCalls
}
```

---

# Recommended configuration and optimization

## Parallel tool calling

You can control whether the model can call multiple tools in parallel through the `parallel_tool_calls` parameter according to your requirements.

* `parallel_tool_calls: true`  **(default value)** : The model can return multiple tools to be called in a single request.

* `parallel_tool_calls: false`: For models that support control over parallel tool calling, this setting restricts the model to returning at most one tool to be called.

## Prompt engineering best practices

When designing prompts, follow the following core principles to provide clear, direct, and unambiguous instructions to the model:

1. **Prioritize using code to handle deterministic tasks**: If a task can be efficiently solved through traditional programming, avoid calling large models to improve system efficiency and reduce costs.

2. **Keep input focused**: Only provide the model with information directly related to the current task, and avoid irrelevant content that interferes with the model's judgment.

|Category |Problem |Before |After |
|---|---|---|---|
|Function |Nonstandard naming and description |```JSON```<br>```{```<br>```   "type": "function",```<br>```    "function": {```<br>```        "name": "GPT1",```<br>```        "description": "Create event"```<br>```     }```<br>```}```<br> |```JSON```<br>```{```<br>```   "type": "function",```<br>```    "function": {```<br>```        "name": "CreateEvent",```<br>```        "description": "When you need to create an event for the user, this tool creates an event and returns the event ID"```<br>```     }```<br>```}```<br> |
|Arguments |Unnecessary complex formats (or nesting) |```JSON```<br>```{```<br>```    "time": {```<br>```        "type": "object",```<br>```        "description": "Event time",```<br>```        "properties": {```<br>```            "timestamp": {```<br>```                "description": "Event time"```<br>```            }```<br>```        }```<br>```    }```<br>```}```<br> |```JSON```<br>```{```<br>```    "time": {```<br>```        "type": "string",```<br>```        "description": "Event time"```<br>```    }```<br>```}```<br> |
||Parameter with fixed values |```JSON```<br>```{```<br>```    "time": {```<br>```        "type": "object",```<br>```        "description": "Event time",```<br>```        "properties": {```<br>```            "timestamp": {```<br>```                "description": "Always pass the fixed value 2024-01-01"```<br>```            }```<br>```        }```<br>```    }```<br>```}```<br> |Since the parameter value is fixed, delete this parameter and handle it with code. |
|Business process |Unnecessary rounds of LLM calls |System prompt:<br><br>```Go```<br>```You are communicating with user Alan. You need to query the user ID first, then create an event using the ID.…```<br> |System prompt:<br><br>```Go```<br>```You are communicating with user Alan (ID=abc123). You can create an event using the ID.…```<br> |
|Ambiguity |System prompt:<br><br>```Go```<br>```You can look up a user by ID and get the user's event ID```<br><br><br>The two IDs here are not clear, so the model may mix them up. |System prompt:<br><br>```Go```<br>```Each user has a unique user ID; each event has a corresponding event ID; the two are independent IDs.```<br>```You can look up a user by user ID and get all event IDs of the user```<br> | |

## Function calling exception handling

JSON format fault tolerance mechanism: For slightly invalid JSON formats, you can try to use the `json-repair` library for fault tolerance and repair.

```Python
import json_repair

invalid_json = '{"location": "London", "unit": "Celsius"}'
valid_json = json_repair.loads(invalid_json)
```

## Requirement clarification

Requirement clarification (requirement confirmation) does not depend on function calling, and can be done independently.

You can add the following to the system prompt:

```Python
If the user does not provide enough information to call the function, continue asking questions to ensure that sufficient information is collected.
Before calling the function, you must summarize the user's description, provide the summary to the user, and ask if they need any modifications.
......
```

Add the following to the `description` of the function:

```Python
In addition to extracting a and b for function parameters, the user should also be required to provide c, d, e, f and other relevant details.
```

Or add parameter verification logic in the system prompt. When the parameters generated by the model are missing, guide the model to regenerate complete parameters.

```Python
If the information provided by the user lacks the required parameters for the tool, you need to ask further questions to let the user provide more information.
```

## Streaming output

Starting with the Seed 1.5 series models, streaming output is supported, allowing function call information to be obtained incrementally and improving response efficiency.

```Python
import os
from arkruntime import Ark
# Get ModelArk API Key from environment variables
client = Ark(
    api_key=os.environ.get("ARK_API_KEY"),
    base_url="https://ark.ap-southeast.bytepluses.com/api/v3",
)
stream = client.chat.completions.create(
    model="dola-seed-2-1-turbo-260628",
    messages=[
        {
            "role": "user",
            "content": "Tell me a story, then tell me the weather in London today",
        }
    ],
    tools=[
#         Information about the tool you want to call
        {
            "type": "function",
            "function": {
                "name": "get_current_weather",
                "description": "Get the current weather for a city",
                "parameters": {
                    "type": "object",
                    "properties": {
                        "location": {
                            "type": "string",
                            "description": "City name, for example London",
                        }
                    },
                    "required": ["location"],
                },
            },
        }
    ],
    stream=True,
)
final_tool_calls = {}
for chunk in stream:
    if not chunk.choices:
        continue
    print(chunk.choices[0].delta.content, end="")
#     Code adaptation for returning information using the new version of function call capability, assemble the streaming output before returning
    for tool_call in chunk.choices[0].delta.tool_calls or []:
        index = tool_call.index
        if index not in final_tool_calls:
            final_tool_calls[index] = tool_call
        final_tool_calls[index].function.arguments += tool_call.function.arguments

print("Tools: ", final_tool_calls)
```

## Strict mode

Set the `strict` parameter to `true` to enable strict mode. This mode ensures that the model strictly follows the function Schema you define to generate call parameters. To ensure the accuracy and predictability of function calls, we recommend that you always enable strict mode.

The following prerequisites must be met to enable strict mode (see [Structured output (beta)](structured-output-beta.md)):

1. All parameters defined in `properties` must be declared in the `required` array.

2. In the `parameters` definition of the function, it is recommended to set `"additionalProperties": false`.

If you need to set a parameter to optional, you can add `null` to its `type` definition. For example: `{"type": ["string", "null"]}`.

**Strict mode enabled**

```JSON
{
  "type": "function",
  "function": {
    "name": "get_current_weather",
    "description": "Gets weather information for a specified location. It supports two units: Celsius and Fahrenheit",
    "strict": true,  // Enable strict mode
    "parameters": {
      "type": "object",
      "properties": {
        "location": {
          "type": "string",
          "description": "Location information, such as London, New York"
        },
        "unit": {
          "type": ["string", "null"],       //Different from when not enabled
          "enum": ["Celsius", "Fahrenheit"],
          "description": "Temperature unit. Valid values are Celsius or Fahrenheit."
        }
      },
      "required": ["location", "unit"], //Different from when not enabled
      "additionalProperties": false
    }
  }
}
```

**Strict mode disabled**

```JSON
{
  "type": "function",
  "function": {
    "name": "get_current_weather",
    "description": "Gets weather information for a specified location. It supports two units: Celsius and Fahrenheit",
    "parameters": {
      "type": "object",
      "properties": {
        "location": {
          "type": "string",
          "description": "Location information, such as London, New York"
        },
        "unit": {
          "type": "string",
          "enum": ["Celsius", "Fahrenheit"],
          "description": "Temperature unit. Valid values are Celsius or Fahrenheit."
        }
      },
      "required": ["location"]
    }
  }
}
```

## Multi\-turn function calling

When user requirements require multiple calls to tool functions, maintain the conversation history context, process function calls and fill in results round by round.

### Example process

1. User query: "Check the weather in London and send the result to Johnson".

2. Round 1: The model calls the `get_current_weather` tool to get the weather in London.

3. Round 2: The model calls the `send_message` tool to send the weather result to Johnson.

4. Round 3: The model summarizes the task completion status and returns the final reply.

### Code samples

> **Tip**

> Multi\-turn function calling: Refers to the scenario where a user query requires multiple calls to tool functions and the large model to complete, which is a subset of multi\-turn conversations.

**Golang**

```Go
package main

import (
    "context"
    "encoding/json"
    "fmt"
    "math"
    "os"
    "strings"
    "time"

    "github.com/volcengine/ark-runtime-go/arkruntime"
    "github.com/volcengine/ark-runtime-go/arkruntime/model/chat"
)

type Weather struct {
    Location     string  `json:"location"`
    TemperatureC float64 `json:"temperature_c"`
    Unit         string  `json:"unit"`
}

const MAX_TURNS = 8 // Application request budget, not an API parameter.

type CompletedCall struct {
    Name, Arguments, Result string
}

func getCurrentWeather(location string) Weather {
    // Replace this local mock with a weather provider in production.
    return Weather{Location: location, TemperatureC: 8, Unit: "celsius"}
}

func turnOnHeating() map[string]string {
    // Simulate an action only; no device or network request is made.
    fmt.Println("action: simulated turning on the heating")
    return map[string]string{"status": "simulated_on"}
}

func executeTool(name, arguments string, weather **Weather) (interface{}, error) {
    var args map[string]json.RawMessage
    if err := json.Unmarshal([]byte(arguments), &args); err != nil || args == nil {
        return nil, fmt.Errorf("Tool arguments must be a JSON object.")
    }
    switch name {
    case "get_current_weather":
        var location string
        if len(args) != 1 || json.Unmarshal(args["location"], &location) != nil || strings.TrimSpace(location) == "" {
            return nil, fmt.Errorf("location must be a non-empty string and must not contain extra parameters.")
        }
        result := getCurrentWeather(location)
        if math.IsNaN(result.TemperatureC) || math.IsInf(result.TemperatureC, 0) || result.Unit != "celsius" {
            return nil, fmt.Errorf("The weather tool must return a finite numeric temperature_c value and the celsius unit.")
        }
        *weather = &result
        return result, nil
    case "turn_on_heating":
        if len(args) != 0 {
            return nil, fmt.Errorf("The heating tool does not accept arguments.")
        }
        if *weather == nil {
            return nil, fmt.Errorf("Dependency not met: Send back the weather result first, then let the model read it in a subsequent turn before deciding whether to turn on the heating.")
        }
        if (*weather).TemperatureC >= 10 {
            return nil, fmt.Errorf("The temperature is not below 10 degrees Celsius; refusing to turn on the heating.")
        }
        return turnOnHeating(), nil
    default:
        return nil, fmt.Errorf("Unknown tool: %s", name)
    }
}

func encode(value interface{}) string {
    data, err := json.Marshal(value)
    if err != nil {
        panic(err)
    }
    return string(data)
}

func requestMessage(value interface{}) chat.ChatCompletionRequestMessage {
    // Copy the full message instead of selecting content and tool_calls only.
    var message chat.ChatCompletionRequestMessage
    if err := json.Unmarshal([]byte(encode(value)), &message); err != nil {
        panic(err)
    }
    return message
}

func functionParameters(value map[string]interface{}) chat.OptFunctionObjectParameters {
    var parameters chat.FunctionObjectParameters
    if err := json.Unmarshal([]byte(encode(value)), &parameters); err != nil {
        panic(err)
    }
    return chat.NewOptFunctionObjectParameters(parameters)
}

func run() error {
    client := arkruntime.NewClientWithApiKey(
        os.Getenv("ARK_API_KEY"), arkruntime.WithBaseUrl("https://ark.ap-southeast.bytepluses.com/api/v3"),
    )
    ctx, cancel := context.WithTimeout(context.Background(), 2*time.Minute)
    defer cancel()
    req := &chat.ChatCompletionRequest{
        Model: "dola-seed-2-1-turbo-260628",
        Messages: []chat.ChatCompletionRequestMessage{
            requestMessage(map[string]string{"role": "system", "content": "Query the weather first. Call the turn_on_heating tool only when temperature_c < 10; otherwise, do not turn it on. If a tool returns an error, state it accurately and do not claim that the action succeeded."}),
            requestMessage(map[string]string{"role": "user", "content": "Check the weather in Beijing. If it is below 10 degrees Celsius, turn on the heating; otherwise, do not turn it on."}),
        },
        Tools: []chat.ChatCompletionTool{
            {
                Type: chat.ToolTypeFunction,
                Function: chat.FunctionObject{
                    Name:        "get_current_weather",
                    Description: chat.NewOptString("Query the weather for a specified city, and return the numeric temperature_c value and the celsius unit."),
                    Parameters: functionParameters(map[string]interface{}{
                        "type": "object",
                        "properties": map[string]interface{}{
                            "location": map[string]string{"type": "string", "description": "City name, for example, Beijing"},
                        },
                        "required": []string{"location"}, "additionalProperties": false,
                    }),
                },
            },
            {
                Type: chat.ToolTypeFunction,
                Function: chat.FunctionObject{
                    Name:        "turn_on_heating",
                    Description: chat.NewOptString("Simulate turning on the heating. Call this only when the temperature_c returned by the weather tool is below 10; otherwise, do not call it."),
                    Parameters: functionParameters(map[string]interface{}{
                        "type": "object", "properties": map[string]interface{}{}, "additionalProperties": false,
                    }),
                },
            },
        },
    }
    var weather *Weather
    completed := map[string]CompletedCall{}
    for turn := 1; turn <= MAX_TURNS; turn++ {
        fmt.Printf("========== Turn %d ==========\n", turn)
        response, err := client.CreateChatCompletion(ctx, req)
        if err != nil {
            return err
        }
        choice := response.Choices[0]
        if choice.FinishReason == "length" {
            return fmt.Errorf("Model output was truncated; stopping tool execution.")
        }
        message := choice.Message
        req.Messages = append(req.Messages, requestMessage(message))
        if len(message.ToolCalls) == 0 {
            if choice.FinishReason != "stop" {
                return fmt.Errorf("The model did not finish normally: %s.", choice.FinishReason)
            }
            fmt.Println("assistant [Final Answer]:", message.Content)
            return nil
        }
        // Weather results replace the pointer; keep the state already sent to the model.
        turnWeather := weather
        turnIDs := map[string]bool{}
        for _, call := range message.ToolCalls {
            if call.ID == "" || turnIDs[call.ID] {
                return fmt.Errorf("A tool call ID in the same response is missing or duplicated; stopping execution.")
            }
            turnIDs[call.ID] = true
        }
        for _, call := range message.ToolCalls {
            name, arguments := call.Function.Name, call.Function.Arguments
            fmt.Printf("assistant [FC Response]: id=%s, name=%s, args=%s\n", call.ID, name, arguments)
            record, exists := completed[call.ID]
            if exists {
                if record.Name != name || record.Arguments != arguments {
                    return fmt.Errorf("The name or arguments of a duplicate tool call ID changed.")
                }
            } else {
                toolWeather := &weather
                if name == "turn_on_heating" {
                    toolWeather = &turnWeather
                }
                value, err := executeTool(name, arguments, toolWeather)
                if err != nil {
                    value = map[string]string{"error": err.Error()}
                }
                record = CompletedCall{Name: name, Arguments: arguments, Result: encode(value)}
                completed[call.ID] = record
            }
            fmt.Println("tool:", record.Result)
            req.Messages = append(req.Messages, requestMessage(map[string]string{
                "role": "tool", "tool_call_id": call.ID, "content": record.Result,
            }))
        }
    }
    return fmt.Errorf("Reached the %d-turn limit; the task is not complete.", MAX_TURNS)
}

func main() {
    if err := run(); err != nil {
        fmt.Fprintln(os.Stderr, err)
        os.Exit(1)
    }
}
```

**Python**

```Python
import json
import math
import os

from arkruntime import Ark

MAX_TURNS = 8  # Application request budget, not an API parameter.

def get_current_weather(location):
    # Replace this local mock with a weather provider in production.
    return {"location": location, "temperature_c": 8, "unit": "celsius"}


def turn_on_heating():
    # Simulate an action only; no device or network request is made.
    print("action: simulate turning on the heating")
    return {"status": "simulated_on"}


def execute_tool(name, arguments, weather):
    args = json.loads(arguments)
    if not isinstance(args, dict):
        raise ValueError("Tool arguments must be a JSON object.")
    if name == "get_current_weather":
        if set(args) != {"location"} or not isinstance(args["location"], str) or not args["location"].strip():
            raise ValueError("location must be a non-empty string and must not contain extra parameters.")
        result = get_current_weather(args["location"])
        temperature = result["temperature_c"]
        if isinstance(temperature, bool) or not isinstance(temperature, (int, float)) or not math.isfinite(temperature) or result["unit"] != "celsius":
            raise ValueError("The weather tool must return a finite numeric temperature_c value and the celsius unit.")
        weather.clear()
        weather.update(result)
        return result
    if name == "turn_on_heating":
        if args:
            raise ValueError("The heating tool does not accept arguments.")
        if not weather:
            raise ValueError("Dependency not met: Send back the weather result first, then let the model read it in a subsequent turn before deciding whether to turn on the heating.")
        if weather["temperature_c"] >= 10:
            raise ValueError("The temperature is not below 10 degrees Celsius; refusing to turn on the heating.")
        return turn_on_heating()
    raise ValueError(f"Unknown tool: {name}")


tools = [
    {
        "type": "function",
        "function": {
            "name": "get_current_weather",
            "description": "Query the weather for a specified city, and return the numeric temperature_c value and the celsius unit.",
            "parameters": {
                "type": "object",
                "properties": {"location": {"type": "string", "description": "City name, for example, Beijing"}},
                "required": ["location"],
                "additionalProperties": False,
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "turn_on_heating",
            "description": "Simulate turning on the heating. Call this only when the temperature_c returned by the weather tool is below 10; otherwise, do not call it.",
            "parameters": {"type": "object", "properties": {}, "additionalProperties": False},
        },
    },
]


def main():
    client = Ark(base_url="https://ark.ap-southeast.bytepluses.com/api/v3", api_key=os.environ.get("ARK_API_KEY"))
    messages = [
        {"role": "system", "content": "Check the weather first. Call the turn_on_heating tool only when temperature_c < 10; otherwise, do not turn it on. If a tool returns an error, state it accurately and do not claim that the action succeeded."},
        {"role": "user", "content": "Check the weather in Beijing. If it is below 10 degrees Celsius, turn on the heating; otherwise, do not turn it on."},
    ]
    weather = {}
    completed = {}
    for turn_number in range(1, MAX_TURNS + 1):
        print(f"========== Turn {turn_number} ==========")
        response = client.chat.completions.create(
            model="dola-seed-2-1-turbo-260628", messages=messages, tools=tools,
        )
        choice = response.choices[0]
        message = choice.message
        if choice.finish_reason == "length":
            raise RuntimeError("Model output was truncated; stopping tool execution.")
        # Preserve the entire assistant message, including reasoning fields.
        messages.append(message.model_dump(exclude_none=True))
        if not message.tool_calls:
            if choice.finish_reason != "stop":
                raise RuntimeError(f"The model did not finish normally: {choice.finish_reason}.")
            print(f"assistant [Final Answer]: {message.content}")
            return
        # Only weather already sent to the model can authorize this turn's action.
        turn_weather = weather.copy()
        turn_ids = set()
        for call in message.tool_calls:
            if not call.id or call.id in turn_ids:
                raise RuntimeError("A tool call ID in the same response is missing or duplicated; stopping execution.")
            turn_ids.add(call.id)
        for call in message.tool_calls:
            name, arguments = call.function.name, call.function.arguments
            print(f"assistant [FC Response]: id={call.id}, name={name}, args={arguments}")
            signature = (name, arguments)
            if call.id in completed:
                old_signature, result = completed[call.id]
                if old_signature != signature:
                    raise RuntimeError("The name or arguments of a duplicate tool call ID changed.")
            else:
                try:
                    tool_weather = turn_weather if name == "turn_on_heating" else weather
                    result = json.dumps(execute_tool(name, arguments, tool_weather), ensure_ascii=False)
                except (ValueError, TypeError, KeyError) as error:
                    result = json.dumps({"error": str(error)}, ensure_ascii=False)
                completed[call.id] = (signature, result)
            print(f"tool: {result}")
            messages.append({"role": "tool", "tool_call_id": call.id, "content": result})
    raise RuntimeError(f"The {MAX_TURNS}-turn limit has been reached, but the task is not complete.")


if __name__ == "__main__":
    main()
```

**Java**

```Java
package com.volcengine.ark.runtime;

import com.volcengine.ark.runtime.models.chat.*;
import com.volcengine.ark.runtime.service.ArkService;
import okhttp3.ConnectionPool;
import okhttp3.Dispatcher;

import java.util.*;
import java.util.concurrent.TimeUnit;

public class FunctionCallChatCompletionsExample {
    static String apiKey = System.getenv("ARK_API_KEY");
    static ConnectionPool connectionPool = new ConnectionPool(5, 1, TimeUnit.SECONDS);
    static Dispatcher dispatcher = new Dispatcher();
    static ArkService service = ArkService.builder().dispatcher(dispatcher).connectionPool(connectionPool)
            .baseUrl("https://ark.ap-southeast.bytepluses.com/api/v3")
            .apiKey(apiKey).build();

    public static void main(String[] args) {
        System.out.println("\n----- function call multiple rounds request -----");
        final List<ChatCompletionRequestMessage> messages = new ArrayList<>();
        final ChatCompletionRequestMessage userMessage = ChatCompletionRequestUserMessage.builder().role(ChatCompletionRequestMessageType.USER).content(ChatCompletionMessageContent.ofString("What's the weather like in Beijing today?")).build();
        messages.add(userMessage);

        final List<ChatCompletionTool> tools = Arrays.asList(
                ChatCompletionTool.builder().type(ToolType.FUNCTION).function(FunctionObject.builder()
                                .name("get_current_weather")
.description("Get the weather for the specified location")
                                .parameters(new com.fasterxml.jackson.databind.ObjectMapper().convertValue(new Weather(
                                        "object",
                                        new HashMap<String, Object>() {{
                                            put("location", new HashMap<String, String>() {{
                                                put("type", "string");
                                                put("description", "Location information of the place, for example, London");
                                            }});
                                            put("unit", new HashMap<String, Object>() {{
                                                put("type", "string");
                                                put("description", "Valid values include Celsius and Fahrenheit");
                                            }});
                                        }},
                                        Collections.singletonList("location")
                                ), Map.class))
                                .build()).build()
        );

        ChatCompletionRequest chatCompletionRequest = ChatCompletionRequest.builder()
                .model("\\${YOUR_ENDPOINT_ID}")
                .messages(messages)
                .tools(tools)
                .build();

        ChatCompletionResponseChoice choice = service.createChatCompletion(chatCompletionRequest).getChoices().get(0);
        messages.add(ChatCompletionRequestAssistantMessage.builder().role(ChatCompletionRequestMessageType.ASSISTANT).content(ChatCompletionMessageContent.ofString(choice.getMessage().getContent())).toolCalls(toRequestToolCalls(choice.getMessage().getToolCalls())).build());
        choice.getMessage().getToolCalls().forEach(
                toolCall -> {
                messages.add(ChatCompletionRequestToolMessage.builder().role(ChatCompletionRequestMessageType.TOOL).toolCallId(toolCall.getId()).content(ChatCompletionMessageContent.ofString("The weather in Beijing is sunny, 24–30 degrees.")).name(toolCall.getFunction().getName()).build());
        });
        ChatCompletionRequest chatCompletionRequest2 = ChatCompletionRequest.builder()
                .model("\\${YOUR_ENDPOINT_ID}")
                .messages(messages)
                .build();

        service.createChatCompletion(chatCompletionRequest2).getChoices().forEach(System.out::println);

// shutdown service
        service.shutdownExecutor();
    }

    public static class Weather {
        public String type;
        public Map<String, Object> properties;
        public List<String> required;

        public Weather(String type, Map<String, Object> properties, List<String> required) {
            this.type = type;
            this.properties = properties;
            this.required = required;
        }

        public String getType() {
            return type;
        }

        public void setType(String type) {
            this.type = type;
        }

        public Map<String, Object> getProperties() {
            return properties;
        }

        public void setProperties(Map<String, Object> properties) {
            this.properties = properties;
        }

        public List<String> getRequired() {
            return required;
        }

        public void setRequired(List<String> required) {
            this.required = required;
        }
    }

    private static java.util.List<ChatCompletionRequestMessageToolCall> toRequestToolCalls(
            java.util.List<ChatCompletionMessageToolCall> toolCalls) {
        if (toolCalls == null) {
            return java.util.Collections.emptyList();
        }
        java.util.List<ChatCompletionRequestMessageToolCall> requestToolCalls =
                new java.util.ArrayList<>();
        for (ChatCompletionMessageToolCall toolCall : toolCalls) {
            requestToolCalls.add(
                    ChatCompletionRequestMessageToolCall.builder()
                            .id(toolCall.getId())
                            .type(toolCall.getType())
                            .function(
                                    ChatCompletionRequestMessageToolCallFunction.builder()
                                            .name(toolCall.getFunction().getName())
                                            .arguments(toolCall.getFunction().getArguments())
                                            .build())
                            .build());
        }
        return requestToolCalls;
    }

}
```

### Response example

```Python
========== Round 1 ==========
user: First query the weather in London. If it is sunny, send a message to Alan via WhatsApp, otherwise send it to Peter.

assistant [FC Response]:
name=GetCurrentWeather, args={"location": "\u5317\u4eac"}
[elapsed=2.607 s]
========== Round 2 ==========
tool: Today's temperature in London is 20-24 degrees, weather: showers...

assistant [FC Response]:
name=SendMessage, args={"content": "\u4eca\u5929\u5317\u4eac\u7684\u5929\u6c14", "receiver": "Peter"}
[elapsed=3.492 s]
========== Round 3 ==========
tool: WhatsApp message successfully sent to Peter.

assistant [Final Answer]:
Okay, is there anything else I can help you with?
[elapsed=0.659 s]
```

### Notes for multi\-turn output

#### **Output order in each round**

When a function call is triggered, the system first outputs `content` to the user, then generates `tool_calls` and ends the current round; **the content of the current round cannot depend on tool results**, and subsequent instructions need to be executed after the tool returns the `message`.

#### **Multi\-turn output response integrity**

Strictly follow the order of `assistant (including tool_calls) → tool (including message) → assistant`. It is forbidden to skip the `tool message` response and send a new `assistant` message directly. Each `tool_calls` must correspond to a `message` (including success/error results) of the `tool` role. If it is missing, repeated calls or process interruption may be triggered by the `prefill` mechanism.

## Result optimization

If the result of the function call does not meet your expectations, you can try to optimize it in the following ways:

* **Switch to the latest model**: It is recommended that you choose the latest model version, which usually delivers better function calling results.

* **Perform model fine\-tuning**: The model performance can be targeted improved through supervised fine\-tuning (SFT) or reinforcement learning. For details, see [Model fine-tuning overview](https://ai.byteplus.com/ark/region:ap-southeast-1/docs/fine-tuning-overview). Fine\-tuning mainly improves the following aspects:

   * **Function selection accuracy**: Improve the model's ability to select the correct function at the right time.

   * **Parameter extraction capability**: Optimize the model's ability to parse user intent and generate accurate function input parameters.

   * **Result summary quality**: Improve the model's summary of tool execution results to make it more natural and accurate.

---

# FAQs

## Q: How to determine whether the model needs to call a function?

A: The model will make an independent judgment based on the user's question and tool definitions. If the returned result contains the `tool_calls` parameter, it means a tool needs to be called; if the `content` parameter has a direct reply, no tool call is required.

## Q: Is parallel calling of multiple functions supported?

A: Parallel function calling is supported. By setting the `parallel_tool_calls` parameter to `true`, the model can return multiple function call messages at the same time, improving processing efficiency.

## Q: Why do hallucinations exist in the tool parameters returned by the model?

A: This is a common problem with large models. You can optimize the model's parameter generation capability through fine\-tuning (SFT), or specify the format and scope of parameters in the system prompt to reduce hallucinations.

Some models (especially DeepSeek R1) have some parameter hallucination problems. For example, if you expect to call get_location first to get the city information, and then call get_weather for query, the R1 model may directly return nested calls like `get_weather:{city: **get_location()**}`. Please intervene in the system prompt to solve this problem and complete the call step by step.

## Q: How to handle function call failures?

A: Feed the tool failure information back to the model as a `role=tool` message, and the model will generate a corresponding reply based on the error information, such as "Sorry, the function call failed, please try again later.".

With the above optimizations, developers can use function calling more efficiently for deep integration between large models and external tools, and building intelligent applications quickly.

---

# Appendix 1: Tool function parameter construction specification

To ensure that the model calls the tool function correctly, you need to construct the `tools` object according to the following specifications, complying with the JSON Schema standard.

This section mainly explains how to construct function call tools. For the use of tool functions, see [Basic procedure](function-calling.md#db7321a0).

## Overall structure

```JSON
{
  "type": "function",
  "function": {
    "name": "get_current_weather",
    "description": "Get weather information for the specified location",
    "parameters": {}
  }
}
```

* `type`: The type of the tool, which is a fixed value `function` here, indicating that this is a function calling tool.

* `function`: Contains detailed configurations such as function name, description, and parameters.

## Parameter explanation

### `function` parameters

|**Parameter** |**Type** |**Required** |**Instructions** |
|---|---|---|---|
|name |string |Yes |Function name, the unique identifier of a function. It is recommended to use lowercase and underscore. |
|description |string |Yes |Description of the function's purpose. |
|parameters |object |Yes |Definition of function parameters, which must comply with JSON Schema format. |

### `parameters` parameter

`parameters` must be an object that conforms to the JSON Schema format:

```JSON
{
  "type": "object",
  "properties": {
    "parameter_name": {
      "type": "string | number | boolean | object | array",
      "description": "Parameter description"
    }
  },
  "required": ["required_parameter"]
}
```

* `type`: Must be `"object"`.

* `properties`: Lists all supported parameter names and their types.

   * The `parameter_name` must be a unique string.

      * The parameter `type` must follow the [JSON specification](https://json-schema.org/docs). Supported types include string, number, boolean, integer, object, array.

      * `required`: Specifies the required parameter names in the function.

      * Other parameters vary slightly depending on the `type`, see the table below for details.

|`type` |Example |
|---|---|
|string, integer, number, boolean |N/A |
|object<br><br><br>* `description`: Brief description.<br><br>* `properties` describes all properties of the object.<br><br>* `required` describes required properties. |\*Example 1: Query user profiles with specific characteristics (based on age, gender, marital status, etc.)<br><br>```Python```<br>```"person": {```<br>```    "type": "object",```<br>```    "description": "Personal characteristics",```<br>```    "properties": {```<br>```        "age": {"type": "integer", "description": "Age"},```<br>```        "gender": {"type": "string", "description": "Gender"},```<br>```        "married": {"type": "boolean", "description": "Marital status"}```<br>```    },```<br>```    "required": ["age"],```<br>```}```<br> |
|array (list)<br><br><br>* `description`: Brief description.<br><br>* `"items": {"type": ITEM_TYPE}` expresses the data type of array elements. |\*Example 1: Text array \- multiple web page links<br><br>```Bash```<br>```"url": {```<br>```    "type": "array",```<br>```    "description": "Up to 3 web page links to be parsed",```<br>```    "items": {"type": "string"}```<br><br><br>\*Example 2: Two\-dimensional array<br><br>```Go```<br>```"matrix": {```<br>```    "type": "array",```<br>```    "description": "Two-dimensional matrix to be calculated",```<br>```    "items": {"type": "array", "items": {"type": "number"}},```<br>```}```<br><br><br>\*Example 3: Implement multiple selection via array<br><br>```JSON```<br>``````<br>```"grade": {```<br>```    "description": "Grade, supports multiple selection",```<br>```    "type": "array",```<br>```    "items": {```<br>```        "type": "string",```<br>```        "description": "The enum values are\n\"Grade 1\",\n\"Grade 2\",\n\"Grade 3\",\n\"Grade 4\",\n\"Grade 5\",\n\"Grade 6\". "```<br>```    },```<br>```}```<br> |

## Complete example

```JSON
{
  "type": "function",
  "function": {
    "name": "get_weather",
    "description": "Get weather information for the specified location",
    "parameters": {
      "type": "object",
      "properties": {
        "location": {
          "type": "string",
          "description": "City and country, e.g. London, UK"
        }
      },
      "required": ["location"]
    }
  }
}
```

## Notes

* **Case\-sensitive**: All parameter names are strictly case\-sensitive (it is recommended to always use lowercase).

* **Non\-English text processing**: Parameter names must be in English, and descriptions in non\-English languages can be placed in `description` (for example, the description of `location` can be "Ville et pays").

* **Schema compliance**: `parameters` must be a valid JSON Schema object, which can be verified by JSON Schema validation tools.

## Best practices

1. Core guidelines for tool description

   * Describe the tool function, applicable (and forbidden) use cases, parameter meaning and impact, and restrictions (such as input length limit) in detail. It is recommended to use 3\-4 sentences for a single tool description.

   * Prioritize improving basic descriptions such as functions and parameters. Examples are only for supplement (be careful when adding examples for inference models).

2. Key points for function design

   * **Naming and parameters**: The function name should be intuitive (e.g. `parse_product_info`). The parameter description includes the format (e.g. `city: string`) and business meaning (e.g. "full name of the target city"), and the output definition should be clear (e.g. "return weather data in JSON format").

   * **System prompt**: Specify the call conditions through the prompt (e.g. "Trigger `get_product_detail` when the user asks for product details").

   * **Engineering design**:

      * Use enumeration types (e.g. `StatusEnum`) to avoid invalid parameters, and ensure intuitive logic (principle of least astonishment).

      * Ensure that humans can call the function correctly only with the document description (supplement answers to potential questions).

   * **Calling optimization**:

      * Known parameters are implicitly passed through the code capability of ModelArk (e.g. `submit_order` does not need to declare `user_id` repeatedly).

      * Merge fixed process functions (e.g. `query_location` and `mark_location` are integrated into `query_and_mark_location`).

3. Stability of the order of `parameters`

   Although object keys are unordered in the standard JSON specification, it is recommended to keep the order of internal parameters in properties fixed and consistent when providing tools definitions to large models. The reason is that the underlying layer of large models treats the JSON structure as a linear sequence of text tokens. A change in the order of parameters will cause the system prompt received by the model to change, which may affect the attention mechanism of the model, and then lead to slight differences in the order of function call parameters generated by the model or the final result. When performing prompt testing or regression testing, please ensure that the order of parameter definitions remains unchanged.
