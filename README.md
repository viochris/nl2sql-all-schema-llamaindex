# nl2sql-all-schema-llamaindex
Natural language to SQL with LlamaIndex that puts the schemas of all database tables into the prompt, then generates and runs the SQL using Gemini. Includes a single-turn query script and a multi-turn chat script with PostgreSQL memory for follow-up questions, plus Phoenix tracing, token counting, and cost tracking. No vector database needed.
