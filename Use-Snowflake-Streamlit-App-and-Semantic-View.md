# Architecture

<img alt="image" src="https://github.com/user-attachments/assets/47b5b805-c614-4cf9-a305-2a382ec4e76e" />

# Concepts

## Streamlit

Streamlit in Snowflake (SiS) allows you to build, host, and run interactive Python web applications directly inside your Snowflake account—without setting up external servers, managing web hosting, or exposing raw data outside your security perimeter.
* Instead of exporting data to local Python environments or third-party web apps, your Streamlit code runs natively on Snowflake's secure infrastructure.

## Semantic View

Semantic View (or Semantic Model) in Snowflake is a metadata abstraction layer that sits between your raw database tables and end-user consumption tools—such as AI models, BI dashboards, or interactive applications.
* Instead of forcing users or AI agents to write complex SQL, memorize exact table names, or understand manual join logic, a Semantic View translates raw database schema into business-friendly context.

# Use Snowflake Streamlit App to update data in Snowflake table

## Create config.toml

snow://workspace/USER$BAO2902.PUBLIC.DEFAULT$/versions/head/streamlit_app_1/.streamlit/config.toml
* streamlit_app_1\.streamlit\config.toml

**config.toml**

The Streamlit configuration file used for customizing UI themes, layout options, and client settings.
* While pyproject.toml manages Python packages and snowflake.yml configures Snowflake deployment infrastructure, .streamlit/config.toml controls the visual appearance, theme styling, and runtime behavior of the Streamlit frontend interface.

## Create pyproject.toml

snow://workspace/USER$BAO2902.PUBLIC.DEFAULT$/versions/head/streamlit_app_1/pyproject.toml
* streamlit_app_1\pyproject.toml

**pyproject.toml**

The Python project configuration file used to manage dependencies and runtime settings for the app.

## Create snowflake.yml

snow://workspace/USER$BAO2902.PUBLIC.DEFAULT$/versions/head/streamlit_app_1/snowflake.yml
* streamlit_app_1\snowflake.yml

**snowflake.yml**

The manifest file used by the Snowflake CLI (snow) to manage deployment settings.
* While pyproject.toml manages Python package dependencies, snowflake.yml defines the infrastructure, object metadata, and deployment rules for how Snowflake builds and serves the Streamlit app.

## Create streamlit_app.py

snow://workspace/USER$BAO2902.PUBLIC.DEFAULT$/versions/head/streamlit_app_1/streamlit_app.py
* streamlit_app_1\streamlit_app.py

**streamlit_app.py**

The main Python script file executed by Streamlit when the app launches in Snowflake.
* While the other files in this directory handle configuration (snowflake.yml, pyproject.toml, and .streamlit/config.toml), streamlit_app.py is the core executable entry point containing your application logic, SQL queries, Snowpark DataFrames, and user interface layout.

**Create 1_Customer_Manager.py**

snow://workspace/USER$BAO2902.PUBLIC.DEFAULT$/versions/head/streamlit_app_1/pages/1_Customer_Manager.py
* streamlit_app_1\pages\1_Customer_Manager.py

## Deploy Streamlit App

* App will execute with rights of ACCOUNTADMIN
* App title: streamlit_app_1
* App ID (optional): STREAMLIT_APP_1
* Deployed app owner role matches the preview execution role
* Preview app executes as: ACCOUNTADMIN

Execution
* App location: ELS_SOURCE_SYSTEMS_DB_DEV.SRC_NHE_INSIGHTS
* Compute pool: SYSTEM_COMPUTE_POOL_CPU
* Query warehouse: COMPUTE_WH

App deployed successfully
Your app has been deployed. Click "Open app" to view it in a new tab.
Open app
* https://app.snowflake.com/ap-southeast-7.aws/ee99138/#/streamlit-apps/SOURCE_SYSTEMS_DB_DEV.SRC_SCHEMA.STREAMLIT_APP_1

## Run Streamlit App

Snowsight > My Workspace > streamlit_app_1 > Run

<img alt="image" src="https://github.com/user-attachments/assets/5802307e-7240-4628-8eba-d2329d675c6d" />

**Register a New Customer**

<img alt="image" src="https://github.com/user-attachments/assets/3608b550-1a5b-49dc-89a7-0fa6e621e5d0" />

## Check Snowflake table

<img alt="image" src="https://github.com/user-attachments/assets/00d2881e-8bda-463d-84ff-a820c60f9a57" />

# Use Snowflake Sematic View to query Snowflake table

## Create Snowflake table

<img alt="image" src="https://github.com/user-attachments/assets/9a98c53f-674d-474a-ac13-d4631def59d3" />

## Create Sematic View

snow://workspace/USER$BAO2902.PUBLIC.DEFAULT$/versions/head/SematicView_1.sv.yaml
* SematicView_1.sv.yaml

## Deploy Semantic View

* Target name: dev
* Choose where to deploy: ELS_SOURCE_SYSTEMS_DB_DEV.SRC_NHE_INSIGHTS

snow://workspace/USER$BAO2902.PUBLIC.DEFAULT$/versions/head/cortex_project/DEV.sv.yaml

## Create Streamlit page to test Sematic View

snow://workspace/USER$BAO2902.PUBLIC.DEFAULT$/versions/head/streamlit_app_1/pages/2_SematicView.py
* streamlit_app_1\pages\2_SematicView.py

<img alt="image" src="https://github.com/user-attachments/assets/32d55432-98e2-4443-911b-35adb36f124c" />

## Need Snowflake paid account

<img alt="image" src="https://github.com/user-attachments/assets/dad8c69a-35e2-46b0-aa78-5c135c36f8b8" />


