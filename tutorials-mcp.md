# Documentation MCP

Ark Docs MCP is the official remote [Model Context Protocol](https://modelcontextprotocol.io/) server provided by BytePlus ModelArk. After you configure it in an MCP\-compatible AI coding assistant (TRAE, Cursor, Claude Code, VS Code, Windsurf, OpenClaw, and others), the assistant can search ModelArk **documentation, API references, code examples, Agent Skills, and model information** directly in its coding context. This reduces hallucinations and helps the assistant avoid outdated parameters and retired endpoints.

The service endpoint is `https://mcp.ark-doc-resources.com/mcp/` and uses Streamable HTTP. No API key is required.

## Access the MCP server

### Quick install (recommended)

Choose your client and run the corresponding command in a terminal. The command adds the Ark Docs MCP server and reads the saved configuration to verify the installation.

#### Claude Code

The command installs the server for the current project. To use it in all projects, add `--scope user` after `add`.

```Bash
# Copy to a terminal: install and then read the configuration
claude mcp add --transport http ark-docs-mcp https://mcp.ark-doc-resources.com/mcp/ && claude mcp get ark-docs-mcp
```

#### Codex

```Bash
# Copy to a terminal: install and then read the configuration
codex mcp add ark-docs-mcp --url https://mcp.ark-doc-resources.com/mcp/ && codex mcp get ark-docs-mcp
```

Other popular clients support one\-click installation through a URL scheme:

**Card**

Install in TRAE CN

**Card**

Install in TRAE

**Card**

Install in VS Code

**Card**

Install in Cursor

**Card**

Install in Windsurf

**Card**

OpenClaw and other AI agents

Send the following content to the AI agent and let it complete the installation.

\`\`\`plaintext
Install the ModelArk documentation MCP.
{
  "mcpServers": {
    "ark-docs-mcp": {
      "type": "http",
      "url": "https://mcp.ark-doc-resources.com/mcp/"
    }
  }
}
\`\`\`

### Manual configuration

Add a server entry to the MCP configuration file of your client:

```JSON
{
  "mcpServers": {
    "ark-docs-mcp": {
      "type": "http",
      "url": "https://mcp.ark-doc-resources.com/mcp/"
    }
  }
}
```

* Cursor / Windsurf: write the entry to `~/.cursor/mcp.json` / `~/.codeium/windsurf/mcp_config.json`

* Claude Code: write the entry to `~/.claude.json` or the project `.mcp.json`

* VS Code (GitHub Copilot MCP): write the entry to the workspace `.vscode/mcp.json`

* TRAE: go to Settings \> MCP \> Add

After saving the file, restart the client. The `ark-docs-mcp` server and its `ark_*` tools then appear in the tool list.

## Tool reference

Ark Docs MCP provides 11 read\-only tools. The tools are grouped by purpose: migration notice, documentation, models, API, Skills, and code examples. You do not need to call individual tools manually; the AI assistant reads the tool list and selects the tools that match the task.

|Category |Tool |Purpose and key parameters |
|---|---|---|
|Migration |`ark_migration_notice` |Returns the Ark Docs MCP migration notice and installation instructions. This tool has no parameters. |
|Documentation |`ark_search_docs` |Searches ModelArk documentation with hybrid retrieval (BM25 + embedding) and document\-level deduplication. Key parameters: `query` (required), `top_k` (1\-20, number of documents), `path_prefix`, `output_format` (`text` or `json`), and `snippet_size`. |
|Documentation |`ark_list_docs` |Lists documentation pages with pagination. Key parameters: `limit` (default 10), `offset`, `path_prefix`, and `category`. |
|Documentation |`ark_fetch_doc` |Fetches the body of a documentation page by URL. Key parameters: `url` (required), `chunk_start`, and `chunk_count` (default 5). Use the chunk parameters to read long pages. |
|Models |`ark_list_models` |Lists model summaries with filters. Key parameters: `domain`, `status`, `vendor`, capability flags such as `web_browsing`, `mcp`, `knowledge_base`, `thinking`, and `tools`, price filters `min_price` / `max_price` / `price_type`, rate\-limit filters `min_tpm` / `max_tpm` / `min_rpm` / `max_rpm`, and `page` / `page_size`. |
|Models |`ark_get_model` |Returns details for one model. Key parameter: `model_id` (required). |
|API |`ark_get_spec` |Returns the OpenAPI specification for ModelArk APIs. Supports filtering by `method`. Provide `service` (for example, `audio-generation`) or `api_path` (for example, `/api/v3/contents/generations`); if you omit both, the full specification (several MB) is returned. |
|API |`ark_list_apis` |Lists API endpoints. `query` performs natural\-language semantic search and results include a `score` (maximum 1.0). Default output is `METHOD PATH — summary`. `output_format` supports `text` or `json`. `top_k` defaults to 10 and accepts up to 50; it applies only to query mode. `detail` supports `summary`, `paths`, and `full`. |
|Skills |`ark_list_skills` |Lists available Agent Skills. Key parameter: `category`. |
|Skills |`ark_get_skill` |Returns the installation bundle and installation instructions for one Skill. Key parameter: `skill_id` (required). |
|Code examples |`ark_search_examples` |Searches official code examples in multiple languages (Python, Go, Java, Shell, and others) with hybrid retrieval. Key parameters: `query` (required), `top_k` (1\-20, default 5), and `output_format` (`text` or `json`). |

## Typical examples

After you connect the server, describe the task in natural language. The AI assistant orchestrates the `ark_*` tools automatically; you do not need to specify the tool call sequence.

### Troubleshoot an error

Example prompt: "The `chat/completions` API returns 401. Search the ModelArk documentation for possible causes."

Assistant behavior: searches the documentation for the error code \> reads the matching documents \> returns possible causes and remediation steps.

### Find an API endpoint

Example prompt: "Find the ModelArk API endpoints for audio generation."

Assistant behavior: calls `ark_list_apis(query="audio generation")` for semantic search \> selects the target endpoint from the returned `METHOD PATH — summary` lines and `score` values \> calls `ark_get_spec(service="audio-generation", method="POST")` to retrieve the parameter specification.

The endpoint, ranking, and summary in this example are illustrative; actual results vary by site and index.

### Generate API code

Example prompt: "Write Python code that calls the ModelArk `chat/completions` API with streaming enabled, and follow the latest official example."

Assistant behavior: retrieves the API reference \> searches official Python examples \> assembles code from the specification and examples instead of inventing parameters.

### Select a model

Example prompt: "Find ModelArk models that support vision, have low latency, and are cost\-sensitive, and output a comparison table."

Assistant behavior: filters candidates by capability, status, and price \> retrieves details for each candidate \> outputs a comparison table with cost, rate limits, and capability differences.

### Upgrade or migrate a model

Example prompt: "The `<model ID to retire>` used by this project is on the retirement list. Give me a migration checklist first, and do not modify the code."

Assistant behavior: finds the recommended replacement \> checks capability compatibility \> retrieves the new model's code examples \> outputs a migration checklist.

### End\-to\-end example: Dola\-Seed\-Audio\-1.5

This example shows how the assistant can trace a model from documentation search to a runnable example.

1. `ark_search_docs("Seed Audio 1.5")` returns the Dola\-Seed\-Audio\-1.5 tutorial, prompt guide, migration guide, and Audio generation API reference.

2. `ark_fetch_doc` reads the matched pages:

   * `https://ai.byteplus.com/ark/region:ap-southeast-1/docs/seed-audio-1-5`

   * `https://ai.byteplus.com/ark/region:ap-southeast-1/docs/seed-audio-1-5-prompt-guide`

   * `https://ai.byteplus.com/ark/region:ap-southeast-1/docs/generate-audio-api`

3. `ark_list_apis(query="audio generation", top_k=3)` returns candidate endpoints with `METHOD PATH — summary` lines and `score` values.

4. `ark_get_spec(service="audio-generation")` or `ark_get_spec(api_path="/api/v3/contents/generations")` returns the OpenAPI specification for `POST /api/v3/contents/generations`.

5. `ark_get_model("dola-seed-audio-1-5-261128")` returns the model summary.

6. `ark_get_skill("seed-audio-1-5-pe")` returns the prompt\-optimization Skill package and installation instructions.

7. `ark_search_examples("audio dubbing video")` returns the official cURL example `bash/audio-gen-generate-seed-audio-dubbing-video-curl.sh`, which you can adapt to other languages.

## Usage limits

* **Read\-only**: The server does not provide write or state\-changing operations. A failed read has no side effects.

* **No authentication**: All tools are publicly available and do not require an API key.

* **Context budget**: `ark_list_apis` returns a concise `METHOD PATH — summary` output by default and limits the number of results with `top_k`. `ark_get_spec` should always include a `service` or `api_path` filter; otherwise it returns the full specification (several MB). `ark_fetch_doc` supports chunked reads. A single call therefore does not return an oversized payload that consumes the LLM context.

* **Data freshness**: Documentation and model metadata are synchronized with ModelArk releases. If the client cache is stale, restart the MCP session to refresh it.

## Appendix: System prompt and service metadata

For Agent Skill and system prompt developers

### Service metadata

* **Endpoint**: [Ark Docs MCP](https://mcp.ark-doc-resources.com/mcp/)

* **Protocol**: MCP 2025\-03\-26; transport Streamable HTTP

* **Authentication**: No API key

* **Data freshness**: Real time, synchronized with ModelArk releases

### API tool parameters

|Tool |Parameter |Description |
|---|---|---|
|`ark_list_apis` |`query` |Natural\-language semantic search; results include `score` (maximum 1.0). |
|`ark_list_apis` |`service` |Filters by service, for example `audio-generation`. |
|`ark_list_apis` |`method` |Filters by HTTP method, for example `POST`. |
|`ark_list_apis` |`top_k` |Number of results. Defaults to 10; maximum 50; applies only to query mode. |
|`ark_list_apis` |`output_format` |Output format: `text` or `json`. JSON results include `path`, `method`, `summary`, `score`, and `match`. |
|`ark_list_apis` |`detail` |Detail level: `summary`, `paths`, or `full`. |
|`ark_get_spec` |`api_path` |Full API path, for example `/api/v3/contents/generations`. |
|`ark_get_spec` |`service` |Service name, for example `audio-generation`. |
|`ark_get_spec` |`method` |Filters by HTTP method, for example `POST`. |

Call examples:

```text
ark_list_apis(query="audio generation")
ark_list_apis(query="audio generation", top_k=3, output_format="json")
ark_get_spec(service="audio-generation", method="POST")
ark_get_spec(api_path="/api/v3/contents/generations", method="POST")
```

In text mode, `ark_list_apis` returns `No API endpoints found.` when no endpoints match the filters, or `No matching API endpoints found for query: <query>` when a semantic query returns no matches.

When you filter by `service`, `api_path`, or `method`, the returned specification slice still includes `servers` and `securitySchemes`, but it does not guarantee path\-item\-level `parameters`.

### System prompt template

You can embed the following text in the system prompt of an AI assistant or in the `instructions` field of a Skill definition to constrain when and how the assistant calls the tools. This reduces answers based on training data and invented parameters.

```text
You are connected to the ark-docs-mcp toolset. Follow these rules:

1. When a user asks about ModelArk concepts, APIs, troubleshooting, model
   selection, or model migration, call ark-docs-mcp to retrieve the official
   documentation first. Do not answer from prior knowledge alone.

2. Before generating ModelArk API code, call ark_get_spec to retrieve the
   API reference. If no specification is available, do not generate code.

3. When searching for code examples, include the target language
   (Python, Go, Java, cURL, and others) in the query to avoid examples in
   other languages.

4. When ark_fetch_doc reports that more chunks are available, keep fetching
   with chunk_start += chunk_count until the document is complete.

5. To find ModelArk APIs, first call ark_list_apis(query="...") for semantic
   search, then call ark_get_spec to retrieve the parameters. Do not guess
   endpoints from memory.
```

Adapt the template to your own requirements.
