# Hi there, I'm Warunchai Chaipanya 👋

An engineer with an **M.S. in Data Science and Analytics (KMITL)** and **4 years of industrial experience as an Estimate Engineer** (Phelps Dodge). Focused on transforming raw industrial, macroeconomic, and unstructured data into actionable insights and high-accuracy predictive models.

- 🎯 **Target Roles:** Data Scientist | Data Engineer | AI / ML Engineer
- 🌐 **Portfolio Hub:** [Warunchai Chaipanya | Data Science & Analytic Portfolios](https://app.notion.com/p/Warunchai-Chaipanya-3f777ec2ac418009a402dae9039511a4)

---

### 🛠️ Tech Stack
- **Languages & Data:** Python, SQL, Pandas, SQLAlchemy, Scikit-Learn, Statsmodels
- **Data Engineering & ELT:** Apache Airflow 3, dbt-core, PostgreSQL 16, Docker, Docker Compose, Open-Meteo API, DBeaver
- **Machine Learning & NLP:** Supervised Learning, Unsupervised Learning, Deep Learning, Hugging Face (`transformers`, `peft`, `bitsandbytes`), DistilBERT, Streamlit

---

### 🚀 Featured Projects

#### 1. [Chiang Mai Air Quality Automated ELT Pipeline](https://github.com/warunchai-lab/aq_cm_pipeline)
Containerized hourly ELT pipeline ingesting Chiang Mai air quality metrics (PM2.5, PM10, dust, CO₂, CO, NO₂, SO₂, O₃, CH₄) from the Open-Meteo Air Quality API into **PostgreSQL 16**, transforming into a **Star Schema** with **dbt**, and orchestrated via **Apache Airflow 3**.
- **Reliability & Atomicity:** Idempotent `DELETE-INSERT` inside a single SQLAlchemy transaction (`with engine.begin() as conn:`), 5-minute HTTP caching (`requests-cache`), exponential-backoff retries, and forecast filtering.
- **Dynamic Load Mode:** Automatically runs a **7-day initial backfill** when empty, then switches to a **1-day incremental load**.
- **Layered Modeling & Testing:** `raw.cnx_air_quality` → `analytics_staging.stg_air_quality` (view) → `analytics_marts` (`dim_date` & `fct_hourly_aqi` with MD5 surrogate key and PM2.5 severity levels), validated by `dbt test` (`unique`, `not_null`).
- **Tech Stack:** Python, SQL, SQLAlchemy, Open-Meteo API, PostgreSQL 16, dbt-core, Apache Airflow 3, Docker Compose

#### 2. [News Topics Classifier (QLoRA & DistilBERT)](https://github.com/warunchai-lab/news-topics-classifier-distilbert)
End-to-end NLP text classification project fine-tuning **DistilBERT** with **4-bit NormalFloat (`nf4`) quantization (QLoRA)** on `fancyzhx/ag_news` (120,000 train / 7,600 test samples across 4 topics), deployed via an interactive **Streamlit** web app.
- **Key Results (Best of 4 Experiments on T4 GPU):** Improved zero-shot baseline accuracy from **25.00% → 92.64%** (**0.93 Macro F1**) using `distilbert-base-cased`, LoRA $r=64$, 3 epochs.
- **Model Optimization:** Reduced model memory footprint by **33%** (from 251 MB to 168.8 MB) via `bitsandbytes` and `peft` adapters.
- **Tech Stack:** Python, Hugging Face (`transformers`, `peft`, `bitsandbytes`), DistilBERT, Streamlit, Google Colab (T4 GPU)
