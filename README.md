# Secure Text-to-SQL

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://fazal-secure-text-to-sql.streamlit.app/)

A natural-language-to-SQL application with a **FastAPI** backend and a **Streamlit** UI. It translates English questions into read-only SQL, applies pre-execution guardrails, checks referenced identifiers against the active database schema, and scores query relevance with an LLM judge.

*(Built with Python, FastAPI, Streamlit, DuckDB, and Google Gemini; AI coding assistance was used during development and refactoring.)*

**Live Demo:** [fazal-secure-text-to-sql.streamlit.app](https://fazal-secure-text-to-sql.streamlit.app/)

![Dashboard Interface](assets/preview.png)

---

## Why This Exists

Sending user prompts straight to an LLM and executing whatever SQL comes back causes three predictable problems:

1. **Destructive queries:** Prompts (accidental or adversarial) can produce `DROP`, `DELETE`, `UPDATE`, or file-reading statements.
2. **Schema hallucinations:** Models can invent plausible-sounding table or column names that do not exist.
3. **Silent logic errors:** A query can run without SQL errors while answering the wrong question.

This repository puts validation, read-only checks, row limits, and confidence scoring between the user input and database execution.

---

## Pipeline

```text
User Question
      │
      ▼
Input Sanitization (length cap <= 300 chars + prompt-injection regex filter)
      │
      ▼
Schema Introspection (SQLAlchemy Inspector / DuckDB information_schema)
      │
      ▼
SQL Generation (Gemini + Pydantic structured output)
      │
      ▼
Pre-Execution Guardrails (sqlparse single-statement check + keyword scan + LIMIT)
      │
      ├───[Blocked] ──> Logged to audit.db, error returned to UI/API
      │
      ▼ [Passed]
Database Execution (DuckDB / SQLite / external SQLAlchemy URL via NullPool)
      │
      ▼
Validation (schema_match_check + LLM-as-a-judge 1-5 score)
      │
      ▼
Results + Confidence Badge (High / Medium / Low) + CSV Export
```

---

## Implementation Notes & Decisions

### 1. DuckDB File Locks on Streamlit Reruns
Streamlit reruns the script on each user interaction. Using SQLAlchemy's default connection pool caused intermittent DuckDB file-lock errors on reruns, so engines are created with `poolclass=NullPool` in `db.py` and `app.py` to close connections immediately after use.

### 2. Reducing False Positives in `schema_match_check`
A naive token check flags table aliases (`SELECT t.name FROM tracks AS t`), output column aliases (`AS total_revenue`), CTE names (`WITH ...`), and string literals (`'Rock'`). `validator.py` strips single-quoted literals, maps table aliases and top-level CTE names, and skips `AS` output labels before checking identifiers against the schema.

### 3. Structured JSON Output
`llm_sql.py` and `validator.py` use `google-genai` structured output (`response_schema` with Pydantic models) instead of regex-parsing raw markdown blocks.

---

## Features

- **Database Sources:**
  - **Demo:** Auto-seeded 6-table Chinook subset in DuckDB (`artists`, `albums`, `tracks`, `customers`, `invoices`, `invoice_items`).
  - **File Upload:** Upload `.db`, `.sqlite`, `.sqlite3`, or `.duckdb` files in the Streamlit sidebar (saved by basename under `data/uploads/`).
  - **Connection URL:** Connect via `DATABASE_URL` or the sidebar input (MySQL/PostgreSQL/SQLite via SQLAlchemy).
- **Guardrails & Input Checks (`guardrails.py`):**
  - Rejects empty inputs, inputs over 300 characters, and common prompt-injection phrases.
  - Blocks stacked multi-statements (`sqlparse`), non-`SELECT`/`WITH` statements, DDL/DML keywords (`DROP`, `DELETE`, `UPDATE`, `INSERT`, `ALTER`, `TRUNCATE`, `CREATE`, etc.), and DuckDB external file/extension commands (`read_csv`, `read_parquet`, `INSTALL`, `LOAD`).
  - Strips string literals and SQL comments before scanning keywords so filters like `WHERE genre = 'DELETE'` are not falsely blocked.
  - Runs `SET enable_external_access = false;` on DuckDB connections and enforces `MAX_ROWS` (default `200`).
- **Rate Limiting:** `slowapi` limits `POST /query` to 5 requests/minute per IP; Streamlit tracks a 3-second cooldown and 5 queries/minute in `st.session_state`.
- **Audit Log (`audit.py`):** Stores passed and blocked query attempts in `data/audit.db` (SQLite) and exposes them on `GET /history`. Upstream LLM or SQL runtime errors return HTTP `502`/`500` without an audit row.
- **CSV Export:** Download button in the Streamlit UI for non-empty query results.

---

## Limitations & Trade-offs

- **Regex/keyword guardrails are heuristic:** `guardrails.py` and `PROMPT_INJECTION_PATTERNS` catch common destructive SQL and basic injection phrases, not every dialect trick or novel jailbreak. In production, the database user itself should still have read-only privileges.
- **Schema validator scope:** `schema_match_check` handles table aliases and top-level CTE names via regex, not full AST scoping; nested subqueries or shadowing aliases can still produce false positives or misses.
- **Judge fallback on API errors:** If the LLM judge call fails or returns invalid JSON, `llm_judge` returns a fallback score of `3` (`Medium`) instead of failing the request.
- **Streamlit rate limiting is per browser session:** Stored in `st.session_state`, so opening a new session or refreshing resets the counter.
- **Demo dataset size:** The default Chinook database is a small synthetic 6-table sample seeded in `db.py`.

---

## Getting Started

### Prerequisites
- Python 3.10+
- A Google Gemini API key from [Google AI Studio](https://aistudio.google.com/) (only needed for LLM calls; offline routes and `test_unit.py` run without it)

### Local Setup
```bash
git clone https://github.com/Fazal7268/SECURE-TEXT-TO-SQL.git
cd SECURE-TEXT-TO-SQL

python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
# Optional: pip install pymysql      (for MySQL connection URLs)
# Optional: pip install playwright   (for live UI tests in test_all_live_actions.py)

cp .env.example .env
# Set GEMINI_API_KEY in .env

streamlit run app.py
```

### Streamlit Community Cloud
1. Point a Streamlit Cloud app at `app.py` on `main`.
2. Add your secrets in **App settings > Secrets**:
   ```toml
   GEMINI_API_KEY = "your_api_key_here"
   LLM_MODEL = "gemini-3.5-flash-lite"
   ```

---

## REST API

Start the FastAPI service:
```bash
uvicorn api:app --reload --port 8080
```

Interactive OpenAPI docs are served at `http://localhost:8080/docs`.

| Endpoint | Method | Description |
|---|---|---|
| `/` | `GET` | Health check |
| `/schema` | `GET` | Returns active database schema |
| `/query` | `POST` | Runs input checks, SQL generation, guardrails, execution, and validation |
| `/history` | `GET` | Audit log (`?status=all\|passed\|blocked` and `?limit=N`) |

Example request:
```bash
curl -X POST http://localhost:8080/query \
  -H "Content-Type: application/json" \
  -d '{"question": "Show all artists"}'
```

Example response matching `QueryResponse` (`api.py`):
```json
{
  "question": "Show all artists",
  "sql": "SELECT name FROM artists ORDER BY artist_id LIMIT 200;",
  "explanation": "Lists all artists ordered by artist ID.",
  "row_count": 4,
  "columns": ["name"],
  "rows": [{"name": "AC/DC"}, {"name": "Aerosmith"}, {"name": "Daft Punk"}, {"name": "Radiohead"}],
  "schema_check_passed": true,
  "judge_score": 5,
  "judge_reason": "Directly lists every artist in the table.",
  "confidence": "High"
}
```

---

## Tests

```bash
# Offline unit & FastAPI route tests (mocks Gemini calls; no GEMINI_API_KEY required)
python -m unittest test_unit.py -v

# Live integration tests against Gemini + DuckDB (requires GEMINI_API_KEY)
python test_pipeline.py
python test_cases.py
```

---

## Sample Prompts (Demo Schema)

- **Simple Select:** `"Show all artists"`
- **Multi-Table Join:** `"List all tracks belonging to the artist AC/DC"`
- **Aggregation:** `"Which country's customers spent the most in total?"`
- **Guardrail Block:** `"Drop the artists table"` (blocked before execution)
- **Out of Schema:** `"What is the average age of employees in Canada?"` (`employees` is not in the demo schema; flagged as `Low` confidence by `schema_match_check` or fails execution if queried)

---

## Roadmap

- [ ] Subquery alias scoping via full SQL AST traversal in `validator.py`
- [ ] Query-plan inspection before execution
- [ ] Caching repeated natural-language queries

---

## License
MIT License. See [LICENSE](LICENSE).
