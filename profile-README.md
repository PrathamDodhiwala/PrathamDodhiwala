<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img alt="Pratham Dodhiwala — Data Analyst, Business Analyst and Data Science. I turn messy data into decisions." src="assets/header-dark.svg" width="100%">
</picture>

<p align="center">
  <img alt="Data Analyst · Business Analyst · Data Science · AI Engineer · ML Engineer · GenAI Builder · FinTech Analytics" src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=24&duration=2200&pause=1000&color=E86A17&center=true&vCenter=true&width=640&lines=Data+Analyst;Business+Analyst;Data+Science;AI+Engineer;ML+Engineer;GenAI+Builder;FinTech+Analytics">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/prathamdodhiwala"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Pratham_Dodhiwala-CC5500?style=flat&logo=linkedin&logoColor=white"></a>
  <a href="mailto:prathamdodhiwala17@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-prathamdodhiwala17%40gmail.com-0A0A0A?style=flat&logo=gmail&logoColor=white"></a>
  <a href="assets/Pratham_Dodhiwala_Resume.pdf"><img alt="Resume (PDF)" src="https://img.shields.io/badge/Resume-PDF-CC5500?style=flat&logo=adobeacrobatreader&logoColor=white"></a>
</p>

## About me

Final-year B.Sc. Data Science student in Mumbai (University of Mumbai, expected 2027), targeting **Data Analyst, Business Analyst and Data Science** roles.
I build end-to-end analytics and ML tools — dashboards, forecasting, and fraud/risk prototypes — with Python, SQL, scikit-learn and Streamlit; synthetic or educational data is always labelled as such.
Internship experience across data analytics, Generative AI, Python development and cybersecurity. Open to roles in Mumbai and remote.

## Featured projects

### [Seasonal Agriculture Performance Analysis](https://github.com/PrathamDodhiwala/seasonal_agriculture_analysis)

![Seasonal agriculture output: loss-making share rises by season while crop-normalised yield falls](assets/projects/seasonal-agriculture.png)
- **Problem:** How do yield, profitability, irrigation efficiency and pest risk actually change across India's Kharif, Rabi and Zaid seasons?
- **Built with:** Python, pandas, NumPy, Matplotlib, Seaborn, SciPy, Jupyter
- **Result:** Internship major project (VOIS / AICTE) on 4,000 farm-level records. Crop-normalised yield is highest in Kharif (ANOVA p < 0.001), loss-making farms rise from 42.2% in Kharif to 64.5% in Zaid, Rainfed and drip irrigation beat flood on water efficiency in every season, and disease/pest risk is highest in Kharif (54.5%).

### [ChurnIQ-AI — Customer Churn Prediction](https://github.com/PrathamDodhiwala/ChurnIQ-AI)

![ChurnIQ output: churn by contract type and tenure, with random forest test metrics](assets/projects/churniq.png)
- **Problem:** Which customers are likely to churn, early enough for a retention team to act?
- **Built with:** Python, pandas, scikit-learn, Streamlit, Plotly
- **Result:** Rebuilt on IBM's Telco churn sample (7,043 fictional labelled customers, 26.5% churn). Random forest scored ROC-AUC 0.842 and 80% recall on a stratified 20% test set; month-to-month churn is 42.7% vs 2.8% on two-year contracts. Retrain-on-setup, no committed model file.

### [Intelligent Supply Chain Optimization](https://github.com/PrathamDodhiwala/day_03_intelligent_supply_chain_optimization)

![Supply chain output: 14-day XGBoost forecast and OR-Tools replenishment plan](assets/projects/supply-chain.png)
- **Problem:** How much stock to reorder, per product, without breaching supplier capacity?
- **Built with:** Python, XGBoost, OR-Tools, Streamlit
- **Result:** Forecasts product demand over a 7–30 day horizon, estimates safety stock, and recommends replenishment quantities under capacity constraints, with automated tests. Demo data is synthetic; CSV upload with schema validation is supported.

### [ServiceDesk AI](https://github.com/PrathamDodhiwala/ServiceDeskAI)

