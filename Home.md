## Snowflake SQL API

The **Snowflake SQL API** (`/api/v2/statements`) is Snowflake's primary REST API for executing SQL, checking statement status, canceling runs, and reading results over HTTPS. Below is a complete example tailored to `ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO`, using **key-pair JWT** (or programmatic access token / OAuth) bearer authentication.

### 1. Generate a JWT Token (Key-Pair Auth)

For SQL API calls, use `Authorization: Bearer <JWT>` (optionally paired with `X-Snowflake-Authorization-Token-Type: KEYPAIR_JWT`, `OAUTH`, or `PROGRAMMATIC_ACCESS_TOKEN`).

```bash
# Using Snowflake CLI to generate a short-lived JWT (valid up to 1 hour)
snow connection generate-jwt \
  --account <ORG_NAME-ACCOUNT_NAME> \
  --user <SNOWFLAKE_USER> \
  --private-key-file /path/to/rsa_key.p8

```

### 2. Submit a Parameterized Query (`POST /api/v2/statements`)

`database`, `schema`, `warehouse`, and `role` in the request body are case-sensitive.

```bash
curl -sS -X POST \
  "https://<YOUR_ACCOUNT>.snowflakecomputing.com/api/v2/statements" \
  -H "Authorization: Bearer $SNOWFLAKE_JWT" \
  -H "X-Snowflake-Authorization-Token-Type: KEYPAIR_JWT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{
    "statement": "SELECT PROGRAMKEY, COUNT(*) AS ATTEMPT_CNT, ROUND(AVG(SCORE), 2) AS AVG_SCORE FROM FACTTESTTAKINGEDITION WHERE EXAMKEY <> -1 AND PROGRAMKEY = ? GROUP BY PROGRAMKEY",
    "timeout": 60,
    "database": "ELS_SOURCE_SYSTEMS_DB_DEV",
    "schema": "DWHHESI_1_DBO",
    "warehouse": "COMPUTE_WH",
    "role": "ANALYST_READ_ROLE",
    "bindings": {
      "1": { "type": "FIXED", "value": "15051" }
    }
  }'

```

### 3. Poll Status, Fetch Results & Cancel (`GET` / `POST`)

```bash
# Check status / retrieve ResultSet for an async or long-running statement
curl -sS -X GET \
  "https://<YOUR_ACCOUNT>.snowflakecomputing.com/api/v2/statements/${STATEMENT_HANDLE}" \
  -H "Authorization: Bearer $SNOWFLAKE_JWT"

# Cancel an in-flight statement
curl -sS -X POST \
  "https://<YOUR_ACCOUNT>.snowflakecomputing.com/api/v2/statements/${STATEMENT_HANDLE}/cancel" \
  -H "Authorization: Bearer $SNOWFLAKE_JWT"

```

### 4. Python Client Helper (Sync + Async Polling)

```python
import time
import requests

def run_sql_api(
    account_url: str,
    bearer_token: str,
    sql_text: str,
    bindings: dict | None = None,
    poll_interval: float = 1.0,
    token_type: str = "KEYPAIR_JWT",
) -> dict:
    headers = {
        "Authorization": f"Bearer {bearer_token}",
        "X-Snowflake-Authorization-Token-Type": token_type,
        "Content-Type": "application/json",
        "Accept": "application/json",
    }
    payload = {
        "statement": sql_text,
        "timeout": 120,
        "database": "ELS_SOURCE_SYSTEMS_DB_DEV",
        "schema": "DWHHESI_1_DBO",
        "warehouse": "COMPUTE_WH",
    }
    if bindings:
        payload["bindings"] = bindings

    resp = requests.post(
        f"{account_url.rstrip('/')}/api/v2/statements",
        headers=headers,
        json=payload,
        timeout=60,
    )
    resp.raise_for_status()
    data = resp.json()

    # 202 indicates asynchronous execution; poll statementHandle until complete
    handle = data.get("statementHandle")
    while resp.status_code == 202 and handle:
        time.sleep(poll_interval)
        resp = requests.get(
            f"{account_url.rstrip('/')}/api/v2/statements/{handle}",
            headers=headers,
            timeout=60,
        )
        resp.raise_for_status()
        data = resp.json()

    return data

```

### Operational Notes

* **Multi-statement & session rules:** Session-mutating commands (`USE`, `ALTER SESSION`, `BEGIN`/`COMMIT`/`ROLLBACK`, temp tables/stages) are only supported inside multi-statement requests, and statement-level autocommit behavior applies.
* **JWT formatting:** Use uppercase for `account_identifier` and `user` in the JWT claims, replace dots with hyphens if your account identifier contains periods, and keep expiration within the 1-hour maximum.
* **Adjacent REST APIs:** For AI/orchestration over your semantic view, pair SQL API calls with the Cortex Agents run endpoints (`/api/v2/databases/{db}/schemas/{schema}/agents/{name}:run` or `/api/v2/cortex/agent:run`).

## Cortex Analyst

**Cortex Analyst** is Snowflake's text-to-SQL engine that translates natural-language questions into SQL against a governed **Semantic View** (recommended) or a stage-hosted **Semantic Model YAML** file. While Snowflake recommends wiring new conversational apps through **Cortex Agents** (which can invoke Cortex Analyst as a tool alongside search or code tools), calling `/api/v2/cortex/analyst/message` directly is still useful for standalone SQL generation, evaluation harnesses, and CI checks.

