
![](https://img.shields.io/badge/ML%20Engineer-4169E1?style=for-the-badge&logo=python&logoColor=white)&nbsp;&nbsp;![](https://img.shields.io/badge/Nairobi%2C%20Kenya%20🇰🇪-4169E1?style=for-the-badge&logo=googlemaps&logoColor=white)&nbsp;&nbsp;![](https://img.shields.io/badge/10%2B%20Years%20Analytics-4169E1?style=for-the-badge&logo=databricks&logoColor=white)&nbsp;&nbsp;![](https://img.shields.io/badge/12%20Systems%20Shipped-brightgreen?style=for-the-badge&logo=amazonaws&logoColor=white)

### Fraud and credit-risk ML first, plus climate and Kiswahili AI. Built in Nairobi, for African data.

<table>
<tr>
<td width="55%" valign="top">

I'm an ML engineer in Nairobi with 10+ years of analytics experience: 7 delivering data science to the C-suite, 4 building production ML systems in Python (XGBoost, dbt, Airflow, Kafka, FastAPI). 12 systems shipped on AWS and GCP.

I build the layer around the model: fraud scores shaped for case management, credit risk outputs shaped for capital and pricing, portfolio metrics shaped for provisioning and regulatory reporting. Public data, not a live bank, but built to the standard a regulator would ask for. A model that can't be explained to a regulator, or doesn't plug into the system that acts on it, isn't finished.

Same discipline every time: the right metric, leakage-free evaluation, monitoring, and an honest answer to "what happens to this score after it's produced?"

Done: re-evaluated my fraud, churn and credit-risk models (leakage-free evaluation, calibration, cost-based thresholds, sealed tests, model cards). Next: cloud architecture, LLM and agent systems with evals and guardrails, then fraud and identity AI.

Tunajijengea sisi wenyewe. 🇰🇪

</td>
<td width="45%" align="center" valign="top">
<img src="https://raw.githubusercontent.com/abhisheknaiidu/abhisheknaiidu/master/code.gif" width="100%" alt="ML Engineer coding"/>
</td>
</tr>
</table>

---

<table>
<tr>
<td width="50%" valign="top">

📍 **Nairobi, Kenya** &nbsp;|&nbsp; ✉️ [ngangam93@gmail.com](mailto:ngangam93@gmail.com)

🔭 **Now:** Phase 2 — step 2.1 done (churn, fraud and credit risk re-evaluated)
🌱 **Next:** Terraform + ECS, then Kubernetes

</td>
<td width="50%" valign="top" align="center">

![Systems](https://img.shields.io/badge/Systems%20Built-12-4169E1?style=for-the-badge)
![Phase](https://img.shields.io/badge/Now-Phase%202-orange?style=for-the-badge)

*"Data is only as powerful as the institution's willingness to act on it."*

</td>
</tr>
</table>

## 🔥 Selected Results

| Achievement | Detail |
|-------------|--------|
| 🎯 **Real-time fraud detection** | 284,807 transactions · Random Forest · Kafka streaming · 22ms API response · sealed-test PR-AUC 0.879 (95% range 0.816-0.936), threshold fixed beforehand, model card and tests |
| 💳 **Credit risk scoring + SHAP explainability** | XGBoost · SHAP waterfall per decision · audit-trail-friendly · sealed-test ROC-AUC 0.694 on 2014 loans (time-based split, calibrated) |
| 📊 **Loan Portfolio at Scale** | 221,518 loans · BigQuery + dbt + Airbyte · 5-task Airflow DAG, fully automated · Looker Studio dashboard |
| 🌍 **Deforestation Risk Classifier** | GFW satellite API · Random Forest · SageMaker Training Jobs · S3 Parquet · East Africa · scipy KS + PSI drift monitoring |
| 🌍 **Environmental anomaly detection** | ARIMA RMSE 9.93 µg/m³ (beat LSTM 19.46, Prophet 22.05) · PM2.5 spike 469 µg/m³ detected · 11,998 OpenAQ readings |
| 📊 **Institutional M&E Architecture** | 50+ KPIs · Results-Based Management · World Bank KYEOP: A-rating from Ministry of Public Service |
| 🏆 **Best Paper Award** | 22nd International ICIT · Beijing Institute of Technology · 2018 · 34 countries |

---

## 🚀 Production ML Systems

*12 end-to-end ML systems on real data, from fraud and credit risk to air quality and satellite forest monitoring. Phase 2 is in progress: the core models are re-evaluated with leakage-free evaluation and sealed tests (step 2.1 done); cloud architecture is next.*

![Progress](https://geps.dev/progress/40?successColor=4169E1) **Phase 1 complete — 12 systems shipped · Phase 2 in progress**

| Week | Project | Stack | Status |
|------|---------|-------|--------|
| **01** | Churn Prediction Pipeline | XGBoost · FastAPI · Docker · PostgreSQL · Grafana | ✅ [Repo](https://github.com/M20Jay/churn-prediction-pipeline) · ✅ rigour pass |
| **02** | Real-Time Fraud Detection | Random Forest · Kafka · Redis · FastAPI · Docker · Grafana | ✅ [Repo](https://github.com/M20Jay/fraud-detection-pipeline) · ✅ rigour pass |
| **03** | Customer Segmentation | KMeans · PCA · MLflow · Evidently · Streamlit · FastAPI · Docker | ✅ [Repo](https://github.com/M20Jay/customer-segmentation) |
| **04** | RAG Document Search System *(evolving toward LangChain · FAISS · pgvector · RAGAS · Langfuse)* | LaBSE · ChromaDB · FastAPI · pypdf · Docker | ✅ [Repo](https://github.com/M20Jay/rag-unep-documents) |
| **05** | Credit Risk Scoring + Propensity + RFM | XGBoost · SHAP · ADASYN · DVC · RFM · FastAPI · PostgreSQL · Grafana · Docker | ✅ [Repo](https://github.com/M20Jay/credit-risk-scoring-pipeline) · ✅ rigour pass |
| **06** | Environmental Anomaly Detection + Time Series 🌍 | ARIMA · Prophet · LSTM (PyTorch) · Isolation Forest · Streamlit · FastAPI · Docker | ✅ [Repo](https://github.com/M20Jay/air-quality-anomaly-detection) |
| **07** | Recommendation System | Item-CF · SVD · scikit-surprise · FastAPI · Streamlit · PostgreSQL · Docker | ✅ [Repo](https://github.com/M20Jay/recommendation-system) |
| **08** | MLOps Automation | MLflow · DVC · Evidently AI · GitHub Actions · Prefect | ✅ Complete |
| **09** | Apache Airflow — Pipeline Orchestration | Airflow · DAGs · Scheduling · Docker · LocalExecutor | ✅ [Repo](https://github.com/M20Jay/airflow-mlops-pipeline) |
| **10** | AWS Deep Dive — Permanent Infrastructure | Elastic IP · Route 53 · Nginx · HTTPS · S3 · RDS | ✅ Complete |
| **11** | Environmental Capstone 🌍 | GFW API · Random Forest · SageMaker Training Jobs · S3 Parquet · scipy drift · FastAPI · Docker | ✅ [Repo](https://github.com/M20Jay/week11-forest-capstone) |
| **12** | Loan Portfolio at Scale — Modern Data Stack | PySpark · BigQuery · BigQuery ML · Airbyte · dbt · CLV · Looker Studio | ✅ [Repo](https://github.com/M20Jay/loan-portfolio-analysis) |

**Parked prototype:** Account Takeover / Behavioral Anomaly Detection → [account-takeover-detection](https://github.com/M20Jay/account-takeover-detection) · resumes in Phase 8 (2027 track).

### 🔧 Phase 2 — In progress

| Step | Project | Stack | Status |
|------|---------|-------|--------|
| **2.1** | Evaluation rigour pass: churn, fraud, credit risk | StratifiedKFold · imblearn Pipeline · OOF thresholds · time-based splits · isotonic / Platt calibration · PR-AUC · cost-based threshold · sealed test · drift · tests + CI · model card | ✅ Done (churn ✅ · fraud ✅ · credit risk ✅) |
| **2.2** | Cloud architecture reference build: Terraform + ECS, private networking, managed data | Terraform · VPC (private subnets) · ALB · ECR · ECS Fargate · RDS · S3 · IAM · Secrets Manager · multi-AZ and cost notes · architecture diagram · teardown script | ⏳ Planned |
| **2.3** | Data engineering core | SQL window functions · star schema + SCDs · dbt tests · Airflow · Great Expectations · lineage · data contracts · PySpark batch · Snowflake and BigQuery warehouse targets (dbt on both) | ⏳ Planned |
| **2.4** | Kubernetes on EKS + Helm | Terraform EKS · Helm · probes · HPA + KEDA · RBAC + network policies · pod security basics + image scanning · break-and-recover drill | ⏳ Planned |
| **2.5** | CI/CD with rollback; observability; governance | GitHub Actions · secrets management (AWS Secrets Manager, no secrets in code or images) · Prometheus · Grafana · SLOs · Evidently alerts · MLflow registry · model cards · audit trail · data provenance | ⏳ Planned |
| **2.6** | Azure rebuild of the data pipeline | Data Factory or Fabric · Databricks · Power BI · Terraform | ⏳ Planned |

<details>
<summary><b>▶ Phases 3–8: what comes next (click to expand)</b></summary>

| Step | Project | Stack | Status |
|------|---------|-------|--------|
| **Phase 3** | **LLM and agents** | | |
| **3.0** | Neural network foundations in PyTorch | training loop from scratch · CNN · transfer learning · Vision Transformer · error analysis · model card | ⏳ Planned |
| **3.1** | RAG v2 | modular src/ structure · tests per component · pgvector · hybrid retrieval · RAGAS · Langfuse · FastAPI | ⏳ Planned |
| **3.2** | LLM serving + guardrails | vLLM · evaluation harness · regression tests | ⏳ Planned |
| **3.3** | Fine-tuning | LoRA · QLoRA · PEFT · model card | ⏳ Planned |
| **3.4** | Agents + MCP | LangGraph · MCP · tool use · memory | ⏳ Planned |
| **3.5** | Second-cloud LLM service | Azure OpenAI / Bedrock · same service on both clouds | ⏳ Planned |
| **3.6** | Multimodal: image-text retrieval and a vision-language model feeding RAG v2 | CLIP-style embeddings · VLM · pgvector · evaluation | ⏳ Planned |
| **Phase 4** | **Applied science** | | |
| **4.1** | Experimentation | A/B test simulation · Bayesian A/B testing (Beta-Binomial, expected loss) · confounders · observational vs randomised | ⏳ Planned |
| **4.2** | SIR / SEIR epidemiology 🌍 (short extension) | SciPy ODEs · R0 · scenarios · Prophet/ARIMA comparison · MLflow · Streamlit | ⏳ Planned |
| **4.3** | Intelligent Supply Chain (short extension) | Demand forecasting · supplier risk · anomaly detection | ⏳ Planned |
| **Phase 5** | **Data engineering depth** | | |
| **5.1–5.5** | Feature stores, Spark tuning, streaming + data contracts at scale, governance, API design | Feast · PySpark · Kafka · lineage · versioned APIs | ⏳ Planned |
| **Phase 6** | **Security and reliability** | | |
| **6.1–6.6** | Security + IAM, model governance, inference optimisation (ONNX export, quantisation, Triton vs FastAPI serving), reliability + SLOs, time-series backtesting | least privilege · model cards · ONNX · Triton · quantisation · load testing · rolling-origin backtests | ⏳ Planned |
| **Phase 7** | **Capstone** | | |
| **7.1–7.3** | Kiswahili RAG + agent system on Kubernetes 🌍 | AfriBERTa · LaBSE · pgvector · LangGraph · Kubernetes · monitoring · evaluation | ⏳ Planned |
| **7.4–7.6** | Portfolio hardening, system design drills, final review | READMEs · diagrams · 10 worked system designs | ⏳ Planned |
| **Phase 8** | **Fraud, identity and financial-crime AI (2027 track)** | | |
| **8.1** | Account takeover / behavioural anomaly detection (resumes the parked prototype) | Behavioural features · cost-based allow / step-up / block · reason codes · latency budget | ⏳ Planned |
| **8.2** | Document fraud (KYC) | Classical OCR vs vision-language model vs hybrid · field-level accuracy · hallucination cases · validation checks · tamper signals | ⏳ Planned |
| **8.3** | Liveness and deepfake detection (image, video, voice) | Presentation-attack and injection-attack tests · APCER/BPCER-style error rates · voice deepfake test · evaluation on generators unseen in training | ⏳ Planned |
| **8.4** | Agentic KYC review with guardrails | LangGraph · untrusted-input handling (OCR text) · hard guardrails · agent-vs-human evaluation · logging | ⏳ Planned |
| **8.5** | Identity-risk decision engine | Layers document, face, liveness, account and transaction signals · stress-tests the whole chain · audit trail · human-review queue · one explained decision per request | ⏳ Planned |

</details>

**Postgraduate (planned, 2027, subject to admission):** an online MS in Computer Science (AI or Machine Learning specialization), to add theory in machine learning, deep learning, computer vision and NLP.

*Every system: runs from a clean clone · leakage-free evaluation · monitoring or tests · plain-language README.*

![Phase 1](https://img.shields.io/badge/Phase%201-12%20systems%20shipped-4169E1?style=flat)&nbsp;![Building](https://img.shields.io/badge/Currently%20Building-Phase%202-orange?style=flat)

---

## 💼 Featured Projects

### 🎯 Project 2 — Real-Time Fraud Detection *(Week 2)*
**Random Forest · Kafka · Redis · FastAPI · Docker · Grafana**

End-to-end fraud scoring on 284,807 real card transactions: Kafka streams the transactions, Redis caches, FastAPI returns a fraud score in 22ms, and Grafana monitors the service.

**Phase 2 rigour pass (done):**
- Leakage-free evaluation: stratified cross-validation with resampling inside each fold; out-of-fold PR-AUC 0.846
- Calibration checked: isotonic and Platt scaling did not beat the raw scores (PR-AUC 0.831 and 0.836 vs 0.846), so the raw scores are kept
- Sealed test: 20% of rows held out and scored once, at a threshold fixed beforehand. PR-AUC 0.879 (95% range 0.816 to 0.936); a random guess scores 0.0017
- Model card, tests and CI are in the repo

*Outputs a fraud score designed to feed a case-management queue, not just a prediction.*

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)

> ✅ Built · ✅ Rigour pass done · Week 2 · [Repository](https://github.com/M20Jay/fraud-detection-pipeline)

---

### 📊 Project 12 — Loan Portfolio at Scale *(Week 12)*

**PySpark · BigQuery · dbt · Airbyte · Airflow · Looker Studio**

End-to-end loan portfolio pipeline processing 221,518 loans with full weekly automation — Airbyte syncs data, dbt transforms it, a CLV model retrains, an A/B test recalculates, all orchestrated through a single Airflow DAG.

- Data: 221,518 loans, 955,815 payments, ingested via Airbyte

- Metrics: PAR, DPD, NIM, CLV segmentation via BigQuery + dbt
- Orchestration: 5-task Airflow DAG, weekly, fully automated
- Dashboard: Looker Studio executive dashboard, live

*Produces PAR, DPD and NIM metrics in the shape provisioning and regulatory reporting need — designed to feed those processes, not just a dashboard.*

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![BigQuery](https://img.shields.io/badge/BigQuery-4285F4?style=flat&logo=googlebigquery&logoColor=white) ![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white)

![Loan Portfolio Dashboard](assets/week12_looker_dashboard.png)

✅ Complete · Week 12 · [Repository](https://github.com/M20Jay/loan-portfolio-analysis)

---

### 🌍 Project 11 — Deforestation Risk Classifier *(Week 11)*
**GFW API · Random Forest · SageMaker Training Jobs · S3 Parquet · scipy drift · FastAPI · Docker · AWS**

End-to-end deforestation risk classifier for East Africa using real satellite data from the Global Forest Watch API. Ingested programmatically via authenticated POST requests — no manual downloads. SageMaker Training Jobs submitted via boto3, comparing managed cloud training against self-managed EC2 training.

- Countries covered: Kenya · Tanzania · Uganda · Ethiopia · DRC
- Drift monitoring: scipy KS test + PSI (Population Stability Index)
- Pipeline: GFW API → S3 Parquet → SageMaker Training Job → FastAPI → Grafana monitoring
- 74.9ms API response time

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)

![Airflow DAG — All 6 tasks complete](https://raw.githubusercontent.com/M20Jay/week11-forest-capstone/main/outputs/airflow_dag_complete.png)

> ✅ Complete · Week 11 · [Repository](https://github.com/M20Jay/week11-forest-capstone)

---

### 🌍 Project 6 — Environmental Anomaly Detection + Time Series *(Week 6)*
**ARIMA · Prophet · LSTM (PyTorch) · Isolation Forest · Streamlit · FastAPI · Docker · AWS EC2**

End-to-end environmental monitoring pipeline trained on 11,998 real PM2.5 sensor readings from 5 Nairobi locations via OpenAQ. Answers two questions automatically for every hourly reading: What will PM2.5 be next? Is this reading dangerous?

**Key EDA findings:**
- PM2.5 peaks at **4am every day** — likely night burning trapped in cold air (a hypothesis, not tested here)
- **Friday** is consistently the worst day of the week
- Maximum spike: **469 µg/m³** on 2024-02-18 at 4am (one hourly reading), far above the WHO 24-hour guideline of 15 µg/m³
- 1.8% of all readings exceed the dangerous US EPA threshold of 55 µg/m³

| Model | RMSE | MAE | Type |
|---|---|---|---|
| **ARIMA ✅ Best** | **9.93** | **8.35** | Forecasting |
| LSTM (PyTorch) | 19.46 | 17.87 | Deep Learning |
| Prophet | 22.05 | 19.40 | Forecasting |
| Isolation Forest | — | — | Anomaly Detection |

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)

<img src="https://github.com/M20Jay/air-quality-anomaly-detection/raw/main/screenshots/nairobi_air_quality_dashboard.png" width="65%" alt="Nairobi Air Quality Dashboard — Anomaly Detection and PM2.5 Forecast"/>

> ✅ Complete · Week 6 · Tests: 10/10 passing · [Repository](https://github.com/M20Jay/air-quality-anomaly-detection)

---

### 💳 Project 5 — Credit Risk Scoring Pipeline *(Week 5)*
**XGBoost · SHAP · ADASYN · DVC · RFM · FastAPI · PostgreSQL · Grafana · Docker · AWS EC2**
Credit risk scoring for loan applicants — answers three questions simultaneously: Will they default? Will they accept the offer? How valuable are they? Built on 252,971 real LendingClub loans. Re-evaluated with a time-based split and a sealed test on 2014 loans: ROC-AUC 0.694 (range 0.690-0.699), calibrated probabilities (predicted 20.5% vs actual 20.4% default rate). Includes a model card, tests and CI. SHAP explanation stored for every decision — an audit-trail-friendly design. Propensity scoring, RFM segmentation, 6-panel Grafana monitoring dashboard, PostgreSQL predictions storage.

*Outputs a default probability designed to feed capital and pricing calculations, not just a scoring endpoint.*

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-FF6600?style=flat)
![SHAP](https://img.shields.io/badge/SHAP-FF4B4B?style=flat)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)

<img src="https://github.com/M20Jay/credit-risk-scoring-pipeline/raw/main/screenshots/shap_waterfall.png" width="65%" alt="SHAP Waterfall — Credit Risk Explainability"/>

> ✅ Complete · ✅ Rigour pass done · Week 5 · [Repository](https://github.com/M20Jay/credit-risk-scoring-pipeline)

---

## 🛠️ Skills

**💻 Programming and Data Science**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)&nbsp;
![R](https://img.shields.io/badge/R-276DC3?style=flat&logo=r&logoColor=white)&nbsp;
![SQL](https://img.shields.io/badge/SQL-4169E1?style=flat&logo=postgresql&logoColor=white)&nbsp;
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)&nbsp;
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)&nbsp;
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)&nbsp;
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)

**🤖 NLP and AI**
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat&logo=huggingface&logoColor=black)&nbsp;
![mBERT](https://img.shields.io/badge/mBERT-FF6F00?style=flat)&nbsp;
![AfriBERTa](https://img.shields.io/badge/AfriBERTa-1E6B3C?style=flat)&nbsp;
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat)&nbsp;
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)&nbsp;
![LaBSE](https://img.shields.io/badge/LaBSE-4285F4?style=flat)&nbsp;
![ChromaDB](https://img.shields.io/badge/ChromaDB-6B48FF?style=flat)

**🔧 Data Engineering**
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white)&nbsp;
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white)&nbsp;
![Airbyte](https://img.shields.io/badge/Airbyte-615EFF?style=flat&logo=airbyte&logoColor=white)&nbsp;
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat&logo=apachespark&logoColor=white)&nbsp;
![BigQuery](https://img.shields.io/badge/BigQuery-4285F4?style=flat&logo=googlebigquery&logoColor=white)

**⚙️ Deployment and Infrastructure**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)&nbsp;
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)&nbsp;
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)&nbsp;
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)&nbsp;
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)&nbsp;
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)

**☁️ Cloud and MLOps**
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)&nbsp;
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)&nbsp;
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)&nbsp;
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white)&nbsp;
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)&nbsp;
![Evidently](https://img.shields.io/badge/Evidently-6B48FF?style=flat)&nbsp;
![DVC](https://img.shields.io/badge/DVC-945DD6?style=flat)

**📊 Visualisation and BI**
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)&nbsp;
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)&nbsp;
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat&logo=plotly&logoColor=white)&nbsp;
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)&nbsp;
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat&logo=tableau&logoColor=white)

---

## 🎯 Core Competencies

| Area | Skills |
|------|--------|
| **Fintech ML** | Credit risk · fraud detection · CLV · RFM · propensity models · PAR · NIM · DPD · cohort analysis |
| **Machine Learning** | Fraud detection · churn · credit risk · segmentation · time series forecasting · anomaly detection · SHAP explainability · leakage-free cross-validation · calibration · threshold selection |
| **Deep Learning** | LSTM (PyTorch) · sequence modelling · time series |
| **Data Engineering** | Airflow orchestration · dbt · Airbyte ingestion · PySpark · BigQuery · Kafka streaming |
| **MLOps** | End-to-end pipelines · Docker · MLflow · Evidently drift monitoring · pytest · DVC |
| **Streaming** | Real-time scoring · Apache Kafka · Redis caching · sub-22ms latency |
| **NLP & RAG** | Semantic search · LaBSE · ChromaDB · vector embeddings · multilingual · 109 languages |
| **Environmental ML** | Air quality forecasting · PM2.5 anomaly detection · OpenAQ · ARIMA · Isolation Forest |
| **Cloud AWS** | EC2 · S3 · RDS · IAM · SageMaker · Route 53 · Nginx · HTTPS |
| **Cloud GCP** | BigQuery · BigQuery ML · Cloud Run · Looker Studio |
| **Research & M&E** | MSc Marketing Analytics · World Bank KYEOP · RBM · 50+ KPI frameworks · Board diversity research |

---

## 🌐 Socials

[![GitHub](https://img.shields.io/badge/GitHub-M20Jay-181717?style=flat&logo=github&logoColor=white)](https://github.com/M20Jay)&nbsp;
[![LinkedIn](https://img.shields.io/badge/LinkedIn-martin--james--nganga-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/martin-james-nganga)&nbsp;
[![HuggingFace](https://img.shields.io/badge/HuggingFace-MartinJayMLOps-FFD21E?style=flat&logo=huggingface&logoColor=black)](https://huggingface.co/MartinJayMLOps)&nbsp;
[![X](https://img.shields.io/badge/X-jeymartins2-000000?style=flat&logo=x&logoColor=white)](https://www.twitter.com/jeymartins2)

---

## 📈 GitHub Stats

<img src="https://streak-stats.demolab.com/?user=M20Jay&theme=github-dark-blue&hide_border=true&date_format=M%20j%5B%2C%20Y%5D" alt="GitHub Streak Stats" width="100%"/>

![Profile Views](https://komarev.com/ghpvc/?username=M20Jay&color=4169E1&style=flat)

<img src="https://github-trophies.vercel.app/?username=M20Jay&theme=darkhub&no-frame=true&no-bg=true&margin-w=4&column=7" width="100%"/>

![Snake](https://raw.githubusercontent.com/M20Jay/M20Jay/output/github-contribution-grid-snake-dark.svg)

---

## 🏆 Goals

- 🎓 **MSc Marketing Analytics** — University of Nairobi
- 🌍 **Kiswahili NLP** — Building African language AI for East African communities — capstone in Phase 7
- ☁️ **AWS + GCP Certification** — Target 2026
- 🎓 **Georgia Tech OMSCS** — MSc Computer Science, AI Specialisation — Target Aug 2027
- 🔬 **PhD Quantitative Finance / Financial Data Science** — AfDB / NUS / Edinburgh — Target 2029

---

*"A model that can't explain a decision, or doesn't plug into the system that acts on it, isn't finished."*

### Tunajijengea sisi wenyewe. 🇰🇪

<img src="https://capsule-render.vercel.app/api?type=waving&color=4169E1&height=60&section=footer" width="100%"/>