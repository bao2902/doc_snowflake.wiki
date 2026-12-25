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