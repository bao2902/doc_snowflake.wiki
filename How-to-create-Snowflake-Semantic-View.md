
# Concepts

## Semantic View

Semantic View (or Semantic Model) in Snowflake is a metadata abstraction layer that sits between your raw database tables and end-user consumption tools—such as AI models, BI dashboards, or interactive applications.
* Instead of forcing users or AI agents to write complex SQL, memorize exact table names, or understand manual join logic, a Semantic View translates raw database schema into business-friendly context.

# Prerequisites

## Create Snowflake table

<img alt="image" src="https://github.com/user-attachments/assets/9a98c53f-674d-474a-ac13-d4631def59d3" />

# How to create Snowflake Semantic View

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