### 1. RBAC & Base-Table Access

Cortex Analyst requires `SNOWFLAKE.CORTEX_ANALYST_USER` (or `CORTEX_USER`), usage/select privileges on the semantic view (or stage for YAML), and `SELECT` on the underlying tables in `ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO`.

```sql
USE ROLE ACCOUNTADMIN;

GRANT DATABASE ROLE SNOWFLAKE.CORTEX_ANALYST_USER TO ROLE ANALYST_READ_ROLE;

GRANT USAGE ON DATABASE ELS_SOURCE_SYSTEMS_DB_DEV TO ROLE ANALYST_READ_ROLE;
GRANT USAGE ON SCHEMA ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO TO ROLE ANALYST_READ_ROLE;
GRANT SELECT ON SEMANTIC VIEW ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.SV_PROGRAM_ASSESSMENT_INSIGHTS
    TO ROLE ANALYST_READ_ROLE;

-- Ensure the execution role can read the physical tables referenced by the semantic view
GRANT SELECT ON TABLE ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.FACTTESTTAKINGEDITION
    TO ROLE ANALYST_READ_ROLE;
GRANT SELECT ON TABLE ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.DIMPROGRAM
    TO ROLE ANALYST_READ_ROLE;
GRANT SELECT ON TABLE ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.DIMDELIVERY
    TO ROLE ANALYST_READ_ROLE;

```

### 2. Optional Legacy Stage Setup (Semantic Model YAML + Verified Queries)

If you maintain a YAML semantic model on a stage instead of (or while migrating from) a SQL semantic view, store the YAML in a stage and curate verified queries using logical names:

```sql
CREATE STAGE IF NOT EXISTS ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.STG_SEMANTIC_MODELS
    DIRECTORY = (ENABLE = TRUE);

-- Upload els_program_assessment.yaml via SnowSQL PUT or Snowsight, then verify:
LIST @ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.STG_SEMANTIC_MODELS;

```

### 3. Call Cortex Analyst REST API (`POST /api/v2/cortex/analyst/message`)

#### A. Using the Governed Semantic View (Recommended)

```bash
curl -sS -X POST \
  "https://<YOUR_ACCOUNT>.snowflakecomputing.com/api/v2/cortex/analyst/message" \
  -H "Authorization: Bearer $SNOWFLAKE_PAT" \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [
      {
        "role": "user",
        "content": [
          {
            "type": "text",
            "text": "What are the top 5 programs by total attempts and average score in 2026?"
          }
        ]
      }
    ],
    "semantic_view": "ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.SV_PROGRAM_ASSESSMENT_INSIGHTS",
    "stream": false
  }'

```

#### B. Using a Staged Semantic Model YAML File (Legacy / Git-Ported Path)

```bash
curl -sS -X POST \
  "https://<YOUR_ACCOUNT>.snowflakecomputing.com/api/v2/cortex/analyst/message" \
  -H "Authorization: Bearer $SNOWFLAKE_PAT" \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [
      {
        "role": "user",
        "content": [
          {
            "type": "text",
            "text": "Show monthly attempt counts for program 15051."
          }
        ]
      }
    ],
    "semantic_model_file": "@ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.STG_SEMANTIC_MODELS/els_program_assessment.yaml",
    "stream": false
  }'

```

### 4. Sample Response & Python Execution Helper

Cortex Analyst returns a `message` with `content` blocks (`text`, `sql`, and `suggestions`), plus `confidence.verified_query_used` when a Verified Query Repository entry matched.

```json
{
  "message": {
    "role": "analyst",
    "content": [
      {
        "type": "text",
        "text": "Top programs in 2026 ranked by total test-taking attempts."
      },
      {
        "type": "sql",
        "statement": "SELECT PROGRAM_NAME, AGG(TOTAL_ATTEMPTS) AS TOTAL_ATTEMPTS, AGG(AVG_SCORE) AS AVG_SCORE FROM ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.SV_PROGRAM_ASSESSMENT_INSIGHTS WHERE TEST_DATE >= '2026-01-01' GROUP BY PROGRAM_NAME ORDER BY TOTAL_ATTEMPTS DESC LIMIT 5",
        "confidence": {
          "verified_query_used": null
        }
      }
    ]
  }
}

```

```python
import requests
from snowflake.snowpark import Session

def ask_and_execute_analyst(
    session: Session,
    account_url: str,
    pat_token: str,
    question: str,
    semantic_view: str = "ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.SV_PROGRAM_ASSESSMENT_INSIGHTS",
):
    resp = requests.post(
        f"{account_url}/api/v2/cortex/analyst/message",
        headers={
            "Authorization": f"Bearer {pat_token}",
            "Content-Type": "application/json",
        },
        json={
            "messages": [{"role": "user", "content": [{"type": "text", "text": question}]}],
            "semantic_view": semantic_view,
            "stream": False,
        },
        timeout=120,
    )
    resp.raise_for_status()
    payload = resp.json()

    sql_stmt = None
    for block in payload.get("message", {}).get("content", []):
        if block.get("type") == "sql":
            sql_stmt = block.get("statement")

    if not sql_stmt:
        return payload, None

    # Validate / run only after reviewing or policy-checking the generated SQL
    rows = session.sql(sql_stmt).collect()
    return payload, rows

```

