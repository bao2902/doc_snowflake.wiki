
# Concepts

## Snowpark Container Services (SPCS)

Snowpark Container Services (SPCS) is a fully managed container execution environment embedded directly within Snowflake. It allows you to run custom containerized workloads—including complex Python applications, custom AI/ML models, Streamlit apps, long-running web services, and data pipelines—without extracting data outside Snowflake's security perimeter.
* Unlike traditional virtual warehouses that only run standard SQL and lightweight Python scripts, SPCS provides access to full containerized infrastructure (similar to Docker/Kubernetes) powered by customizable Compute Pools.

## SYSTEM_COMPUTE_POOL_CPU

SYSTEM_COMPUTE_POOL_CPU is a default, system-managed hardware resource pool provided by Snowflake to run containerized workloads within Snowpark Container Services (SPCS).
* Instead of requiring you to define, configure, and maintain custom cloud infrastructure, Snowflake provisions this system pool out-of-the-box so you can instantly execute Python scripts, notebooks, Streamlit apps, and custom container services.

## SNOWFLAKE.SNOWPARK.PYPI_SHARED_REPOSITORY

SNOWFLAKE.SNOWPARK.PYPI_SHARED_REPOSITORY is a built-in, Snowflake-managed artifact repository that acts as a secure, pre-configured channel for downloading Python packages from PyPI (Python Package Index) directly into your Snowpark Container Services environment.

## Task

Task is a native orchestration object that allows you to schedule and execute single SQL statements, call Stored Procedures (including Snowpark Python procedures), or construct complex multi-step data pipelines directly inside Snowflake without requiring external orchestrators like Airflow or Cron.

# How to run Python file in Snowflake

## Option 1: Run Python file

### Create Snowpark Container Service

* Service name: BAO2902_SERVICE_1
* Artifact repositories: SNOWFLAKE.SNOWPARK.PYPI_SHARED_REPOSITORY
* Enable distributed compute: Enabled
* Compute type: CPU
* Python version: Python 3.12
* Runtime version: v2.10
* Compute pool: SYSTEM_COMPUTE_POOL_CPU
* Idle timeout: 24 hours

### Create Python file

snow://workspace/USER$BAO2902.PUBLIC.DEFAULT$/versions/head/Python/Python_2.py
* Python\Python_2.py

### Connect Snowpark Container Service and run Python file

<img alt="image" src="https://github.com/user-attachments/assets/1c6711c6-e1fb-4b41-96ea-9cf0a365a8ca" />

## Option 2: Run Python procedure

### Create Python procedure

SQL\REFRESH_DELIVERY_METRICS_PROC.sql

### Create, enable, show, and run task

> CREATE OR REPLACE TASK ELS_SOURCE_SYSTEMS_DB_DEV.SRC_NHE_INSIGHTS.SCHEDULED_REFRESH_DELIVERY_METRICS
>   WAREHOUSE = COMPUTE_WH
>   SCHEDULE = 'USING CRON 0 6 * * * UTC'  -- Runs daily at 6:00 AM UTC
> AS
>   CALL ELS_SOURCE_SYSTEMS_DB_DEV.SRC_NHE_INSIGHTS.REFRESH_DELIVERY_METRICS_PROC();

-- Enable the task (tasks are created in SUSPENDED state by default)
> ALTER TASK ELS_SOURCE_SYSTEMS_DB_DEV.SRC_NHE_INSIGHTS.SCHEDULED_REFRESH_DELIVERY_METRICS RESUME;

-- List all tasks in the current database/schema context
> SHOW TASKS;

-- Filter for a specific task
> SHOW TASKS LIKE 'SCHEDULED_REFRESH_DELIVERY_METRICS';

-- Run task
> EXECUTE TASK ELS_SOURCE_SYSTEMS_DB_DEV.SRC_NHE_INSIGHTS.SCHEDULED_REFRESH_DELIVERY_METRICS;

-- Task history
> SELECT 
>     NAME AS TASK_NAME,
>     STATE,
>     ERROR_CODE,
>     ERROR_MESSAGE,
>     SCHEDULED_TIME,
>     QUERY_START_TIME,
>     COMPLETED_TIME,
>     DATEDIFF('second', QUERY_START_TIME, COMPLETED_TIME) AS DURATION_SECONDS
> FROM TABLE(INFORMATION_SCHEMA.TASK_HISTORY(
>     TASK_NAME => 'SCHEDULED_REFRESH_DELIVERY_METRICS',
>     SCHEDULED_TIME_RANGE_START => DATEADD('hour', -1, CURRENT_TIMESTAMP())
> ))
> ORDER BY SCHEDULED_TIME DESC;




