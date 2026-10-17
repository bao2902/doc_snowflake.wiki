
# Concepts

**Streamlit**

Streamlit in Snowflake (SiS) allows you to build, host, and run interactive Python web applications directly inside your Snowflake account—without setting up external servers, managing web hosting, or exposing raw data outside your security perimeter.
* Instead of exporting data to local Python environments or third-party web apps, your Streamlit code runs natively on Snowflake's secure infrastructure.

**config.toml**

The Streamlit configuration file used for customizing UI themes, layout options, and client settings.
* While pyproject.toml manages Python packages and snowflake.yml configures Snowflake deployment infrastructure, .streamlit/config.toml controls the visual appearance, theme styling, and runtime behavior of the Streamlit frontend interface.

**pyproject.toml**

The Python project configuration file used to manage dependencies and runtime settings for the app.

**snowflake.yml**

The manifest file used by the Snowflake CLI (snow) to manage deployment settings.
* While pyproject.toml manages Python package dependencies, snowflake.yml defines the infrastructure, object metadata, and deployment rules for how Snowflake builds and serves the Streamlit app.

**streamlit_app.py**

The main Python script file executed by Streamlit when the app launches in Snowflake.
* While the other files in this directory handle configuration (snowflake.yml, pyproject.toml, and .streamlit/config.toml), streamlit_app.py is the core executable entry point containing your application logic, SQL queries, Snowpark DataFrames, and user interface layout.

# How to create Snowflake Streamlit App

## Create config.toml

snow://workspace/USER$BAO2902.PUBLIC.DEFAULT$/versions/head/streamlit_app_1/.streamlit/config.toml
* streamlit_app_1\.streamlit\config.toml

## Create pyproject.toml

snow://workspace/USER$BAO2902.PUBLIC.DEFAULT$/versions/head/streamlit_app_1/pyproject.toml
* streamlit_app_1\pyproject.toml

## Create snowflake.yml

snow://workspace/USER$BAO2902.PUBLIC.DEFAULT$/versions/head/streamlit_app_1/snowflake.yml
* streamlit_app_1\snowflake.yml

## Create streamlit_app.py

snow://workspace/USER$BAO2902.PUBLIC.DEFAULT$/versions/head/streamlit_app_1/streamlit_app.py
* streamlit_app_1\streamlit_app.py

## Create 1_Customer_Manager.py

snow://workspace/USER$BAO2902.PUBLIC.DEFAULT$/versions/head/streamlit_app_1/pages/1_Customer_Manager.py
* streamlit_app_1\pages\1_Customer_Manager.py

## Run streamlit_app_1

Snowsight > My Workspace > streamlit_app_1 > Run

<img alt="image" src="https://github.com/user-attachments/assets/5802307e-7240-4628-8eba-d2329d675c6d" />

## Register a New Customer

<img alt="image" src="https://github.com/user-attachments/assets/3608b550-1a5b-49dc-89a7-0fa6e621e5d0" />

## Check Snowflake

<img alt="image" src="https://github.com/user-attachments/assets/00d2881e-8bda-463d-84ff-a820c60f9a57" />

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




