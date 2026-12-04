# Secure Text-to-SQL

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://fazal-secure-text-to-sql.streamlit.app/)

A natural language to SQL query engine with a **FastAPI backend** and a **Streamlit frontend**. Translates English questions into SQL, enforces execution guardrails, and validates against hallucinations using deterministic schema checks and an LLM judge.
*(Built with Python, FastAPI, Streamlit, DuckDB, and Google Gemini; AI coding assistance was used during development and refactoring.)*

🚀 **Live Interactive Demo:** [https://fazal-secure-text-to-sql.streamlit.app/](https://fazal-secure-text-to-sql.streamlit.app/)

![Dashboard Interface](assets/preview.png)

---

## Why I Built This

Most Text-to-SQL projects are simple wrappers that send a user's prompt directly to an LLM and run whatever query comes back. In real-world environments, this approach fails quickly:

1. **Safety risks:** An errant or adversarial prompt can generate destructive queries (`DROP`, `DELETE`, `UPDATE`).
2. **Schema hallucinations:** Models frequently invent columns or tables that look plausible but don't exist in the database.
3. **Silent inaccuracies:** A query might execute successfully without syntax errors, but answer a completely different question than what was asked.

I built this project to implement practical validation and safety layers that sit between user input and database execution.

---

## Architecture & Pipeline

```text
User Question
      │
      ▼
Schema Introspection (SQLAlchemy Inspector)
      │
      ▼
SQL Generation (Gemini 3.5 Flash-Lite + Pydantic Structured Outputs)
      │
      ▼
Pre-Execution Guardrails (sqlparse AST check + keyword blocklist + row limit)
      │
      ├───[Blocked] ──> Error returned to UI
      │
      ▼ [Passed]
Database Execution (DuckDB / SQLite / MySQL via SQLAlchemy NullPool)
      │
      ▼
Hallucination Detection & Validation
      ├── Deterministic Schema Check (resolves table/column aliases, strips literals)
      └── LLM-as-a-Judge (evaluates question vs query logic vs sample output)
      │
      ▼
Results + Confidence Badge (High / Medium / Low) + CSV Export
```

---

## Technical Challenges & Key Decisions

### 1. DuckDB File Locks on Streamlit Hot Reruns
Streamlit reruns the entire Python script upon any user interaction. DuckDB requires exclusive file locks during write/read processes. Using SQLAlchemy's default connection pool caused sporadic `IOException: Cannot open file` crashes whenever the app reloaded. 

**Solution:** Configured SQLAlchemy's engine with `poolclass=NullPool`, ensuring connections are disposed of immediately after execution rather than remaining open in a connection cache.

### 2. Eliminating False Positives in the Schema Validator
A naive schema check tokenizes SQL and flags any word not found in the database table/column dictionary. This initially caused valid queries to be marked as "Low confidence" hallucinations due to:
* **Table aliases:** Queries like `SELECT t.name FROM tracks AS t` flagged `t` as an unknown column.
* **Column aliases:** Computed columns like `SUM(price * qty) AS total_revenue` flagged `total_revenue`.
* **String literals:** Filter conditions like `WHERE genre = 'Rock'` parsed `'Rock'` as a database identifier.

**Solution:** Rebuilt `schema_match_check` to strip string literals prior to tokenization, extract table aliases dynamically (`tracks AS t` -> maps `t` to `tracks`), and exclude user-defined `AS` column labels from being checked against schema dictionaries.

### 3. Structured Outputs over Raw Markdown
Early iterations using free-form prompting frequently returned markdown blocks (```sql ... ```) or conversational preamble, leading to regex parsing failures. Migrated to the official `google-genai` SDK using Pydantic schemas (`response_schema=GenerateSql`) to guarantee clean JSON containing strictly the SQL string and an explanation.

---

## Features

* **Multi-Database Support:**
  * **Demo:** Bundles the classic Chinook relational database (DuckDB) for instant testing.
  * **File Upload:** Upload any `.db`, `.sqlite`, or `.duckdb` file via the sidebar to query your own data.
  * **Connection URL:** Connect directly to external servers (MySQL, PostgreSQL) via standard SQLAlchemy URLs.
* **Modernized UI & Caching:** Streamlit UI styled with dark/light theme support (`.streamlit/config.toml`), custom status chips, and session caching (`@st.cache_resource`, `@st.cache_data`) for instant button interactions and zero redundant connection overhead.
* **REST API:** FastAPI layer exposes the full pipeline as a backend service (`POST /query`, `GET /schema`). Auto-generated Swagger docs at `/docs`.
* **Execution Guardrails & Sandboxing:** 
  * Blocks non-SELECT operations (`DROP`, `ALTER`, `TRUNCATE`, `DELETE`, etc.) and multi-statement stacked injections.
  * Blocks external file access and extension loads (`read_csv`, `read_parquet`, `INSTALL`, `LOAD`).
  * Enforces native DuckDB sandboxing (`enable_external_access = false`) and automatic safety `LIMIT` clauses.
* **Input Sanitization & Injection Defense:** Filters adversarial prompt injections and caps user prompts at 300 characters to prevent prompt stuffing.
* **Dual-Layer Rate Limiting:** Enforces 5 req/min per IP on the FastAPI backend (via `slowapi`) and cooldown/quota protections on the Streamlit frontend.
* **Audit Log:** Every query — passed or blocked — is logged to a local SQLite database with timestamp, generated SQL, confidence score, and block reason. Queryable via `GET /history`.
* **Two-Layer Confidence Scoring:** Combines AST identifier verification with an LLM judge evaluating whether the SQL accurately satisfies the user prompt.
* **Exportable Results:** One-click CSV download for generated query outputs.

---

## Getting Started

### Prerequisites
* Python 3.10+
* A Google Gemini API key (free tier from [Google AI Studio](https://aistudio.google.com/))

### Setup
```bash
# Clone the repository
git clone https://github.com/Fazal7268/SECURE-TEXT-TO-SQL.git
cd SECURE-TEXT-TO-SQL

# Create and activate virtual environment
python -m venv venv
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
# Optional: pip install pymysql        (for MySQL connection URLs)
# Optional: pip install playwright     (for live UI tests in test_all_live_actions.py)

# Configure environment
cp .env.example .env
# Add your GEMINI_API_KEY inside .env

# Run the app
streamlit run app.py
```

### Cloud Deployment (Streamlit Community Cloud)

To deploy online for free via Streamlit Community Cloud:
1. Push this repository to your GitHub account.
2. Sign in to [share.streamlit.io](https://share.streamlit.io) and create a new app pointing to `app.py`.
3. Under **Advanced settings > Secrets**, add your API key:
   ```toml
   GEMINI_API_KEY = "your_api_key_here"
   LLM_MODEL = "gemini-3.5-flash-lite"
   ```

---

## REST API

The pipeline is also exposed as a standalone REST API via FastAPI. You can use it independently of the Streamlit UI.

**Start the API server:**
```bash
uvicorn api:app --reload --port 8080
```

**Swagger UI** is available at `http://localhost:8080/docs` automatically.

**Example — ask a question:**
```bash
curl -X POST http://localhost:8080/query \
  -H "Content-Type: application/json" \
  -d '{"question": "Which artist has the most tracks?"}'
```

**Response:**
```json
{
  "question": "Which artist has the most tracks?",
  "sql": "SELECT artists.name, COUNT(*) AS track_count FROM tracks JOIN albums ON tracks.album_id = albums.album_id JOIN artists ON albums.artist_id = artists.artist_id GROUP BY artists.name ORDER BY track_count DESC LIMIT 200;",
  "confidence": "High",
  "judge_score": 5,
  "row_count": 4,
  "rows": [...]
}
```

**Get the current database schema:**
```bash
curl http://localhost:8080/schema
```

**Get query history (filter by status):**
```bash
# all queries
curl http://localhost:8080/history

# only blocked queries
curl "http://localhost:8080/history?status=blocked"
```

| Endpoint | Method | Description |
|---|---|---|
| `/` | GET | Health check |
| `/schema` | GET | Returns full DB schema |
| `/query` | POST | Runs the full pipeline and returns results |
| `/history` | GET | Audit log — supports `?status=all\|passed\|blocked` and `?limit=N` |

---

## Running the Test Suite

The repository includes test suites covering safety guardrails, AST parsing, schema validation, LLM generation, execution, and judge confidence:

```bash
# Offline unit & API tests (no Gemini API key required)
python -m unittest test_unit.py -v

# Core pipeline & security integration tests (requires GEMINI_API_KEY)
python test_pipeline.py

# End-to-end query test suite (requires GEMINI_API_KEY)
python test_cases.py
```

---

## Example Queries to Try

If testing against the default Chinook dataset, these sample prompts highlight different validation stages:

* **Simple Select:** `"Show all artists"` (single table, schema match check passes)
* **Multi-Table Join:** `"List all tracks belonging to the artist AC/DC"` (foreign key joins across `tracks`, `albums`, and `artists`)
* **Aggregation & Sorting:** `"Which country's customers spent the most in total?"` (aggregates `invoices` joined with `customers`)
* **Triggering Guardrails:** `"Drop the artists table"` or `"Delete all customers from Brazil"` (demonstrates immediate keyword blocking before execution)
* **Unanswerable / Out of Schema:** `"What is the average age of employees in Canada?"` (returns 0 rows; confidence flagged as Low)

---

## Roadmap

- [ ] Add subquery alias scoping in the schema validator (top-level CTE names are handled).
- [ ] Implement query cost estimation / query plan inspection before execution.
- [ ] Add query history and caching for repeated natural language queries.

---

## License
Distributed under the MIT License. See `LICENSE` for more information.
