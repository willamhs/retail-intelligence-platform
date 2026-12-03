# Retail Intelligence Platform

> Transforming real-world e-commerce data into actionable business insights.

![Python](https://img.shields.io/badge/Python-3.14.10-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Status](https://img.shields.io/badge/Status-In%20Development-orange?style=flat-square)

## Project Overview

Retail Intelligence Platform is an end-to-end Data Analytics
and Business Intelligence project designed to analyze
real-world e-commerce operations.

The project integrates data processing, data quality assessment,
relational data modeling, exploratory data analysis, customer
segmentation, and interactive dashboards to support
data-driven business decisions.

## Business Problem

E-commerce companies generate large volumes of transactional,
customer, product, payment, and logistics data.

Without an integrated analytical solution, identifying
commercial opportunities, customer purchasing patterns,
operational inefficiencies, and customer satisfaction
issues becomes challenging.

This project aims to address these challenges through
a centralized and reproducible analytics platform.

## Business Objectives

- Analyze sales performance and commercial trends.
- Identify purchasing patterns and customer behavior.
- Segment customers using RFM analysis.
- Evaluate customer retention through cohort analysis.
- Assess product and category performance.
- Evaluate seller performance.
- Identify delivery delays and logistics inefficiencies.
- Analyze customer satisfaction.
- Generate evidence-based business recommendations.

## Data Source

The project uses the Brazilian E-Commerce Public Dataset
published by Olist on Kaggle.

| Attribute | Description |
|---|---|
| Company | Olist |
| Industry | E-commerce |
| Country | Brazil |
| Period | 2016–2018 |
| Orders | Approximately 100,000 |
| Format | CSV |
| Data files | 9 |
| Currency | BRL |
| Data type | Real-world anonymized historical data |

Dataset:

https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

### Dataset Entities

| Dataset | Description |
|---|---|
| Customers | Customer identifiers and locations |
| Orders | Order status and timestamps |
| Order Items | Products, prices, and freight values |
| Payments | Payment methods and transaction values |
| Reviews | Customer ratings and feedback |
| Products | Product attributes and categories |
| Sellers | Seller identifiers and locations |
| Geolocation | Geographic coordinates and postal codes |
| Category Translation | Product category translations |

## Planned Architecture

```mermaid
flowchart TD
    A[Olist CSV Datasets] --> B[Data Ingestion]
    B --> C[Data Quality Assessment]
    C --> D[Data Cleaning and Transformation]
    D --> E[(PostgreSQL Data Warehouse)]
    E --> F[SQL Analytics Layer]
    F --> G[Business Metrics and KPIs]
    G --> H[Streamlit and Plotly]
    H --> I[Business Insights and Recommendations]
```

## Planned Analytics Modules

| Module | Description |
|---|---|
| Executive Overview | Strategic business indicators |
| Sales Analytics | Sales performance and growth |
| Customer Analytics | Purchasing behavior and recurrence |
| RFM Segmentation | Customer value segmentation |
| Cohort Analysis | Customer retention |
| Product Analytics | Product and category performance |
| Seller Performance | Commercial and operational performance |
| Logistics Analytics | Delivery times and delays |
| Customer Experience | Reviews and satisfaction |
| Business Insights | Evidence-based recommendations |
| Data Quality | Data integrity and consistency |

## Planned Key Performance Indicators

- Gross Merchandise Value (GMV)
- Total Orders
- Average Order Value (AOV)
- Monthly Sales Growth
- Unique Customers
- Repeat Purchase Rate
- Customer Retention Rate
- On-Time Delivery Rate
- Late Delivery Rate
- Average Delivery Time
- Cancellation Rate
- Average Review Score
- Negative Review Rate

Metric definitions, filters, aggregation levels,
and calculation rules will be documented and validated
during the analytical development stages.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.14.10 | Data processing and development |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computing |
| Jupyter Notebook | Data exploration and documentation |
| Matplotlib | Exploratory visualization |
| Seaborn | Statistical visualization |
| PostgreSQL | Analytical data storage |
| SQL | Data querying and transformations |
| SQLAlchemy | Database integration |
| Psycopg | PostgreSQL connectivity |
| Plotly | Interactive visualization |
| Streamlit | Analytics web application |
| Pytest | Automated testing |
| Git and GitHub | Version control |
| Docker | Containerization and deployment |

The stack includes both installed and planned technologies.

## Methodology

The project follows the Data Analytics Lifecycle.

```mermaid
flowchart LR
    A[Ask] --> B[Prepare]
    B --> C[Process]
    C --> D[Analyze]
    D --> E[Share]
    E --> F[Act]
    F --> A
```

## Project Structure

```text
retail-intelligence-platform/
├── app/
├── data/
│   ├── raw/
│   └── processed/
├── docs/
├── notebooks/
├── reports/
├── sql/
├── src/
├── tests/
├── .gitignore
├── AGENTS.md
├── README.md
└── requirements.txt
```

| Directory | Responsibility |
|---|---|
| app/ | Streamlit application |
| data/raw/ | Original datasets |
| data/processed/ | Transformed datasets |
| docs/ | Technical and business documentation |
| notebooks/ | Exploratory and analytical notebooks |
| reports/ | Analytical findings and reports |
| sql/ | Database schemas and analytical queries |
| src/ | Reusable Python modules |
| tests/ | Automated validation and testing |

## Getting Started

### Prerequisites

- Python 3.14.10
- Git
- Visual Studio Code (recommended)

### 1. Clone the repository

```bash
git clone <repository-url>
cd retail-intelligence-platform
```

### 2. Create a virtual environment

```powershell
py -3.14 -m venv .venv
```

### 3. Activate the virtual environment

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 5. Download the dataset

Download the original Olist dataset from Kaggle
and place the nine CSV files inside:

```text
data/raw/
```

Original and processed datasets are excluded
from version control.

### 6. Launch Jupyter Notebook

```powershell
python -m jupyter notebook
```

## Project Roadmap

- [x] 01. Business Understanding
- [x] 02. Project Setup
- [ ] 03. Data Understanding
- [ ] 04. Data Quality
- [ ] 05. Database and Data Modeling
- [ ] 06. ETL Development
- [ ] 07. Exploratory Data Analysis
- [ ] 08. Sales and Product Analytics
- [ ] 09. Customer Analytics
- [ ] 10. Operational Analytics
- [ ] 11. Business Insights
- [ ] 12. Dashboard Development
- [ ] 13. Testing and Optimization
- [ ] 14. Deployment and Portfolio

## Data Governance

- Preserve original datasets without modifications.
- Maintain reproducible data transformations.
- Validate data quality and table relationships.
- Prevent duplicated metrics caused by incorrect joins.
- Protect credentials and sensitive information.
- Document analytical assumptions and limitations.
- Avoid unsupported business conclusions.

## Limitations

- The dataset contains historical information from 2016 to 2018.
- Real-time commercial monitoring is outside the current scope.
- Complete company revenue, operational costs, and profit
  information are not available.
- Statistical associations do not establish causation.

## Project Status

In development.

Current phase: Data Understanding.

## Disclaimer

This is an independent educational and professional
portfolio project based on publicly available historical
data. It is not officially affiliated with Olist.

The original dataset is subject to the terms and
license provided by its publisher.
