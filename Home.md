# BridgeCart Analytics


## 1. Company Overview
Our e-commerce platform, **BridgeCart**, aims to offer a personalized shopping experience by understanding and segmenting customers based on their purchase patterns, demographics, and engagement. The company is focused on:
- **Customer Retention**: Reducing churn by targeting offers.
- **Growth**: Identifying high-value customers and nurturing them.
- **Innovation**: Leveraging data science to power marketing and product decisions.

**Key Benefits**:
- More effective marketing campaigns thanks to accurate segmentation.
- Higher customer lifetime value through data-driven retention efforts.
- Streamlined operational decisions enabled by consistent, real-time data flows.

---

## 2. Project Architecture
Our architecture employs a **Medallion** (Raw → Silver → Gold) concept to ensure data integrity and traceability:
1. **Raw Layer**: Ingests and stores data in its original form.  
2. **Silver Layer**: Cleans and standardizes the raw data, making it analysis-friendly.  
3. **Gold Layer**: Final aggregated tables, including segmentation assignments and historical records for key metrics.

From an **infrastructure** perspective, we orchestrate data flows with [Airflow](https://airflow.apache.org/) , and use [Kafka](https://kafka.apache.org/) for real-time data generation & ingestion.

We use a [docker](https://github.com/bharathpatnaik/bridge-cart/blob/main/docker-compose.yml) fleet to manage all our services.

<img width="1667" alt="image" src="https://github.com/user-attachments/assets/1709be25-d6de-41b2-bf87-38420fc586c2" />


---

## 3. Data Generation Mechanism
To power demos and testing, we create **synthetic data** with:
- **[Faker](https://faker.readthedocs.io/)** for customer profiles.
- **[Custom Scripts](https://github.com/bharathpatnaik/bridge-cart/blob/main/customer_segmentation/data_generation.py)** for generating realistic purchase behavior (e.g., coupon usage, random discount amounts).
- **[Kafka](https://github.com/bharathpatnaik/bridge-cart/blob/main/customer_segmentation/ingestion.py)** for streaming these synthetic records into the system, mimicking real-time data flow.

Because the data is artificially generated, we can rapidly produce new scenarios (like flash sales or holiday spikes) to test our pipelines trying to keep it close to live production data.

We use an [Airflow DAG](https://github.com/bharathpatnaik/bridge-cart/blob/main/airflow/dags/customer_segmentation_dag.py) to manage the pipeline.

<img width="1688" alt="graph" src="https://github.com/user-attachments/assets/7ae1c50c-99b1-4546-b501-c8f04ce4405b" />


---

## 4. Database Design
We employ a **PostgreSQL** [database](https://github.com/bharathpatnaik/bridge-cart/blob/main/catalog/create_tables.sql) (though the design is portable to other SQL systems). Tables are grouped by layer:

![data_model](https://github.com/user-attachments/assets/abffa8fb-0b87-4af7-a2f9-2429296f32f1)

1. **Raw Tables**: Store transactions as-is for auditing and replay.

2. **Silver Tables**: Deduplicated, standardized columns (e.g., consistent timezones, gender encoded as 0/1).

3. **[Gold Tables](https://github.com/bharathpatnaik/bridge-cart/blob/main/catalog/demo/gold_customers_segments.csv)**  
   - Contain enriched fields like **Customer Lifetime Value (CLV)**, **segmentation labels**, and **churn indicators**.
   - Some tables use **SCD2** (Slowly Changing Dimensions Type 2) for capturing historical changes over time.

This structure ensures each stage has a clear responsibility and that data can be traced from its raw form through final analytics.

---

## 5. Data Capture and Processing Mechanisms (including ML)
1. **[Kafka Consumer](https://github.com/bharathpatnaik/bridge-cart/blob/main/customer_segmentation/ingestion.py)**: Reads incoming transactions and lands them into the Raw Layer.
2. **[ETL to Silver](https://github.com/bharathpatnaik/bridge-cart/blob/main/customer_segmentation/transformation.py)**: Uses scripts or Airflow tasks to clean and unify records (removing duplicates, handling missing values).
3. **[ML Integration](https://github.com/bharathpatnaik/bridge-cart/blob/main/customer_segmentation/modeling/predict.py)**:
   - **[Clustering](https://github.com/bharathpatnaik/bridge-cart/blob/main/customer_segmentation/segmentation.py) (K-Means)**: Assigns customers to segments based on purchase behavior (CLV, spending patterns).
   - **[Feature Engineering](https://github.com/bharathpatnaik/bridge-cart/blob/main/customer_segmentation/segmentation.py)**: Adds derived columns like total spend or churn flags.
   - **Scoring**: Assigns segment labels or churn probabilities back into the database for use in the Gold Layer.

---

## 6. **Reporting Mechanism**
We provide a **reports** section with:
- **[Dashboards](https://github.com/bharathpatnaik/bridge-cart/blob/main/reports/figures/BridgeCart%20Analytics.pdf)** showing churn rate, segment-level metrics (e.g., average order value, segment contribution).
- **[Automated Visualizations](https://github.com/bharathpatnaik/bridge-cart/blob/main/reports/app.py)**: Plotly/Flask apps or Jupyter notebooks that let business stakeholders quickly see how segments and KPIs are changing over time.
- **SCD2 Analytics**: Historical tracking of changes to segment definitions and metrics, making it easier to understand trends.

[Here's a demo](https://github.com/bharathpatnaik/bridge-cart/blob/main/reports/figures/Dashboard%20Demo.mp4) (download the video and play it) that demonstrates what type of analyses can be performed given the reporting in place.

**Business Benefit**: Marketing teams and product owners can make informed decisions about promotions, new customer acquisition strategies, and personalized campaigns.

---

## 7. Incremental Capabilities
**Key Feature**: We only process **new** or **updated** records in each pipeline run.
- **Timestamp-based** or **Offset-based** logic ensures we don’t reprocess the same data multiple times.
- **Airflow Variables** (e.g., `last_silver_ts`) track the highest timestamp we processed in Silver, so subsequent runs only pick up fresh data.
- **Scalability**: This approach means we can handle large volumes without repeatedly ingesting duplicates, drastically reducing processing costs and run times.

---

### References
- **[Data Science Cookie Cutter Template](https://cookiecutter-data-science.drivendata.org/)**: Base for our code structure and layout
- **[Customer Segmentation KPIs](https://mark-bridges.medium.com/kpi-management-series-customer-segmentation-and-analysis-kpis-e70278643992)**: Base for what KPIs to keep an eye out for while segmenting