![ServiceDesk AI evaluation output: 10 of 10 cases passed by route](assets/projects/servicedesk-ai.png)
- **Problem:** HR/IT policy answers must quote evidence, not invent facts — and must refuse injection attempts.
- **Built with:** Python, Streamlit, LangGraph, Chroma, PostgreSQL
- **Result:** Demonstration agent on synthetic policies and employee records, with input guards, PII redaction and a 10-case evaluation suite covering injection and out-of-domain refusal — 10/10 passed.

### [Kestrel — Warranty Fraud Intelligence](https://github.com/PrathamDodhiwala/kestrel-warranty-fraud-intelligence)

![Kestrel workflow: claim to 13 features to logistic regression to expected-value review queue capped at 40 per month](assets/projects/kestrel.png)
- **Problem:** Which warranty claims deserve scarce investigator time first, after small claims could skip partner inspection?
- **Built with:** Python, Pandas, scikit-learn logistic regression, 13 engineered features, expected-value ranking under a 40-reviews/month cap, HTTP integration tests
- **Result:** Assessment project with chronological June holdout and shadow-mode review queue. Small-claim fraud rate signal 0.51% → 3.23% (descriptive, not causal). No external API or production deployment; model and records stay out of the public repo.

### [CREDORA — Credit Risk Analytics (Day 37)](https://github.com/PrathamDodhiwala/day_37_CREDORA)

![CREDORA synthetic portfolio output: exposure and expected loss by segment](assets/projects/credora.png)
- **Problem:** How do portfolio-level credit risk, expected loss and risk pricing behave under stress?
- **Built with:** Python, NumPy, pandas, SciPy, Excel financial modelling
- **Result:** Synthetic, educational build: 10,000 borrower rows, a 21-sheet financial model with portfolio calculations, documented methodology, assumptions and dataset provenance. Financial checks passed at aggregate level; not a production banking system.

> More work: a 40-day public build series (`day_01`–`day_40`) spanning ML, NLP, forecasting, anomaly detection and financial analytics — Days 31–40 are finance, credit-risk, lending and AML prototypes on synthetic, educational data.

## Tech stack

**Data & ML**

<p>
<a href="https://www.python.org" title="Python"><img alt="Python" height="38" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg"></a> <a href="https://pandas.pydata.org" title="Pandas"><img alt="Pandas" height="38" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pandas/pandas-original.svg"></a> <a href="https://numpy.org" title="NumPy"><img alt="NumPy" height="38" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/numpy/numpy-original.svg"></a> <a href="https://scikit-learn.org" title="scikit-learn"><img alt="scikit-learn" height="38" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/scikitlearn/scikitlearn-original.svg"></a> <a href="https://xgboost.readthedocs.io" title="XGBoost"><img alt="XGBoost" height="28" src="https://img.shields.io/badge/XGBoost-0A0A0A?style=flat-square&logo=xgboost&logoColor=E86A17"></a> <a href="https://www.sqlite.org" title="SQLite"><img alt="SQLite" height="38" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/sqlite/sqlite-original.svg"></a> <a href="https://cloud.google.com/bigquery" title="Google Cloud / BigQuery"><img alt="Google Cloud / BigQuery" height="38" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/googlecloud/googlecloud-original.svg"></a> <a href="https://www.microsoft.com/microsoft-365/excel" title="Microsoft Excel"><img alt="Microsoft Excel" height="28" src="https://img.shields.io/badge/Microsoft_Excel-0A0A0A?style=flat-square&logo=microsoftexcel&logoColor=E86A17"></a>
</p>

SQL (intermediate) · Prophet · data cleaning · EDA · model evaluation

**Programming**

<p>
<a href="https://www.python.org" title="Python"><img alt="Python" height="38" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg"></a> <a href="https://learn.microsoft.com/dotnet/csharp/" title="C#"><img alt="C#" height="38" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/csharp/csharp-original.svg"></a> <a href="https://www.r-project.org" title="R"><img alt="R" height="38" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/r/r-original.svg"></a> <a href="https://flask.palletsprojects.com" title="Flask"><img alt="Flask" height="38" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/flask/flask-original.svg"></a> <a href="https://fastapi.tiangolo.com" title="FastAPI"><img alt="FastAPI" height="38" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/fastapi/fastapi-original.svg"></a> <a href="https://git-scm.com" title="Git"><img alt="Git" height="38" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg"></a> <a href="https://github.com" title="GitHub"><img alt="GitHub" height="38" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/github/github-original.svg"></a>
</p>