### Operational Notes

* **Streaming events:** When `"stream": true`, the endpoint emits SSE events (`status`, `message.content.delta`, `warnings`, `response_metadata`, `done`, and `error`).
* **Model & region routing:** If your deployment region lacks a requested model, check `CORTEX_ENABLED_CROSS_REGION` and residency rules before enabling cross-region inference.
* **Accuracy hygiene:** Prioritize clear column/metric descriptions and join relationships in the semantic view before relying on verified queries as a patch.

## Cortex Agent

A **Cortex Agent** is a schema-level Snowflake object that bundles orchestration instructions, model settings, and tools—such as Cortex Analyst over a semantic view, Cortex Search, code execution, or custom SQL/UDF tools—into a reusable reasoning loop. Below is a complete example wired to `ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.SV_PROGRAM_ASSESSMENT_INSIGHTS`.

### 1. Required RBAC & Privileges

```sql
USE ROLE ACCOUNTADMIN;

GRANT DATABASE ROLE SNOWFLAKE.CORTEX_AGENT_USER TO ROLE ANALYST_READ_ROLE;
GRANT DATABASE ROLE SNOWFLAKE.CORTEX_ANALYST_USER TO ROLE ANALYST_READ_ROLE;

GRANT USAGE ON DATABASE ELS_SOURCE_SYSTEMS_DB_DEV TO ROLE ANALYST_READ_ROLE;
GRANT USAGE ON SCHEMA ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO TO ROLE ANALYST_READ_ROLE;
GRANT CREATE AGENT ON SCHEMA ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO TO ROLE DATA_ENGINEER_ROLE;
GRANT USAGE ON WAREHOUSE COMPUTE_WH TO ROLE ANALYST_READ_ROLE;
GRANT SELECT ON SEMANTIC VIEW ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.SV_PROGRAM_ASSESSMENT_INSIGHTS
    TO ROLE ANALYST_READ_ROLE;

```

### 2. Create the Cortex Agent Object (`CREATE OR REPLACE AGENT`)

The `FROM SPECIFICATION` JSON payload mirrors the Cortex Agents REST API schema (`models`, `instructions`, `orchestration`, `tools`, and `tool_resources`).

```sql
CREATE OR REPLACE AGENT ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.AGENT_PROGRAM_ASSESSMENT
    COMMENT = 'Governed Cortex Agent for ELS assessment metrics and insights'
    PROFILE = '{"display_name": "ELS Assessment Agent"}'
    FROM SPECIFICATION $$
{
  "models": {
    "orchestration": "claude-4-sonnet"
  },
  "instructions": {
    "response": "Be concise, cite metric names, and highlight anomalies in exam volume or scores.",
    "orchestration": "Use the semantic_analyst tool for structured counts, averages, and date rollups over SV_PROGRAM_ASSESSMENT_INSIGHTS.",
    "sample_questions": [
      {
        "question": "What are the top 5 programs by total attempts in 2026?"
      }
    ]
  },
  "tools": [
    {
      "tool_spec": {
        "type": "cortex_analyst_text_to_sql",
        "name": "semantic_analyst",
        "description": "Query structured test-taking metrics from the governed semantic view."
      }
    }
  ],
  "tool_resources": {
    "semantic_analyst": {
      "semantic_view": "ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.SV_PROGRAM_ASSESSMENT_INSIGHTS",
      "execution_environment": {
        "type": "warehouse",
        "warehouse": "COMPUTE_WH"
      }
    }
  }
}
$$;

```

### 3. Invoke the Agent via REST API (SSE Streaming)

Client applications call the agent's `:run` endpoint with `Accept: text/event-stream` to stream reasoning steps, tool calls, charts, and final text.

```bash
curl -N -X POST \
  "https://<YOUR_ACCOUNT>.snowflakecomputing.com/api/v2/databases/ELS_SOURCE_SYSTEMS_DB_DEV/schemas/DWHHESI_1_DBO/agents/AGENT_PROGRAM_ASSESSMENT:run" \
  -H "Authorization: Bearer $SNOWFLAKE_PAT" \
  -H "Accept: text/event-stream" \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [
      {
        "role": "user",
        "content": [
          {
            "type": "text",
            "text": "Compare average scores and total attempts by program for Q1 2026."
          }
        ]
      }
    ],
    "tool_choice": { "type": "auto" }
  }'

```

### 4. Inspect & Grant Access

```sql
SHOW AGENTS IN SCHEMA ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO;

GRANT USAGE ON AGENT ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.AGENT_PROGRAM_ASSESSMENT
    TO ROLE ANALYST_READ_ROLE;

```

### Operational Notes

* **Key matching:** Every entry in `tool_resources` must match the corresponding tool `name` in `tools`, and its `semantic_view` / search resource path must be fully qualified.
* **Permissions & budgets:** Tool execution respects the request's Snowflake RBAC context and configured warehouse, and long-running REST calls can hit a 15-minute timeout.
* **Schema verification:** Confirm your account's exact `CREATE AGENT` / `tool_resources` syntax and enabled cross-region inference settings before promoting to shared environments.

