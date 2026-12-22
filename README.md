# AutoCode

**AutoCode is a mini software engineering agent that works in your terminal.** Give it a coding task in plain language, and it can inspect a codebase, use tools, and run commands with configurable approval controls.

## Small demo: Holiday greetings

This project also includes a small, standalone holiday greeting card demo in [`holiday-card.html`](holiday-card.html). [View the live demo](https://zhaoyangwang-home.github.io/AutoCode/holiday-card.html), or open the file locally in a web browser. Click **Next Greeting** to cycle through five seasonal messages; greetings also change automatically every 10 seconds. The demo uses plain HTML, CSS, and JavaScript, so it needs no setup or dependencies.

### Video demo

[Open the holiday demo video](agent_holiday.mov) from the repository.

### Prompt

> Create holiday-card.html beside main.py. Make a simple interactive card with a button that cycles through five warm, inclusive seasonal greetings. Briefly announce each step before using a tool, then verify the file was created. Change no other files.

## Features

- Read, search, create, and edit project files; run shell commands.
- Use web search and fetch tools, memory, and task tracking.
- Delegate focused work to subagents, including codebase investigation and code review.
- Connect to Model Context Protocol (MCP) servers and discover project-specific tools.
- Manage conversation context, detect loops, and save sessions.
- Configure approval policies for tool actions.

## Requirements

- Python 3.10 or newer.
- An API key for the model provider. Set `BASE_URL` if you use an API-compatible endpoint that requires it.

## Installation

Clone the repository and enter its directory, then create and activate a virtual environment:

```bash
git clone https://github.com/zhaoyangwang-home/AutoCode.git
cd AutoCode
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## Configure an API key

AutoCode uses an OpenAI-compatible API. You need an API key from a supported provider. For example, to use OpenRouter:

1. Create an account at [OpenRouter](https://openrouter.ai/).
2. Open [Keys](https://openrouter.ai/settings/keys) in the dashboard and create an API key.
3. After activating `.venv`, set the key and OpenRouter API endpoint in the same terminal. Replace the example key with your own. Keep this terminal open when you start AutoCode; these environment variables apply to this terminal session.

```bash
export API_KEY="sk-or-your-key-here"
export BASE_URL="https://openrouter.ai/api/v1"
```

Keep your key private. Do not paste it into source code, commit it to Git, or share it in screenshots. OpenRouter usage may cost money; check the model's pricing and your account limits before making requests. Choose a model available on OpenRouter and set its ID in `.ai-agent/config.toml` under `[model] name`.

## Choose and configure a model

Browse the [OpenRouter model catalog](https://openrouter.ai/models) and choose a model that supports tool calling, which AutoCode needs to use its tools. Check its price and context limits before selecting it. Model IDs use the provider/model format shown in the catalog.

Edit the existing `[model]` section in `.ai-agent/config.toml`. For example, this selects DeepSeek V3.2 through OpenRouter:

```toml
[model]
name = "deepseek/deepseek-v3.2"
temperature = 0
max_output_tokens = 4096
```

Replace `name` with the exact ID of another compatible model to switch models. `max_output_tokens` limits how long a response can be; larger values can increase the maximum cost of a request. Keep the `API_KEY` and `BASE_URL` environment variables set in the same terminal when you run AutoCode.

## Quick start

After setting `API_KEY` (and `BASE_URL` when using OpenRouter) in the terminal as described above, start an interactive session from the project directory:

```bash
python main.py
```

Or send a one-shot task and select a project directory:

```bash
python main.py --cwd /path/to/project "Explain how this codebase is organized"
```

Use `/help` in an interactive session to see available commands. Project-specific configuration and instructions can be placed in `.ai-agent/`.

## Architecture

AutoCode runs an agent loop: it sends the conversation and available tool descriptions to a language model, handles the model's response, executes requested tools, and returns tool results to the model until the task is complete or the turn limit is reached.

### Repository layout

- `agent/` — agent loop, session setup, events, and persistence.
- `client/` — language model API client and streamed response parsing.
- `tools/` — tool interface, registry, built-in tools, subagents, custom-tool discovery, and MCP integration.
- `context/` — conversation history, compaction, and loop detection.
- `config/` — model, project, and server configuration loading.
- `safety/` — approval policies and command safety checks.
- `hooks/` — lifecycle hooks that can run around agent and tool actions.
- `ui/` — terminal interface.
- `scripts/` and `test_hooks.py` — utility and hook test scripts.
- `holiday-card.html` and `agent_holiday.mov` — standalone demo assets.

### Available tools

The default registry includes these built-in tools:

| Tool | Description |
| --- | --- |
| `read_file` | Read text files, with optional line offsets and limits. |
| `write_file` | Create or replace a file. |
| `edit` | Replace exact text in a file or create a new file. |
| `shell` | Run shell commands, scripts, and CLI tools. |
| `list_dir` | List the contents of a directory. |
| `glob` | Find files matching a glob pattern, including recursive patterns. |
| `grep` | Search file contents with a regular expression. |
| `web_search` | Search the web and return result titles, URLs, and snippets. |
| `web_fetch` | Fetch a URL and return its response body as text. |
| `todos` | Add, complete, list, and clear tasks for the current session. |
| `memory` | Store, retrieve, list, and clear persistent notes. |

AutoCode also registers two focused subagent tools:

- `subagent_codebase_investigator` — investigates the codebase to answer structure and implementation questions.
- `subagent_code_reviewer` — reviews code for bugs, security issues, and improvement opportunities.

Additional tools can come from configured [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) servers. Project-specific Python tools are discovered from `.ai-agent/tools/` in the project directory or the user configuration directory. The tools available in a session can be restricted with `allowed_tools` in configuration.

## License

AutoCode is licensed under the MIT License.
