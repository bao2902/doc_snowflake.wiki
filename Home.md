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