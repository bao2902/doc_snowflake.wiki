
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