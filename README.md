### Hi, I'm Nakul 👋

Data engineer who builds pipelines people can trust: traceable from raw source to final number, checked before they ship, and fast enough that nobody waits on them.

I spent two years as a Data Engineer at ExxonMobil turning drilling data into decisions worth ~$5M a year. Now I'm finishing an MS in Computer Science at Stevens and building data systems where every output can prove where it came from.

---

### 🔧 Experience

**Return on Creators** · Data Engineering Intern (2026)
Built the creator-scoring logic brands use to discover and rank creators on Supabase/PostgreSQL. Set up an isolated staging environment with CI/CD that auto-syncs migrations from production, and added Row-Level Security for per-brand data isolation.

**ExxonMobil** · Data Engineer II (2023–2025)
Built ETL pipelines with Azure Data Factory and Databricks into Snowflake and Azure Data Lake Gen2. Cut CI/CD deployment time by 82%. Led the Hole Section Grading Project, which combined drilling data from several sources into standard KPIs and reduced evaluation errors by 15%. Delivered the Spotfire and Power BI reporting layer used by 200+ engineers, worth ~$5M in annual savings.

**Regal Shipping** · Data Engineering Intern (2021–2022)
Built SQL dashboards for fleet KPIs, improving compliance tracking by 20% and cutting vessel turnaround time by 12%.

---

### 🚀 Selected Projects

**[VALORANT Coaching Copilot](https://github.com/nakuljadeja08/valorant-copilot)** · [live demo](https://valorant-copilot.vercel.app)
An analytics pipeline that explains why a match was lost and backs up every sentence it writes.
- Rate-limited, resumable ingest into a normalized store, with row-level lineage stored as data
- A Watchdog that re-checks every cited value against the store before it reaches a report
- Byte-stable exports and a CI drift check that rebuilds from a seeded simulator and fails on any diff

**Wayne Industries: Autonomous Portfolio Intelligence**
A six-agent pipeline (Data Pipeline, Analyst, Risk Manager, Allocator, Report Writer, Watchdog) that runs end to end on market data. Hard constraints are enforced in code *before* any LLM call. A self-auditing Watchdog and a React decision-trace panel make every allocation explainable.

**[RoCathon Search Engine](https://github.com/nakuljadeja08/RoCathon-SearchEngine)** · 🥈 2nd place
A hybrid creator search engine. A 5-step ingest pipeline enriches 200 profiles with a 127-trait taxonomy. Results come from two retrieval methods (BM25 and 1536-d embeddings) merged with Reciprocal Rank Fusion, then ranked by six signals.

---

### 🛠️ Stack

```python
pipelines   = ["Azure Data Factory", "Databricks (PySpark)", "Apache Airflow", "GitHub Actions CI/CD"]
storage     = ["Snowflake", "PostgreSQL / Supabase", "Azure Data Lake Gen2", "SQLite", "MySQL"]
languages   = ["Python", "SQL", "TypeScript", "Shell/Bash"]
analytics   = ["pandas", "NumPy", "scikit-learn", "Power BI", "Spotfire"]
platform    = ["Azure", "Docker", "Vercel"]
market_data = ["Bloomberg Terminal"]
```

### 🎓 Certifications
Snowflake Data Engineering Professional Certificate · IBM Data Engineering Professional Certificate · Bloomberg Market Concepts (BMC)

---

💬 Open to data engineering roles, especially in **fintech, banking, and financial services**. Always happy to talk pipelines, data quality, or market data.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nakul-jadeja-797a29197)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:nakuljadeja08@gmail.com)
