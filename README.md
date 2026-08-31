<h1 align="center">Prabhath Vinay Vipparthi</h1>

<p align="center">
  <b>Applied AI Engineer @ Scale AI</b> &nbsp;·&nbsp; Data Scientist<br/>
  NLP &nbsp;·&nbsp; Embeddings &nbsp;·&nbsp; RAG &nbsp;·&nbsp; LLM Evaluation &nbsp;·&nbsp; Production ML Pipelines<br/>
  <sub>M.S. Data Science, NJIT (GPA 3.7) &nbsp;·&nbsp; 4 years across enterprise data science and applied AI</sub>
  <br/><br/>
  <a href="https://prabhathv07.github.io">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/prabhath-vipparthi-90544b225/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:vipparthi.prabhathvinay23@gmail.com">Email</a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=prabhathv07&color=blue&style=flat" alt="Profile Views"/>
</p>

---

## About

I build AI systems that survive contact with production — not notebooks that work once on clean data.

Four years in, my path runs in two halves. The first was enterprise data science at HCL Tech: churn models, demand forecasting, and customer analytics for real clients, where the hard part was translating a vague retention goal into a model someone would actually act on. The second is applied AI — NLP, embeddings, and retrieval systems — first through graduate work at NJIT, now at Scale AI, where I prepare training and evaluation datasets, engineer features, evaluate classification and language models, and keep ML/AI pipelines running after deployment.

The thread through both is the unglamorous part: cleaning bad data before it corrupts a dashboard, wiring data-quality tests into the pipeline so failures are loud, logging every LLM call so a model regression shows up as a query instead of a silent wrong answer, and running experiments with enough power that a null result is a *confident* null.

Currently at Scale AI · open to Data Scientist and AI/ML Engineer roles in the US · F-1 STEM OPT, no sponsorship needed.

---

## Experience

**Applied AI Engineer** · Scale AI · Jan 2026 – Present
Training and evaluation dataset preparation, feature engineering, and model evaluation across classification and language models. Embedding-based retrieval workflows and Python REST APIs for similarity search and LLM evaluation. Deployment and monitoring with MLflow, Docker, Kubernetes, Azure, and Databricks — tracking model quality, data drift, and latency.

**Data Scientist** · HCL Tech · Jun 2021 – Jul 2024
Churn and demand forecasting for enterprise clients. Engineered 30+ customer-level features; compared Logistic Regression, Random Forest, and Gradient Boosting under cross-validation and ROC-AUC, improving high-risk customer recall by 18%. Automated recurring workflows with Airflow, AWS, and MLflow.

---

## Featured Projects

