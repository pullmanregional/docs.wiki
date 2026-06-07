## Overview

Located at [`prh-dashboards/agent`](https://gitlab.com/pullmanregional/prh-dashboards/tree/main/agent). Dependencies are managed with `uv`.

See [Agent Design](Agent-Design) first for the architecture and public interface. This page covers how details how the conversation gets built for the model, how to run the CLI, and how to run the type checker and tests.

## Data Flow

`PrwAgent.chat()` turns a conversation plus any failed attempts into a message list for the model to respond to.

`chat()` keeps two lists across the retry loop:

- `messages`: the conversation the caller passed in
- `attempts`: a list of `LlmFailedAttempt`. Each holds a failed reply from the model and why it failed, typed as `"error"` for a runtime or security failures or `"output_type"` for a result that didn't match the user requested result type.

On every iteration `llm.generate()` rebuilds the Anthropic message params from those two lists:

<img width="800" alt="Retry message construction" src="img/agent-retry.svg" />

- Prior turns pass through verbatim. User questions as written, assistant turns as the JSON reply the model produced before.
- The latest user turn is replaced by the rendered `generate_code.j2`, which wraps the question with the result-type instructions.
- Each failed attempt is appended as the model's own failed reply (assistant) followed by a correction prompt (user). The prompt used is `correct_error.j2` when the code errored, or `correct_output_type.j2` when the type was wrong.

The LLM is given a Pydantic type that its response must use, and is enforced by the Anthropic client:

```python
class LlmReplyWithCode(BaseModel):
    text: str         # short narrative explanation
    type: ForcedType  # string | number | dataframe | chart
    code: str         # Python that assigns `result` as its last statement
```

Lastly, `code` must end by setting the variable `result`. The executor reads `result` out of the environment after the code runs and fails if it isn't set.

## Running the CLI

`cli/main.py` is a REPL for exercising the library locally.

An `agent.sqlite3` and API key are required. `PRH_AGENT_DB_PATH` and `ANTHROPIC_API_KEY` can be set in `agent/.env`, which the tool will load before running.

Run with:

```bash
uv run cli/main.py
> What was PFM's volume in April 2026?
  [generate] Generating code...
  [execute] Running code...
  (4210 ms)
Text:   PFM saw 1,240 visits in April 2026.
Result: (number) 1240
Code:
  df = execute_sql_query("SELECT value FROM metrics WHERE ...")
  result = int(df["value"].iloc[0])

> graph it by month for the year
```

Force the output type by starting the line with a type. For example: `dataframe show me the top 10 providers by volume` makes `chat()` return a DataFrame. The recognized types are `string`, `number`, `dataframe`, and `chart`.

## Type Checking

The project uses `mypy --strict` which prohibits untyped defs and implicit `Any`. `strict = true` is set in `pyproject.toml`.

Exceptions:

- `DataFrameResponse` sets `arbitrary_types_allowed` because Pydantic can't validate a `pd.DataFrame`
- The executor's environment is typed `dict[str, Any]` because it is handed to `exec()`

Run using `mypy`:

```bash
cd agent
uv run mypy .
```

## Tests

Run using `pytest`:

```bash
cd agent
uv run pytest
```

Retry and executor tests build a temporary SQLite datamart using the `tmp_path` fixture with a fake `schema_desc` plus a small metrics table.
