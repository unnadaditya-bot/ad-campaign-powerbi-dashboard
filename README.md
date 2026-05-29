# Ad Campaign Analytics Dashboard | Power BI
Interactive Power BI dashboard analysing 1000+ marketing campaigns across 6 channels | 
KPIs: CTR, ROI, CPC, Acquisition Cost | Built for media agency use case | 
Tools: Power BI, Power Query, DAX

# Project Overview
An interactive 2-page Power BI dashboard built to analyse 
marketing campaign performance across 6 channels for a 
media agency use case. Designed to help media planners 
identify top-performing channels, optimise budget allocation, 
and track audience engagement trends.

---

# Business Problem
A media planner managing multiple campaigns needs a single 
view to answer:
- Which channel delivers the best ROI?
- Where is budget being wasted?
- Which audience segment converts best?
- When should budget be increased across planning cycles?

---

# Tools Used
Power BI Desktop — Dashboard & Visualisation
Power Query — Data Cleaning & Transformation
DAX — Calculated Measures & KPIs

---

#  Dataset
Source: Kaggle — Marketing Campaign Performance Dataset
Size: 1000+ rows, 16 columns
Link: https://www.kaggle.com/datasets/manishabhatt22/marketing-campaign-performance-dataset

---

# Key DAX Measures
CTR = DIVIDE([Total Clicks], [Total Impressions])
Avg ROI = AVERAGE('Table'[ROI])
CPC = DIVIDE([Total Acquisition Cost], [Total Clicks])
CPM = DIVIDE([Total Acquisition Cost], [Total Impressions]) * 1000
Conversion Rate = DIVIDE([Total Conversions], [Total Clicks])

Key Insights
- Facebook leads with highest avg ROI (5.02x)  
  strongest channel for campaign performance
- Instagram underdelivers at 4.99x ROI despite 
  receiving ~20% of total budget candidate for reallocation
- Email drives the highest CTR (10.01%) across 
  all audience segments strongest for audience engagement
- February 2021 saw the sharpest click drop (8.5M) 
  Q2–Q3 should receive heavier budget in future cycles
- Budget is split equally (~20% per channel) regardless 
  of performance data-driven reallocation recommended

   Author
Aditya Unnad  
BBA | Data Analyst   
🔗 LinkedIn:-
https://www.linkedin.com/in/aditya-h-unnad
