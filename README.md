# Renjie Li

**Integration engineer working on financial data pipelines, reconciliation and data quality.**

<img src="comic.svg" width="100%" alt="Three-panel comic. At 2 AM a robot says: Load complete! An engineer with coffee asks: Nice. How many rows? The robot, sweating, answers: Zero. Caption: A green job is not a successful load.">

I make sure the positions, transactions and prices a wealth-management platform shows match what the custodian actually holds, and that someone finds out quickly when they don't.

### What I've worked on

**d1g1t** (wealth-management platform), Apr 2022 – Dec 2026.

- **Data quality:** founding member and later owner of the daily custodian reconciliation service. It grew from scripts run by hand for each client into an automated AWS service covering 20+ custodian feeds.
- **Data pipelines:** moved custodian loaders from AWS Lambda to Airflow, with transformations in Polars, and built new ones.
- **Platform upgrades:** ran reconciliation migrations across major versions, and led the technical side of a parallel run comparing old and new systems before go-live.
- **AI-assisted engineering:** wrote the integration team's Claude Code guide and built pull request review agents.

### Featured project

**[recon-demo](https://github.com/Renjie-d1g1t/recon-demo):** a small reconciliation pipeline on made-up data. It refuses bad files, keeps daily history, and reports every position where the custodian and the internal book disagree. Built with Polars, Apache Iceberg, dbt and DuckDB.

### How I work

- Check the row counts, not just the job status.
- Fail loudly. A silent default turns a config error into a data error.
- Prove the fix: the test has to fail on the old code.

### Tools

| | |
|---|---|
| **Pipelines** | Python, Airflow 3, Polars, pandas, Docker |
| **Data** | SQL, PostgreSQL, Athena, MongoDB |
| **AWS** | S3, Lambda, Step Functions, Glue, CloudWatch |
| **Quality** | Reconciliation, parallel runs, pytest |
| **AI tooling** | Claude Code: custom agents, skills and hooks |
| **Domain** | Custodian feeds, book of record, book value, performance returns |

### Contact

[LinkedIn](https://www.linkedin.com/in/renjie-li-8a0513b1/)
