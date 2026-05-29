# Ad Campaign Analytics Dashboard | Power BI

Interactive Power BI dashboard analysing 1000+ marketing campaigns across multiple digital channels using Power Query and DAX to track ROI, CTR, CPC, CPM, conversions, and acquisition costs.

---

## Project Overview

This project presents an interactive Power BI dashboard designed to evaluate marketing campaign performance across multiple advertising channels.

The dashboard helps media planners and marketing teams:

* monitor campaign efficiency
* compare channel performance
* optimise advertising spend
* identify audience engagement trends
* support data-driven budget allocation decisions

The project was built using Power BI, Power Query, and DAX.

---

## Business Problem

Marketing teams often struggle to track campaign performance across different platforms in a single unified view.

This dashboard was built to answer key business questions such as:

* Which marketing channel delivers the highest ROI?
* Which campaigns are underperforming?
* Which audience segments generate stronger engagement?
* How should future marketing budgets be allocated?

---

## Tools & Technologies Used

* Power BI Desktop — Data Visualisation & Dashboard Development
* Power Query — Data Cleaning & Transformation
* DAX — KPI Measures & Business Calculations

---

## Dataset Information

* Source: Kaggle — Marketing Campaign Performance Dataset
* Size: 1000+ rows | 16 columns
* Dataset Link: https://www.kaggle.com/datasets/manishabhatt22/marketing-campaign-performance-dataset

---

## Dashboard Features

### Executive Summary Page

* KPI Cards
* Monthly Click Trend Analysis
* ROI by Marketing Channel
* Ad Spend Distribution
* Interactive Slicers

### Channel Performance Analysis

* Channel-wise ROI comparison
* Engagement trend analysis
* Budget distribution tracking
* Audience segmentation filters

---

## Key DAX Measures

```DAX
CTR = DIVIDE([Total Clicks], [Total Impressions])

Avg ROI = AVERAGE('marketing_campaign_dataset'[ROI])

CPC = DIVIDE([Total Acquisition Cost], [Total Clicks])

CPM = DIVIDE([Total Acquisition Cost], [Total Impressions]) * 1000

Conversion Rate = DIVIDE([Total Conversions], [Total Clicks])
```

---

## Key Business Insights

* Facebook generated the highest average ROI among all marketing channels, making it the strongest-performing platform overall.

* Instagram received a similar share of advertising spend but delivered comparatively lower ROI, indicating possible budget inefficiencies.

* Email campaigns achieved the highest CTR, suggesting stronger audience engagement performance.

* Click activity dropped significantly during February 2021, while Q2 and Q3 showed stronger engagement trends.

* Advertising spend was distributed almost equally across channels despite performance differences, highlighting opportunities for data-driven budget reallocation.

---

## Skills Demonstrated

* Data Cleaning
* Data Modelling
* DAX Calculations
* Dashboard Design
* Business Analysis
* KPI Reporting
* Data Storytelling

---

## Dashboard Screenshots

Page 1 (https://github.com/unnadaditya-bot/ad-campaign-powerbi-dashboard/blob/main/Ad%20Analytics%20dashboard.png)

Page 2 (https://github.com/unnadaditya-bot/ad-campaign-powerbi-dashboard/blob/main/Channel%26Audience%20analysis.png)


---

## Future Improvements

* Add campaign-level drill-down analysis
* Include ROAS and CAC metrics
* Build automated refresh using Power BI Service
* Add forecasting visuals for future campaign planning

---

## Author

Aditya Unnad
BBA | Aspiring Data Analyst

LinkedIn: https://www.linkedin.com/in/aditya-h-unnad
