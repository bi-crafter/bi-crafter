<div align="center">

# Abhijit Sarkar

### Data Engineer · Microsoft Fabric · PySpark · Direct Lake · Power BI

**I turn raw, multi-source data into reliable pipelines and decision-ready analytics.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/bi-crafter)
[![Portfolio](https://img.shields.io/badge/Portfolio-111827?style=for-the-badge&logo=vercel&logoColor=white)](https://bicrafter-portfolio.vercel.app)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:wokabhijit@gmail.com)
[![Open to Work](https://img.shields.io/badge/Open_to_Work-Data_Engineering-2EA44F?style=for-the-badge)](https://github.com/bi-crafter#lets-connect)

</div>

---

## About

I'm a data engineer with **7+ years of professional experience** across analytics and mobile engineering, now focused on building end-to-end data platforms on **Microsoft Fabric**.

My work covers the full analytics lifecycle: ingesting data from live APIs, landing raw data in Delta Lake, enforcing quality through a **Medallion (Bronze → Silver → Gold)** architecture, and modeling it into **Direct Lake** semantic models that power executive-ready Power BI reports.

I care about pipelines that are **reliable, observable, and easy to operate** — not just dashboards that look good in a demo. I'm currently preparing for **DP-600: Fabric Analytics Engineer Associate**.

> **Open to:** Data Engineer, Fabric Analytics Engineer, and Analytics Engineer roles — Remote or Hybrid, India.

---

## Experience

| Role | Company / Client | Period |
| :--- | :--- | :--- |
| **Power BI / Analytics Engineer** | UnoTasker Private Limited | Jan 2026 – Jun 2026 |
| **Power BI Developer** | Centreax Technologies · Client: UNO Digital Bank | Feb 2025 – Dec 2025 |
| **Data Analyst** | Solace Infotech · Client: Tata Digital | Jan 2024 – Jan 2025 |

*Earlier career: Mobile Engineering (Flutter) · 2018–2023*

---

## Tech Stack

| Layer | Tools & Technologies |
| :--- | :--- |
| **Lakehouse & orchestration** | ![Microsoft Fabric](https://img.shields.io/badge/Microsoft_Fabric-0078D4?style=flat-square&logo=microsoft&logoColor=white) ![Azure Data Factory](https://img.shields.io/badge/Azure_Data_Factory-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Delta Lake](https://img.shields.io/badge/Delta_Lake-00ADD8?style=flat-square&logo=databricks&logoColor=white) ![ADLS Gen2](https://img.shields.io/badge/ADLS_Gen2-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) |
| **Processing & languages** | ![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) |
| **Modeling & analytics** | ![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black) ![Direct Lake](https://img.shields.io/badge/Direct_Lake-0078D4?style=flat-square&logo=microsoft&logoColor=white) ![DAX](https://img.shields.io/badge/DAX-F2C811?style=flat-square&logo=powerbi&logoColor=black) ![Star Schema](https://img.shields.io/badge/Star_Schema-1F6FEB?style=flat-square&logoColor=white) |
| **Quality & delivery** | ![Medallion Architecture](https://img.shields.io/badge/Medallion_Architecture-1F6FEB?style=flat-square&logoColor=white) ![Data Quality](https://img.shields.io/badge/Data_Quality-2EA44F?style=flat-square&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) |

---

## Selected Work

### Global Renewable Energy & Grid Decarbonization Command Center

**Microsoft Fabric · PySpark · Delta Lake · Direct Lake · Power BI**

<a href="https://github.com/bi-crafter/Global-Electricity-Generation-Telemetry">
  <img src="https://raw.githubusercontent.com/bi-crafter/Global-Electricity-Generation-Telemetry/main/docs/images/page1_executive_command_center.png" alt="Executive overview of the Global Renewable Energy Command Center in Power BI" width="100%" />
</a>

An end-to-end Microsoft Fabric platform that unifies **774.8 TWh of global generation data** and real-time grid carbon intensity from **five live APIs** into a Direct Lake analytics model.

- **Ingestion & orchestration:** Parameterized Fabric pipelines pull from Electricity Maps, Ember Climate, NASA POWER, Open-Meteo, and the World Bank.
- **Medallion pipeline:** PySpark handles schema enforcement, UTC normalization, unit conversion, and window-based deduplication across Bronze → Silver → Gold.
- **Quality & modeling:** Automated quality checks log results to a `dq_results` audit table (**99.8% pass rate**); Gold is modeled as a star schema for Direct Lake.
- **Decision support:** 26 DAX measures power What-If scenario modeling (+5% to +30% target expansion) across a 7-page executive Power BI report.

**[View the repository →](https://github.com/bi-crafter/Global-Electricity-Generation-Telemetry)**

---

### More Projects

**CCU Airport Intelligence Platform**  
`Microsoft Fabric` · `PySpark Streaming` · `Delta Lake` · `Power BI`  
Real-time operations analytics ingesting **50K+ flight records/day** from 5 live APIs. Reduced reporting latency from **4 hours to 8 minutes** and delivered 3 operational dashboards. *Repository not public — walkthrough available on request.*

**UNO Digital Bank — KYC Compliance Pipeline**  
`Microsoft Fabric` · `PySpark` · `Delta Lake` · `JWT / REST APIs`  
Automated KYC compliance reporting from **4 hours to under 5 minutes**, with quality checks catching **99.2% of malformed records** before the Silver layer and an end-to-end audit trail. *Client project — case study available on request.*

**Oncology & Clinical Analytics**  
`Power BI` · `SQL` · `DAX` · `Star Schema`  
Multi-page clinical analytics covering drug efficacy, survival rates, treatment response, and country-level distribution, with time intelligence and row-level security.  
**[View the dashboard repository →](https://github.com/bi-crafter/oncology-dashboard)**

**Retail CRM & Data Warehouse**  
`Python` · `MySQL` · `Power BI` · `Star Schema`  
End-to-end retail analytics warehouse with staging ETL, dimensional modeling, and executive dashboards for sales, customer 360, and loyalty.  
**[View the repository →](https://github.com/bi-crafter/crm-analytics)**

**More on GitHub:** [All repositories →](https://github.com/bi-crafter?tab=repositories) · [Portfolio →](https://bicrafter-portfolio.vercel.app)

---

## Certifications

| Certification | Issuer | Status |
| :--- | :--- | :--- |
| **DP-600 — Fabric Analytics Engineer Associate** | Microsoft | In progress |
| **Delta Lake in Microsoft Fabric** | Microsoft Learn | Completed |
| **HackerRank SQL** | HackerRank | Certified · Apr 2026 |
| **Data Fundamentals** | IBM | Certified · Apr 2026 |

---

## GitHub Activity

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=bi-crafter&theme=github" alt="Abhijit's GitHub profile summary: contributions, public repositories, and contribution timeline" width="100%" />

</div>

---

## Let's Connect

I'm actively looking for **Data Engineer**, **Fabric Analytics Engineer**, and **Analytics Engineer** opportunities — **Remote or Hybrid, India**. If you're building a Fabric or lakehouse platform and need someone who can own it end to end, let's talk.

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/bi-crafter)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:wokabhijit@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-111827?style=for-the-badge&logo=vercel&logoColor=white)](https://bicrafter-portfolio.vercel.app)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/bi-crafter)

</div>
