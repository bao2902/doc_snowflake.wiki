# Architecture

<img alt="image" src="https://github.com/user-attachments/assets/94dee021-fa7c-4062-866c-0fd6db748c22" />

# Concepts

## Storage Integration, External Stage, and External Volume

External Volume in Snowflake is a top-level database object that defines the storage connection, credentials, and locations for Apache Iceberg tables stored outside of Snowflake's internal storage (e.g., in your own AWS S3, Azure Blob Storage, or Google Cloud Storage account).
* While standard Storage Integrations and Stages are used to read and unload flat files (CSV, Parquet, JSON), an External Volume is specifically designed to handle the complex read and write operations required by the Apache Iceberg format.

<img alt="image" src="https://github.com/user-attachments/assets/560985e5-0e7a-4524-8ffa-a7215e8884b7" />

## Iceberg table

Iceberg table is an open-source, high-performance table format for massive analytic datasets stored in cloud storage (such as AWS S3, Azure Blob Storage, or Google Cloud Storage).
* In a Snowflake context, an Iceberg table allows you to store data directly in your own cloud storage in an open format while using Snowflake's query engine to run high-speed SQL analytics and full DML operations (SELECT, INSERT, UPDATE, DELETE, MERGE).

## Shared Access Signature (SAS) token

Shared Access Signature (SAS) token is a signed URI string that provides delegated, time-bound, and fine-grained access to Azure Storage resources (such as Blob containers or files) without exposing your storage account's primary master access key.
* It works like a temporary digital keycard: you decide exactly what the token can access, what actions it can perform, and when it expires.

## Stage

Stage is a location in cloud storage used to hold data files so they can be loaded into Snowflake tables (via COPY INTO) or queried directly in place using SQL.
* Think of a stage as an intentional landing zone or pointer between your raw files (CSV, Parquet, JSON, ORC, Avro) and Snowflake's internal database engine.

# Use Snowflake to query AWS S3

## Prerequisites

**Create Parquet file in AWS S3**

* s3://bucket29022902/fivetran/snowflake/DIMDELIVERY_DBT_FIVETRAN_DATASET_09-28-26_full.parquet

## Create Parquet file format

> CREATE OR REPLACE FILE FORMAT my_parquet_format
>     TYPE = 'PARQUET';

## Create S3 stage

> CREATE OR REPLACE STAGE s3_fivetran_stage
>     URL = 's3://bucket29022902/fivetran/snowflake/'
>     CREDENTIALS = (
>         AWS_KEY_ID = '•••••••••••••••'
>         AWS_SECRET_KEY = '•••••••••••••••'
>     )
>     FILE_FORMAT = my_parquet_format;

## Query S3 stage

> SELECT 
>     :DELIVERY_KEY::INT            AS delivery_key,
>     :DESCRIPTION::STRING          AS description,
>     :NEW_DESCRIPTION::STRING      AS new_description,
>     :PKG_EXECUTION_KEY::INT       AS pkg_execution_key,
>     :SESSION_ID::INT              AS session_id,
>     :unique_id::STRING            AS unique_id
> FROM @s3_fivetran_stage/DIMDELIVERY_DBT_FIVETRAN_DATASET_09-28-26_full.parquet;

<img alt="image" src="https://github.com/user-attachments/assets/ddddd983-2aa0-47d1-9755-0276bf28772d" />

# Use Snowflake to query Azure Storage

## Prerequisites

**Get Azure Tenant ID**

Microsoft Entra ID > Overview > Tenant ID > f6b6df41-b2b5-4a6a-bfb1-9039d4be181c

**Create CSV file in Azure Storage**

https://storageaccount2902.blob.core.windows.net/container2902/Data/titan_Dim_PurchaseOrderStatus.csv

<img alt="image" src="https://github.com/user-attachments/assets/c6f953cf-8798-4051-b0a6-61ff209b506e" />

**Create Shared Access Token**

Azure > Storage accounts > Settings > Shared access tokens
* Signing method: Account key
* Signing key: Key 1
* Permissions: Read, List
* Start and expiry date/time
* Start: 9/30/2026 8:52:04 AM (UTC+07:00) Bangkok, Hanoi, Jakarta
* Expiry: 10/7/2026 5:07:04 PM (UTC+07:00) Bangkok, Hanoi, Jakarta
* Allowed protocols: HTTPS only
* Blob SAS token: sp=rl&st=2026-09-30T01:52:04Z&se=2026-10-07T10:07:04Z&spr=https&sv=2026-02-06&sr=c&sig=bLm6yKD2•••••••••••••••

## Option 1: Query Snowflake Iceberg table

**Create Azure storage integration**

