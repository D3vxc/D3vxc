<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b1d3a,60:12507a,100:00b4a6&height=210&section=header&text=Dev%20Mistri&fontSize=62&fontColor=ffffff&fontAlignY=36&desc=Data%20Analyst%20%C2%B7%20Birmingham%2C%20UK&descSize=20&descAlignY=58" alt="Dev Mistri, Data Analyst, Birmingham UK" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&pause=1000&color=00B4A6&center=true&vCenter=true&width=640&lines=SELECT+insight+FROM+messy_data%3B;Python+%C2%B7+SQL+%C2%B7+Statistics+%C2%B7+Power+BI;8+analyses+of+real+data%2C+with+their+proof" alt="SELECT insight FROM messy_data" />
</p>

<p align="center">
  <a href="https://devmistri.co.uk/"><img src="https://img.shields.io/badge/Portfolio-devmistri.co.uk-00b4a6?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/dev-mistri-/"><img src="https://img.shields.io/badge/LinkedIn-Dev%20Mistri-0a66c2?style=for-the-badge" alt="LinkedIn" /></a>
  <a href="https://github.com/D3vxc/data-analysis-portfolio"><img src="https://img.shields.io/badge/Case%20studies-8-12507a?style=for-the-badge" alt="8 case studies" /></a>
</p>

## 📊 whoami

```sql
SELECT * FROM analysts WHERE github = 'D3vxc';
```

| field | value |
|:--|:--|
| **name** | Dev Mistri |
| **role** | Data analyst |
| **education** | MSc Data and Artificial Intelligence, University of Wales Trinity Saint David |
| **before** | Two years as a backend developer building APIs and data pipelines in Node.js, MongoDB and SQL |
| **based in** | Birmingham, UK |
| **status** | 🟢 Open to data analyst and graduate data roles |

<sub>(1 row returned)</sub>

## 🛡️ Featured: MSc dissertation

**Can a detector catch an attack nobody has labelled yet?** A hybrid intrusion detection system that pairs an autoencoder trained only on normal traffic with a supervised model, tested on 257,673 labelled network flows from UNSW-NB15.

| Model | ROC AUC | Attacks caught | False alarms |
|:--|--:|--:|--:|
| Autoencoder only | 0.901 | 76.3% | 9.8% |
| Supervised | 0.984 | 98.4% | 26.4% |
| **Hybrid** | **0.984** | **98.3%** | **26.5%** |

> **The honest finding:** the hybrid adds 0.020 ROC AUC when only 50 labelled flows are available, and nothing once the full training set is used. It only earns its keep before the labels arrive.

📓 [Notebook](https://github.com/D3vxc/data-analysis-portfolio/blob/main/08-hybrid-intrusion-detection/analysis.ipynb) · 📄 [Write-up and limitations](https://github.com/D3vxc/data-analysis-portfolio/tree/main/08-hybrid-intrusion-detection)

## 🔎 Case studies

```sql
SELECT question, method, finding FROM case_studies;
```

| Question | Method | Finding |
|:--|:--|:--|
| 💳 [Who misses next month's payment?](https://github.com/D3vxc/data-analysis-portfolio/tree/main/07-credit-default-risk) | XGBoost, SHAP · 30,000 customers | Calling the riskiest 20% reaches 51% of next month's defaults |
| 📱 [Which telecom customers are about to leave?](https://github.com/D3vxc/data-analysis-portfolio/tree/main/04-telecom-customer-churn) | Logistic regression · 7,043 customers | 49.9% of the customers who left sat in the riskiest fifth |
| 🎮 [Should a mobile game move its paywall?](https://github.com/D3vxc/data-analysis-portfolio/tree/main/05-mobile-game-ab-test) | A/B test, z-test, bootstrap · 90,189 players | No: the later gate cost 0.82 points of 7-day retention (p = 0.002) |
| 📦 [What do late deliveries cost in reviews?](https://github.com/D3vxc/data-analysis-portfolio/tree/main/06-ecommerce-late-deliveries) | SQL, CTEs, window functions · 99,441 orders | Ratings fall from 4.29 to 1.70 stars once an order is 8+ days late |
| 🛒 [Where does a UK retailer's revenue come from?](https://github.com/D3vxc/data-analysis-portfolio/tree/main/01-uk-online-retail) | SQL, RFM, cohorts · 541,909 transactions | 14% of customers bring in 45% of £9.63m revenue |
| 🎯 [What is a 99.9% accurate model hiding?](https://github.com/D3vxc/data-analysis-portfolio/tree/main/03-network-traffic-eda) | Evaluation design, random forest · 148,517 connections | It catches only 22% of the attack types it never saw in training |
| 🏠 [How long do UK house price crashes last?](https://github.com/D3vxc/data-analysis-portfolio/tree/main/02-uk-house-prices) | Time series, data validation · 290 quarters | 8.5 years to recover from the 1989 peak |

## 🧰 Toolkit

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square" alt="SQL" />
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/XGBoost-1f6feb?style=flat-square" alt="XGBoost" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter" />
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" alt="Power BI" />
  <img src="https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white" alt="Tableau" />
</p>

| Area | Tools |
|:--|:--|
| **Analysis** | Python (pandas, NumPy, SciPy), SQL (joins, CTEs, window functions), data validation |
| **Statistics** | Hypothesis testing, bootstrap, A/B testing, calibration, time series |
| **Modelling** | scikit-learn, XGBoost, logistic regression, random forests, SHAP, cross-validation |
| **Visualisation** | Power BI, Tableau, matplotlib, D3 |
| **Engineering** | Git and GitHub, REST APIs, Node.js, MongoDB, Jupyter |

## ✅ How I check my own work

- [x] **Validate the data before modelling it.** Every analysis opens with a data-quality table.
- [x] **Choose the metric that matches the decision.** Accuracy hid a failing intrusion detector.
- [x] **Test the experiment, not just the result.** The A/B test also had a sample ratio mismatch, and both went into the recommendation.
- [x] **Explain the model and look for unequal outcomes.** Reason codes, calibration by score band, and error rates by sex and age.

<details>
<summary>🛠️ <b>The developer side</b></summary>

<br>

| Project | What it does | Stack |
|:--|:--|:--|
| 🎯 [JobPilot UK](https://github.com/D3vxc/Job-Pilot-App) | Finds UK data and AI vacancies and ranks each one by fit against a candidate profile | Next.js, TypeScript, SQLite, Drizzle |
| 💳 [Digital Wallet](https://github.com/D3vxc/wallet-Backend) | REST API and React front end with JWT authentication | Express, MongoDB, React |

</details>

<p align="center">
  <b>Hiring for a data role?</b> <a href="https://devmistri.co.uk/">Send me a message from my portfolio</a> or <a href="https://www.linkedin.com/in/dev-mistri-/">find me on LinkedIn</a>.
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00b4a6,40:12507a,100:0b1d3a&height=110&section=footer" alt="" />
</p>
