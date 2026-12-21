<h1 align="center">Prabhath Vinay Vipparthi</h1>

<p align="center">
  <strong>AI/ML Engineer | Data Scientist | Generative AI &amp; LLMs</strong><br/>
  NLP, embeddings, retrieval systems, and the pipelines that keep them running<br/>
  <sub>AI/ML Engineer at Scale AI · M.S. Data Science, NJIT</sub>
  <br/><br/>
  <a href="https://prabhathv07.github.io">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/prabhath-vipparthi-90544b225/">LinkedIn</a> ·
  <a href="mailto:prabhathvipparthi7@gmail.com">Email</a>
</p>

---

## About

I build machine learning and AI systems for production use: training and evaluation datasets, classification and language models, embedding-based retrieval, and the data pipelines behind them. I have four years of experience across Scale AI and HCLTech, and an M.S. in Data Science from NJIT.

My work moves between traditional statistical modeling and newer AI engineering depending on what the problem needs. A gradient boosting model with well-chosen features often beats something more fashionable, and knowing when that is true saves a lot of time. Either way, I care about the same things: clean data, honest evaluation, tests that run in CI, and outputs other people can trust.

## What I build

- **LLM and retrieval systems** — RAG, embeddings, vector search, LLM-as-a-judge evaluation, prompt and latency logging
- **Production ML** — classification, forecasting, feature engineering, threshold tuning, model monitoring and drift detection
- **Data pipelines** — PySpark and Databricks ETL, medallion architecture, data-quality validation, dbt tests, Airflow orchestration
- **MLOps** — MLflow, Docker, Kubernetes, FastAPI services, GitHub Actions CI, Azure and AWS

## Experience

**AI/ML Engineer, Scale AI** (January 2026 to present)

Python, SQL, and PySpark pipelines for dataset preparation and feature engineering, including automated validation that processed 150K+ records and cut manual preparation time by 30%. Classification models in scikit-learn and PyTorch with cross-validation and threshold tuning to improve minority-class detection. Hugging Face transformers and embeddings for text classification and semantic evaluation, and embedding-based retrieval behind Python REST APIs for similarity search and LLM evaluation. LLM and model variants evaluated with A/B testing, LLM-as-a-judge scoring via the OpenAI API, and LangSmith tracing across quality, latency, and cost. Deployment and monitoring through MLflow, Docker, Kubernetes, Azure, Databricks, and Vertex AI, tracking model quality, data drift, and latency; PySpark optimization cut recurring processing time by 28%, and streaming ingestion was prototyped with Apache Kafka and Spark Streaming.

**Data Scientist, HCLTech** (June 2021 to July 2024)

Churn and demand forecasting for enterprise clients. Engineered 30+ customer-level features, then compared logistic regression, random forest, and gradient boosting under cross-validation and ROC-AUC, improving recall on high-risk customers by 18%. Forecasting models cut error by roughly 15%. Processed 250K+ transaction records with PySpark and Databricks, cutting recurring analytical batch runtime by 35%. Workflows on Airflow, AWS, and MLflow, with Tableau dashboards for the business side.

## Featured projects

### [FinSight — pre-market intelligence platform](https://github.com/prabhathv07/finsight)

