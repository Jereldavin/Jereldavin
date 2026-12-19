# Jereldavin Igvander

**Data Science Student at BINUS University (GPA 3.44 / 4.00)** · Jakarta, Indonesia  
Building end-to-end **ETL/ELT data pipelines**, **Business Intelligence (BI) dashboards**, and **Machine Learning & LLM/RAG** projects.

> [!TIP]
> **Internship Availability (Feb 2027 – Jan 2028 · 12 Months · Onsite / Hybrid / Remote):** Seeking internships in **Data Engineering**, **Data Analytics / Business Intelligence**, **Data Science**, or **AI / Machine Learning**.  
> **Explore my interactive portfolio:** [**jereldavin-portfolio.vercel.app →**](https://jereldavin-portfolio.vercel.app/)

[![Portfolio](https://img.shields.io/badge/Portfolio-111827?style=flat-square&logo=vercel&logoColor=white)](https://jereldavin-portfolio.vercel.app/) [![CV](https://img.shields.io/badge/CV%20%2F%20Resume-2563EB?style=flat-square&logo=googledocs&logoColor=white)](https://drive.google.com/file/d/1V5uKs2kt6bi_Ol9EcShfcEPP6srlqRmO/view?usp=sharing) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/jereldavin) [![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:Jereldavinigvander@gmail.com)

---

### Core Focus

- **Data Engineering & Pipelines:** Building automated **ETL / ELT** pipelines from REST APIs and CSV/relational sources into **Data Warehouses** and **Data Marts** (**Medallion Architecture**, **Kimball Star Schema**) using **Apache Airflow** and **dbt**, gated by automated **data quality & reconciliation tests**.
- **Data Analytics & Business Intelligence (BI):** Performing **data cleaning**, **exploratory data analysis (EDA)**, **data validation**, and **KPI monitoring**, and building interactive **Power BI (DAX, Star Schema modeling)**, **Metabase**, and **Microsoft Excel** reports and dashboards backed by structured analytical tables.
- **Data Science, Machine Learning & AI:** Developing end-to-end ML and **Generative AI** workflows covering **data preprocessing**, **feature engineering**, **predictive modeling** (classification & imbalanced learning), **hyperparameter tuning**, **model evaluation**, **Computer Vision (CNN / transfer learning)**, **LLM / RAG** pipelines, and interactive **Streamlit** model deployment.

---

### Selected Projects

#### Data Engineering, Warehousing & Business Intelligence

- **[Stripe Incremental ELT Pipeline](https://github.com/Jereldavin/stripe-elt-pipeline)**  
  Built a self-hosted **ELT** pipeline ingesting **Stripe REST JSON API** (or offline Stripe-schema JSON) via `dlt` into **DuckDB**, orchestrated with **Apache Airflow + Astronomer Cosmos** and modeled in **dbt** (Bronze → Silver → Gold Star Schema). Implemented hybrid incremental ingestion, 7-day late-arriving refund merge logic, **31 automated data quality & financial reconciliation tests** (`net = gross - fee - refund`, `ARR = 12 * MRR`, MRR waterfall parity), Parquet/CSV export, and an optional Power BI Service REST API refresh script.
- **[Olist E-Commerce Medallion Pipeline](https://github.com/Jereldavin/Olist-Airflow-Pipeline)**  
  Built an **Apache Airflow 3.4**, **PostgreSQL 16**, and **Docker** Medallion pipeline on ~100K Brazilian e-commerce orders (9 datasets). Ingests raw CSVs via native PostgreSQL `COPY`, runs atomic Bronze → Silver → Gold SQL transformations, enforces automated **SQL data quality checks** (`SQLCheckOperator`, `SQLColumnCheckOperator`, `SQLTableCheckOperator`), and feeds downstream **Metabase** and **Power BI** dashboards.
- **[Olist E-Commerce Executive Dashboard (Power BI)](https://github.com/Jereldavin/Ollist-powerbi-dashboard)**  
  Built an interactive **Power BI** dashboard over the Olist Gold tables (`daily_revenue`, `delivery_performance`, `category_performance`, `customer_reviews`) using a **Star Schema semantic model** (`Date` dimension + **DAX** `_Measures`) for **KPI monitoring** (Total Revenue, Total Orders, AOV, On-Time Delivery %, Avg Review Score), Top-7 category revenue, and review score vs. delivery status analysis.
- **[Databricks CDC Lakehouse (DLT & SCD Type 2)](https://github.com/Jereldavin/cdc-lakehouse)**  
  Exploratory **Databricks Delta Live Tables (DLT)** and Unity Catalog pipeline ingesting Debezium CDC JSON files with Auto Loader schema evolution, tracking customer history via **SCD Type 1 & SCD Type 2** (`APPLY CHANGES INTO`), and serving point-in-time Gold **data marts** alongside a Lakeview dashboard.
- **[Czech Banking Data Modeling (dbt)](https://github.com/Jereldavin/dbt-czech-bank)**  
  Modeled legacy PKDD'99 banking tables in **dbt** into a **Kimball Star Schema** (`dim_customers`, `dim_accounts`, `fact_transactions`, `fact_loans`), resolving client–account fan-outs with ephemeral intermediate models, MD5 surrogate keys, an incremental merge `fact_transactions` table, and automated schema/referential integrity tests.

#### AI, LLMs, Machine Learning & Data Science

- **[Crypto News Archive RAG QA (LLM / Generative AI)](https://www.kaggle.com/code/jereldavinigvander/crypto-archive-rag)**  
  Built a **Retrieval-Augmented Generation (RAG)** question-answering pipeline over a 1,270-post Telegram crypto-news archive (38 channels) using **LangChain**, **ChromaDB**, MiniLM embeddings, and **Qwen2.5-3B**, enforcing source citations, out-of-context refusal, and **LLM-as-a-Judge** evaluation.
- **[Credit Score Classification & Live App](https://github.com/Jereldavin/creditlocal)** · [Live Streamlit Demo](https://creditlocal-bq7n6692srwyee6d9mkzxg.streamlit.app/)  
  Built a modular OOP **Scikit-learn** classification pipeline featuring regex **data cleaning**, outlier masking, **PII column removal**, and **MLflow** experiment tracking (`Logistic Regression`, `Random Forest`, `Gradient Boosting`), deployed as a live interactive app on **Streamlit Community Cloud**.
- **[Bank Term Deposit Subscription Prediction](https://github.com/Jereldavin/Term-Deposit-Subscription-Prediction)**  
  Built an imbalanced **predictive modeling** pipeline on 41,188 banking marketing records (11.3% subscribe) with **EDA**, **feature engineering**, leakage-free in-fold **SMOTE** resampling, and 3-fold Stratified `GridSearchCV` **hyperparameter tuning** in **Scikit-learn** and **XGBoost**; champion Random Forest + SMOTE reached **0.7531 test ROC-AUC**, **0.5201 F1**, and **2.8x** lead capture over baseline.
- **[Real-Time Rain Prediction (PySpark MLlib)](https://github.com/Jereldavin/Real-Time-Rain-Prediction)**  
  Built a **PySpark** classification pipeline ingesting live Jakarta weather data from **Open-Meteo** and **MET Norway REST APIs**, assembling features with `VectorAssembler`, and evaluating a **PySpark MLlib** Logistic Regression model (**0.883 test ROC-AUC**).
- **[Disaster Image Classification (Computer Vision)](https://github.com/Jereldavin/Disaster-Classification)**  
  Conducted a comparative **Deep Learning / Computer Vision** study in **TensorFlow / Keras** evaluating a custom CNN baseline against **MobileNetV2** transfer learning (<2.5M parameters) with data augmentation across 4 disaster image categories (**~88% test accuracy**).

---

### Technical Skills

| Category | Skills & Technologies |
| :--- | :--- |
| **Languages** | Python, SQL, R |
| **Data Engineering & Concepts** | Apache Airflow, dbt, PySpark, ETL / ELT, Data Pipelines, Data Warehousing, Data Marts, Medallion Architecture (Bronze / Silver / Gold), Kimball Dimensional Modeling, Star Schema, Incremental Modeling, Data Quality Testing & Reconciliation, Pipeline Automation |
| **Databases** | PostgreSQL, DuckDB, MySQL |
| **Analytics & Business Intelligence** | Power BI (DAX, Star Schema Data Modeling), Metabase, Microsoft Excel (Pivot Tables, Formulas), Pandas, NumPy, Matplotlib, Exploratory Data Analysis (EDA), Data Cleaning, Data Validation, KPI Monitoring, Data Visualization, Interactive Dashboards |
| **Machine Learning, Deep Learning & AI** | Machine Learning, Deep Learning, Generative AI (LLM / RAG), Computer Vision (Image Classification, CNN, Transfer Learning), Scikit-learn, TensorFlow, Keras, XGBoost, LangChain, ChromaDB, Data Preprocessing, Feature Engineering, Predictive Modeling, Hyperparameter Tuning, Model Evaluation, MLflow |
| **Tools & Deployment** | Docker, Git, GitHub, Streamlit, REST API Integration, Model Deployment, Technical Documentation |

---

### Education & Certifications

- **B.Sc. in Data Science**, Bina Nusantara (BINUS) University — Jakarta, Indonesia *(2024 – 2028 · GPA: 3.44 / 4.00)*
- **Associate Data Engineer** — DataCamp
- **dbt Fundamentals** — dbt Labs
- **Databricks Fundamentals** — Databricks
- **SQL (Intermediate)** — HackerRank
- **Python (Basic)** — HackerRank
- **Introduction to Data Engineering in Google Cloud (GCP)** — Google Cloud
