# Ashok Reddy Bhimavarapu

Data Analyst at Broadridge, with over four years making numbers trustworthy in financial services, healthcare and technology: SQL and dbt data models, automated reconciliation and data quality checks, and the dashboards built on top. M.S. in Information Science (Artificial Intelligence and Data Analytics), University at Albany.

**Portfolio:** [ashokreddy010.github.io](https://ashokreddy010.github.io) · **LinkedIn:** [linkedin.com/in/ashokreddy1](https://www.linkedin.com/in/ashokreddy1)

## Full applications

Three projects built the way production systems are: a governed warehouse, tested pipelines, an API and a web app, deployed by CI only when every test passes. Each has a live app you can sign in to or explore (free hosting: the first load after a quiet spell takes about a minute).

| Project | What it is | Live | Tools |
|:--|:--|:--|:--|
| [LedgerWatch](https://github.com/AshokReddy010/ledgerwatch) | Reconciliation, transaction monitoring and credit risk on 1,056,320 postings of a real Czech bank (1993–1998). Balances match postings to the crown on 217,691 account-days; masking and row-level security are enforced in Snowflake and checked as each role in CI. An operations console works alerts as cases with four-eyes escalation and an audit trail. | [Console](https://ledgerwatch-6ru8.onrender.com) | Snowflake, dbt, Snowpark, FastAPI, React, PostgreSQL |
| [RxSentinel](https://github.com/AshokReddy010/medicare-cost-analysis) | Medicare Part D prescriber risk: CMS prescribing, Open Payments and OIG exclusion data in a Databricks lakehouse with Unity Catalog. 1,108,526 prescribers scored against their peers; the top 1,000 scores on 2020 data held 15.1 times the base rate of later exclusions. CMS-HCC risk scores reconciled with CMS's own software, 0 mismatches. | [Review desk](https://rxsentinel-4q2x.onrender.com) | Databricks, PySpark, dbt, FastAPI, React, Power BI, Tableau |
| [Olist Marketplace Intelligence](https://github.com/AshokReddy010/olist-analytics-engineering) | Analytics engineering on the Olist e-commerce data: 32 dbt models, 121 data tests, 13 semantic-layer metrics, a 41-endpoint API and a 13-page React app with review search over redacted customer comments; a monthly Excel and PowerPoint review built by CI. A late delivery costs 1.93 stars within the same seller. | [App](https://olist-analytics-engineering.onrender.com) | dbt, DuckDB, MetricFlow, FastAPI, React, R |

## More projects

Each with tests and CI, and something you can open: a live dashboard, a status page updated by a scheduled pipeline, or a tool that runs in the browser.

| Project | What it is | Live | Tools |
|:--|:--|:--|:--|
| [Fund Proxy Voting Analysis](https://github.com/AshokReddy010/fund-proxy-voting) | 73.8 million SEC fund votes from 12,416 funds, testing whether ESG-named funds vote differently. Tested dbt pipeline, proposal matching, LLM labelling scored on a held-out set (91%). | [Explorer](https://ashokreddy010.github.io/fund-proxy-voting/) | Python, DuckDB, dbt, BigQuery, LLM evaluation |
| [SQL Bench](https://github.com/AshokReddy010/text-to-sql-eval) | 50 business questions over a realistic DuckDB warehouse, scoring language models by whether their SQL returns the right answer, in a read-only sandbox, with confidence intervals. | [Leaderboard](https://ashokreddy010.github.io/text-to-sql-eval/) | Python, DuckDB, sqlglot, LLM evaluation |
| [Feed Watch](https://github.com/AshokReddy010/pipeline-observability) | Data observability running every 3 hours on three public APIs: freshness, volume, schema, completeness and drift checks, with incidents raised as GitHub issues. | [Status page](https://ashokreddy010.github.io/pipeline-observability/) | Python, pandas, anomaly detection, GitHub Actions |
| [Data Contract Guard](https://github.com/AshokReddy010/data-contract-guard) | YAML data contracts enforced in CI: validate files, draft contracts from data, and flag breaking schema changes. Ships as a GitHub Action. 75 tests. | [Playground](https://ashokreddy010.github.io/data-contract-guard/) | Python, pandas, GitHub Actions, Pyodide |
| [NYC 311 Pulse](https://github.com/AshokReddy010/nyc-311-pulse) | A daily briefing on New York's 311 requests: unusual complaint types for the weekday, a map, trends and agency closure speed. Refreshed every morning. | [Dashboard](https://ashokreddy010.github.io/nyc-311-pulse/) | Python, pandas, Socrata API, Leaflet |
| [Data Validation Framework](https://github.com/AshokReddy010/data-validation-framework) | Two-level reconciliation of three systems. A live console injects random faults daily and scores whether every one is caught with the right reason. | [Console](https://ashokreddy010.github.io/data-validation-framework/) | SQL, dbt, DuckDB, Python |
| [A/B Testing Toolkit](https://github.com/AshokReddy010/ab-testing-toolkit) | Experiment planning, health checks, significance tests, CUPED and a ship decision, verified against simulation. | [Experiment Desk](https://ashokreddy010.github.io/ab-testing-toolkit/) | Python, SciPy, pandas, Pyodide |
| [Stock Market Analysis and Prediction](https://github.com/AshokReddy010/Stock-Market-Analysis-and-Prediction) | Full-stack app with 7-day forecasts backtested against a no-change baseline, news sentiment, JWT accounts; tested and packaged with Docker Compose. | Docker | Python, FastAPI, React, SQLite |

## What I work with

| Area | Tools |
|:--|:--|
| Analytics and BI | SQL, Python, Power BI, Tableau, Excel |
| Data modelling and quality | dbt, Snowflake, Databricks, BigQuery, Redshift, DuckDB, reconciliation, automated tests |
| Modelling and AI | scikit-learn, forecasting, A/B test analysis, causal inference, LLM evaluation |
| Apps and delivery | FastAPI, React, TypeScript, PostgreSQL, Docker, GitHub Actions, CI/CD |
