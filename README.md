<h1 align="center">Prabhath Vinay Vipparthi</h1>

<p align="center">
  <strong>AI/ML Engineer | LLM &amp; RAG Systems, NLP, LLM Evaluation | Python, PyTorch, Databricks</strong><br/>
  LLM/RAG applications, NLP classification, model evaluation, and data pipelines<br/>
  <sub>AI/ML Engineer at Scale AI · M.S. Data Science, NJIT</sub>
  <br/><br/>
  <a href="https://prabhathv07.github.io">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/prabhath-vipparthi-90544b225/">LinkedIn</a> ·
  <a href="mailto:prabhathvipparthi7@gmail.com">Email</a>
</p>

---

## About

I am an AI/ML Engineer at Scale AI with about four years of experience across Scale AI and HCLTech. My work includes LLM/RAG applications, NLP classification, model evaluation, and data pipelines. Before Scale AI, I worked as a Data Scientist at HCLTech on churn and demand forecasting. I also hold an M.S. in Data Science from NJIT.

My work moves between traditional statistical modeling and newer AI engineering depending on what the problem needs. A gradient boosting model with well-chosen features often beats something more fashionable, and knowing when that is true saves a lot of time. Either way, I care about the same things: clean data, honest evaluation, tests that run in CI, and results that are clear to review.

## What I work on

- **LLM and retrieval systems** — RAG, embeddings, vector search, LLM-as-a-judge evaluation, prompt and latency logging
- **ML models** — classification, forecasting, feature engineering, threshold tuning, model monitoring and drift detection
- **Data pipelines** — PySpark and Databricks ETL, medallion architecture, data-quality validation, dbt tests, Airflow orchestration
- **Deployment and monitoring** — MLflow, Docker, FastAPI services, GitHub Actions CI, Azure and AWS

## Experience

**AI/ML Engineer, Scale AI** (January 2026 to present)

Python, SQL, and PySpark pipelines for dataset preparation and feature engineering, including automated validation that processed 150K+ records and cut manual preparation time by 30%. Classification models in scikit-learn and PyTorch with cross-validation and threshold tuning to improve minority-class detection. Hugging Face transformers and embeddings for text classification and semantic evaluation, and embedding-based retrieval behind Python REST APIs for similarity search and LLM evaluation. LLM and model variants evaluated with A/B testing, LLM-as-a-judge scoring via the OpenAI API, and LangSmith tracing across quality, latency, and cost. Supported deployment and monitoring with MLflow, Docker, Azure, Databricks, and Vertex AI, tracking model quality, data drift, and latency. PySpark optimization cut recurring processing time by 28%.

**Data Scientist, HCLTech** (June 2021 to July 2024)

Churn and demand forecasting for enterprise clients. Engineered 30+ customer-level features, then compared logistic regression, random forest, and gradient boosting under cross-validation and ROC-AUC, improving recall on high-risk customers by 18%. Forecasting models cut error by roughly 15%. Processed 250K+ transaction records with PySpark and Databricks, cutting recurring analytical batch runtime by 35%. Workflows used Airflow, AWS, and MLflow.

## Featured projects

### [FinSight — pre-market intelligence platform](https://github.com/prabhathv07/finsight)

