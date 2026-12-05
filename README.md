# Service-Desk-Data-Analysis
End-to-end analysis of 50,000 IT service desk tickets using Excel, Python (Pandas), SQL Server, and Power BI.

## Project Overview
This is an end-to-end Data Analyst portfolio project focused on analyzing Service Desk ticket data.

The project follows a complete data analysis workflow using Excel, Python (Pandas), SQL Server and Power BI, from data quality checks and cleaning to analysis, KPI creation and interactive dashboard development.

## Power BI Dashboard

[![Power BI executive overview showing ticket status, volume trends, categories, and team performance](PowerBI/ServiceDesk_Executive_Overview.jpg)](PowerBI/ServiceDesk_Analytics_Dashboard%20.pdf)

## Key Findings

- **Access & Authentication had the highest ticket volume**, with approximately 7,100 tickets. It is the first category to review for recurring issues and potential self-service improvements.
- **45,982 of 50,000 tickets (92.0%) were closed** in the dashboard snapshot. Another 191 were still active, including 6 pending and 2 with a current status of Reopened.
- **Security Operations had the longest average resolution time among teams**, at 147 hours. Network Support handled the highest volume (about 10,200 tickets) and averaged 125 hours to resolve a ticket.

[Source: Power BI dashboard export](PowerBI/ServiceDesk_Analytics_Dashboard%20.pdf)

## Tools Used
- Excel – Data exploration and initial data quality checks
- Python (Pandas) – Data cleaning, transformation and validation
- SQL Server – Data modeling, validation and analysis
- Power BI – Data visualization and dashboard development

## Project Workflow

### 1. Excel – Data Quality & Exploratory Analysis 

- **Data Quality:** Identified missing values, duplicate records, data type inconsistencies, and validated temporal rules, categories, and subcategories.

- **Pivot Tables & KPIs:** Analyzed the distribution of 50,005 service desk tickets across different statuses.

- **Monthly Trends:** Created monthly summaries and calculated percentage contributions to identify changes in ticket volumes from 2024 to 2026.

- **Data Visualization:** Developed line and combo charts to visualize ticket trends and support further analysis in SQL Server and Power BI.

  <img width="1827" height="654" alt="AdobeExpressPhotos_8cdee7fecda34081aaf7bf4d9969fc58_CopyEdited" src="https://github.com/user-attachments/assets/5f1c9d92-a1a7-4158-9dcb-b015500775d6" />


### 2. Python – Data Cleaning & Validation

**Data Cleaning:** Removed duplicate records, standardized text fields, and handled missing or inconsistent values using Pandas.

**Data Validation:** Converted datetime columns and verified temporal consistency between ticket creation, first response, resolution, and closure.

**First-response KPI caveat:** The notebook identifies 12 records with a first response timestamp earlier than the ticket opening timestamp and retains those source timestamps because their correct values are unknown. The final SQL query checks for missing timestamps before calculating first-response minutes, so it can return negative values for these records. The PDF export does not establish whether the Power BI measure excludes them.

**Feature Engineering:** Calculated ticket resolution time and first response time in hours to support performance analysis.

**Data Export:** Exported the cleaned and validated dataset to CSV for further analysis in SQL Server and Power BI.

[View Python Notebook](Python/Data_Cleaning.ipynb)


### 3. SQL Server – Data Analysis
- Built and validated the analytical data model
- Used joins, aggregations, CTEs and window functions
- Analyzed ticket status, categories and priorities
- Calculated response and resolution metrics
- Analyzed pending and reopened tickets
- Analyzed ticket resolution times and identified categories with high average resolution times.

  [View SQL Queries](SQL/Data_Preparation_Analysis.sql)

### 4. Power BI – Interactive Report
Created an interactive Service Desk report covering:
- Total Tickets
- Closed and Resolved Tickets
- Pending and Reopened Tickets
- Average First Response Time
- Average Resolution Time
- Ticket analysis by Category and Subcategory
- Year-over-Year analysis
- Drill-down and drill-through analysis
- Interactive bookmarks for switching between Category and Priority views
- Buttons for report navigation
- Slicers for dynamic filtering
- DAX measures for KPI calculation 

[Download Power BI Report (.pbix)](PowerBI/ServiceDesk_Analytics.pbix)

[View Dashboard PDF](PowerBI/ServiceDesk_Analytics_Dashboard%20.pdf)

## Repository Structure
- `Excel/` – Data exploration and quality checks
- `Python/` – Data cleaning and validation notebook
- `SQL/` – SQL analysis queries
- `PowerBI/` – Power BI dashboard and PDF preview

## Key Skills Demonstrated
Excel | Python | Pandas | SQL Server | Power BI | DAX | Data Cleaning | Data Validation | Data Modeling | Data Visualization | Business Analysis
