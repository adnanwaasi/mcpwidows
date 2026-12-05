# mcpwidows

A personal playground for two related ideas: a small **Model Context Protocol (MCP) server** built with the Python `mcp` SDK (FastMCP) that exposes dataset-summary tools to MCP clients such as Claude Desktop, and an **LLM-powered code generator** (in `utils/`) that uses the Groq API to turn a natural-language prompt into a multi-file project on disk, lets you iteratively update it, and logs every prompt/response to PostgreSQL (with a SQLite fallback).

## Features

**MCP server (repo root)**
- FastMCP server (`server.py`) started from `main.py`.
- `summarize_csv_file(filename)` - returns the row and column count of a CSV file in `datAa/`.
- `summarise_parquet_file(filename)` - intended to do the same for Parquet files (see limitations).
- Sample data in `datAa/` and a helper (`parquet.py`) that converts `sample.csv` to `sample.parquet`.
- Example `claude_desktop_config.json` for registering the server with Claude Desktop.

**Code generator (`utils/`)**
- Sends a prompt to Groq (`llama-3.3-70b-versatile`) with a system prompt that forces output in a `#project_name:` / `#file:<path>` ... `#endfile` format.
- `code_seperator.py` parses that output, creates a project folder named after the generated `#project_name`, and writes every file (creating sub-directories as needed).
- "Update" flow (`change_maker.py`) sends the previous code plus a change request back to the model and rewrites the files.
- Three front ends: an interactive terminal loop (`runner.py`) and two Tkinter GUIs (`app.py`, `ui_runner.py`).
- Prompt/output history stored in a PostgreSQL `llm` table; falls back to a local `local_fallback.db` SQLite file if PostgreSQL is unreachable.
- Extra experiments: `arch_gen.py` (generates a file-tree architecture for a project), `summariser.py` (summarises stored code), `langgen.py` / `codewriter.py` (LangChain + Groq variant), `lru_cache.py` (standalone LRU cache).
- Dockerfile, `docker-compose.yml` (PostgreSQL 16 + app) and a `run.sh` helper.

## Tech stack

- Python 3.12+ (managed with [uv](https://github.com/astral-sh/uv); `pyproject.toml` + `uv.lock`)
- `mcp[cli]`, `pandas`, `pyarrow` for the MCP server
- `groq`, `psycopg2-binary`, `python-dotenv`, Tkinter, SQLite/PostgreSQL for the code generator
- Docker / docker-compose
- Node.js + `@modelcontextprotocol/sdk` (scaffold only, in `my-mcp-client/`)

## Project structure

```
.
├── main.py                    # MCP entry point: imports tools and runs the server
├── server.py                  # FastMCP instance
├── tools/
│   ├── csv_tools.py           # summarize_csv_file tool
│   └── parquet_tools.py       # summarise_parquet_file tool
├── datAa/                     # sample.csv / sample.parquet read by the tools
├── parquet.py                 # converts datAa/sample.csv -> datAa/sample.parquet
├── claude_desktop_config.json # example Claude Desktop MCP config
├── pyproject.toml / uv.lock
├── tssdk.sh                   # scaffolds a Node project with the MCP TypeScript SDK
├── my-mcp-client/             # Node MCP client scaffold (package.json only, no source yet)
└── utils/
    ├── runner.py              # terminal code generator
    ├── app.py, ui_runner.py   # Tkinter GUIs
    ├── code_gen_with_groq.py  # prompt -> generated code (Groq)
    ├── change_maker.py        # update existing code with a new prompt
    ├── code_seperator.py      # parse #file blocks and write them to disk
    ├── postgres.py            # PostgreSQL logging with SQLite fallback
    ├── file_reader.py         # CSV/Parquet summary helpers used by the MCP tools
    ├── arch_gen.py, summariser.py, langgen.py, codewriter.py, lru_cache.py
    ├── init.sql               # creates the llm table
    ├── requirement.txt
    ├── Dockerfile, docker-compose.yml, run.sh
```

## Setup

### MCP server

```bash
uv sync
```

### Code generator

```bash
cd utils
pip install -r requirement.txt
```

Optionally start PostgreSQL (database `meme`, table created from `init.sql`) - for example with the `postgres` service in `utils/docker-compose.yml`. If PostgreSQL is not available the code falls back to SQLite automatically.

## Usage

### Run the MCP server

```bash
uv run main.py
```

To try it in the MCP Inspector (provided by `mcp[cli]`):

```bash
uv run mcp dev main.py
```

To use it from Claude Desktop, copy the entry from `claude_desktop_config.json` into your Claude Desktop config and replace `/ABSOLUTE/PATH/TO/mix_server` with the absolute path of this repo. Tool arguments are file names relative to `datAa/`, e.g. `sample.csv`.

### Run the code generator

The modules import each other by bare name, so run them from inside `utils/`:

```bash
cd utils
export GROQ_API_KEY=...        # or put it in a .env file

python runner.py               # terminal: enter a prompt, then optionally send update prompts
python app.py                  # Tkinter GUI (generate + update with pasted previous code)
python ui_runner.py            # alternative Tkinter GUI
```

Generated files are written to a new folder (named by the model) in the current working directory.

### Docker

`utils/run.sh` expects to be run from the repo root and requires `GROQ_API_KEY` (exported or in `.env`):

```bash
./utils/run.sh rebuild   # build the image from utils/
./utils/run.sh run       # run the interactive container (runner.py)
./utils/run.sh up        # docker-compose up (postgres + app)
./utils/run.sh down
./utils/run.sh logs
```

## Configuration

| Variable | Used by | Purpose |
|----------|---------|---------|
| `GROQ_API_KEY` | `utils/*` | Groq API key (read from the environment or `.env` via `python-dotenv`) |

PostgreSQL connection settings (database, user, password, host, port) are currently hard-coded in `utils/postgres.py`, `utils/change_maker.py` and `utils/summariser.py`. The `DB_*` variables set in `docker-compose.yml` are not read by the code.

## Known limitations / TODO

- `read_parquet_summary` in `utils/file_reader.py` calls `pd.read_csv`, so the Parquet tool will fail on real Parquet files.
- `push_data_to_postgres` always inserts `id = 1`, while `init.sql` makes `id` a primary key - repeated inserts into PostgreSQL will hit a duplicate-key error (the SQLite fallback has no such constraint).
- The `__main__` blocks of `change_maker.py` and `summariser.py` query a `response` column that does not exist in the `llm` table (`output` is the actual column).
- `docker-compose.yml` references `Dockerfile.linux`, which is not in the repo; `run.sh build` uses the repo root as build context, which does not match the `Dockerfile`'s `COPY requirement.txt` (use `run.sh rebuild`).
- `langgen.py` / `codewriter.py` need `langchain` and `langchain-groq`, which are not in `requirement.txt`; `codewriter.py` is unfinished.
- Database credentials are hard-coded for local development; move them to environment variables before using this anywhere else.
- `my-mcp-client/` has no client code yet, and its `node_modules/` is committed to the repo.
- `tssdk.sh` installs Node via `pacman` (Arch Linux only).
