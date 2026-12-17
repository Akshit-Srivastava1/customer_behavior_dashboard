# Customer Shopping Behavior Analysis

## Overview

This project focuses on analyzing customer shopping behavior to identify purchasing patterns, customer preferences, and business insights using data analytics tools.

The project follows an end-to-end data analytics workflow, starting with dataset loading and exploration in Python, followed by data cleaning, SQL-based analysis, and interactive dashboard development in Power BI. The final insights are presented through a structured report and a PowerPoint presentation created using Gamma.

## Dataset

The dataset contains customer shopping information, including:

- Customer ID
- Age and Gender
- Item Purchased
- Category
- Purchase Amount (USD)
- Location
- Size and Color
- Season
- Review Rating
- Subscription Status
- Discount Applied
- Previous Purchases
- Payment Method
- Shipping Type
- Purchase Frequency

The dataset is used to understand customer preferences, spending habits, and purchasing trends.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis and preprocessing |
| Pandas & NumPy | Data manipulation and cleaning |
| Matplotlib & Seaborn | Exploratory Data Analysis (EDA) |
| PostgreSQL / MySQL / SQL Server | Database management and SQL analysis |
| SQL | Data querying and business analysis |
| Power BI | Interactive dashboards and visualizations |
| Gamma | Presentation creation |

## Project Workflow

### 1. Data Loading
- Imported the dataset into Python using Pandas.
- Explored the dataset structure, columns, and data types.
- Checked the number of rows and columns.

### 2. Exploratory Data Analysis (EDA)
- Analyzed data distributions and patterns.
- Examined customer demographics and purchasing behavior.
- Identified trends using visualizations.
- Explored relationships between different variables.

### 3. Data Cleaning
- Checked and handled missing values.
- Identified and removed duplicate records where necessary.
- Corrected data types and inconsistent values.
- Prepared the dataset for further analysis.

### 4. SQL Analysis
- Loaded the cleaned dataset into a relational database.
- Created tables and performed SQL queries.
- Used filtering, grouping, sorting, and aggregate functions.
- Applied JOINs, subqueries, and other SQL techniques where required.
- Answered business-related questions using SQL.

**Supported databases:** PostgreSQL, MySQL, and Microsoft SQL Server.

### 5. Power BI Dashboard
- Connected the analyzed dataset to Power BI.
- Created interactive visualizations and charts.
- Designed KPIs to highlight important business metrics.
- Used filters and slicers for better data exploration.
- Built a dashboard to present key findings.

### 6. Report Creation
- Summarized the analysis and important findings.
- Presented key business insights in a structured format.
- Highlighted customer behavior and purchasing trends.

### 7. Presentation
- Created a PowerPoint presentation using Gamma.
- Included project objectives, methodology, visualizations, and key findings.
- Presented insights in a simple and professional format.

## Dashboard

The Power BI dashboard focuses on:

- Customer purchasing patterns
- Revenue and purchase amount analysis
- Category-wise shopping behavior
- Customer demographics
- Gender-based purchasing trends
- Seasonal shopping patterns
- Payment method preferences
- Subscription and discount analysis

*Dashboard screenshots can be added here.*

## Results & Key Insights

The project helps identify:

- Popular product categories and purchasing preferences.
- Differences in shopping behavior across customer groups.
- Seasonal trends and purchasing patterns.
- Customer spending behavior and payment preferences.
- The relationship between discounts, subscriptions, and purchasing activity.

The analysis converts raw customer data into meaningful insights that can support business decisions and improve understanding of customer behavior.

## How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/Akshit-Srivastava1/customer_behavior_dashboard
cd Customer-Shopping-Behavior-Analysis
```

### 2. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn sqlalchemy psycopg2-binary
```

For MySQL or SQL Server, install the appropriate database drivers.

### 3. Load the Dataset

Place the CSV dataset in the project directory and load it using Pandas.

```python
import pandas as pd

df = pd.read_csv("customer_shopping_behavior.csv")
```

### 4. Perform Data Analysis

Run the Python notebook or script to perform:
- EDA
- Data cleaning
- Data visualization
- Data preparation

### 5. Connect to the Database

Configure your database credentials and load the cleaned dataset into PostgreSQL, MySQL, or SQL Server.

### 6. Run SQL Queries

Execute the SQL scripts using your preferred database client.

### 7. Open the Power BI Dashboard

Open the `.pbix` file in Power BI Desktop or import the supported report into Power BI Service.

### 8. Review the Final Report and Presentation

Access the project report and Gamma presentation from the repository.

## Project Structure

```text
Customer-Shopping-Behavior-Analysis/
│
├── Dataset/
│   └── customer_shopping_behavior.csv
│
├── Python/
│   └── Analysis.ipynb
│
├── SQL/
│   └── analysis_queries.sql
│
├── PowerBI/
│   └── dashboard.pbix
│
├── Report/
│   └── project_report.pdf
│
├── Presentation/
│   └── presentation.pdf
│
└── README.md
```

## Conclusion

This project demonstrates an end-to-end data analytics workflow by combining Python, SQL, and Power BI to transform raw customer shopping data into actionable business insights.

It showcases practical skills in data preprocessing, exploratory analysis, database querying, data visualization, dashboard development, and business reporting.

---

**Author:** Akshit Srivastava  
**Domain:** Data Analytics  
**Technologies:** Python | SQL | PostgreSQL | Power BI | Gamma