### 📈 [FinSight — Pre-Market Intelligence Platform](https://github.com/prabhathv07/finsight)
[![CI](https://github.com/prabhathv07/finsight/actions/workflows/ci.yml/badge.svg)](https://github.com/prabhathv07/finsight/actions/workflows/ci.yml)

Production pre-market briefing system running unattended every weekday — **live at [finsight-api-7ghk.onrender.com](https://finsight-api-7ghk.onrender.com)**. Ingests **~130 symbols** (futures, macro, sector ETFs, mover universe, watchlist) via yfinance with a Polygon.io fallback, computes RSI-14 / MA9 / MA20 / MA50 and 20-day sparklines, feeds a compact structured summary to **Gemini 2.5 Flash**, and emails the briefing to confirmed subscribers.

- **Retrieval-augmented Q&A over the full briefing archive** — each briefing is chunked and embedded (`text-embedding-004`) into a **pgvector** column; `POST /ask` retrieves the most relevant past chunks and answers with inline date citations
- Every LLM call is logged to Postgres with exact input, output, model name, latency, and status — a model regression or latency spike surfaces as a query, not a missing alert
- **68 tests across 9 modules**, fully offline — SQLite plus deterministic fake providers, zero network or API keys required
- One retrieval interface over two backends: Python cosine on SQLite locally, native HNSW `embedding <=> query` on Postgres in production

`FastAPI` `PostgreSQL` `pgvector` `Gemini` `RAG` `SQLAlchemy` `Docker` `Render` `GitHub Actions`

---

### 🤖 [AI-Assisted Digital Badge Classification](https://github.com/prabhathv07/AI_Digital_Badge_Classification)

Graduate capstone delivered to NJIT's Learning & Development Initiative and **actively used by NJIT staff** — replaced manual taxonomy tagging of digital badges. A multi-layer NLP signal-extraction pipeline combines **130+ lexicon phrase patterns, 44 regex rules, and a spaCy verb matcher**, feeding a three-stage engine (Category → Type → Cognitive Level).

- Deterministic rule engine **classified all 20 badges correctly** on the human-labeled evaluation set
- **351-test suite at 100% pass rate**, 85%+ coverage, running in GitHub Actions CI
- Confidence scoring, plain-English explanations, audit logging, and human-in-the-loop review — explainability was a requirement, not a bonus

`FastAPI` `React/Vite` `spaCy` `SQLite` `Python` `TDD`

---

### 🧠 [StarCoder2 Self-Alignment Pipeline](https://github.com/prabhathv07/StarCoder2-Self-Alignment-Pipeline)

Adapted the self-instruct methodology to TypeScript — streaming source files from The Stack v2, extracting functions with **tree-sitter**, and filtering high-quality seed examples through automated validation. A multi-stage generation pipeline runs **StarCoder2-3B via vLLM** to produce instruction-response pairs, with an **LLM-as-a-judge** stage filtering low-confidence outputs.

`Python` `vLLM` `StarCoder2` `Hugging Face` `PyTorch` `tree-sitter`

---

### 🚕 [NYC Taxi Medallion Pipeline](https://github.com/prabhathv07/nyc-taxi-pipeline)
[![CI](https://github.com/prabhathv07/nyc-taxi-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/prabhathv07/nyc-taxi-pipeline/actions/workflows/ci.yml)

Bronze → silver → gold medallion pipeline over **5,972,150 real NYC TLC Yellow Taxi trips (Jan–Feb 2024)**. The PySpark cleaning job drops **528,764 bad rows (8.85%)** — bad fares, zero-distance, inverted timestamps, impossible occupancy — leaving 5,443,386 clean trips. dbt builds 4 gold marts and runs **23 data-quality tests, all passing**, chained into a daily Airflow DAG. CI runs the pipeline end-to-end on every push.

- Manhattan accounts for **75% of revenue ($111.9M of $149.1M)** — yellow taxis are a Manhattan + airport product
- Credit card drives **$128.3M (86%)** of revenue; airport-run hours (4–6 AM) carry avg fares of $23–$28
- Interactive Streamlit dashboard over revenue and payment trends by borough and time period

`PySpark` `dbt` `DuckDB` `Airflow` `Streamlit` `Docker` `GitHub Actions`

---

### 📊 [Olist SQL + A/B Experimentation](https://github.com/prabhathv07/olist-sql-experimentation)
[![CI](https://github.com/prabhathv07/olist-sql-experimentation/actions/workflows/ci.yml/badge.svg)](https://github.com/prabhathv07/olist-sql-experimentation/actions/workflows/ci.yml)

Hypothesis test on **96,096 real Olist customers (99,441 orders, 2016–2018)**: do credit-card-first customers retain better than boleto-first customers? Six DuckDB window-function queries, a monthly cohort retention matrix, and a two-proportion z-test.

- Repeat rates: credit card **2.07%** vs boleto **2.10%** (Δ = −0.03 pp, **p = 0.76**)
- Power analysis shows the test detects gaps ≥ **0.34 pp** at 80% power — the null is *confident*, not underpowered
- The real finding: only **3.1% of customers ever order again** — the opportunity is first→second purchase

`Python` `DuckDB` `SQL` `statsmodels` `scipy` `pandas`

---

### ₿ [Crypto Market Analysis — Hadoop MapReduce](https://github.com/prabhathv07/crypto-hadoop-analysis)

Three-job MapReduce pipeline on a **4-node AWS EC2 Hadoop cluster**, processing **2 GB of OHLCV tick data** across 100+ trading pairs. Computes volatility rankings, open-to-close performance, and cumulative volume with peak timestamps in parallel. A single reducer per job forces a **global** Top-10 rather than per-node local rankings.

`Java` `Apache Hadoop` `MapReduce` `HDFS` `AWS EC2`

---

## 🛠️ Tech Stack

**Languages & Core**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)

**NLP, LLMs & Applied AI**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Transformers-FFD21E?style=flat&logo=huggingface&logoColor=black)
![spaCy](https://img.shields.io/badge/spaCy-09A3D5?style=flat&logo=spacy&logoColor=white)
![vLLM](https://img.shields.io/badge/vLLM-30A2FF?style=flat)
![RAG](https://img.shields.io/badge/RAG-6E56CF?style=flat)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat&logo=postgresql&logoColor=white)
![Gemini](https://img.shields.io/badge/Google_GenAI-4285F4?style=flat&logo=googlegemini&logoColor=white)

**ML & Statistics**

![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-3C3C3C?style=flat)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat&logo=scipy&logoColor=white)

**Data Engineering**

![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat&logo=apachespark&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat&logo=databricks&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat&logo=duckdb&logoColor=black)
![Hadoop](https://img.shields.io/badge/Hadoop-66CCFF?style=flat&logo=apachehadoop&logoColor=black)

**MLOps, Infra & Visualization**

![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)

---

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=prabhathv07&show_icons=true&theme=dark&hide_border=true&count_private=true&include_all_commits=true" height="165"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=prabhathv07&layout=compact&theme=dark&hide_border=true&langs_count=8" height="165"/>
</p>

---

## 📬 Let's Connect

Applied AI Engineer at Scale AI, open to **Data Scientist** and **AI / ML Engineer** roles. F-1 STEM OPT — no sponsorship needed · open to any US location.

- 🌐 [Portfolio](https://prabhathv07.github.io)
- 🔗 [LinkedIn](https://www.linkedin.com/in/prabhath-vipparthi-90544b225/)
- 📧 [vipparthi.prabhathvinay23@gmail.com](mailto:vipparthi.prabhathvinay23@gmail.com)
