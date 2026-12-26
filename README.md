# Renjie Li

**Integration engineer working on financial data pipelines and reconciliation.**

I make sure the positions, transactions and prices a wealth-management platform shows match what the custodian actually holds, and that someone finds out quickly when they don't.

### What I've worked on

**d1g1t** (wealth-management platform), Apr 2022 – Dec 2026. Joined as a Business Analyst, moved into engineering in 2025.

- **Reconciliation:** founding member and later owner of the daily custodian reconciliation service. It grew from scripts run by hand for each client into an automated AWS service covering 20+ custodian feeds.
- **Data pipelines:** moved custodian loaders from AWS Lambda to Airflow, and built new ones.
- **Platform upgrades:** ran reconciliation migrations across major versions, and led the technical side of a parallel run comparing old and new systems before go-live.
- **AI tooling:** wrote the integration team's Claude Code guide and built pull request review agents.

### How I work

- A green job is not a successful load. Check the row counts.
- Fail loudly. A silent default turns a config error into a data error.
- Prove the fix: the test has to fail on the old code.

### Tools

| | |
|---|---|
| **Languages** | Python (pandas, Django ORM, boto3), SQL |
| **Data** | PostgreSQL, MongoDB, Athena, Airflow |
| **AWS** | S3, Lambda, Step Functions, Glue, CloudWatch |
| **Domain** | Custodian feeds, book of record, book value, performance returns |

### Contact

[LinkedIn](https://www.linkedin.com/in/renjie-li-8a0513b1/)
