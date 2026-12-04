<div align="center">

<img src="assets/quote_banner.svg" width="100%" alt="“Told in detail, a victory can no longer be distinguished from a defeat.” — Jean-Paul Sartre" />

<br/>

# Yassir Lagnaoui

**Big Data & AI Engineering Student · ENSA Tétouan**

Data Engineering · Machine Learning · Applied AI

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-yassir--lagnaoui-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yassir-lagnaoui/)
[![Email](https://img.shields.io/badge/Email-yassirlagnaoui79%40gmail.com-111111?style=flat-square&logo=gmail&logoColor=white)](mailto:yassirlagnaoui79@gmail.com)
![Location](https://img.shields.io/badge/Based_in-Morocco-111111?style=flat-square)
![Open to](https://img.shields.io/badge/Open_to-PFE_internship_2027-2EA44F?style=flat-square)

</div>

<br/>

## About

I'm a final-year engineering student in **Big Data & Artificial Intelligence** at ENSA Tétouan (graduating 2027).
I build data systems end to end: getting raw data in, modelling it so it can be trusted, and turning it into something people can act on, whether that's a dashboard or a prediction.

- **Data engineering:** batch & streaming pipelines, ELT, orchestration, dimensional modelling
- **Machine learning:** forecasting, feature engineering, model evaluation
- **Applied AI:** deep learning and computer vision

I'm looking for a **2027 PFE internship** on a data or AI team.

<br/>

## Tech stack

<table>
<tr>
<td width="180"><b>Languages</b></td>
<td>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
<img src="https://img.shields.io/badge/SQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="SQL"/>
<img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++"/>
</td>
</tr>
<tr>
<td><b>Data engineering</b></td>
<td>
<img src="https://img.shields.io/badge/Apache_Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white" alt="Spark"/>
<img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Kafka"/>
<img src="https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white" alt="Airflow"/>
<img src="https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white" alt="dbt"/>
</td>
</tr>
<tr>
<td><b>Cloud & storage</b></td>
<td>
<img src="https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white" alt="Snowflake"/>
<img src="https://img.shields.io/badge/AWS_S3-569A31?style=flat-square&logo=amazons3&logoColor=white" alt="AWS S3"/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
</td>
</tr>
<tr>
<td><b>ML & AI</b></td>
<td>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"/>
<img src="https://img.shields.io/badge/XGBoost-1F6FB2?style=flat-square" alt="XGBoost"/>
<img src="https://img.shields.io/badge/LightGBM-2E7D32?style=flat-square" alt="LightGBM"/>
</td>
</tr>
<tr>
<td><b>DevOps & BI</b></td>
<td>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/>
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git"/>
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux"/>
<img src="https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logoColor=black" alt="Power BI"/>
</td>
</tr>
</table>

<br/>

## Featured projects

<table>
<tr>
<td width="42%" valign="top">
<a href="https://github.com/CRlNBOUCH/olist_db_pipeline"><img src="assets/olist_db_architecture.jpg" width="100%" alt="Olist ELT pipeline architecture"/></a>
</td>
<td valign="top">

### Olist E-Commerce ELT Pipeline
<sub><b>AWS S3 · Snowflake · dbt · Airflow · Docker · Power BI</b></sub>

A cloud ELT platform built on the Olist Brazilian marketplace dataset (100K+ orders across 9 relational tables).

- Raw files land in **S3** and load into **Snowflake**
- **dbt** builds tested staging, fact and dimension models
- **Airflow** (in Docker) orchestrates the end-to-end run
- Data marts feed a **Power BI** dashboard on sales, delivery and customers

[**View repository →**](https://github.com/CRlNBOUCH/olist_db_pipeline)

</td>
</tr>
<tr>
<td width="42%" valign="top">
<a href="https://github.com/CRlNBOUCH/Real_time_football_pipeline"><img src="assets/real_time_football_pipeline.jpg" width="100%" alt="Real-time football telemetry dashboard"/></a>
</td>
<td valign="top">

### Real-Time Football Telemetry Pipeline
<sub><b>Kafka · Python · PostgreSQL · Docker Compose · Power BI</b></sub>

A streaming pipeline that ingests and monitors player telemetry live.

- Producers publish telemetry events to **Kafka** topics
- Python consumers process and persist events into **PostgreSQL**
- The full stack runs with **Docker Compose**
- A live **Power BI** dashboard tracks player performance

[**View repository →**](https://github.com/CRlNBOUCH/Real_time_football_pipeline)

</td>
</tr>
<tr>
<td width="42%" valign="top">
<a href="https://github.com/CRlNBOUCH/xG_model"><img src="assets/xG_model.jpg" width="100%" alt="Expected goals shot map"/></a>
</td>
<td valign="top">

### Expected Goals (xG) Model
<sub><b>Python · Machine Learning · StatsBomb open data</b></sub>

A football analytics model that estimates the probability that a shot becomes a goal.

- Collects shot events from **StatsBomb** open data
- Explores and prepares the shot data
- Implements and evaluates the expected-goals model
- Visualises shooting patterns on the pitch

[**View repository →**](https://github.com/CRlNBOUCH/xG_model)

</td>
</tr>
</table>

<br/>

## Experience

**AI Engineering Intern · Centrale Danone**  
<sub>July – August 2026 · Morocco</sub>

Daily sales forecasting for dairy products across **100 store-product series**.

- Built and compared **XGBoost** and **LightGBM** forecasting models
- Reached **87% forecast accuracy**, with **33% lower error** than a naive baseline
- Added **P90 forecasts** to support safety-stock planning

<sub><i>Built on a simulated dataset, as the company's real data is confidential.</i></sub>

<br/>

## Certifications

| Issuer | Certification |
|---|---|
| **Snowflake** | Modern Data Engineering · Developer / Data Engineer courses |
| **IBM** | Python Project for Data Engineering · Python for Data Science, AI & Development |
| **Stanford / DeepLearning.AI** | Advanced Learning Algorithms |
| **Oracle** | Cloud Infrastructure Foundations |
| **Google** | Introduction to Git and GitHub |

<br/>

<div align="center">
<sub>Open to PFE opportunities in data engineering & AI · <a href="mailto:yassirlagnaoui79@gmail.com">Get in touch</a></sub>
</div>