## Semantic View

A Snowflake **Semantic View** is a schema-level metadata object that centralizes logical tables, relationships, facts, dimensions, metrics, and AI guidance (such as synonyms and verified queries) for BI and Cortex Analyst / Cortex Agents. Below is a complete example adapted to `ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO` using `FACTTESTTAKINGEDITION`, `DIMPROGRAM`, and `DIMDELIVERY`.

### 1. Create the Semantic View (`CREATE OR REPLACE SEMANTIC VIEW`)

```sql
CREATE OR REPLACE SEMANTIC VIEW ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.SV_PROGRAM_ASSESSMENT_INSIGHTS
    TABLES (
        FACT_ATTEMPTS AS ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.FACTTESTTAKINGEDITION
            PRIMARY KEY (TESTTAKERKEY)
            WITH SYNONYMS ('attempts', 'test takings')
            COMMENT = 'Fact table of candidate test-taking editions',
        DIM_PROGRAM AS ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.DIMPROGRAM
            PRIMARY KEY (PROGRAMKEY)
            WITH SYNONYMS ('programs', 'academic programs')
            COMMENT = 'Program dimension',
        DIM_DELIVERY AS ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.DIMDELIVERY
            PRIMARY KEY (DELIVERYKEY)
            WITH SYNONYMS ('deliveries', 'exam windows')
            COMMENT = 'Delivery dimension'
    )
    RELATIONSHIPS (
        FACT_TO_PROGRAM AS
            FACT_ATTEMPTS (PROGRAMKEY) REFERENCES DIM_PROGRAM (PROGRAMKEY),
        FACT_TO_DELIVERY AS
            FACT_ATTEMPTS (DELIVERYKEY) REFERENCES DIM_DELIVERY (DELIVERYKEY)
    )
    FACTS (
        FACT_ATTEMPTS.RAW_SCORE AS FACT_ATTEMPTS.SCORE
            COMMENT = 'Row-level exam score before aggregation'
    )
    DIMENSIONS (
        DIM_PROGRAM.PROGRAM_KEY AS DIM_PROGRAM.PROGRAMKEY
            WITH SYNONYMS ('program id'),
        DIM_PROGRAM.PROGRAM_NAME AS DIM_PROGRAM.PROGRAMNAME
            WITH SYNONYMS ('program', 'course name'),
        DIM_DELIVERY.DELIVERY_KEY AS DIM_DELIVERY.DELIVERYKEY,
        FACT_ATTEMPTS.TEST_DATE AS FACT_ATTEMPTS.TESTDATE
            WITH SYNONYMS ('exam date', 'attempt date')
    )
    METRICS (
        FACT_ATTEMPTS.TOTAL_ATTEMPTS AS COUNT(FACT_ATTEMPTS.TESTTAKERKEY)
            WITH SYNONYMS ('attempt count', 'candidate volume')
            COMMENT = 'Total test-taking records',
        FACT_ATTEMPTS.AVG_SCORE AS AVG(FACT_ATTEMPTS.SCORE)
            WITH SYNONYMS ('mean score', 'average exam score')
            COMMENT = 'Average score across attempts'
    )
    AI_SQL_GENERATION 'Exclude EXAMKEY = -1 when reporting official assessment outcomes unless explicitly requested.'
    COMMENT = 'Governed semantic layer for ELS program assessment reporting';

```

### 2. Query the Semantic View

#### A. Standard SQL with `AGG()` (GA March 2026)

```sql
SELECT
    PROGRAM_NAME,
    TEST_DATE,
    AGG(TOTAL_ATTEMPTS) AS TOTAL_ATTEMPTS,
    AGG(AVG_SCORE)      AS AVG_SCORE
FROM ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.SV_PROGRAM_ASSESSMENT_INSIGHTS
WHERE TEST_DATE >= DATE '2026-01-01'
GROUP BY
    PROGRAM_NAME,
    TEST_DATE
ORDER BY
    TOTAL_ATTEMPTS DESC;

```

#### B. `SEMANTIC_VIEW()` Clause Query

```sql
SELECT *
FROM SEMANTIC_VIEW(
    ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.SV_PROGRAM_ASSESSMENT_INSIGHTS
    DIMENSIONS PROGRAM_NAME, TEST_DATE
    METRICS TOTAL_ATTEMPTS, AVG_SCORE
);

```

### 3. Governance & Inspection Helpers

```sql
SHOW SEMANTIC VIEWS IN SCHEMA ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO;

-- Check valid dimensions for a given metric
SHOW SEMANTIC DIMENSIONS FOR METRIC
    ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.SV_PROGRAM_ASSESSMENT_INSIGHTS.AVG_SCORE;

-- Grant read access to BI/analyst roles
GRANT SELECT ON SEMANTIC VIEW ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.SV_PROGRAM_ASSESSMENT_INSIGHTS
    TO ROLE ANALYST_READ_ROLE;

```

### Operational Notes

