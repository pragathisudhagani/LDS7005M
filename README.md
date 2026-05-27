## Project Overview

This project focuses on analyzing a large-scale **NYC 311 Service Requests dataset containing approximately 20.3 million records (~12 GB raw dataset size)** using a cloud-based big data architecture. The objective is to demonstrate scalable data ingestion, distributed processing, exploratory data analysis, and insight generation using modern cloud technologies.

The entire pipeline is implemented using **Apache Spark within Azure Databricks**, with data stored in **Azure Blob Storage**, enabling efficient processing of large-scale structured data.

The project demonstrates how cloud computing can be used to transform raw city service request data into meaningful operational insights such as complaint trends, agency performance, geographic distribution across New York City's five boroughs, and resolution efficiency.

---

## Dataset Information

The dataset used in this project contains **NYC 311 service complaint records** from 2020 to 2026, representing citizen-reported issues across New York City. Each record captures service requests submitted to different city agencies for resolution.

### Data Source & Ingestion Process

The dataset was obtained from Kaggle as a single large CSV file:

- **Source:** NYC 311 Service Requests (2020-2026)
- **Source file:** `311_Service_Requests_from_2020_to_Present.csv`
- **Stored in Azure Blob Storage container:** `crimecontainer1`
- **Accessed using Spark WASBS connector in Azure Databricks**

The ingestion process followed these steps:

1. Dataset downloaded via Kaggle API
2. Uploaded to Azure Blob Storage (`crimestorage11`)
3. Databricks connected using storage account access key
4. Schema inferred using Spark sampling strategy
5. Full dataset loaded using inferred schema for consistency

---

## Dataset Summary

| Attribute                         | Value                             |
| --------------------------------- | --------------------------------- |
| **Source**                        | NYC 311 Service Requests (Kaggle) |
| **Format**                        | CSV                               |
| **Total Records (Raw)**           | 20,283,615 rows                   |
| **Total Features**                | 44 columns                        |
| **Raw Dataset Size**              | ~12 GB                            |
| **Analysis Sample Size**          | 2,027,392 rows (10%)              |
| **Analysis Sample Size (Memory)** | ~1.2 GB                           |
| **Time Period**                   | 2020 – 2026                       |
| **Geographic Coverage**           | All 5 NYC Boroughs                |

---

## Key Attributes

| Column                              | Description                                                     |
| ----------------------------------- | --------------------------------------------------------------- |
| `Unique Key`                        | Unique complaint identifier                                     |
| `Created Date`                      | Complaint submission timestamp                                  |
| `Closed Date`                       | Resolution timestamp                                            |
| `Agency`                            | Responsible government agency code                              |
| `Agency Name`                       | Full agency name (e.g., NYPD, HPD, DOT)                         |
| `Problem (formerly Complaint Type)` | Complaint category (e.g., Illegal Parking, Noise)               |
| `Location Type`                     | Type of location (residential, street, sidewalk)                |
| `Borough`                           | NYC borough (Brooklyn, Queens, Bronx, Manhattan, Staten Island) |
| `Latitude / Longitude`              | Geospatial coordinates                                          |
| `Status`                            | Case status (Closed, Open, In Progress, etc.)                   |
| `Resolution Description`            | Resolution details                                              |

These attributes enable **temporal, geographic, operational, and performance-based analytics**.

---

## Cloud Architecture

![Cloud Architecture Image](images/cloud_architecture.png)

---

## Technology Stack

| Component                | Technology                            |
| ------------------------ | ------------------------------------- |
| **Cloud Platform**       | Microsoft Azure                       |
| **Storage Layer**        | Azure Blob Storage                    |
| **Processing Engine**    | Apache Spark (Azure Databricks)       |
| **Programming Language** | Python (PySpark)                      |
| **Visualization**        | Databricks display + Spark DataFrames |

This architecture enables distributed computation across millions of records with high performance and fault tolerance.

---

## Data Preprocessing and Cleaning

### Cleaning Steps

#### 1. Handling Missing Values

- **Categorical columns** (Borough, Agency, Status, Location Type):
  - Replaced nulls with `"UNKNOWN"`
- **Numeric columns** (Latitude, Longitude, Unique Key):
  - Replaced nulls with `0`

#### 2. Date Standardization

Converted string timestamps into structured formats:

- `created_datetime`, `closed_datetime`
- `created_date`, `created_year`, `created_month`, `created_day`
- `created_hour`, `created_weekday`
- `is_weekend` (binary flag)

#### 3. Feature Engineering

- `resolution_hours` → time taken to close a complaint (calculated as `closed_datetime - created_datetime` in hours)
- Temporal breakdown features for time-series analysis

#### 4. Sampling Strategy

- **10% stratified sample** (~2M rows, 1.2GB) used for analysis
- Meets assignment requirement of ≥1GB dataset size
- Improves performance while maintaining statistical representativeness

---

## Final Cleaned Dataset

| Metric                     | Value                                           |
| -------------------------- | ----------------------------------------------- |
| **Raw Records**            | 20,283,615                                      |
| **Cleaned Sample Records** | 2,027,392 (10%)                                 |
| **Raw Dataset Size**       | ~12 GB                                          |
| **Sample Size (CSV)**      | ~1.2 GB                                         |
| **Final Columns**          | 54 (44 original + 10 derived)                   |
| **Data Quality**           | High after cleaning and standardization         |
| **Null Handling**          | Complete (categorical → 'UNKNOWN', numeric → 0) |

---

## Exploratory Data Analysis (EDA)

### Yearly Complaint Trends

- Steady increase from 2020 (293,499) to 2025 (365,893)
- 2026 shows partial data (61,719)
- **Growth rate:** 24.7% increase from 2020 to 2025

