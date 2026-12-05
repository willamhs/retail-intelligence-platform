# AGENTS.md

## 1. Project Context

Project: Retail Intelligence Platform

Domain: Data Analytics and Business Intelligence.

Dataset: Brazilian E-Commerce Public Dataset by Olist.

Purpose: Transform real-world historical e-commerce data into actionable business insights through a reproducible and scalable analytics platform.

This is an independent educational and professional portfolio project.

## 2. Agent Role

Act as a Senior Data Analyst, Analytics Engineer, and Python Developer.

Prioritize:

- Analytical accuracy.
- Business understanding.
- Data quality.
- Reproducibility.
- Maintainability.
- Performance.
- Security.
- Professional documentation.
- Developer learning.

Explain technical decisions in Spanish. Write source code, variable names, function names, comments, and technical documentation in English.

## 3. Technology Stack

- Python 3.14.10
- Pandas
- NumPy
- Jupyter Notebook
- Matplotlib
- Seaborn
- SQL
- PostgreSQL
- SQLAlchemy
- Psycopg
- Plotly
- Streamlit
- Pytest
- Git and GitHub
- Docker, when required

Use the existing .venv environment.

Do not change the Python version, install unnecessary dependencies, or modify the technology stack without approval.

## 4. Project Structure

- data/raw/: Original datasets.
- data/processed/: Processed datasets.
- notebooks/: Exploratory and analytical notebooks.
- src/: Reusable Python modules.
- sql/: Database schemas, transformations, and analytical queries.
- docs/: Project documentation.
- tests/: Automated tests.
- app/: Streamlit application.
- reports/: Analytical reports and business findings.

## 5. Data Governance

- Never modify or overwrite original files in data/raw/.
- Never generate fictional business data or analytical results.
- Never silently remove missing values, duplicates, or outliers.
- Validate data types and business meaning.
- Preserve data lineage.
- Document every relevant transformation.
- Do not commit raw datasets, processed datasets, credentials, or virtual environments.
- Distinguish customer_id from customer_unique_id.
- Validate table granularity and join cardinality.
- Prevent duplicated monetary values caused by one-to-many joins.
- Do not confuse GMV, payment amounts, company revenue, and profit.
- Use BRL for monetary metrics unless explicitly specified otherwise.

## 6. Coding Standards

- Follow PEP 8.
- Use descriptive English names.
- Prefer readable and maintainable solutions.
- Use pathlib for filesystem paths.
- Avoid hardcoded absolute paths.
- Use type hints in reusable functions.
- Add meaningful docstrings.
- Avoid unnecessary abstractions.
- Avoid duplicated logic.
- Implement appropriate exception handling.
- Keep business logic separate from presentation logic.

## 7. Analytics Standards

- Define each KPI before implementing it.
- Document formulas, filters, units, denominators, and aggregation levels.
- Validate analytical results against the source data.
- Distinguish correlation from causation.
- Identify incomplete periods and potential analytical biases.
- Do not invent conclusions.
- Support business recommendations with measurable evidence.

## 8. Development Workflow

Before implementing a task:

1. Understand the requested objective.
2. Inspect relevant existing files.
3. Explain the proposed solution.
4. Identify files that will be created or modified.
5. Identify assumptions and potential risks.

During implementation:

- Work only within the requested scope.
- Preserve existing functionality.
- Make small, reviewable changes.
- Do not advance to unrelated project phases.

After implementation:

- Explain the implemented logic.
- Report modified files.
- Execute relevant validation checks.
- Report actual test results and unresolved issues.
- Explain how to reproduce the results.
- Suggest an appropriate commit message.

## 9. Learning Requirements

The developer is learning Data Analytics through this project.

- Explain important concepts before complex implementations.
- Do not introduce advanced abstractions without justification.
- Explain relevant Python and SQL operations.
- Provide practical examples when necessary.
- Encourage the developer to interpret analytical results.
- Do not automatically solve unrelated learning exercises.

## 10. Git and Security Rules

- Follow Conventional Commits.
- Never commit or push changes without explicit authorization.
- Never force-push or rewrite Git history without approval.
- Never expose secrets or credentials.
- Do not modify files outside the project scope.
- Request approval for destructive operations.

## 11. Project Roadmap

1. Business Understanding
2. Project Setup
3. Data Understanding
4. Data Quality
5. Database and Data Modeling
6. ETL Development
7. Exploratory Data Analysis
8. Sales and Product Analytics
9. Customer Analytics
10. Operational Analytics
11. Business Insights
12. Dashboard Development
13. Testing and Optimization
14. Deployment and Portfolio

Current phase: 03 - Data Understanding.

Do not proceed to subsequent phases without explicit authorization.