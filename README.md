<p align="center">
  <a href="https://devmistri.co.uk/"><img src="./assets/header.svg" width="100%" alt="Dev Mistri, data analyst in Birmingham, UK. 8 analyses of real data, 1.17M rows analysed, 0.984 ROC AUC on held-out data, 51% of defaults found in the riskiest 20%." /></a>
</p>

<p align="center">
  <a href="https://devmistri.co.uk/"><img src="https://img.shields.io/badge/portfolio-devmistri.co.uk-2dd4bf?style=for-the-badge&labelColor=161b22" alt="Portfolio: devmistri.co.uk" /></a>
  <a href="https://www.linkedin.com/in/dev-mistri-/"><img src="https://img.shields.io/badge/linkedin-dev%20mistri-58a6ff?style=for-the-badge&labelColor=161b22" alt="LinkedIn: Dev Mistri" /></a>
  <a href="https://github.com/D3vxc/data-analysis-portfolio"><img src="https://img.shields.io/badge/case%20studies-8-f78166?style=for-the-badge&labelColor=161b22" alt="8 case studies" /></a>
</p>

## 📊 whoami

<img src="./assets/whoami.svg" width="100%" alt="SQL console showing Dev Mistri's profile: data analyst, MSc Data and Artificial Intelligence from UWTSD, two years as a backend developer, based in Birmingham, open to data analyst and graduate data roles." />

## 🛡️ Featured: MSc dissertation

<a href="https://github.com/D3vxc/data-analysis-portfolio/tree/main/08-hybrid-intrusion-detection"><img src="./assets/dissertation.svg" width="100%" alt="Dissertation results on UNSW-NB15: the hybrid model matches the supervised model at 0.984 ROC AUC and catches 98.3% of attacks, with 26.5% false alarms. It adds 0.020 ROC AUC only when labels are scarce." /></a>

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
  <img src="https://img.shields.io/badge/Python-161b22?style=for-the-badge&logo=python&logoColor=FFD43B" alt="Python" />
  <img src="https://img.shields.io/badge/SQL-161b22?style=for-the-badge&logo=sqlite&logoColor=7ec8e3" alt="SQL" />
  <img src="https://img.shields.io/badge/pandas-161b22?style=for-the-badge&logo=pandas&logoColor=E70488" alt="pandas" />
  <img src="https://img.shields.io/badge/NumPy-161b22?style=for-the-badge&logo=numpy&logoColor=4DABCF" alt="NumPy" />
  <img src="https://img.shields.io/badge/scikit--learn-161b22?style=for-the-badge&logo=scikitlearn&logoColor=F7931E" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/XGBoost-161b22?style=for-the-badge" alt="XGBoost" />
  <img src="https://img.shields.io/badge/Jupyter-161b22?style=for-the-badge&logo=jupyter&logoColor=F37626" alt="Jupyter" />
  <img src="https://img.shields.io/badge/Power%20BI-161b22?style=for-the-badge" alt="Power BI" />
  <img src="https://img.shields.io/badge/Tableau-161b22?style=for-the-badge" alt="Tableau" />
  <img src="https://img.shields.io/badge/Git-161b22?style=for-the-badge&logo=git&logoColor=F05032" alt="Git" />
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
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f766e,100:0d1117&height=110&section=footer" width="100%" alt="" />
</p>
