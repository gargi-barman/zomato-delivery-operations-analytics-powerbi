# Zomato Delivery Operations Analytics | Excel & Power BI

An end-to-end data analytics project exploring Zomato delivery operations through Microsoft Excel and Power BI. The project includes in-depth analysis, PivotTables, charts, an Excel dashboard, and a four-page interactive Power BI dashboard.

## Project Background

This project is an extension of my earlier **Zomato Delivery Operations Analytics project developed in Microsoft Excel**.

The original Excel project involved data preparation, in-depth analysis using PivotTables and charts, and the development of an Excel dashboard to explore delivery operations and performance.

Building upon that work, the cleaned dataset and supporting analytical tables were imported into Power BI to further explore the data through a multi-page interactive dashboard.

This progression allowed me to extend the original analysis, develop additional DAX measures, establish data relationships, and create a more comprehensive visual exploration of delivery performance, SLA adherence, vehicle efficiency, and external risk factors.

Dataset size: 45,584 orders

## Project Files

| File | Description |
|---|---|
| [Zomato_Delivery_Operations_Analytics.xlsx](Zomato_Delivery_Operations_Analytics.xlsx)| Original Excel analytics project containing analysis, PivotTables, charts, and dashboard. |
| [Zomato_Delivery_Operations_Analytics_Dashboard.pbix](Zomato_Delivery_Operations_Analytics_Dashboard.pbix) | Four-page interactive Power BI dashboard. |
| [Zomato_Delivery_Operations_Analytics_Dashboard.pdf](Zomato_Delivery_Operations_Analytics_Dashboard.pdf) | PDF export of the Power BI dashboard for easy viewing. |

## Dashboard Overview

### Page 1 — Executive Overview
Provides a high-level summary of delivery operations and overall performance.

- Total Orders
- SLA-Eligible Orders
- Breached Orders
- SLA Adherence %
- SLA Breach %
- Average Delivery Time
- SLA Status Distribution
- SLA-Eligible Orders by City Type

![Executive Overview](./Page_1_Executive_Overview.png)

### Page 2 — Delivery Performance
Examines delivery efficiency across operational segments.

- SLA Breach % by City Type
- Average Delivery Time by City Type
- SLA Breach % by Vehicle Type
- Average Delivery Time by Multiple Deliveries
- Electric Scooter performance spotlight
- Motorcycle performance warning
- Electric Scooter performance spotlight
- Motorcycle performance warning

![Delivery Performance](./Page_2_Delivery_Performance.png)

### Page 3 — Risk & External Conditions
Explores how external conditions relate to delivery performance.

- SLA Breach % by Traffic Density
- SLA Breach % by Weather Conditions
- SLA Breach % — Festival vs Non-Festival
- Average Delivery Time — Festival vs Non-Festival
- Key operational insights

![Risk and External Conditions](./Page_3_Risk_Conditions.png)

### Page 4 — Dataset Info & Methodology
Documents the analytical approach, missing information, assumptions, and limitations.

![Dataset Info and Methodology](./Page_4_Data_Methodology.png)

## Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Orders | 45,584 |
| SLA-Eligible Orders | 44,384 |
| Breached Orders | 11,906 |
| SLA Breach Rate | 26.82% |
| SLA Adherence | 73.18% |
| Average Delivery Time | 26.29 minutes |

## Key Findings
- **Electric Scooters** recorded the lowest vehicle-wise SLA breach rate at **20.96%**, across 3,717 SLA-eligible orders, accounting for **8.37%** of SLA-eligible orders.
- **Motorcycles** recorded the highest vehicle-wise SLA breach rate at **30.55%**, across 25,798 SLA-eligible orders, accounting for **58.12%** of SLA-eligible orders, making them a significant segment for      operational attention.
- Jam traffic showed an SLA breach rate of **46.03%**, compared with **6.91%** under low traffic conditions.
- Festival orders showed a considerably higher SLA breach rate than non-festival orders. However, the festival category contained **only 883** SLA-eligible orders.

These findings describe observed patterns in the dataset and do not establish direct causation.

## Power BI Methodology

The Power BI dashboard was developed using the cleaned Excel dataset and supporting lookup tables.

The following steps were performed:

1. Imported the cleaned Zomato dataset from Excel.
2. Imported supporting SLA Targets, Traffic Risk, and Weather Risk tables.
3. Established relationships between the main dataset and supporting lookup tables.
4. Created DAX measures for:
   - Total Orders
   - SLA-Eligible Orders
   - Breached Orders
   - SLA Breach %
   - SLA Adherence %
   - Average Delivery Time
5. Developed interactive KPI cards, charts, and dashboard pages.

## Data Quality & Missing Information

| Missing Information | Orders | Treatment |
|---|---:|---|
| City | 1,200 | Excluded from SLA calculations |
| Festival | 210 | Not represented in Festival vs Non-Festival analysis |
| Weather / Traffic | 594 | Not represented in relevant risk analysis |
| Multiple Deliveries | 993 | Not represented in Multiple Deliveries analysis |

**Important notes:**

- City is required to determine the applicable SLA target. Orders with missing City information were excluded from SLA calculations.
- Orders with missing Festival information were not included in the Festival vs Non-Festival comparison.
- Orders with missing Weather or Traffic information were not represented in the corresponding risk analysis.
- Orders with missing Multiple Deliveries information were not represented in the Multiple Deliveries analysis.

*Missing-value counts refer to different columns and may overlap. They should not be added together to calculate the total number of affected orders.*

## Assumptions & Limitations

### SLA Targets

The following illustrative SLA targets were used:

| City Type | Assumed SLA Target |
|---|---:|
| Metropolitan | 30 minutes |
| Urban | 40 minutes |
| Semi-Urban | 50 minutes |

These are analytical assumptions and should not be interpreted as official Zomato delivery commitments.

### Traffic & Weather Risk Scores

Traffic and weather risk scores are assumption-based values used to support the risk analysis. They are not scores derived from observed delivery outcomes.

### Multiple Deliveries

Multiple Deliveries is assumed to represent a rider's concurrent delivery load, as a detailed data dictionary was not available.

### Risk Levels

Risk Levels are general analytical indicators based on the scoring approach used in this project. They should not be treated as precise predictors of delivery delays or SLA breaches.

### Small Sample Categories

Some categories contain relatively few records. For example, Bicycle orders account for only 63 SLA-eligible orders. Results for smaller groups should therefore be interpreted cautiously.

### Correlation vs Causation

Observed relationships indicate associations, not necessarily causation. Other operational factors may also influence delivery performance.

## Tools & Technologies

- Microsoft Excel
- Microsoft Power BI
- DAX (Data Analysis Expressions)
- PivotTables
- Data Modelling
- Data Visualization

## Project Objective

The objective of this project is to transform delivery data into meaningful operational insights through in-depth analysis, data modelling, and interactive visualizations.

By combining Excel and Power BI, the project demonstrates an end-to-end analytical workflow, from detailed spreadsheet-based analysis to a multi-page business intelligence dashboard.


***Built by Gargi Barman***
