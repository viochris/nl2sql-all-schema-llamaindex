# 🗄️ NL2SQL with All Schema Context (LlamaIndex)

Ask questions about a database in plain language and get answers back. These two CLI scripts give Gemini the schema of every table in the database, let it write the SQL, run it, and explain the result. There is no vector database and no embedding model, so the setup stays small. One script answers single questions, and the other keeps a conversation in PostgreSQL so follow-up questions work.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=flat&logo=python&logoColor=white)
![LlamaIndex](https://img.shields.io/badge/Framework-LlamaIndex-6E56CF?style=flat)
![Gemini](https://img.shields.io/badge/LLM-Google%20Gemini-4285F4?style=flat&logo=googlegemini&logoColor=white)
![LiteLLM](https://img.shields.io/badge/Routing-LiteLLM-black?style=flat)
![Database](https://img.shields.io/badge/Database-PostgreSQL%20%7C%20SQLite-336791?style=flat&logo=postgresql&logoColor=white)
![Phoenix](https://img.shields.io/badge/Tracing-Arize%20Phoenix-purple?style=flat)
![License](https://img.shields.io/badge/License-MIT-green?style=flat)

## 📌 Overview

This repository contains two CLI scripts that translate natural language questions into SQL (NL-to-SQL). Both are built on LlamaIndex and share one core idea called **all schema context**.

To write correct SQL, an LLM has to know the table names, the columns, the data types, and how values are written in the data. Here, the scripts read the list of tables from the database when they start and hand the schema of every table to `NLSQLTableQueryEngine`. The schema of all those tables becomes part of the prompt (the full text sent to the LLM) for each question. Nothing is embedded, stored, or retrieved, so there is no index to build and keep in sync. The trade-off is that the prompt grows with every table in the database.

The scripts are demonstrated on a sample SQLite database, [`dresses.db`](dresses.db), which holds one `dresses` table with 500 women's dress products described by 14 attributes. The same scripts work with any PostgreSQL or SQLite database.

| Script | Mode | What it does |
| :--- | :--- | :--- |
| `all-schema-query.py` | Single turn | Handles each question on its own. Generates the SQL, runs it, and prints the answer |
| `all-schema-chat.py` | Multi turn | Does the same, but wraps it in a chat engine whose history is stored in PostgreSQL, so follow-ups such as "only the summer ones" can be understood |

Both scripts follow the same skeleton:

1. Load `.env` and stop with a clear error that names any missing variable.
2. Configure the LLM (Gemini through LiteLLM), the token counter, and the debug handler.
3. Register Phoenix tracing, so every run is recorded as a trace.
4. Connect to the database and print the tables found.
5. Wrap the database in `SQLDatabase` and apply the hand-written table descriptions.
6. Create the `NLSQLTableQueryEngine` with every table listed (and, in the chat script, the memory and the chat engine).
7. Run an interactive loop in the terminal until you type an exit word.
8. For every question, print the answer, the generated SQL, the source nodes (the rows the database returned), the token usage, and the estimated cost.
9. If anything fails, print the traceback and a categorized summary, then exit with code 1.

This repository uses `NLSQLTableQueryEngine`. LlamaIndex also offers `SQLTableRetrieverQueryEngine`, which selects the tables for each question instead of using all of them. The difference is explained in [Two Approaches to NL-to-SQL](#-two-approaches-to-nl-to-sql).

### ✨ Key Features
* 📚 **All schema in the prompt.** Every table found in the database is given to the LLM, so the model always sees the whole database structure.
* ✍️ **Hand-written table context.** The `dresses` table has a detailed description with its allowed values, the meaning of each column, and the exact spelling of unusual column names. The script forces the engine to use it.
* 🪶 **No vector database and no embeddings.** The scripts need only Gemini, Phoenix, and a database. There is no vector database account, no embedding model, and no index to rebuild.
* 🔄 **Always up to date.** The table list is read at every start, so a new table or an edited description takes effect on the next run.
* 💬 **Two modes.** A single-turn script, and a multi-turn script whose chat history is stored in PostgreSQL.
* 🔁 **Model fallback.** LiteLLM calls `gemini/gemini-3.5-flash` first, retries twice, and falls back to `gemini/gemini-3.6-flash`.
* 🔍 **Transparent answers.** Every answer is printed together with the generated SQL and the raw rows the database returned.
* 📊 **Token and cost tracking.** Token counts come from LlamaIndex's callback handler, and the cost is estimated per question from the LLM responses.
* 🛰️ **Phoenix tracing.** Each script sends its traces to its own Phoenix project, so every step of a run can be inspected.
* 🛡️ **Categorized error handling.** Database, quota, authentication, network, and processing errors each get a readable summary after the raw traceback.

---

## 🎯 Context & Problem Statement

### 📖 The Problem

A language model has never seen your database. To answer "how many party dresses have a rating above 4.5?" it must write a SQL query, and for that it needs the exact table and column names and the way values are stored. Building this reliably runs into six practical problems.

1. **The model does not know the database.** Without the table and column names in front of it, the LLM can only guess, and a wrong guess produces SQL that fails or returns the wrong rows.
2. **Auto-generated schemas carry no meaning.** A raw schema lists names and types only. It does not say that `Price` is a tier such as `'low'` or `'very-high'` and not a number, that text values are lowercase, that a `Rating` of `0.0` usually means no reviews yet, that one column is spelled `waiseline`, or that `"Pattern Type"` contains a space and must be quoted. Without this knowledge, the generated SQL is often wrong.
3. **A small database should not need a large setup.** Extra services such as a vector database or an embedding model add accounts, keys, and parts that have to be kept in sync. For a database with a few tables, that is more than the job needs.
4. **A single question has no context.** A follow-up such as "now only the summer ones" means nothing if every question is processed on its own.
5. **Conversation history disappears.** If the history lives only in the running process, it is gone when the script ends.
6. **It is hard to see what happened and what it cost.** Without tracing and token counting, you cannot tell which model answered, how many tokens a question used, or what it cost.

### 💡 The Solution

Each problem above is handled by one specific part of the pipeline, and each part also has a known gap.

| Problem | How this repo handles it | What is still missing |
| :--- | :--- | :--- |
| 1. Model does not know the database | The table list is read from the database at startup, and every table is given to `NLSQLTableQueryEngine` | The prompt grows with every table, so a database with many tables makes each question longer and more expensive |
| 2. Schemas without meaning | `custom_table_info` replaces the auto-generated description with a hand-written one, and the script forces the engine to read it | Only `dresses` has one. Other tables use the default description |
| 3. Setup larger than the job needs | No vector database, no embeddings, and no index. The scripts need only Gemini, Phoenix, and a database | Nothing in the scripts limits how many tables go into the prompt as the database grows |
| 4. No context in single questions | The chat script wraps the query engine in `CondenseQuestionChatEngine`, which rewrites a follow-up into a standalone question | The rewrite is done by the LLM, so an unclear follow-up can still be misread |
| 5. Lost history | Chat history is stored in a PostgreSQL table through `Memory` | The session id is fixed in the script, so every run continues the same conversation |
| 6. Hidden behavior and cost | Phoenix tracing, `TokenCountingHandler`, and a per-question cost estimate from LiteLLM | Token counts use an OpenAI tokenizer, so they are approximate for Gemini |

---

## 🧠 Core Concepts Explained

If NL-to-SQL or LlamaIndex is new to you, this table explains the terms used in the rest of the README.

| Concept | Plain-language explanation | Where you see it |
| :--- | :--- | :--- |
| **NL-to-SQL** | Natural language to SQL. A question in plain words is translated into a SQL query, which is then run on the database | Both scripts |
| **Schema** | The structure of a table: its name, its columns, and the data type of each column | Both scripts |
| **Prompt** | The full text sent to the LLM. Here it contains the instructions, the schema of every table, and the question | Both scripts |
| **`SQLDatabase`** | A LlamaIndex wrapper around a SQLAlchemy engine. It lets LlamaIndex read table structures and run queries | Both scripts |
| **Table context (`custom_table_info`)** | A hand-written description of a table that replaces the auto-generated one. It can state allowed values, meanings, and spelling rules | `custom_table_info` |
| **`get_single_table_info`** | The `SQLDatabase` method that returns the description of one table. The scripts replace it so the hand-written text is always used, and tables without one fall back to the default description | `_patched_get_single_table_info` |
| **`NLSQLTableQueryEngine`** | A query engine that puts the schema of the listed tables into the prompt, asks the LLM to write SQL, runs the SQL, and writes the answer | Both scripts |
| **Source nodes** | In NL-to-SQL, the source nodes hold the raw rows the database returned for the generated SQL, which is the data the LLM used for its answer | The `📂 [SOURCE NODES RECOVERED]` block |
| **`CondenseQuestionChatEngine`** | A chat engine that uses the chat history to rewrite each new message as a standalone question, then sends it to a query engine | Chat script |
| **`Memory`** | LlamaIndex's conversation memory. With `async_database_uri`, the history is stored in a database table. `token_limit` caps how much history is kept | Chat script |
| **LiteLLM** | A library that offers one interface to many LLM providers. Here it calls Gemini and handles retries and the fallback model | Both scripts |
| **Fallback and retries** | `num_retries` repeats a failed call. `fallbacks` names a second model to try when the first keeps failing | `additional_kwargs` of `LiteLLM` |
| **`drop_params`** | A LiteLLM option that drops request parameters a model does not support, instead of raising an error | `additional_kwargs` of `LiteLLM` |
| **Trace** | A step-by-step record of what happened inside a run. Arize Phoenix collects traces and shows them in a web interface | `register(...)` and `LlamaIndexInstrumentor` |
| **`TokenCountingHandler`** | A LlamaIndex callback that counts the tokens sent to and received from the LLM | Both scripts |
| **`LlamaDebugHandler`** | A LlamaIndex callback that records LLM inputs and outputs. The scripts read its events to calculate the cost | Both scripts |
| **`nest_asyncio`** | Allows async code to run in environments where an event loop is already running | Both scripts |

---

## 🧩 Tech Stack Highlights

| Layer | Tool | Role |
| :--- | :--- | :--- |
| **Orchestration** | LlamaIndex core (`Settings`, `SQLDatabase`) | Global configuration and database access |
| **Query engines** | `NLSQLTableQueryEngine`, `CondenseQuestionChatEngine` | SQL generation over all tables, and conversation handling |
| **LLM** | LiteLLM with `gemini/gemini-3.5-flash` (fallback `gemini/gemini-3.6-flash`) | SQL writing, question rewriting, and answer synthesis |
| **Database** | PostgreSQL or SQLite through SQLAlchemy. The sample is the SQLite file `dresses.db` | Holds the data and receives the generated SQL |
| **Conversation memory** | `Memory` + AsyncPG (PostgreSQL) | Chat history across runs (chat script only) |
| **Observability** | Arize Phoenix (`phoenix.otel`, OpenInference LlamaIndex instrumentor) | Traces of every run |
| **Metrics** | `TokenCountingHandler` with `tiktoken`, `LlamaDebugHandler`, `litellm.completion_cost` | Token counts and cost estimate |
| **Config & runtime** | `python-dotenv`, `nest-asyncio`, `asyncio` | Loads secrets from `.env` and runs the async loop |

---

## ⚙️ Configuration Reference

Every tunable value lives directly in the scripts. Where the two scripts differ, both values are shown.

| Setting | Value | Effect |
| :--- | :--- | :--- |
| **Required environment variables** | Query: `GOOGLE_API_KEY`, `PHOENIX_API_KEY`, `DATABASE_URL`. Chat: the same three plus `ASYNCPG_DATABASE_URL` | The script stops at startup if any of them is missing |
| **LLM** | `gemini/gemini-3.5-flash`, `temperature=0.3` | The model that writes the SQL and the answer, and its randomness |
| **LLM reliability** | `num_retries=2`, `fallbacks=["gemini/gemini-3.6-flash"]`, `drop_params=True` | Retries a failed call twice, then switches to the fallback model |
| **Embedding model** | None, disabled in the code | There is no vector search, so nothing is embedded |
| **Chunking** | None, disabled in the code | There are no documents to split |
| **Sample database** | `dresses.db` (SQLite) with the table `dresses`, used through `DATABASE_URL=sqlite:///dresses.db` | The sample data used in this project |
| **Tables given to the LLM** | `tables=available_tables` | Every table found in the database at startup |
| **Table descriptions** | `custom_table_info` (only `dresses` is defined) | Hand-written context for each table. Other tables use the default description |
| **Phoenix project** | Query: `nl_sql_query_project`. Chat: `nl_sql_chat_project` | The project that receives the traces |
| **Phoenix endpoint** | `PHOENIX_COLLECTOR_ENDPOINT`, with a hardcoded default | Where traces are sent. The default points to the author's Phoenix space |
| **Chat memory** | `session_id="nl_sql_chat_session"`, `token_limit=40000`, `table_name="nl_sql_chat_memory"` | How the chat history is stored and trimmed (chat script only) |
| **Token counting** | `tiktoken` with `cl100k_base` | The tokenizer behind the token numbers |
| **Cost format** | Six decimal places | The estimated cost is printed with six decimals, for example `$0.001234 USD` |
| **Debug trace** | `LlamaDebugHandler(print_trace_on_end=True)` | Prints a trace in the terminal after each run |
| **Exit commands** | `exit`, `close`, `out`, `break`, `quit`, `x` | Ends the session |

---

## 📚 Script Breakdown

### 1️⃣ `all-schema-query.py`: single-turn NL-to-SQL

**Goal.** Answer one question at a time. Each question is independent, and nothing from earlier questions is carried over.

**What happens when you run it.**
1. Checks that `GOOGLE_API_KEY`, `PHOENIX_API_KEY`, and `DATABASE_URL` exist, and stops with a `ValueError` that names the missing ones.
2. Creates the token counter and the debug handler.
3. Configures the LLM (LiteLLM with Gemini, `temperature=0.3`, two retries, and a fallback model).
4. Registers Phoenix tracing under the project `nl_sql_query_project`.
5. Connects to the database and prints every table it finds.
6. Wraps the database in `SQLDatabase` and applies the hand-written description for `dresses`.
7. Creates an `NLSQLTableQueryEngine` with every table listed.
8. Starts the loop. After each answer it prints the SQL, the source nodes, the token usage, and the estimated cost, then resets the counters.

**Key code.**
```python
sql_database = SQLDatabase(engine, include_tables=available_tables, custom_table_info=custom_table_info)

def _patched_get_single_table_info(table_name: str) -> str:
    if table_name in custom_table_info:
        return custom_table_info[table_name]
    return SQLDatabase.get_single_table_info(sql_database, table_name)

sql_database.get_single_table_info = _patched_get_single_table_info

query_engine = NLSQLTableQueryEngine(
    sql_database=sql_database,
    tables=available_tables
)
```

**Worth knowing.**
* The patched `get_single_table_info` returns the hand-written text when a table has one, and the default description for every other table.
* A single question can trigger more than one LLM call (writing the SQL, then writing the answer). The cost shown is the sum of all of them.
* The source nodes contain the rows the database returned, not table descriptions.
* Empty input is rejected with a warning, and the loop continues.
* The SQL is read from `response.metadata["sql_query"]`.

### 2️⃣ `all-schema-chat.py`: multi-turn NL-to-SQL with PostgreSQL memory

**Goal.** Keep a conversation, so a follow-up question can refer to the previous one.

**What happens when you run it.** Steps 1 to 7 are the same as in the query script, with these differences:
* It also requires `ASYNCPG_DATABASE_URL`.
* The Phoenix project is `nl_sql_chat_project`.
* It creates a `Memory` object and a `CondenseQuestionChatEngine`, and the loop calls `chat_engine.achat(...)`.

**Key code.**
```python
memory = Memory.from_defaults(
    session_id="nl_sql_chat_session",
    token_limit=40000,
    async_database_uri=ASYNCPG_DATABASE_URL,
    table_name="nl_sql_chat_memory"
)

chat_engine = CondenseQuestionChatEngine.from_defaults(
    query_engine=query_engine,
    llm=Settings.llm,
    memory=memory,
    verbose=True
)
```

**Worth knowing.**
* With `verbose=True`, the rewritten (condensed) question is printed, which shows how a follow-up was understood.
* The cost now also includes the LLM call that rewrites the question.
* The SQL is read from `response.sources[0].raw_output.metadata`. If a response has no SQL source, the script prints a message saying so.
* The memory uses a fixed `session_id`, so every run continues the same conversation.
* Empty input and the exit words behave as in the query script.

### 🔬 Side-by-Side Comparison

| Aspect | `all-schema-query.py` | `all-schema-chat.py` |
| :--- | :--- | :--- |
| Mode | Single turn | Multi turn |
| Engine | `NLSQLTableQueryEngine` | `CondenseQuestionChatEngine` around the same query engine |
| Call in the loop | `query_engine.aquery(...)` | `chat_engine.achat(...)` |
| Conversation memory | None | `Memory` stored in PostgreSQL (`nl_sql_chat_memory`, 40000 token limit) |
| Phoenix project | `nl_sql_query_project` | `nl_sql_chat_project` |
| Required variables | Three | Four, adding `ASYNCPG_DATABASE_URL` |
| Where the SQL comes from | `response.metadata["sql_query"]` | `response.sources[0].raw_output.metadata["sql_query"]` |
| Follow-up questions | Not understood | Rewritten into standalone questions using the history |

Everything else is shared: the models, the table descriptions, the token and cost reporting, and the exit words.

### 💡 Questions to Try

The sample table description is written for a `dresses` table, so these questions fit it.

| Question | What it shows |
| :--- | :--- |
| `How many dresses are recommended?` | A simple count. Check that the SQL uses the `Recommendation` flag correctly |
| `Show party dresses with a high price tier and a rating above 4.5` | `Price` is a tier and not a number, which the table context explains |
| `Which dresses have a floral pattern type?` | The SQL must quote the column as `"Pattern Type"` |
| `What is the average rating for each season?` | Grouping and averaging over a text column and a numeric column |
| Chat only: `How many dresses are for summer?`, then `And how many of those are recommended?` | The second question only makes sense with the first. Watch the condensed question that `verbose=True` prints |

---

## 🖥️ Example Console Output

An illustrative session of the query script using the included `dresses.db`, based on the messages the script prints:

```text
⏳ [SYSTEM] Initializing LLM, Telemetry, and SQL Database connections...
✅ [SYSTEM] Successfully connected to database. Found 1 tables.
🗄️  [DATABASE TABLES]:
   1. dresses

======================================================================
💬 [SYSTEM] NL-to-SQL Interactive Session Started. Type 'exit' to stop.
======================================================================

🗣️ [USER] You: <your question>
🧠 [AI] Translating query to SQL and fetching data...
----------------------------------------------------------------------
🤖 [AI RESPONSE]:
<the answer in natural language>

🔍 [GENERATED SQL QUERY]:
<the SQL that was executed>

📂 [SOURCE NODES RECOVERED]: <number of source nodes>
   ↳ Node 1 | Score: <score>
     Content: <the rows returned by the database>

📊 [LLAMAINDEX CALLBACK TOKEN OVERVIEW]:
Model Used        : <model>
Prompt Tokens     : <number>
Completion Tokens : <number>
Total LLM Tokens  : <number>
----------------------------------------------------------------------
💰 [COST ANALYSIS]:
Total Estimated Cost: $<amount> USD
======================================================================
```

The chat script prints the same blocks. It asks `🧠 [AI] Processing query with conversational context...` for every message, and its session banner reads `💬 [SYSTEM] NL-to-SQL Chat Engine Session Started. Type 'exit' to stop.`

---

## 📁 Repository Structure

```text
nl2sql-all-schema-llamaindex/
├── all-schema-query.py
├── all-schema-chat.py
├── dresses.db
├── LICENSE
├── README.md
└── requirements.txt
```

| Path | Description |
| :--- | :--- |
| `all-schema-query.py` | Single-turn NL-to-SQL with all table schemas in the prompt |
| `all-schema-chat.py` | Multi-turn NL-to-SQL with PostgreSQL chat memory |
| [`dresses.db`](dresses.db) | The SQLite sample database used in this project, which holds the `dresses` table |
| `requirements.txt` | All Python dependencies, with notes inside the file |
| `LICENSE` | MIT License |
| `README.md` | You're reading it |

The sample database [`dresses.db`](dresses.db) is included, so you can try the scripts right away with the SQLite option. To query your own data, use a PostgreSQL database or a SQLite file that already contains the tables you want to query (see [Prepare the Database](#5-prepare-the-database)).

---

## 🏗️ Architecture & Data Flow

### 🔄 Query Script Flowchart

```mermaid
flowchart TD
    A["Tables found in the database at startup"] --> B["SQLDatabase with the hand-written table descriptions"]
    B --> C["NLSQLTableQueryEngine with every table listed"]
    Q["Question in the terminal"] --> D["Prompt: the schema of all tables and the question"]
    C --> D
    D --> E["Gemini LLM writes SQL"]
    E --> F["The SQL runs on the database"]
    F --> G["Gemini LLM turns the rows into a natural language answer"]
    G --> H["Answer, SQL, source nodes, tokens, and cost are printed"]
```

> **Note.** There is no storage step. The table list is read at every start, and each question carries the schema of all tables. Phoenix records a trace for each run, and the token counter and debug handler observe every LLM call.

### 💬 What the Chat Script Adds

```mermaid
flowchart LR
    H["Chat history in PostgreSQL"] --> C["CondenseQuestionChatEngine"]
    N["New message, for example: only the summer ones"] --> C
    C --> S["Standalone question"]
    S --> E["NLSQLTableQueryEngine, same flow as above"]
    E --> A["Answer"]
    A --> H
```

The new message and the history are combined into one standalone question. That question goes through the same SQL generation shown above, and the exchange is saved back to the history.

---

## 🆚 Two Approaches to NL-to-SQL

LlamaIndex offers more than one query engine for NL-to-SQL. This repository implements the first approach below, `NLSQLTableQueryEngine`. A companion repository implements `SQLTableRetrieverQueryEngine`, and this section explains how the two differ.

### 📍 Where Each Approach Lives

| Approach | Query engine | Location |
| :--- | :--- | :--- |
| **All schema in the prompt** | `NLSQLTableQueryEngine` | This repository (`all-schema-query.py` and `all-schema-chat.py`) |
| **Selected schema retrieval** | `SQLTableRetrieverQueryEngine` | [nl2sql-selected-schema-llamaindex](https://github.com/viochris/nl2sql-selected-schema-llamaindex) |

### 🔍 What Differs

| Aspect | `NLSQLTableQueryEngine` (this repo) | `SQLTableRetrieverQueryEngine` (companion repo) |
| :--- | :--- | :--- |
| How tables reach the prompt | The schema of every listed table is placed in the prompt for every question | The question is matched against stored table schemas, and only the closest ones are used |
| Who picks the tables | The list given to the engine, which here is every table found | Similarity search, at question time |
| Needs a vector database | No | Yes, ChromaDB Cloud stores the schema embeddings |
| Needs an embedding model | No | Yes, `models/gemini-embedding-2` |
| Extra call per question | None | One embedding call for the question |
| Extra setup | None beyond `SQLDatabase` and the table list | An `ObjectIndex`, a node mapping, and a collection to build and keep in sync |
| Changes to tables or descriptions | Picked up on the next run | Picked up only after the stored index is rebuilt |
| Prompt size as tables grow | Grows with the number of tables included | Stays small because only the top 3 schemas are included |
| Best suited for | Databases with few tables | Databases with many tables |
| Typical failure | The prompt becomes long or noisy when many tables are included | The right table is not retrieved, so the SQL cannot be correct |
| Moving parts | Fewer | More |

### 🧭 Which One Fits Your Case

* If your database has a handful of tables, giving the model all of them is simpler and has fewer things that can go wrong. That is what this repository demonstrates.
* If your database has many tables, or the table descriptions are long, selecting the schemas for each question keeps the prompt small. The companion repository shows that approach.
* The sample database has one table, so both approaches end up giving the model the same single schema. The difference becomes visible once more tables are added.

---

## 💻 Installation & Reproduction Steps

### 📋 Prerequisites
* **Python 3.10 or newer** is required.
* **Accounts and keys** you will need: a Google AI Studio API key for Gemini and an [Arize Phoenix](https://phoenix.arize.com/) API key. No vector database account is needed.
* **A database** that contains the tables to query. This can be PostgreSQL or a SQLite file. The chat script also needs a PostgreSQL database to store the conversation history. A hosted database, for example one on Supabase, works with its connection string.
* **Internet access**, because the scripts call Gemini and Phoenix.

### 🛠️ CLI Installation & Execution

#### 1. Clone the Repository
```bash
git clone https://github.com/viochris/nl2sql-all-schema-llamaindex.git
cd nl2sql-all-schema-llamaindex
```

#### 2. Create and Activate a Virtual Environment
```bash
# macOS/Linux
python3 -m venv venv
source venv/bin/activate

# Windows
python -m venv venv
venv\Scripts\activate
```

#### 3. Install Dependencies
```bash
pip install --upgrade pip
pip install -r requirements.txt
```
> The LlamaIndex ecosystem ships as many small, fast-moving sub-packages. If you hit a resolver conflict, try installing into a clean virtual environment and letting `pip` resolve every package from `requirements.txt` in a single command rather than one at a time, since that gives it the full picture needed to pick mutually compatible versions.

#### 4. Configure Environment Variables
Create a `.env` file in the project root.
```env
GOOGLE_API_KEY=your_google_ai_studio_key
PHOENIX_API_KEY=your_phoenix_key
PHOENIX_COLLECTOR_ENDPOINT=https://app.phoenix.arize.com/s/your-space/v1/traces
# DATABASE_URL has two options. Keep only one of them active.
# Option 1: PostgreSQL, a database server
DATABASE_URL=postgresql://user:password@host:5432/dbname
# Option 2: SQLite, a local database file
# DATABASE_URL=sqlite:///dresses.db
ASYNCPG_DATABASE_URL=postgresql+asyncpg://user:password@host:5432/dbname
```

| Variable | Used by | Purpose |
| :--- | :--- | :--- |
| `GOOGLE_API_KEY` | Both | Gemini key. The scripts only check that it is set, and LiteLLM finds the key in the environment for the LLM calls |
| `PHOENIX_API_KEY` | Both | Authenticates the trace upload to Phoenix |
| `DATABASE_URL` | Both | SQLAlchemy connection string of the database that is queried |
| `ASYNCPG_DATABASE_URL` | Chat only | Async connection string for the chat memory table |
| `PHOENIX_COLLECTOR_ENDPOINT` | Both, optional | Where traces are sent |

> The scripts have a default value for `PHOENIX_COLLECTOR_ENDPOINT` that points to the author's own Phoenix space. Set this variable to your own space, otherwise your traces will not appear in your account.
>
> Keep `.env` out of version control.

**Choosing `DATABASE_URL`: PostgreSQL or SQLite**

`DATABASE_URL` accepts any SQLAlchemy connection string, so the database that is queried can be either of these two. Use one line only.

| Aspect | PostgreSQL | SQLite |
| :--- | :--- | :--- |
| Example | `postgresql://user:password@host:5432/dbname` | `sqlite:///dresses.db` |
| What it is | A database server, which can run locally or be hosted (for example on Supabase) | A single file on your disk, with no server |
| Setup | You need a running server and its credentials | Nothing to install, because SQLite is built into Python |
| Extra driver | `psycopg2-binary` (already in `requirements.txt`) | None |
| Access | Reachable from other machines with the credentials | Only the machine that has the file |
| Best suited for | A shared or hosted database, and larger data | Local testing and small datasets such as the `dresses` sample |

A few details to keep in mind:
* In `sqlite:///dresses.db`, the path is relative to the folder where you run the script. For an absolute path, use four slashes, for example `sqlite:////home/user/data/dresses.db`.
* With SQLite, the file must already contain your tables. The scripts do not create them. The included [`dresses.db`](dresses.db) already has the `dresses` table, so `DATABASE_URL=sqlite:///dresses.db` works as it is when you run the scripts from the project root.
* `all-schema-chat.py` still needs `ASYNCPG_DATABASE_URL`, which must point to a PostgreSQL database, because the chat history is stored there. SQLite replaces `DATABASE_URL` only. It does not replace the chat memory database.
* Nothing is stored between runs except the chat history, so switching `DATABASE_URL` to a different database needs no cleanup. The new tables are read the next time the script starts.

#### 5. Prepare the Database
The scripts read the table list from the database when they start, so the tables must already exist. This project uses the SQLite database [`dresses.db`](dresses.db), which is included in the repository. The sample description in the code is written for its table named `dresses` with 14 columns: `Dress_ID`, `Style`, `Price`, `Rating`, `Size`, `Season`, `NeckLine`, `SleeveLength`, `waiseline`, `Material`, `FabricType`, `Decoration`, `Pattern Type`, and `Recommendation`.

To describe your own tables, add an entry to `custom_table_info` in each script. The key must match the table name exactly.
```python
custom_table_info = {
    "your_table": """
    Table 'your_table': what the table holds, in one or two sentences.

    Columns:
    - column_a (TEXT): what it means, and the exact values it can have.
    - column_b (INTEGER): what it means.
    """
}
```
A table without an entry still works, but it is described only by the default schema information read from the database.

> Use a database user that can only read. The generated SQL is executed as it is, so a read-only user is the safest way to make sure a bad query cannot change your data.

#### 6. Run the Scripts
```bash
# single turn
python all-schema-query.py

# multi turn with PostgreSQL memory
python all-schema-chat.py
```
Type your questions at the `🗣️ [USER] You:` prompt. Type `exit`, `close`, `out`, `break`, `quit`, or `x` to end the session.

---

## 🛠️ Troubleshooting & Error Messages

### 🚨 Error Categories Printed by the Scripts

When something fails during setup or inside the loop, both scripts print the traceback and then one of these summaries, and exit with code 1. The checks run from top to bottom, and the first match is used.

| Message prefix | Matches when |
| :--- | :--- |
| `🚨 [DATABASE ERROR]` | The error type is `OperationalError`, `DatabaseError`, or `ProgrammingError`, or the message contains `sql` or `connection`. The chat script also matches `asyncpg` |
| `🚨 [API QUOTA ERROR]` | The error type is `RateLimitError` or `ResourceExhausted`, or the message contains `quota` or `429` |
| `🚨 [AUTH ERROR]` | The error type is `AuthenticationError` or `PermissionError`, or the message contains `api_key` or `unauthorized` |
| `🚨 [NETWORK ERROR]` | The error type is `TimeoutError`, `ConnectTimeout`, or `APITimeoutError`, or the message contains `timeout` |
| `🚨 [PROCESSING ERROR]` | The error type is `ValueError`, `TypeError`, or `IndexError`, or the message contains `pipeline` or `node`. The chat script also matches `memory` |
| `🚨 [UNKNOWN CRITICAL ERROR]` | Anything that does not match the categories above |

### 🧰 Common Problems

| Symptom | Likely cause | What to do |
| :--- | :--- | :--- |
| `Missing required environment variables: ...` at startup | A variable is missing from `.env` | Add the variables named in the message. The chat script also needs `ASYNCPG_DATABASE_URL` |
| LiteLLM reports a missing Gemini key | LiteLLM did not find the key in the environment | Also set `GEMINI_API_KEY` in `.env` with the same value as `GOOGLE_API_KEY` |
| Traces do not show up in your Phoenix account | `PHOENIX_COLLECTOR_ENDPOINT` still points to the default space | Set it to your own Phoenix endpoint |
| `Found 0 tables` with SQLite | The script was run from another folder, so SQLite created a new empty `dresses.db` instead of opening the included one | Run the script from the project root, or use an absolute path in `DATABASE_URL` |
| The SQL uses wrong column names or values | The table has no hand-written description, or it is incomplete | Add or refine the entry in `custom_table_info` |
| Answers are slow or the token count is high | Every table is in the prompt, so a database with many tables makes each question larger | Query a database with fewer tables, or give the model only the tables it needs by changing `tables=available_tables` in the script |
| A table named `nl_sql_chat_memory` shows up in the table list | `DATABASE_URL` and `ASYNCPG_DATABASE_URL` point to the same database, so the memory table is read like any other table | Use a separate database for the chat memory |
| Error about the async driver in the chat script | `asyncpg` is not installed, or `ASYNCPG_DATABASE_URL` does not start with `postgresql+asyncpg://` | Run `pip install -r requirements.txt` and check the URL |
| The chat remembers an old conversation | The memory uses a fixed `session_id` | Change `session_id` in the script, or clear the `nl_sql_chat_memory` table |
| Long trace output appears after each answer | `LlamaDebugHandler` is created with `print_trace_on_end=True` | Set it to `False` in the script |
| A database error appears for a problem that is not about the database | Any message containing `sql` or `connection` is reported as a database error | Read the printed traceback to find the real cause |

---

## 📝 Conclusion

This project set out to solve six problems: a model that does not know the database, schemas that carry no meaning, a setup larger than a small database needs, questions that have no context, history that disappears, and runs that are hard to inspect. The two scripts address them directly. The table list is read from the database at startup, and every table is given to the LLM together with a hand-written description where one exists. There is no vector database, no embedding model, and no index, so the setup is limited to Gemini, Phoenix, and a database. The query script handles one question at a time. The chat script adds a step that rewrites follow-ups and keeps its history in PostgreSQL. Phoenix tracing, token counting, and cost estimates make every run visible.

A few design choices are worth pointing out. Reading the tables at every start means changes take effect immediately, with nothing to rebuild. Every answer is printed together with its SQL and the rows behind it, so it can be checked. Keeping each script in a single readable file makes it easy to follow, run, and modify.

It is also not a finished product. The prompt grows with every table, so the approach suits small databases best. Only one table has a hand-written description, there is no way to leave a table out, and the generated SQL is run without a safety check. The sections below go through these gaps and lay out the next steps.

---

## ⚠️ System Limitations

### 🏗️ Architectural Limitations
* **The prompt grows with every table.** All tables found at startup go into every prompt. As the database grows, each question uses more tokens, costs more, and takes longer, and the extra text can distract the model.
* **No way to leave a table out.** `tables=available_tables` is built from every table found, so excluding one means changing the code or using a different database.
* **The generated SQL is executed directly.** Nothing blocks statements that change data, so protection depends on the permissions of the database user.
* **One failed question ends the session.** The loop runs inside the main error handler, so any exception stops the script with exit code 1 instead of letting you retry.
* **Settings are hardcoded.** Phoenix project names, model names, the memory session id, and the memory table name are fixed values in the scripts.
* **A fixed conversation in the chat script.** The memory uses one `session_id` and one table name, so every run continues the same conversation.
* **Only tables in the default schema are listed.** The scripts use SQLAlchemy's table list, which leaves out views and tables in other schemas.
* **The memory table can appear in the table list.** If `DATABASE_URL` and `ASYNCPG_DATABASE_URL` point to the same database, the chat memory table is a normal table there. On the next start it is listed like any other table, and its schema is added to every prompt.
* **Startup validation checks presence only.** The scripts confirm that each variable is set, but not that its value is valid. `GOOGLE_API_KEY` is checked but not passed to any client, so LiteLLM must find the Gemini key in the environment on its own.
* **Dependence on external services.** The scripts need live access to Gemini, Phoenix, and the database. There is no offline mode.
* **CLI-only interface.** All interaction happens in a terminal. There is no web page and no visual history.

### 🔬 Model & Domain Limitations
* **Only one table has a hand-written description.** `custom_table_info` contains `dresses` only. Other tables fall back to the default schema information, which can lead to less accurate SQL.
* **The description override is applied at runtime.** The scripts replace a method on the `SQLDatabase` object so the hand-written text is always used. A future LlamaIndex release that changes how table information is read may need an update to this part.
* **The SQL can still be wrong.** The LLM may write a query that runs but does not answer the question. The correctness of the generated SQL was not measured against a labeled question set.
* **Follow-ups depend on the rewrite.** In the chat script, a follow-up is rewritten by the LLM, so an unclear message can be misread.
* **Token counts are approximate.** `TokenCountingHandler` uses the `cl100k_base` tokenizer from OpenAI, while the model is Gemini.
* **The cost covers LLM calls only.** The estimate depends on the response data that LiteLLM receives.
* **The fallback model can change the answer.** If the primary model fails, the fallback model answers, and its output may differ in style and quality.
* **Source nodes can be long.** The scripts print the content of every source node, so a query that returns many rows can print a lot of text.

---

## 🚀 Future Work
* **Choose which tables are given to the LLM.** Take an include list from configuration, so helper tables such as the memory table stay out of the prompt.
* **Describe more tables.** Write hand-written descriptions for several tables, so every table in the prompt carries meaning.
* **Block unsafe SQL.** Reject any generated statement that is not a read query before it is executed.
* **Make the chat loop resilient.** Move error handling inside the loop, so a failed turn prints the error and lets you try again.
* **Move configuration out of the code.** Take model names, Phoenix project names, and the session id from environment variables or command-line arguments.
* **Evaluate the SQL quality.** Build a small labeled set of questions with expected results, and measure how often the generated SQL is correct.
* **Add a simple interface.** A small web interface would make answers, SQL, and source rows easier to read than terminal output.

---

## 📄 License
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---
**Author:** [Silvio Christian, Joe](https://github.com/viochris)

*"Give the model the whole schema, then ask in plain language."*
