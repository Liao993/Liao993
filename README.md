# Hi, I'm Henry Liao 👋

**Data professional working across data engineering, analytics engineering and data analysis.**

I turn scattered, messy data into pipelines, models and dashboards people can trust. The projects below show how I build, and I write about data and AI for 1,200+ followers on Medium.

[LinkedIn](https://www.linkedin.com/in/hn-liao) · [Medium](https://medium.com/@lhungen) · [Email](mailto:lhungen@gmail.com)

## What I do

- **Bringing data together:** pipelines that load from files, APIs and cloud storage into one warehouse, on AWS, GCP or Databricks.
- **Making numbers trustworthy:** dbt models, clear data modeling, and automated quality checks before and after each transformation.
- **Replacing manual reporting:** scheduled data and Streamlit, Tableau or Power BI dashboards instead of spreadsheets rebuilt by hand.

The best way to reach me is by email: [lhungen@gmail.com](mailto:lhungen@gmail.com).

## Featured projects

### [Personal Finance Data Platform](https://github.com/Liao993/personal-finance-data-platform) ⭐ most complete
A platform I built and run monthly for my household finances. Bank statement PDFs, input forms and a Google Sheet load into PostgreSQL, dbt turns them into a tested model behind Streamlit dashboards, and an offline AI chat picks from defined metrics without ever writing SQL or amounts. It has versioned migrations, separate dev and prod setups, CI on pull requests and backups. [Watch the 73-second demo](https://github.com/Liao993/personal-finance-data-platform/blob/main/media/demo.mp4) (invented data).
<br>`PostgreSQL` `dbt` `Docker` `GitHub Actions` `Streamlit` `llama.cpp`

### [AWS E-Commerce Analytics Pipeline](https://github.com/Liao993/aws-ecommerce-analytics)
Takes Brazilian e-commerce orders from raw CSV files to a Streamlit dashboard. Great Expectations stops bad files before they reach the warehouse, dbt tests check the models afterwards, and dbt snapshots keep customer and seller history. In this data, 9% of on-time orders got 1 or 2 stars, against 68% of those delivered 4 to 7 days late.
<br>`AWS Glue` `PySpark` `Redshift` `dbt` `Airflow` `Great Expectations` `Terraform`

### [FMCG Lakehouse on Databricks](https://github.com/Liao993/fmcg-medallion-pipeline-databricks)
Simulates an acquisition: a new subsidiary's daily sales are merged into the parent company's monthly reporting. Each incremental run recalculates only the months that changed and is safe to rerun.
<br>`Databricks` `PySpark` `Delta Lake` `S3` `SQL`

### [Hotel Bookings ELT Pipeline](https://github.com/Liao993/Hotel-Bookings-ELT-Data-Transformation-with-GCP-bigQuery-Airflow-and-Astro)
Models 119,000+ bookings into a star schema with dbt, with Soda quality checks placed before and after the transformation. In this data, bookings made more than 90 days ahead were cancelled 51% of the time, against 19% for those made within 30 days.
<br>`BigQuery` `dbt` `Airflow` `Astronomer Cosmos` `Soda`

### [Public Health ELT Pipeline](https://github.com/Liao993/airflow-bigquery-elt-pipeline)
Loads 1M+ health records into BigQuery and builds reporting views for five countries in parallel, with Airflow running on a virtual machine I managed myself.
<br>`BigQuery` `Airflow` `Cloud Storage` `Compute Engine` `SQL`

## Analysis and machine learning

| Project | What it covers | Tools |
| :--- | :--- | :--- |
| [Bike Sales Dashboard](https://github.com/Liao993/Bike_Sales_Dashboard_Streamlit) | Interactive dashboard over 100,000 sales, by customer, year and region | Streamlit, Plotly, Pandas |
| [Employee Performance Analysis](https://github.com/Liao993/Employment_Performance_SQL) | Common workplace assumptions tested on 100,000 practice records. Job title relates to pay far more than education does | SQL, DuckDB |
| [Medical Insurance Costs](case-studies/machine-learning.md#medical-insurance-costs) | Regression model with an R² of 0.87. Smoking is the strongest cost driver | R |
| [Diabetes Risk](case-studies/machine-learning.md#diabetes-risk) | Four classifiers compared on imbalanced clinical data | Python, scikit-learn |
| [Wine Quality](case-studies/machine-learning.md#wine-quality) | Multi-class prediction, with a focus on overfitting and rare classes | Python, scikit-learn |

## Skills

- **Data engineering:** dbt Core, PostgreSQL, Airflow (Astro, Cosmos), Spark, AWS Glue, incremental loading, dimensional modeling
- **Languages:** SQL, Python (Pandas, Pydantic), R, Bash
- **Cloud and infrastructure:** AWS (S3, Glue, Redshift, Lambda, EC2, IAM), GCP (BigQuery, Cloud Storage), Databricks, Terraform, Docker, Git, GitHub Actions
- **AI engineering:** local LLMs (llama.cpp), embedding search, semantic layer (MetricFlow), evaluation with question sets
- **Analytics and BI:** Streamlit, Tableau, Power BI, Plotly

## Writing

I've published 90+ articles on [Medium](https://medium.com/@lhungen), for readers working in data engineering, analytics engineering and AI.

| Topic | Start here |
| :--- | :--- |
| **Data engineering** | [5 Data Ingestion Methods Every Data Engineer Should Know](https://medium.com/data-engineer-things/5-data-ingestion-methods-every-data-engineer-should-know-e527b0c819d7)<br>[Terraform 101 for Data Engineers](https://medium.com/data-engineer-things/terraform-101-for-data-engineers-how-to-version-control-your-aws-infrastructure-5e6dc21ed6e0) |
| **Analytics engineering** | [Data Modeling: OLTP, OLAP, Inmon, and Kimball Explained](https://medium.com/data-engineer-things/data-modeling-for-data-engineers-oltp-olap-inmon-and-kimball-explained-9ba98f46a9b7)<br>[dbt Materializations: How to Choose](https://medium.com/gitconnected/dbt-materializations-how-to-choose-between-view-table-and-materialized-view-dbt-series-8-b1fdb9b535fe) |
| **Cost and security** | [5 Snowflake Mistakes Burning Your Compute Budget](https://medium.com/gitconnected/5-snowflake-mistakes-burning-your-compute-budget-and-how-to-fix-them-f0a05bc78c02)<br>[How to Set Up AWS IAM for a Data Team](https://medium.com/gitconnected/how-to-set-up-aws-iam-for-a-data-team-the-right-way-with-adaptable-policy-json-0570cb5d73b8) |
| **AI and data careers** | [AI Can Write the Code. These 10 Skills Keep Data Professionals Irreplaceable](https://medium.com/data-science-collective/ai-can-write-the-code-these-10-skills-keep-data-professionals-irreplaceable-8cbdb7137beb) |
