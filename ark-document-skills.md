# ModelArk documentation Skills

This topic lists the Skills currently available with this documentation.

## Skill list

|Skill |Function |
|---|---|
|`ark-docs-reader` |Read the latest official documentation through an entry point available on the target site and list the sources used |
|`sd25-pe` |Optimize prompts for Dreamina\-Seedance\-2.5 video generation |
|`sd2-pe` |Optimize prompts for Dreamina\-Seedance\-2.0 video generation |

## Install Skills

Before installation, prepare Node.js 22.20.0 or later and npm. After installation, reopen the AI Agent session before using the Skill.

### ark\-docs\-reader

`ark-docs-reader` is a documentation retrieval Skill installed in an AI agent. While handling ModelArk tasks, the agent first uses the ModelArk documentation MCP to search and read the latest official documentation. If the MCP is unavailable or not configured, the agent falls back to the ModelArk `llms.txt` index and the matching English Markdown pages. For MCP configuration, see [Documentation MCP](tutorials-mcp.md).

Run the following command to install the Skill:

```Bash
npx --yes skills@latest add "https://arkdocs-en.tos-ap-southeast-1.volces.com/skills/" \
  --skill ark-docs-reader \
  --yes
```

After installation, invoke the Skill using natural language. For example:

```text
Find the latest ModelArk documentation about structured output with the Responses API, and list the sources.
```

For details about documentation retrieval, see [Choose a retrieval method](read-docs-with-ai-agents.md) and [Documentation MCP](tutorials-mcp.md).

### sd25\-pe

`sd25-pe` processes text, story segments, and multimodal reference assets. It organizes prompts for tasks such as video generation, keyframes, storyboards, video editing, audio editing, and video extension.

Run the following command to install the Skill:

```bash
npx --yes skills@latest add "https://arkdocs-en.tos-ap-southeast-1.volces.com/skills/" \
  --skill sd25-pe \
  --yes
```

After installation, enter the following in the AI Agent dialog box:

```text
/sd25-pe + your prompt
```

This Skill only generates or optimizes prompts. It does not submit video generation tasks. For information about writing Dreamina\-Seedance\-2.5 prompts, see [Dreamina-Seedance-2.5 series prompt guide](seedance-2-5-prompt-guide.md).

### sd2\-pe

`sd2-pe` organizes the subjects, actions, scenes, camera movements, styles, and asset references in Dreamina\-Seedance\-2.0 video generation prompts based on the task type.

Run the following command to install the Skill:

```bash
npx --yes skills@latest add "https://arkdocs-en.tos-ap-southeast-1.volces.com/skills/" \
  --skill sd2-pe \
  --yes
```

After installation, enter the following in the AI Agent dialog box:

```text
/sd2-pe + your prompt
```

For information about Dreamina\-Seedance\-2.0 model capabilities and prompt rules, see [Dreamina-Seedance-2.0 series tutorial](seedance-2-0.md).
