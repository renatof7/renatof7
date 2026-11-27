<h1 align="center">Hi, I'm Renato Ferreira de Sousa</h1>

<p align="center">
  <strong>Data / AI Engineer | Python, SQL, dbt, DuckDB, FastAPI, Go | Building data pipelines and LLM agents in production</strong>
</p>

<p align="center">
  Data / AI Engineer building production systems in Brazil — remote. I build tested, reproducible data pipelines and LLM systems that are measured, not just prompted, backed by 7 years in financial analysis.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/renatoferreiradesousa" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:renatof7@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

---

## About

- **Data engineering:** production data pipelines and a Medallion lakehouse (DuckDB + dbt), with data quality checks and daily automated runs.
- **AI / LLMs:** an AI sales agent and a Go LLM router — tool calling, deterministic business rules and guardrails, LLM evaluation and benchmarking, local and cloud inference.
- **Focus:** data pipelines that are tested and reproducible, and LLMs that are measured, not just prompted.
- **Location:** Florianópolis, SC, Brazil · Remote (LATAM / worldwide)
- **Languages:** English — professional working proficiency · Portuguese — native

---

## Core Stack

- **Data Engineering:** Python, SQL, dbt, DuckDB, Parquet, ETL / ELT, Medallion architecture, data modeling, data quality checks
- **AI / LLMs:** LLM APIs (Groq, Anthropic Claude, OpenAI-compatible), tool calling, agents, guardrails, prompt-injection defenses, LLM evaluation & benchmarking, local inference (llama.cpp)
- **Backend & Platform:** FastAPI, Go (stdlib), PostgreSQL, Redis, GitHub Actions, Docker, Cloudflare R2
- **Also:** TypeScript, Next.js, React, Prisma, Power BI

---

## Selected Projects

- **Inteligência Executiva — Financial Lakehouse:** Medallion pipeline (Bronze → Silver → Gold) unifying financial data from 3 companies: 8,836 records in Silver, deduplicated by source ID, with non-conforming rows quarantined instead of discarded. Daily automated run; Gold is published as Parquet only after 19 validation checks pass. Built with Python, SQL, DuckDB, dbt, Parquet, Cloudflare R2 and GitHub Actions.
- **Lili IA — WhatsApp AI Sales Agent:** Production pre-sales agent qualifying real-estate leads on WhatsApp in ~0.3–0.4s per reply. The LLM proposes, deterministic code decides on money: housing-program eligibility, lead scoring and SLAs are never left to the model. Guardrails include prompt-injection blocking, LGPD opt-out and a CRM handover note, covered by a pytest suite. Built with Python, FastAPI, Groq (Claude fallback), tool calling, PostgreSQL and Redis.
- **ssdai — Local vs. Cloud LLM Router & Benchmark:** Go CLI (stdlib only) that benchmarks and routes coding-agent tasks between a local model (`qwen2.5-coder-3b-instruct`) and the cloud (`openai/gpt-oss-20b` on Groq) across 4 experimental conditions: heuristics, in-context learning (few-shot), cascade and a token-budget gate (TPM / TPD). Reproducible evaluation with JSONL results, a metadata sidecar (dataset hash and seed) and USD cost accounting. → [renatof7/gui_ia](https://github.com/renatof7/gui_ia)

---

## Education

- **Postgraduate Specializations** — Data Science, Data Engineering & Data Management, Escola DNC, 2024–2026
- **B.Sc. Mathematics** — Universidade Católica de Brasília (UCB), 2020
- **B.Sc. Civil Engineering** — Universidade Paulista (UNIP)