> CREATE OR REPLACE STORAGE INTEGRATION azure_storage_int
>   TYPE = EXTERNAL_STAGE
>   STORAGE_PROVIDER = 'AZURE'
>   ENABLED = TRUE
>   AZURE_TENANT_ID = 'f6b6df41-b2b5-4a6a-bfb1-9039d4be181c'
>   STORAGE_ALLOWED_LOCATIONS = ('azure://storageaccount2902.blob.core.windows.net/container2902/');

> DESC STORAGE INTEGRATION azure_storage_int;

* AZURE_CONSENT_URL: https://login.microsoftonline.com/f6b6df41-b2b5-4a6a-bfb1-9039d4be181c/oauth2/authorize?client_id=c78352d6-8e49-4e94-ba84-a62c7d789a40&response_type=code
* AZURE_MULTI_TENANT_APP_NAME: cbhtmcsnowflakepacint_1790742655007

Open AZURE_CONSENT_URL in a browser to create the Azure Enterprise Application
* Microsoft Entra ID > Enterprise Application > cbhtmcsnowflakepacint

Add the Storage Blob Data Contributor role to the Azure Enterprise Application
* Storage Account > storageaccount2902 > Access Control (IAM) > Role assignments > Add role assignment
* NOTE: storageaccount2902 level, not container2902 level
* Selected role: Storage Blob Data Contributor
* Assign access to: User, group, or service principal
* Members: Select members > cbhtmcsnowflakepacint

**Create Azure external volume**

> CREATE OR REPLACE EXTERNAL VOLUME azure_iceberg_ext_vol
>   STORAGE_LOCATIONS = (
>     (
>       NAME = 'azure-container2902'
>       STORAGE_PROVIDER = 'AZURE'
>       STORAGE_BASE_URL = 'azure://storageaccount2902.blob.core.windows.net/container2902/'
>       AZURE_TENANT_ID = 'f6b6df41-b2b5-4a6a-bfb1-9039d4be181c'
>     )
>   )
>   ALLOW_WRITES = TRUE;

**Create Snowflake Iceberg table**

> CREATE OR REPLACE ICEBERG TABLE dim_purchase_order_status (
>     DimPurchaseOrderStatusSID INT,
>     Code VARCHAR,
>     Description VARCHAR
> )
>   CATALOG = 'SNOWFLAKE'
>   EXTERNAL_VOLUME = 'azure_iceberg_ext_vol'
>   BASE_LOCATION = 'iceberg_data/dim_purchase_order_status'
>   AS
>   SELECT 
>       ::INT     AS DimPurchaseOrderStatusSID,
>       ::VARCHAR AS Code,
>       ::VARCHAR AS Description
>   FROM @my_azure_stage/Data/titan_Dim_PurchaseOrderStatus.csv;

**Query Snowflake Iceberg table**

> SELECT * FROM dim_purchase_order_status;

<img alt="image" src="https://github.com/user-attachments/assets/e298da6e-59c7-470f-8b02-0eabaa9164f0" />

**Insert, update, and delete Iceberg table**

-- Add new purchase order statuses (e.g., Pending and Approved)
> INSERT INTO dim_purchase_order_status (DimPurchaseOrderStatusSID, Code, Description)
> VALUES 
>     (6, '5', 'Pending'),
>     (7, '6', 'Approved');
    
-- Update description for the Error row (SID 5)
> UPDATE dim_purchase_order_status
> SET Description = 'Failed Processing'
> WHERE DimPurchaseOrderStatusSID = 5;

-- Remove the 'Error' status row (SID 5, Code -1)
> DELETE FROM dim_purchase_order_status
> WHERE DimPurchaseOrderStatusSID = 5;

## Option 2: Query Azure Storage directly

**Create CSV file format**

> CREATE OR REPLACE FILE FORMAT csv_azure_format
>     TYPE = 'CSV'
>     FIELD_DELIMITER = ','
>     SKIP_HEADER = 1
>     FIELD_OPTIONALLY_ENCLOSED_BY = '"';

**Create Azure stage**

> CREATE OR REPLACE STAGE my_azure_stage
>     URL = 'azure://storageaccount2902.blob.core.windows.net/container2902/'
>     CREDENTIALS = (AZURE_SAS_TOKEN = 'sp=rl&st=2026-09-30T01:52:04Z&se=2026-10-07T10:07:04Z&spr=https&sv=2026-02-06&sr=c&sig=bLm6yKD2lkAxeC5aFosZyu1aEXWLcOUgxW0OA3QxH%2F0%3D')
>     FILE_FORMAT = csv_azure_format;

**Query Azure stage**

-- Query all columns using positional parameters
> SELECT 
>      AS DimPurchaseOrderStatusSID,
>      AS Code,
>      AS Description
> FROM @my_azure_stage/Data/titan_Dim_PurchaseOrderStatus.csv;

<img alt="image" src="https://github.com/user-attachments/assets/913c1a90-fd8d-4fa6-a9cb-b05cbf0c84cc" />