[![CI](https://github.com/prabhathv07/finsight/actions/workflows/ci.yml/badge.svg)](https://github.com/prabhathv07/finsight/actions/workflows/ci.yml)

Runs unattended every weekday morning and is [live here](https://finsight-api-7ghk.onrender.com). Pulls about 130 symbols, computes RSI-14 and moving averages, sends a structured summary to Gemini 2.5 Flash, and emails confirmed subscribers. Each briefing is embedded into pgvector, and `POST /ask` answers plain-English questions over the archive with inline date citations. Every LLM call is logged with input, output, model, latency, and status. 68 offline tests across 9 modules.

`FastAPI` `PostgreSQL` `pgvector` `Gemini` `RAG` `SQLAlchemy` `Docker` `GitHub Actions`

### [AI-assisted digital badge classification](https://github.com/prabhathv07/AI_Digital_Badge_Classification)

My NJIT graduate capstone, built for NJIT's Learning and Development Initiative to replace manual taxonomy tagging of digital badges. Deliberately rule-based rather than a fine-tuned model, because staff needed to see why a badge landed in a category and be able to override it: 130+ lexicon phrase patterns, 44 regex rules, and a spaCy verb matcher feed a three-stage engine that assigns category, type, and cognitive level, each with a confidence score, a plain-English explanation, and an audit log entry. 351-test suite in GitHub Actions.

`FastAPI` `React/Vite` `spaCy` `SQLite` `Python` `TDD`

### [NYC taxi medallion pipeline](https://github.com/prabhathv07/nyc-taxi-pipeline)

[![CI](https://github.com/prabhathv07/nyc-taxi-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/prabhathv07/nyc-taxi-pipeline/actions/workflows/ci.yml)

Bronze, silver, and gold pipeline over 5,972,150 real NYC TLC yellow taxi trips. PySpark cleaning with explicit data-quality rules, dbt gold marts with 23 data-quality tests, a daily Airflow DAG, and a Streamlit dashboard. CI runs the pipeline end to end on every push.

`PySpark` `dbt` `DuckDB` `Airflow` `Streamlit` `Docker` `GitHub Actions`

### [StarCoder2 self-alignment pipeline](https://github.com/prabhathv07/StarCoder2-Self-Alignment-Pipeline)

Adaptation of the self-instruct method to TypeScript: streams source files from The Stack v2, extracts functions with tree-sitter, filters seed examples through automated validation, generates instruction-response pairs with StarCoder2-3B through vLLM, and drops low-confidence outputs with an LLM-as-a-judge stage.

`Python` `vLLM` `StarCoder2` `Hugging Face` `PyTorch` `tree-sitter`

### [Olist SQL analysis and A/B experiment](https://github.com/prabhathv07/olist-sql-experimentation)

[![CI](https://github.com/prabhathv07/olist-sql-experimentation/actions/workflows/ci.yml/badge.svg)](https://github.com/prabhathv07/olist-sql-experimentation/actions/workflows/ci.yml)

Hypothesis test on 96,096 real Olist customers: do customers who first pay by credit card come back more often than those who first pay by boleto? DuckDB window-function cohort analysis and a two-proportion z-test say no (2.07% vs 2.10%, p = 0.76), with power analysis showing the test could detect gaps of 0.34 percentage points or larger — a confident null, not an underpowered one.

`Python` `DuckDB` `SQL` `statsmodels` `SciPy` `pandas`

### [Cryptocurrency market analysis on Hadoop](https://github.com/prabhathv07/crypto-hadoop-analysis)

Three MapReduce jobs on a 4-node AWS EC2 Hadoop cluster, processing 2 GB of OHLCV tick data across 100+ trading pairs: volatility rankings, open-to-close performance, and cumulative volume with peak timestamps.

`Java` `Apache Hadoop` `MapReduce` `HDFS` `AWS EC2`

## Tech stack

**Programming and data:** Python · SQL · Java · TypeScript · PySpark · pandas · NumPy · SciPy

**Machine learning and deep learning:** PyTorch · TensorFlow · scikit-learn · XGBoost · Logistic Regression · Random Forest · Gradient Boosting · Feature Engineering · Cross-Validation · Precision/Recall · ROC-AUC · Threshold Tuning

**Statistics and experimentation:** Statistical Modeling · Hypothesis Testing · A/B Testing · Forecasting · Exploratory Data Analysis

**NLP:** Transformers · Hugging Face · spaCy · Text Classification · Embeddings · Semantic Search · Fine-Tuning · PEFT / LoRA

**Generative AI and LLMs:** RAG · Vector Search · Prompt Engineering · LLM Evaluation · LLM-as-a-Judge · LangChain · LangSmith · OpenAI API · Azure OpenAI · Google Gemini API · vLLM

**Big data and data engineering:** Apache Spark · Spark Streaming · Apache Kafka · Apache Flink · Delta Lake · Databricks · Medallion Architecture · DuckDB · Apache Airflow · dbt · ETL / ELT · Data Quality Validation

**MLOps and deployment:** MLflow · Model Serving · Model Monitoring · Data Drift Detection · Docker · Kubernetes · CI/CD · GitHub Actions · Git

**Cloud:** Vertex AI (Google Cloud) · Microsoft Azure · Azure AI Search · AWS · AWS SageMaker · Amazon S3

**APIs, databases, and visualization:** FastAPI · Pydantic · REST APIs · PostgreSQL · pgvector · SQLite · SQLAlchemy · React · Power BI · Tableau · Streamlit

## Education

M.S. Data Science, Computational Track, New Jersey Institute of Technology, Ying Wu College of Computing. Graduated May 2026, GPA 3.7/4.0.

## Certifications

- AI Fluency for Builders — Anthropic Education
- Introduction to Agent Skills — Anthropic Education
- AI Fluency: Framework & Foundations — Anthropic Education
- Supervised Machine Learning: Regression & Classification — Coursera
- Google Cloud Network Engineer Professional Certificate — Coursera

## Contact

- [Portfolio](https://prabhathv07.github.io)
- [LinkedIn](https://www.linkedin.com/in/prabhath-vipparthi-90544b225/)
- [prabhathvipparthi7@gmail.com](mailto:prabhathvipparthi7@gmail.com)
