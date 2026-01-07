Project Overview: This project focuses on building an end-to-end Credit Risk Analytics system to assess borrower risk and identify high-risk customers using structured banking data. A major emphasis of this project is on robust data cleaning, preprocessing, and feature preparation, ensuring high-quality inputs for reliable analysis and visualization.

Data Understanding
The dataset contains customer-level banking information such as demographic details, financial indicators, credit behavior, and repayment history. Since raw financial data often contains inconsistencies, missing values, and outliers, significant preprocessing was required before analysis.

Data Cleaning & Preprocessing
To ensure data quality and analytical reliability, the following steps were performed:

1. Data Inspection
Analyzed data structure, data types, and distributions.
Identified missing values, duplicates, and inconsistent entries.
Verified schema alignment between raw CSV files and database tables.

2. Handling Missing Values
Imputed numerical features using statistical methods (mean/median) based on distribution.
Handled categorical missing values using mode imputation and domain-based assumptions.
Removed records with excessive missing information where imputation could bias results.

3. Data Type Correction
Converted financial fields to appropriate numeric formats.
Standardized date and time columns for consistency.
Ensured categorical variables were correctly encoded for analysis.

4. Outlier Detection & Treatment
Detected outliers using IQR and statistical thresholds.
Capped extreme values to reduce skewness while preserving data integrity.
Validated outliers against business logic to avoid incorrect removals.

5. Feature Engineering
Created derived features such as:
Debt-to-income ratio
Credit utilization metrics
Payment behavior indicators
Normalized and scaled numerical features to improve comparability.
Encoded categorical variables for analytical readiness.

6. Data Validation
Ensured cleaned data met business rules and logical constraints.
Cross-validated summary statistics before and after preprocessing.
Prepared finalized datasets for seamless loading into MySQL and Power BI.

Outcome
Produced a clean, analysis-ready dataset suitable for credit risk evaluation.
Improved accuracy and reliability of downstream EDA and dashboard insights.
Enabled clear identification of high-risk borrowers through consistent, well-structured data.

Tools & Technologies
Python: Pandas, NumPy
Databases: MySQL
Visualization: Power BI, DAX
Techniques: Data Cleaning, EDA, ETL, Feature Engineering