* **Clause order & keys:** Snowflake enforces `CREATE SEMANTIC VIEW` clause ordering (with `FACTS` before `DIMENSIONS`), and relationships reference declared logical primary keys—validate the DDL on your actual `FACTTESTTAKINGEDITION` / `DIMPROGRAM` / `DIMDELIVERY` column names before deploying.
* **Query constraints:** Standard `AGG()` queries do not allow joins, window functions, `QUALIFY`, or `PIVOT` in the same statement, and `SEMANTIC_VIEW()` queries cannot mix `FACTS` and `METRICS` in the same clause.
* **AI & RBAC:** Keep views focused by domain (Snowflake recommends under ~10 tables per semantic view), and remember that Cortex Agents read the semantic view definition to generate SQL against the underlying tables—so verify both semantic view grants and base-table access for your execution path.

## Streams

Here is a Snowflake SQL example for **Streams** (CDC tracking on a table, checking staleness/metadata, consuming deltas inside a transaction, and covering `APPEND_ONLY` / insert-only / view streams), adapted to `ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO`.

### 1. Create Source Tables & Stream Types

```sql
CREATE OR REPLACE TABLE ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.SRC_ASSESSMENT_EVENTS (
    EVENT_ID       NUMBER(38,0),
    PROGRAMKEY     NUMBER(38,0),
    DELIVERYKEY    NUMBER(38,0),
    SCORE          NUMBER(10,2),
    UPDATED_AT     TIMESTAMP_NTZ
);

-- Standard stream: captures INSERT, UPDATE, and DELETE changes
CREATE OR REPLACE STREAM ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.STM_ASSESSMENT_EVENTS
    ON TABLE ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.SRC_ASSESSMENT_EVENTS;

-- Append-only stream: captures only INSERT rows (ignores updates/deletes)
CREATE OR REPLACE STREAM ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.STM_ASSESSMENT_EVENTS_APPEND
    ON TABLE ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.SRC_ASSESSMENT_EVENTS
    APPEND_ONLY = TRUE;

```

### 2. Trigger DML & Inspect Stream Metadata

```sql
-- Initial insert
INSERT INTO ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.SRC_ASSESSMENT_EVENTS
VALUES
    (1, 101, 5001, 88.50, '2026-12-25 08:00:00'),
    (2, 101, 5002, 74.00, '2026-12-25 08:05:00');

-- Update + delete
UPDATE ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.SRC_ASSESSMENT_EVENTS
SET SCORE = 91.00,
    UPDATED_AT = '2026-12-25 08:10:00'
WHERE EVENT_ID = 1;

DELETE FROM ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.SRC_ASSESSMENT_EVENTS
WHERE EVENT_ID = 2;

-- Check stream metadata (SYSTEM$STREAM_HAS_DATA is fast for task predicates)
SELECT SYSTEM$STREAM_HAS_DATA(
    'ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.STM_ASSESSMENT_EVENTS'
) AS HAS_PENDING_CHANGES;

SHOW STREAMS LIKE 'STM_ASSESSMENT_EVENTS%'
    IN SCHEMA ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO;

SELECT
    "name"        AS STREAM_NAME,
    "table_name"  AS TRACKED_OBJECT,
    "mode"        AS STREAM_MODE,
    "stale"       AS IS_STALE,
    "stale_after" AS STALE_AFTER
FROM TABLE(RESULT_SCAN(LAST_QUERY_ID()));

```

### 3. Preview Stream Rows & Consume Atomically via `MERGE`

```sql
-- Preview delta rows (METADATA$ACTION, METADATA$ISUPDATE, METADATA$ROW_ID)
SELECT
    EVENT_ID,
    PROGRAMKEY,
    DELIVERYKEY,
    SCORE,
    UPDATED_AT,
    METADATA$ACTION,
    METADATA$ISUPDATE,
    METADATA$ROW_ID
FROM ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.STM_ASSESSMENT_EVENTS
ORDER BY EVENT_ID, METADATA$ACTION;

-- Consume changes inside an explicit transaction so the offset advances atomically
BEGIN TRANSACTION;

MERGE INTO ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.FACTTESTTAKINGEDITION AS TGT
USING (
    SELECT
        EVENT_ID,
        PROGRAMKEY,
        DELIVERYKEY,
        SCORE,
        METADATA$ACTION,
        METADATA$ISUPDATE
    FROM ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.STM_ASSESSMENT_EVENTS
    QUALIFY ROW_NUMBER() OVER (
        PARTITION BY EVENT_ID
        ORDER BY CASE WHEN METADATA$ACTION = 'INSERT' THEN 1 ELSE 0 END DESC
    ) = 1
) AS SRC
ON TGT.TESTTAKERKEY = SRC.EVENT_ID
WHEN MATCHED AND SRC.METADATA$ACTION = 'INSERT' THEN UPDATE SET
    TGT.PROGRAMKEY  = SRC.PROGRAMKEY,
    TGT.DELIVERYKEY = SRC.DELIVERYKEY,
    TGT.SCORE       = SRC.SCORE
WHEN NOT MATCHED AND SRC.METADATA$ACTION = 'INSERT' THEN INSERT (
    TESTTAKERKEY,
    PROGRAMKEY,
    DELIVERYKEY,
    SCORE
)
VALUES (
    SRC.EVENT_ID,
    SRC.PROGRAMKEY,
    SRC.DELIVERYKEY,
    SRC.SCORE
);

COMMIT;

-- Confirm stream offset is now empty
SELECT SYSTEM$STREAM_HAS_DATA(
    'ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.STM_ASSESSMENT_EVENTS'
) AS REMAINING_CHANGES;

```