REST APIs · testing · debugging

**Visualisation**

<p>
<a href="https://www.microsoft.com/power-platform/products/power-bi" title="Power BI"><img alt="Power BI" height="28" src="https://img.shields.io/badge/Power_BI-0A0A0A?style=flat-square&logo=powerbi&logoColor=E86A17"></a> <a href="https://www.tableau.com" title="Tableau"><img alt="Tableau" height="28" src="https://img.shields.io/badge/Tableau-0A0A0A?style=flat-square&logo=tableau&logoColor=E86A17"></a> <a href="https://streamlit.io" title="Streamlit"><img alt="Streamlit" height="38" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/streamlit/streamlit-original.svg"></a> <a href="https://plotly.com/python/" title="Plotly"><img alt="Plotly" height="38" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/plotly/plotly-original.svg"></a> <a href="https://matplotlib.org" title="Matplotlib"><img alt="Matplotlib" height="38" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/matplotlib/matplotlib-original.svg"></a> <a href="https://seaborn.pydata.org" title="Seaborn"><img alt="Seaborn" height="28" src="https://img.shields.io/badge/Seaborn-0A0A0A?style=flat-square&logo=seaborn&logoColor=E86A17"></a>
</p>

**Tools**

<p>
<a href="https://jupyter.org" title="Jupyter"><img alt="Jupyter" height="38" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/jupyter/jupyter-original-wordmark.svg"></a> <a href="https://git-scm.com" title="Git"><img alt="Git" height="38" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg"></a> <a href="https://github.com" title="GitHub"><img alt="GitHub" height="38" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/github/github-original.svg"></a> <a href="https://azure.microsoft.com" title="Azure"><img alt="Azure" height="38" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/azure/azure-original.svg"></a> <a href="https://aws.amazon.com/sagemaker/" title="Amazon SageMaker"><img alt="Amazon SageMaker" height="28" src="https://img.shields.io/badge/Amazon_SageMaker-0A0A0A?style=flat-square&logo=amazonaws&logoColor=E86A17"></a>
</p>

## Currently learning & building

- Extending my public build series toward a **60-day project challenge** — Days 1–40 are already public across analytics, ML and financial prototypes.
- Designing **AEGIS**, a college capstone proposal for evaluating LLM reliability — hallucination, prompt injection, bias, PII leakage, cost/latency and audit reporting (proposal stage).
- Building **Strateryl** and **Karivion** (details soon).
- Deepening **SQL and Power BI** for analyst roles, alongside Generative AI internship work.

<p align="center"><img alt="Currently building: AEGIS, Strateryl, Karivion, 60-day marathon" src="assets/currently-building.svg" width="100%"></p>

Full series index: **[60-Day Project Marathon](https://github.com/PrathamDodhiwala/60-day-project-marathon)** — every day build in one table.

## GitHub activity

<p align="center"><img alt="Contribution snake animation" src="https://raw.githubusercontent.com/PrathamDodhiwala/PrathamDodhiwala/output/github-snake.svg" width="100%"></p>

<p align="center">
  <img alt="The signal, not the noise — 88 repositories, 253 contributions, 159 commits last year, 78 Python-primary repos, 40-day build series" src="assets/stats-signal.svg" width="100%">
</p>

<p align="center">
  <img alt="Most used languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=PrathamDodhiwala&layout=compact&hide_border=true&bg_color=0A0A0A&title_color=E86A17&text_color=F5EFE8" width="49%">
  <img alt="Repositories per language" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=PrathamDodhiwala&theme=github_dark" width="49%">
</p>

<p align="center">
  <img alt="Pratham's GitHub profile summary and contribution activity" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=PrathamDodhiwala&theme=github_dark" width="100%">
</p>

## Get in touch

- LinkedIn: [linkedin.com/in/prathamdodhiwala](https://www.linkedin.com/in/prathamdodhiwala)
- Email: [prathamdodhiwala17@gmail.com](mailto:prathamdodhiwala17@gmail.com)
- Resume: [Pratham_Dodhiwala_Resume.pdf](assets/Pratham_Dodhiwala_Resume.pdf)
- Based in Mumbai, Maharashtra, India
