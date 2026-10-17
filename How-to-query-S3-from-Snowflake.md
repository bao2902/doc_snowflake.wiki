

# How to query S3 from Snowflake

## Prerequisites

**Create a S3 file**

* s3://bucket29022902/fivetran/snowflake/DIMDELIVERY_DBT_FIVETRAN_DATASET_09-28-26_full.parquet

## Query S3 directly

> CREATE OR REPLACE FILE FORMAT my_parquet_format
>     TYPE = 'PARQUET';

> CREATE OR REPLACE STAGE s3_fivetran_stage
>     URL = 's3://bucket29022902/fivetran/snowflake/'
>     CREDENTIALS = (
>         AWS_KEY_ID = '•••••••••••••••'
>         AWS_SECRET_KEY = '•••••••••••••••'
>     )
>     FILE_FORMAT = my_parquet_format;

> SELECT 
>     :DELIVERY_KEY::INT            AS delivery_key,
>     :DESCRIPTION::STRING          AS description,
>     :NEW_DESCRIPTION::STRING      AS new_description,
>     :PKG_EXECUTION_KEY::INT       AS pkg_execution_key,
>     :SESSION_ID::INT              AS session_id,
>     :unique_id::STRING            AS unique_id
> FROM @s3_fivetran_stage/DIMDELIVERY_DBT_FIVETRAN_DATASET_09-28-26_full.parquet;

<img alt="image" src="https://github.com/user-attachments/assets/ddddd983-2aa0-47d1-9755-0276bf28772d" />







