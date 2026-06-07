## Overview

The agent library allows users to ask natural language questions about the PRH data warehouse. For example, a question like "What was our ED volume last month?" returns in a typed result with the code that produced it.

The library relies on the Agent datamart, a self-contained SQLite copy of the warehouse built during the ingest pipeline. The datamart holds all warehouse table plus a `_kv` table with a plain-text description of all tables and columns.

The library defers to an LLM to writes Python code to answer questions. The LLM provides a short narrative response plus a block of code to answer a question. Code is executed in a sandbox against the read-only datamart.

This page covers the library only. The web service / UI and the ingest pipeline that builds the datamart are described elsewhere.

## Components

`agent.py` is the primary entry point and public interface.

- **`agent.py`**: Defines `PrwAgent`. Owns the retry loop and creates the response.
- **`types.py`**: public Pydantic types. Includes `Message`, `Response`, and the reply contract.
- **`llm.py`**: Anthropic API wrapper. Renders prompts, calls the model, and creates a typed output.
- **`cleaner.py`**: security checks of generated code before execution.
- **`executor.py`**: runs code in a separate process against a read-only database.
- **`schema.py`**: read and cache the schema description created by the datamart ingest process.
- **`config.py`**: agent configuration - API key, db path, timeout, etc.
- **`prompts/`**: Jinja2 templates for interacting with LLM.

## Public Interface

Mirrors OpenAI's stateless chat completions API. Each call to `chat()` includes the full conversation with one new message. The API is thread-safe.

Example:

```python
from lib import PrwAgent, Message

agent = PrwAgent(
    model="claude-sonnet-4-6",
    api_key="<key>",
    db_path="/path/to/agent.sqlite3",
    max_retry=3,
    timeout_ms=60_000,
)

resp = agent.chat(
    messages=[Message(role="user", content="What was PFM's April volume?")],
    output_type=None,          # or "string" | "number" | "dataframe" | "chart" to force the result type
    on_status=None,            # optional callback: (phase, message) -> None
)

if resp.type == "error":
    print(resp.text)
else:
    print(resp.text, resp.result)   # resp.result is typed by resp.type
    next_resp = agent.chat([*resp.messages, Message(role="user", content="Graph it by month")])
```

`chat()` returns a `Response`, a Pydantic union type based on `type`. Checking `resp.type` narrows `resp.result` to a concrete type instead of `Any`:

| `resp.type` | `resp.result`                      |
| ----------- | ---------------------------------- |
| `string`    | `str`                              |
| `number`    | `int` / `float`                    |
| `dataframe` | `pd.DataFrame`                     |
| `chart`     | `dict` (Plotly `{data, layout}`)   |
| `error`     | `None` (message is in `resp.text`) |

Every `Response` has `messages` (the full conversation), `text` (narrative explaning result), `code` (Python code that was run), and `total_ms`.

On generation or execution errors, `chat()` returns `Response(type="error")`.

## Data Flow

<details open><summary>Diagram</summary>
<img height="400" alt="Agent pipeline" src="img/agent-pipeline.svg" />
</details>

`chat()` runs this loop:

1. **Build prompt**: DB schema is included in the system prompt. The latest question is wrapped in a "generate code" template. Prior turns are included verbatim.
2. **Generate**: use Anthropic's structured-outputs API. Instructed to respond with a `LlmReplyWithCode` (`text`, `type`, `code`)
3. **Clean**: `cleaner.py` runs a static safety pass, with violations failing the attempt.
4. **Execute**: runs code in a new process provided with a read-only DB connection. Code assigns its answer to `result`.
5. **Check type**: confirm `results` matches any user specified `output_type` (e.g. a DataFrame shouldn't be returned number if a number was requested)
6. **Answer / retry**: build the `Response` and appends the model's reply to `messages` on success. On failures, appends to the attempt list and loop back to step 2, so the model sees its errors for the next attempt.

## DB Schema Description

This library relies on the agent datamart ingest process to collect, filter out PHI from, and create a plain text description of the database schema to feed to the LLM. The schema is expected to be in the first and only row of the `_kv` table, which should be a JSON object with a single key, `schema_desc`.

The schema is large, so the entire system prompt containing the schema is cached as a singleton for the life of `PrwAgent`.

## Security

Generated code is executed by `chat()` in a worker process using `multiprocessing` / `spawn`.

<details open><summary>Diagram</summary>
<img height="400" alt="Execution sandbox" src="img/agent-sandbox.svg" />
</details>

Each process opens its own read-only SQLite connection, builds a limited environment (`pd`, `np`, and a function `execute_sql_query(sql) -> DataFrame`), runs the code, and puts the result on a queue. The parent reads the result off the queue and joins the process. A worker that exceeds the timeout or dies gets `terminate()` / `kill()` and results in a timeout error.

- **Processes**: threads can't be force-stopped. Processes are used with `kill` to prevent runaway execution.
- **Read-only DB**: prevents update commands. This avoids the need to introspect SQL statements.
- **Code cleaning**: before execution, `code_cleaner.py` blocks imports of filesystem, network, and process modules, rejects restricted builtins (e.g. `open`, `eval`, ...), and strips redefinition of internal functions.
- **Result limits**: only the final `result` crosses the process boundary, and it is limited to picklable types. DataFrames are truncated to a row limit, so display size and history stay contained.

## Design Decisions

- **LLMs reply with code** that is executed locally. This avoid direct access to any underlying confidential data.
- **Pydantic types**: the final HTTP API will use FastAPI, so there is minimal overhead to adopting Pydantic for the public interface. These types add runtime type validation for data in and out of the library.
- **Stateless**: `chat()` receives the whole conversation and returns an updated one, and is thread-safe.

For details on message construction and running development components including type checker and tests, see [Agent Development](Agent-Development).
