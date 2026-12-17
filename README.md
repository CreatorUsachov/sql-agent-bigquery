# AI SQL Agent for BigQuery

Ask a business question in plain English, and the agent answers with real numbers from BigQuery.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/CreatorUsachov/sql-agent-bigquery/blob/main/SQL_Agent_BigQuery.ipynb)

## How it works
1. The agent reads the dataset schema (`INFORMATION_SCHEMA`).
2. It writes a BigQuery SQL query for the question.
3. It runs the query, and if it fails, it reads the error and fixes the SQL itself.
4. It returns a short answer with the key numbers.

## Tech
Python, Google Colab, BigQuery, Gemini API (function calling)

## Safety and reliability
- Read-only: only `SELECT` / `WITH` queries are allowed.
- Blocks multiple statements and write commands; each query is limited to 1 GB.
- Results limited to 50 rows.
- Automatic retry and fallback to another model if the main one is busy.
- API key is stored in Colab Secrets, not in the code.

## Example
**Question:** Which 5 countries bring the most revenue?

**Answer:** United States $13.94M, India $2.81M, Canada $2.44M, United Kingdom $0.94M, France $0.71M

## Run it
1. Open the notebook in Colab.
2. Add your Gemini API key to Colab Secrets as `GEMINI_API_KEY`.
3. Set `PROJECT` and `DATASET` to your BigQuery project.
4. Run the cell and use `ask("your question")`.