[![CI](https://github.com/prabhathv07/finsight/actions/workflows/ci.yml/badge.svg)](https://github.com/prabhathv07/finsight/actions/workflows/ci.yml)

Runs on weekday mornings and is [live here](https://finsight-api-7ghk.onrender.com). It pulls about 130 symbols, computes RSI-14 and moving averages, sends a structured summary to Gemini 2.5 Flash, and emails confirmed subscribers. Each briefing is embedded into pgvector, and the token-gated `POST /ask` endpoint answers plain-English questions over the archive with inline date citations. I also added read-only MCP tools and an offline retrieval-evaluation fixture with 36 chunks and 28 queries to check ranking quality; those are sample-fixture results, not a production benchmark. LLM calls are logged with input, output, model, latency, and status. I also added a LangChain integration (custom retriever, structured tools, and a structured answer chain with citation validation) and Kubernetes Kustomize manifests with probes, resource limits, and ConfigMap/Secret wiring; the manifests are validated, not a live-cluster production deployment. The project has 146 tests.

`FastAPI` `PostgreSQL` `pgvector` `Gemini` `RAG` `LangChain` `MCP` `Kubernetes` `SQLAlchemy` `Docker` `GitHub Actions`

### [AI-assisted digital badge classification](https://github.com/prabhathv07/AI_Digital_Badge_Classification)

My NJIT graduate capstone: an explainable prototype for classifying digital badges against a locked taxonomy. It is deliberately rule-based rather than a trained ML model, because reviewers need to see why a badge landed in a category and be able to override it. The showcase includes sanitized excerpts from the work: 130+ lexicon phrase patterns, 44 regex rules, and a spaCy verb matcher feed a three-stage engine that assigns category, type, and cognitive level, each with a confidence score, a plain-English explanation, and an audit log entry. The capstone team documented a 351-test suite for the full codebase, which is not included in the public showcase.

`FastAPI` `React/Vite` `spaCy` `SQLite` `Python` `TDD`

### [NYC taxi medallion pipeline](https://github.com/prabhathv07/nyc-taxi-pipeline)

[![CI](https://github.com/prabhathv07/nyc-taxi-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/prabhathv07/nyc-taxi-pipeline/actions/workflows/ci.yml)

Bronze, silver, and gold pipeline over NYC TLC yellow taxi trips. The Snowflake stage/COPY and SQL silver layers reconciled 5,972,150 bronze rows, 5,443,386 silver rows, and $149.1M in revenue. The dbt gold marts include 30 data tests, and the Snowflake build passed 39 checks twice. I also added a streaming layer: an idempotent Kafka replay producer with a versioned event schema, Flink event-time demand windows with watermarks and late-data handling, and Spark Structured Streaming micro-batch data-quality reconciliation with checkpointing and deduplication, covered by 13 offline tests and a smoke fixture; the live Kafka/Flink/Spark stack has not been run yet. The project also includes a daily Airflow DAG and a Streamlit dashboard.

`PySpark` `Snowflake` `dbt` `Apache Kafka` `Apache Flink` `Spark Structured Streaming` `DuckDB` `Airflow` `Streamlit` `Docker` `GitHub Actions`

### [StarCoder2 self-alignment pipeline](https://github.com/prabhathv07/StarCoder2-Self-Alignment-Pipeline)

Adaptation of the self-instruct method to TypeScript: streams source files from The Stack v2, extracts functions with tree-sitter, filters seed examples through automated validation, generates instruction-response pairs with StarCoder2-3B through vLLM, and drops low-confidence outputs with an LLM-as-a-judge stage. I also added a PEFT/LoRA fine-tuning stage (Transformers + PEFT) with prompt-masked instruction formatting and held-out loss/perplexity evaluation; in a small CPU smoke run on DistilGPT2, held-out perplexity improved from 31.84 to 19.90 with 0.49% trainable parameters. That smoke run proves the training loop at small scale; StarCoder2 itself has not been fine-tuned yet.

`Python` `vLLM` `StarCoder2` `Hugging Face` `PyTorch` `PEFT / LoRA` `Fine-Tuning` `tree-sitter`

### [Olist SQL analysis and A/B experiment](https://github.com/prabhathv07/olist-sql-experimentation)

[![CI](https://github.com/prabhathv07/olist-sql-experimentation/actions/workflows/ci.yml/badge.svg)](https://github.com/prabhathv07/olist-sql-experimentation/actions/workflows/ci.yml)

Hypothesis test on 96,096 real Olist customers: do customers who first pay by credit card come back more often than those who first pay by boleto? DuckDB window-function cohort analysis and a two-proportion z-test say no (2.07% vs 2.10%, p = 0.76), with power analysis showing the test could detect gaps of 0.34 percentage points or larger — a confident null, not an underpowered one.

`Python` `DuckDB` `SQL` `statsmodels` `SciPy` `pandas`

## Technical stack

Tools across professional work and projects. Tools added through the projects above are project experience, not professional or production experience.

**Programming and data:** Python · SQL · TypeScript · PySpark · pandas · NumPy · SciPy

**Machine learning:** PyTorch · TensorFlow · scikit-learn · XGBoost · Logistic Regression · Random Forest · Gradient Boosting · Feature Engineering · Cross-Validation · Precision/Recall · ROC-AUC · Threshold Tuning

**Statistics and experimentation:** Statistical Modeling · Hypothesis Testing · A/B Testing · Forecasting · Exploratory Data Analysis

**NLP:** Transformers · Hugging Face · spaCy · Text Classification · Embeddings · Semantic Search

**Generative AI and LLMs:** RAG · Vector Search · LangChain · PEFT / LoRA · Fine-Tuning · Prompt Engineering · LLM Evaluation · LLM-as-a-Judge · LangSmith · OpenAI API · Google Gemini API · vLLM

**Data engineering:** Apache Spark · Spark Streaming · Apache Kafka · Apache Flink · Delta Lake · Databricks · Snowflake · Medallion Architecture · DuckDB · Apache Airflow · dbt · ETL / ELT · Data Quality Validation

**Deployment and monitoring:** MLflow · Model Monitoring · Data Drift Detection · Docker · Kubernetes · CI/CD · GitHub Actions · Git

**Reporting:** Power BI · Tableau

**Cloud:** Vertex AI (Google Cloud) · Microsoft Azure · AWS

**APIs and databases:** FastAPI · Pydantic · REST APIs · PostgreSQL · pgvector · SQLite · SQLAlchemy · React · Streamlit

## Education

M.S. Data Science, Computational Track, New Jersey Institute of Technology, Ying Wu College of Computing. Graduated May 2026, GPA 3.7/4.0.

## Contact

- [Portfolio](https://prabhathv07.github.io)
- [LinkedIn](https://www.linkedin.com/in/prabhath-vipparthi-90544b225/)
- [prabhathvipparthi7@gmail.com](mailto:prabhathvipparthi7@gmail.com)
