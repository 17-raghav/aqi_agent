# Air Quality Analytics Agent

A natural-language question-answering agent over a year of India air-quality data.
Ask a question in plain English and the agent writes SQL, runs it against a
read-only SQLite database, reads the result, and answers.

## How it works

1. **Ingestion** - `fetch_openaq.py` pulls daily PM2.5 / PM10 data from the
   OpenAQ v3 API into a normalized SQLite database (`db/air_quality.db`), with
   pagination and rate-limit handling. `fix_cities.py` and `normalize_cities.py`
   clean up the city labels OpenAQ leaves blank or inconsistent.
2. **Semantic routing** - before the LLM writes any SQL, `agent/router.py`
   embeds the question with `all-MiniLM-L6-v2` and compares it (cosine
   similarity) to a set of reference questions. The closest match carries a
   table/template hint that gets injected into the prompt, steering the model
   toward the right join and columns.
3. **Agent** - `agent/agent.py` gives Llama 3.3 70B (via Groq) a single tool,
   `run_sql`. The model writes SQL, runs it, reads any error, and retries.
4. **Safe SQL** - `tools/sql_tool.py` enforces read-only access, single
   statements, a SELECT/WITH allowlist, a write/DDL keyword denylist, an
   automatic row limit, and a query timeout.
5. **API + UI** - `api.py` exposes the agent at `POST /ask`; `index.html` is a
   small static frontend that calls it.

## Schema

```
locations(location_id, name, city, country, latitude, longitude, timezone)
sensors(sensor_id, location_id, parameter, units)
measurements(id, sensor_id, date, value)
```

`parameter` is `pm25` or `pm10`. Join `measurements -> sensors -> locations` for
city-level aggregates.

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows  (source .venv/bin/activate on macOS/Linux)
pip install -r requirements.txt
```

Create a `.env` file with your keys:

```
OPENAQ_API_KEY=...   # free at explore.openaq.org/register  (only needed to refetch data)
GROQ_API_KEY=...     # free at console.groq.com
```

## Build the database

Use real data:

```bash
python fetch_openaq.py --days 365 --max-locations 60
python fix_cities.py
python normalize_cities.py
```

Or generate a synthetic database with the same schema (no API key needed):

```bash
python data/generate_synthetic_air.py
```

## Run

```bash
uvicorn api:app --reload        # then open index.html in a browser
```

Or ask a single question from the command line:

```bash
python -m agent.agent
```

## Evaluation

Build the answer key from SQL run directly against the database, then grade the
agent's answers:

```bash
python eval/ground_truth.py     # writes eval/ground_truth.json
python eval/run_eval.py         # prints PASS/FAIL per question and overall accuracy
```

Check the embedding router on its own (no Groq needed):

```bash
python eval/run_routing.py      # routing accuracy on the 14 reference questions
```

## Layout

```
agent/router.py      embedding-based question router (sentence-transformers + cosine)
agent/agent.py       the LLM agent and the ask() entry point
tools/sql_tool.py    safe read-only SQL execution
fetch_openaq.py      OpenAQ ingestion pipeline
fix_cities.py        backfill blank city names from station names
normalize_cities.py  merge city-name variants / flag possible duplicates
data/generate_synthetic_air.py   synthetic database for offline use
eval/ground_truth.py reference questions + answer-key builder
eval/run_eval.py     end-to-end agent accuracy harness
eval/run_routing.py  router-only accuracy harness
api.py               FastAPI service
index.html           static frontend
```
