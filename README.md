# Build Rich Context AI with Anthropic

This project is an MCP-enabled research chatbot that uses Anthropic models and multiple MCP servers to:

- search arXiv papers by topic,
- read saved paper information from local resources,
- optionally use filesystem and fetch MCP servers,
- run an interactive CLI chat loop.

The orchestration logic is in `chatbot_client.py`, server capabilities are defined in `server.py`, and runtime MCP wiring is configured in `server_config.json`.

## How It Works

### 1) MCP client + Anthropic loop (`chatbot_client.py`)

`MCP_ChatBot` does the following:

- loads environment variables with `python-dotenv`,
- connects to all configured MCP servers from `server_config.json`,
- discovers tools, prompts, and resources from each server,
- sends user messages to Anthropic (`claude-sonnet-4-6`) with discovered tools,
- executes tool calls returned by the model and feeds tool results back,
- continues until the model returns a final text response.

It also supports direct resource access and prompt execution from the CLI:

- `@folders` -> reads `papers://folders`
- `@<topic>` -> reads `papers://<topic>`
- `/prompts` -> lists MCP prompts
- `/prompt <name> key=value` -> executes an MCP prompt

### 2) Research MCP server (`server.py`)

The research server exposes:

- Tools:
	- `search_papers(topic, max_results=5)`
	- `extract_info(paper_id)`
- Resources:
	- `papers://folders`
	- `papers://{topic}`
- Prompt:
	- `generate_search_prompt(topic, num_papers=5)`

`search_papers` fetches papers from arXiv and stores results in:

- `papers/<topic_slug>/papers_info.json`

where `<topic_slug>` is lowercased and spaces are replaced by underscores.

### 3) MCP server wiring (`server_config.json`)

The chatbot starts and connects to three MCP servers:

- `filesystem` via `npx -y @modelcontextprotocol/server-filesystem .`
- `research` via `uv run server_local.py`
- `fetch` via `uvx mcp-server-fetch`

This means the chatbot can use local file access, the custom research tools/resources/prompts, and web fetch capabilities in one conversation.

## Requirements

- Python 3.13+
- `uv` installed
- Node.js/npm (for `npx`)
- Anthropic API key

## Setup

1. Create/update your `.env` file:

```bash
ANTHROPIC_API_KEY=your_api_key_here
```

2. Install Python dependencies:

```bash
uv sync
```

3. (Optional) If needed, verify MCP helper commands are available:

```bash
npx -y @modelcontextprotocol/server-filesystem --help
uvx mcp-server-fetch --help
```

## Run

Start the chatbot:

```bash
uv run chatbot_client.py
```

You should see:

- `MCP Chatbot Started!`
- usage hints for `@folders`, `@<topic>`, `/prompts`, and `/prompt ...`

Exit with:

```text
quit
```

## Example Session

```text
Query: /prompts
Query: /prompt generate_search_prompt topic=multimodal tokenizer num_papers=3
Query: @folders
Query: @multimodal_tokenizer
Query: summarize the key contributions of the latest paper
```

## Data Layout

The project persists paper metadata under `papers/`:

- `papers/<topic_slug>/papers_info.json`

Each paper entry includes:

- title
- authors
- summary
- pdf URL
- publication date

## Notes

- `chatbot_client.py` reads `server_config.json` dynamically, so changes to MCP servers can be made without changing client code.
- `server.py` runs with SSE transport (`mcp.run(transport='sse')`), while local stdio usage is provided through `server_local.py` and referenced by `server_config.json`.
