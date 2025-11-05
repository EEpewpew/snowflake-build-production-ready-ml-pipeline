# Snowflake: Build a Production-Ready ML Pipeline

This repo packages the SQL and notebook to spin up an end‑to‑end ML workflow inside Snowflake.

> Based on the Snowflake Labs guide: https://github.com/Snowflake-Labs/sfguide-build-end-to-end-ml-workflow-in-snowflake  
> Attribution preserved; see upstream for more details.

## Contents
```
/notebooks/
  train_deploy_monitor_ML_in_snowflake.ipynb   # Exported from Snowflake (see below)
/snowflake-setup/
  e2e_setup.sql                                 # Run in Snowflake to provision and link this repo
```

## How to Use

1. **Run the setup SQL in Snowflake**
   - Open a worksheet (using `ACCOUNTADMIN`).
   - Paste and run `snowflake-setup/e2e_setup.sql`.
   - This creates roles/warehouse/DB/schema, configures a Git integration, and points Snowflake to *this* GitHub repo.

2. **(Optional) Make the repo public or configure auth**
   - Public repos can work without auth but are subject to GitHub rate limits.
   - For **private** repos, set up a network rule + security integration and a secret with a GitHub token, then reference it in the API INTEGRATION.

3. **Export the notebook from Snowflake to include it here**
   - In Snowsight, open the created notebook:  
     `E2E_SNOW_MLOPS_DB.MLOPS_SCHEMA.TRAIN_DEPLOY_MONITOR_ML`
   - **File → Download** to get `train_deploy_monitor_ML_in_snowflake.ipynb`.
   - Save it to `./notebooks/` in this repo and commit.

4. **Run the notebook in Snowflake**
   - Use role `E2E_SNOW_MLOPS_ROLE`.
   - Open the notebook in Snowsight and execute cells end‑to‑end.

## License & Attribution

This work builds on materials from Snowflake Labs, which are typically MIT‑style licensed.  
Please review the upstream repository’s license and keep attribution when redistributing.

---

## App Environment (Dependencies)

This repo includes an App Environment YAML at `notebooks/environment.yml`. You can use it to provision the dependencies for your Snowflake Notebook runtime (e.g., `seaborn`, `shap`, `snowflake-ml-python`).

**How to use in Snowsight:**
1. Open **Projects → Environments** (or **Notebooks → Environments**, depending on UI version).
2. Create a new environment and upload `notebooks/environment.yml` from this repo.
3. Attach the environment to the notebook `E2E_SNOW_MLOPS_DB.MLOPS_SCHEMA.TRAIN_DEPLOY_MONITOR_ML`.
4. Re-open the notebook so the kernels pick up the new environment.

> Note: `CREATE NOTEBOOK` SQL does not currently attach an App Environment file directly. Attach it via the UI after creation.

---

## Data

The demo CSV used by the notebook is included in this repo under `data/`.

### Files
- `data/mortgage_lending_demo_data.csv` (or similarly named; see the `data/` folder)

### Load into Snowflake (quick options)

**Option A: Snowsight UI**
1. Go to **Data → Databases → E2E_SNOW_MLOPS_DB → MLOPS_SCHEMA**.
2. Create a **Named Stage** (e.g., `MLOPS_DATA_STAGE`).
3. Upload the CSV from `data/` to that stage.
4. Use **Load Data** to create a table with inferred schema.

**Option B: SQL (template)**
```sql
-- Adjust types/columns to your real CSV schema
USE ROLE E2E_SNOW_MLOPS_ROLE;
USE DATABASE E2E_SNOW_MLOPS_DB;
USE SCHEMA MLOPS_SCHEMA;

CREATE OR REPLACE FILE FORMAT MLOPS_CSV_FF
  TYPE = CSV
  FIELD_OPTIONALLY_ENCLOSED_BY = '"'
  SKIP_HEADER = 1;

CREATE OR REPLACE STAGE MLOPS_DATA_STAGE;

-- Put the file via Snowsight UI or SnowSQL, then run:
-- LIST @MLOPS_DATA_STAGE;

-- Example target table (edit columns/types):
-- CREATE OR REPLACE TABLE MORTGAGE_LENDING_DEMO (...);

-- COPY INTO MORTGAGE_LENDING_DEMO
-- FROM @MLOPS_DATA_STAGE/mortgage_lending_demo_data.csv
-- FILE_FORMAT = (FORMAT_NAME = MLOPS_CSV_FF);
```



> Note: In the original Snowflake Labs example, the demo dataset is stored as a ZIP file (`mortgage_lending_demo_data.zip`).
> When you run the notebook, Snowflake automatically extracts the CSV from this archive inside the project stage.
> You do **not** need to unzip it manually when using the Snowflake Git integration.



> The dataset is located in `notebooks/MORTGAGE_LENDING_DEMO_DATA.csv.zip` as per the original Snowflake Labs layout.