### 4. Task-Driven Incremental Consumption Pattern

```sql
CREATE OR REPLACE TASK ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.TSK_CONSUME_ASSESSMENT_STREAM
    WAREHOUSE = COMPUTE_WH
    SCHEDULE = '5 MINUTE'
    WHEN SYSTEM$STREAM_HAS_DATA('ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.STM_ASSESSMENT_EVENTS')
AS
    MERGE INTO ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.FACTTESTTAKINGEDITION AS TGT
    USING (
        SELECT
            EVENT_ID,
            PROGRAMKEY,
            DELIVERYKEY,
            SCORE,
            METADATA$ACTION
        FROM ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.STM_ASSESSMENT_EVENTS
        WHERE METADATA$ACTION = 'INSERT'
    ) AS SRC
    ON TGT.TESTTAKERKEY = SRC.EVENT_ID
    WHEN NOT MATCHED THEN INSERT (
        TESTTAKERKEY,
        PROGRAMKEY,
        DELIVERYKEY,
        SCORE
    )
    VALUES (
        SRC.EVENT_ID,
        SRC.PROGRAMKEY,
        SRC.DELIVERYKEY,
        SRC.SCORE
    );

```

### Operational Notes

* **Offset advancement:** A stream's offset only advances when its rows are consumed inside a **committed DML transaction** (`INSERT`, `UPDATE`, `DELETE`, `MERGE`, or `COPY INTO`); a standalone `SELECT` leaves the delta unread.
* **Staleness prevention:** If a stream is not consumed before `MAX_DATA_EXTENSION_TIME_IN_DAYS` / retention expires, it becomes `STALE = TRUE` and must be recreated (or `ALTER TABLE ... SET MAX_DATA_EXTENSION_TIME_IN_DAYS` adjusted proactively).
* **Rename & swap behavior:** `ALTER TABLE ... RENAME TO` preserves the stream, whereas `CREATE OR REPLACE TABLE` severs lineage; re-verify stream state after any `SWAP WITH` cutover.

## Change Tracking

Here is a Snowflake SQL example for **Change Tracking** (`CHANGE_TRACKING = TRUE` and the `CHANGES (INFORMATION => ...)` clause), adapted to `ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO`.

### 1. Enable Change Tracking on a Table