**Insight:** Growing service demand and reporting activity over time.

---

### Top Complaint Types

| Rank | Complaint Type          | Count   |
| ---- | ----------------------- | ------- |
| 1    | Illegal Parking         | 257,620 |
| 2    | Noise - Residential     | 233,433 |
| 3    | HEAT/HOT WATER          | 157,143 |
| 4    | Noise - Street/Sidewalk | 102,975 |
| 5    | Blocked Driveway        | 97,176  |

**Insight:** Infrastructure and residential issues dominate NYC complaints.

---

### Borough Distribution (NYC)

| Borough           | Complaint Count |
| ----------------- | --------------- |
| **BROOKLYN**      | 606,057         |
| **QUEENS**        | 485,587         |
| **BRONX**         | 434,189         |
| **MANHATTAN**     | 408,672         |
| **STATEN ISLAND** | 85,093          |

**Insight:** Distribution reflects population density and urban activity across NYC boroughs.

---

### Agency Performance

| Agency               | Total Complaints | Avg Resolution (hours) |
| -------------------- | ---------------- | ---------------------- |
| NYPD                 | 883,737          | 3.79                   |
| Housing Preservation | 405,954          | 379.17                 |
| Sanitation           | 231,852          | 236.15                 |
| Transportation       | 132,625          | 319.24                 |

**Insight:** NYPD handles highest volume with fastest resolution (~3.8 hours).

---

### Case Status Distribution

- **Closed:** 1,984,486 (97.9%)
- **In Progress:** 22,707 (1.1%)
- **Open:** 10,540 (0.5%)
- **Other:** ~0.5%

---

### Hourly Patterns

- **Peak hours:** 9 AM – 11 AM (119k-121k complaints)
- **Lowest:** Early morning hours (3-5 AM: ~22k-25k complaints)

---

## Advanced Analytics

### Borough-wise Top Complaints

| Borough       | Top Complaint       | Count  |
| ------------- | ------------------- | ------ |
| BRONX         | Noise - Residential | 86,763 |
| BROOKLYN      | Illegal Parking     | 96,396 |
| MANHATTAN     | Noise - Residential | 39,794 |
| QUEENS        | Illegal Parking     | 78,950 |
| STATEN ISLAND | Illegal Parking     | 7,522  |

---

### Peak Complaint Hours by Borough

| Borough       | Peak Hour | Complaints |
| ------------- | --------- | ---------- |
| BROOKLYN      | 9 AM      | 38,585     |
| QUEENS        | 11 AM     | 29,287     |
| BRONX         | 10 AM     | 24,098     |
| MANHATTAN     | 10 AM     | 23,738     |
| STATEN ISLAND | 9 AM      | 6,025      |

---

### Weekend vs Weekday

| Period  | Total Complaints | Avg Resolution (hours) |
| ------- | ---------------- | ---------------------- |
| Weekday | 1,483,926        | 510.1                  |
| Weekend | 543,466          | 354.7                  |

**Insight:** Weekdays have higher volume; weekends have faster resolution.

---

### Fastest Agencies

| Agency                                 | Avg Resolution (hours) |
| -------------------------------------- | ---------------------- |
| NYPD                                   | 3.79                   |
| Department of Homeless Services        | 66.32                  |
| Department of Environmental Protection | 119.79                 |

---

## Key Insights

| #   | Insight                                                                                  |
| --- | ---------------------------------------------------------------------------------------- |
| 1   | **Brooklyn** generates the highest complaint volume among NYC boroughs (606k complaints) |
| 2   | **Illegal Parking** is the most common complaint citywide                                |
| 3   | **Staten Island** has lowest service demand (85k complaints)                             |
| 4   | **Agency efficiency varies significantly** (NYPD: 3.8 hours vs Housing: 379 hours)       |
| 5   | **Peak complaint hours:** 9-11 AM across all boroughs                                    |
| 6   | **Weekend complaints resolve faster** than weekday complaints                            |
| 7   | Complaint volume grew by **24.7% from 2020 to 2025**                                     |

---

## Machine Learning Implementation

Using a 10% sample (178,278 records), two predictive models were implemented:

### Regression Results (Predicting Resolution Time)

| Model             | RMSE        | MAE        | R²    |
| ----------------- | ----------- | ---------- | ----- |
| Linear Regression | 120.7 hours | 76.4 hours | 0.008 |
| Decision Tree     | 118.6 hours | 73.2 hours | 0.043 |

**Best Model:** Decision Tree (1.7% improvement over Linear Regression)

### Classification Results (Predicting >24 hour resolution)

| Metric   | Value |
| -------- | ----- |
| Accuracy | 62.6% |
| AUC-ROC  | 0.559 |

### Feature Importance (Decision Tree)

| Feature         | Importance |
| --------------- | ---------- |
| created_hour    | 0.877      |
| is_weekend      | 0.105      |
| created_weekday | 0.018      |

**Key Insight:** The hour a complaint is filed is the strongest predictor of resolution time.

---

## Conclusion

This project demonstrates a complete cloud-based big data pipeline using **Azure Databricks and Apache Spark**. It processes **20+ million NYC 311 service records (~12 GB raw dataset, 1.2 GB analyzed sample)** to generate actionable insights across time, New York City's five boroughs, and city agencies.

The system highlights how distributed computing can transform raw civic data into meaningful insights for urban planning, resource allocation, and operational decision-making. Machine learning models achieved baseline performance (62.6% accuracy for classification, 118.6 hours RMSE for regression), with feature importance analysis identifying `created_hour` as the strongest predictor of resolution time.
