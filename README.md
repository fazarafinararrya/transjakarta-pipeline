# Transjakarta Cloud-Native ELT Pipeline

End-to-end ELT pipeline for Transjakarta transportation data using GCP, Airflow, dbt, and Terraform.

![GCP](https://img.shields.io/badge/GCP-BigQuery%20%7C%20GCS-4285F4?logo=googlecloud&logoColor=white)
![Airflow](https://img.shields.io/badge/Apache%20Airflow-orchestration-017CEE?logo=apacheairflow&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-transformation-FF694B?logo=dbt&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

---

## 📌 Project Overview

This project turns raw Transjakarta transit tap-in / tap-out records into an analytics-ready warehouse.
It processes **189K+ records**, loads them into BigQuery as raw daily-partitioned data, and transforms them with dbt into a layered model that powers a ridership dashboard.

The goal is to replace manual processing with an automated, repeatable, and testable data workflow.

## ❓ Problem

- Raw ridership data was not analytics-ready.
- Missing values (such as route and fare) and duplicates needed to be handled.
- There was no automated, repeatable workflow for daily processing.

## 🏗️ Architecture

![Pipeline architecture](architecture.png)

## 🧰 Tech Stack

| Layer | Tools |
|---|---|
| Cloud & Storage | GCP (BigQuery, Cloud Storage) |
| Transformation | dbt |
| Orchestration | Apache Airflow (containerized with Docker Compose) |
| Infrastructure as Code | Terraform |
| Data Quality | dbt tests, Great Expectations |
| Visualization | Dashboard (link below) |

## ⚙️ Pipeline Details

### 1. Ingestion
- Raw data is loaded into BigQuery with **daily partitioning**.
- Airflow automates **daily incremental ingestion** and transformation.

### 2. Transformation (dbt)
A layered model:

`staging` → `1 fact table + 3 dimension tables` → `analytics marts`

### 3. Data Enrichment
- A **multi-tier enrichment strategy** recovered **99% of missing route data**.
- Missing fares were **imputed by service type**.
- Each row carries **quality flags**, so every enriched or imputed value stays traceable (full data lineage transparency).

### 4. Data Quality
- **8 automated dbt tests**.
- **Great Expectations** validation suites covering uniqueness, null checks, and business rules.

### 5. Infrastructure as Code
- All cloud infrastructure (GCS buckets, BigQuery datasets) is provisioned with **Terraform**, giving reproducible, version-controlled deployments.

## 📊 Dashboard

🔗 **[View the dashboard](https://binusianorg-my.sharepoint.com/personal/muhammad_nararrya_binus_ac_id/_layouts/15/guestaccess.aspx?share=IQCsrfQ5KA9aRoGUD5-PivCyAeJuQ7-2tufTsvmF-tjgIgQ&e=DRIfzQ)**

Sample insights from the analysis:

- Ridership peaks at **06:00**, and also at **17:00 on weekdays**, matching commuter rush hours.
- **44.98%** of trips are free trips.
- The top corridor is **Matraman Baru – Ancol**.
- **50.2%** of payments are made with the DKI card.

## 🚀 Getting Started

**Prerequisites:** a GCP project with billing enabled, Terraform, and Docker with Docker Compose.

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/transjakarta-pipeline.git
cd transjakarta-pipeline

# 2. Provision the infrastructure (GCS buckets, BigQuery datasets)
terraform init
terraform apply

# 3. Start Airflow
docker compose up -d
```

Then open the Airflow UI and trigger the DAG to run the pipeline.

## 💡 Key Learnings

- **Layer your data:** separating raw, staging, and marts keeps each step testable.
- **Automate the routine:** Airflow removes repeated manual runs.
- **Make data quality visible:** per-row quality flags and automated tests make the numbers trustworthy.

## 👤 Author

**Muhammad Faza Rafi Nararrya**

[LinkedIn](https://www.linkedin.com/in/faza-nararrya/) · [Portfolio](https://fazanararrya-portfolio.vercel.app/)