Change tracking is a table-level property that enables Snowflake to record DML history for a specified window (up to the table's Time Travel retention period) without requiring you to pre-create a stream first.

```sql
CREATE OR REPLACE TABLE ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.ASSESSMENT_CANDIDATES (
    CANDIDATE_ID  NUMBER(38,0),
    PROGRAMKEY    NUMBER(38,0),
    STATUS        VARCHAR(50),
    UPDATED_AT    TIMESTAMP_NTZ
)
CHANGE_TRACKING = TRUE;

-- Or enable it on an existing table
ALTER TABLE ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.FACTTESTTAKINGEDITION
    SET CHANGE_TRACKING = TRUE;

```

### 2. Capture a Baseline Timestamp & Perform DML Changes

```sql
-- Record a baseline timestamp (or capture CURRENT_TIMESTAMP() in your orchestrator)
SET BASELINE_TS = (SELECT CURRENT_TIMESTAMP());

INSERT INTO ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.ASSESSMENT_CANDIDATES
VALUES
    (9001, 101, 'REGISTERED', '2026-12-25 06:00:00'),
    (9002, 101, 'REGISTERED', '2026-12-25 06:05:00');

-- Wait/commit a second checkpoint
SET MID_TS = (SELECT CURRENT_TIMESTAMP());

UPDATE ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.ASSESSMENT_CANDIDATES
SET STATUS = 'COMPLETED',
    UPDATED_AT = '2026-12-25 06:15:00'
WHERE CANDIDATE_ID = 9001;

DELETE FROM ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.ASSESSMENT_CANDIDATES
WHERE CANDIDATE_ID = 9002;

```

### 3. Query Changes with `CHANGES (INFORMATION => ...)`

#### A. Append-Only Changes (`INFORMATION => APPEND_ONLY`)

Returns only inserted rows since the specified point in time:

```sql
SELECT
    CANDIDATE_ID,
    PROGRAMKEY,
    STATUS,
    METADATA$ACTION,
    METADATA$ISUPDATE,
    METADATA$ROW_ID
FROM ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.ASSESSMENT_CANDIDATES
CHANGES (INFORMATION => APPEND_ONLY)
AT (TIMESTAMP => $BASELINE_TS)
ORDER BY CANDIDATE_ID;

```

#### B. Full Change Delta (`INFORMATION => DEFAULT`)

Returns net inserts, updates (split into `DELETE` + `INSERT` pairs when applicable), and deletes between two timestamps:

```sql
SELECT
    CANDIDATE_ID,
    PROGRAMKEY,
    STATUS,
    UPDATED_AT,
    METADATA$ACTION,
    METADATA$ISUPDATE,
    METADATA$ROW_ID
FROM ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.ASSESSMENT_CANDIDATES
CHANGES (INFORMATION => DEFAULT)
AT (TIMESTAMP => $BASELINE_TS)
END (TIMESTAMP => CURRENT_TIMESTAMP())
ORDER BY CANDIDATE_ID, METADATA$ACTION;

```

### 4. Incremental `MERGE` Using Change Tracking (Stateless Window)

```sql
MERGE INTO ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.FACTTESTTAKINGEDITION AS TGT
USING (
    SELECT
        CANDIDATE_ID,
        PROGRAMKEY,
        STATUS,
        METADATA$ACTION
    FROM ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.ASSESSMENT_CANDIDATES
    CHANGES (INFORMATION => DEFAULT)
    AT (TIMESTAMP => $MID_TS)
    END (TIMESTAMP => CURRENT_TIMESTAMP())
    WHERE METADATA$ACTION IN ('INSERT', 'UPDATE')
    QUALIFY ROW_NUMBER() OVER (
        PARTITION BY CANDIDATE_ID
        ORDER BY METADATA$ACTION DESC
    ) = 1
) AS SRC
ON TGT.TESTTAKERKEY = SRC.CANDIDATE_ID
WHEN MATCHED THEN UPDATE SET
    TGT.PROGRAMKEY = SRC.PROGRAMKEY
WHEN NOT MATCHED THEN INSERT (
    TESTTAKERKEY,
    PROGRAMKEY
)
VALUES (
    SRC.CANDIDATE_ID,
    SRC.PROGRAMKEY
);

```

### 5. Check Whether Change Tracking Is Enabled

```sql
SHOW TABLES LIKE 'ASSESSMENT_CANDIDATES'
    IN SCHEMA ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO;

SELECT
    "name"             AS TABLE_NAME,
    "change_tracking"  AS CHANGE_TRACKING_STATUS,
    "retention_time"   AS TIME_TRAVEL_DAYS
FROM TABLE(RESULT_SCAN(LAST_QUERY_ID()));

```

### Operational Notes

* **Streams vs. `CHANGES`:** A `STREAM` tracks a stateful consumer offset that advances only when consumed inside a DML transaction; `CHANGES (INFORMATION => ...)` lets multiple consumers or backfill jobs query arbitrary `[AT, END)` windows without advancing a shared cursor.
* **Retention bound:** You cannot query `CHANGES` older than the table's Time Travel retention period, and `ALTER TABLE ... RENAME TO` preserves the table's `CHANGE_TRACKING` property.
* **Cloning caveat:** Zero-copy cloning a table with `CHANGE_TRACKING = TRUE` does not automatically carry over active stream offsets, so re-verify downstream CDC jobs after cutovers.

## AI / ML workflows

Here is a Snowflake SQL example for **AI / ML workflows** built on `ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.FACTTESTTAKINGEDITION`, covering two practical patterns:

1. **Cortex LLM / AI SQL** (summarizing or classifying assessment feedback/notes using `AI_COMPLETE` / `SNOWFLAKE.CORTEX.COMPLETE`—with a note on current function naming).
2. **ML Feature Engineering & Snowpark ML** (building a point-in-time feature view and training/scoring a readiness model).

---

### 1. Feature Engineering View for ML & Anomaly Detection

Keep all identifiers uppercase and unquoted, and isolate training/scoring keys cleanly:

```sql
CREATE OR REPLACE VIEW ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.VW_TESTTAKING_AI_FEATURES AS
SELECT
    STUDENTKEY,
    PROGRAMKEY,
    EDITIONKEY,
    DELIVERYKEY,
    TESTTAKERKEY,
    TESTDATE,
    SCORE,
    AVG(SCORE) OVER (
        PARTITION BY PROGRAMKEY, EDITIONKEY
    ) AS EDITION_AVG_SCORE,
    SCORE - AVG(SCORE) OVER (
        PARTITION BY PROGRAMKEY, EDITIONKEY
    ) AS SCORE_DIFF_FROM_EDITION_AVG,
    PERCENT_RANK() OVER (
        PARTITION BY PROGRAMKEY, EDITIONKEY
        ORDER BY SCORE
    ) AS SCORE_PERCENTILE_IN_EDITION
FROM ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.FACTTESTTAKINGEDITION
WHERE EXAMKEY <> -1
  AND SCORE IS NOT NULL;

```

---

### 2. AI Text Enrichment (Cortex LLM Pattern)

If you join `FACTTESTTAKINGEDITION` to an item/proctor/candidate remarks table (or have a notes column), you can run structured classification/tagging in SQL:

```sql
-- Example: Classify candidate attempt risk tiers using Snowflake Cortex LLM functions
-- (Verify exact AI_COMPLETE / SNOWFLAKE.CORTEX.COMPLETE availability & model names in your region)
WITH SCORED_ATTEMPTS AS (
    SELECT
        F.STUDENTKEY,
        F.PROGRAMKEY,
        F.DELIVERYKEY,
        F.SCORE,
        F.SCORE_PERCENTILE_IN_EDITION,
        CASE
            WHEN F.SCORE_PERCENTILE_IN_EDITION < 0.15 THEN 'HIGH_REMEDIATION_RISK'
            WHEN F.SCORE_PERCENTILE_IN_EDITION < 0.50 THEN 'MODERATE_RISK'
            ELSE 'ON_TRACK'
        END AS RISK_TIER
    FROM ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.VW_TESTTAKING_AI_FEATURES AS F
    WHERE F.TESTDATE >= DATEADD('day', -90, CURRENT_DATE())
)
SELECT
    PROGRAMKEY,
    RISK_TIER,
    COUNT(*) AS ATTEMPT_CNT,
    ROUND(AVG(SCORE), 2) AS AVG_SCORE,
    SNOWFLAKE.CORTEX.COMPLETE(
        'mistral-large',
        CONCAT(
            'Summarize this cohort risk bucket in one sentence for an academic advisor: ',
            'PROGRAMKEY=', PROGRAMKEY::VARCHAR,
            ', RISK_TIER=', RISK_TIER,
            ', ATTEMPTS=', COUNT(*)::VARCHAR,
            ', AVG_SCORE=', ROUND(AVG(SCORE), 2)::VARCHAR
        )
    ) AS ADVISOR_BRIEF
FROM SCORED_ATTEMPTS
GROUP BY PROGRAMKEY, RISK_TIER;

```

---

### 3. Snowpark Python ML Scoring Pipeline (Feature Table -> Prediction Table)

```python
from snowflake.snowpark import Session
from snowflake.snowpark.functions import col

session = Session.builder.configs({
    "account": "<YOUR_ACCOUNT>",
    "user": "<YOUR_USER>",
    "role": "<YOUR_ROLE>",
    "warehouse": "COMPUTE_WH",
    "database": "ELS_SOURCE_SYSTEMS_DB_DEV",
    "schema": "DWHHESI_1_DBO",
}).create()

# 1. Load engineered features (lazy DataFrame)
features_df = session.table(
    "ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.VW_TESTTAKING_AI_FEATURES"
).filter(col("TESTDATE") >= "2026-01-01")

# 2. Example: materialize a deterministic AI scoring snapshot
# (In production, load a registered model from the Snowflake Model Registry and call model.run())
scored_df = features_df.with_column(
    "PASS_LIKELIHOOD_PROXY",
    col("SCORE_PERCENTILE_IN_EDITION")
)

scored_df.write.mode("overwrite").save_as_table(
    "ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.AI_TESTTAKING_SCORES"
)

```

---

### Operational Notes for AED & Governance

* **PII before AI calls:** Never pass raw student names, emails, or SSNs into LLM prompts; join only on surrogate keys (`PROGRAMKEY`, `DELIVERYKEY`) or tokenized identifiers.
* **Cost & latency:** Gate LLM calls with `WHERE` date filters and `GROUP BY` rollups (as above) rather than row-by-row prompts over multi-hundred-million-row fact tables.
* **Reproducibility:** Persist feature snapshots or use a Snowflake Feature Store / Model Registry version so offline training and batch inference stay aligned.

## Time Travel

### Recovery SQL Examples

#### 1. Single-Table Recovery (Preferred for Targeted Truncates)

```sql
-- 1. Confirm the accidental TRUNCATE query_id
SELECT QUERY_ID, QUERY_TEXT, START_TIME, END_TIME
FROM TABLE(INFORMATION_SCHEMA.QUERY_HISTORY_BY_SESSION())
WHERE QUERY_TEXT ILIKE '%TRUNCATE%'
ORDER BY START_TIME DESC
LIMIT 10;

-- 2. Clone the table as it existed right before the TRUNCATE
CREATE OR REPLACE TABLE ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.FACTTESTTAKINGEDITION_REC
    CLONE ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.FACTTESTTAKINGEDITION
    BEFORE (STATEMENT => '<TRUNCATE_QUERY_ID>');

-- 3. Verify row count before restoring
SELECT COUNT(*) AS RECOVERED_ROWS
FROM ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.FACTTESTTAKINGEDITION_REC;

-- 4. Restore (swap if no new inserts need to be kept)
ALTER TABLE ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.FACTTESTTAKINGEDITION_REC
    SWAP WITH ELS_SOURCE_SYSTEMS_DB_DEV.DWHHESI_1_DBO.FACTTESTTAKINGEDITION;

```

#### 2. Database-Level Clone Fallback (If Multiple Tables Were Hit)

```sql
-- Clone the database before the statement; add IGNORE TABLES WITH INSUFFICIENT DATA RETENTION
-- if any child table has a shorter retention window than the target point in time.
CREATE DATABASE ELS_SOURCE_SYSTEMS_DB_DEV_RECOVERY
    CLONE ELS_SOURCE_SYSTEMS_DB_DEV
    BEFORE (STATEMENT => '<TRUNCATE_QUERY_ID>')
    IGNORE TABLES WITH INSUFFICIENT DATA RETENTION;

```

### When Time Travel Is Not Enough

* **Expired Time Travel on permanent tables:** Historical data may be in the 7-day Fail-safe window, where recovery is best-effort and requires opening a case with Snowflake Support.
* **Re-ingestion from stages:** If a staging table was truncated and outside Time Travel, reload from external/internal stages (or reset Snowpipe metadata with `CREATE OR REPLACE PIPE` + `REFRESH` if re-ingesting the same files).