# 🚗 Automotive Warranty Claims Analytics Dashboard

> **Note:** Sample dataset — generic model names — not affiliated with any organization.

![Dashboard Banner](assets/warranty_banner.png)

## 📋 Project Overview
An advanced, interactive 6-page warranty claims analytics dashboard that turns raw
warranty claim records into clear, decision-ready insights. It covers claim volumes,
warranty cost, component failures, vehicle and regional performance, trend forecasting
and repeat-claim behaviour — helping quality, service and finance teams act faster.

## 🎯 Business Problem
Automotive manufacturers face growing warranty cost pressure. Without structured
analysis it is hard to:
- Identify which components and vehicle models drive the most failures
- Understand where warranty money is spent (parts vs labour, region, dealer)
- Forecast future claim volumes for budgeting and spare-parts planning
- Spot repeat-failure vehicles early and prioritise corrective actions

This dashboard answers these questions in one place.

## 📊 Dashboard Pages
| # | Page | Key Features |
|---|------|--------------|
| 1 | Executive Overview | KPI cards, monthly claim trend, cost summary, top models |
| 2 | Warranty Cost Analysis | Parts vs labour split, cost per claim, cost-to-revenue ratio |
| 3 | Failure & Component Analysis | Failure Pareto, component heatmap, failure categories |
| 4 | Vehicle & Regional Performance | Model comparison, regional map/bars, dealer benchmarking |
| 5 | Trend & Forecast | Seasonality, moving averages, 6-month claims forecast |
| 6 | Repeat Claims & Insights | Repeat-claim rate, vehicle watch-list, business recommendations |

## 🔢 Key KPIs Tracked
- Total Claims & Monthly Claim Volume
- Total Warranty Cost (Parts + Labour)
- Average Cost per Claim
- Warranty Cost as % of Revenue
- Claims per Vehicle Model
- Top Failure Components & Categories
- Repeat Claim Rate
- Average Repair Time / Days to Failure
- Forecasted Claims (next 6 months)

## 🛠️ Technologies Used
| Technology | Purpose |
|------------|---------|
| Python (pandas) | Data cleaning, transformation and aggregation |
| Apache ECharts | Interactive charts and visualisations |
| HTML / CSS / JavaScript | Dashboard layout, navigation and interactivity |
| Microsoft Excel | Source dataset (WARRANTY DATA.xlsx) |
| JSON | Pre-aggregated data feeding the dashboard |

## 🔍 Analytical Methods
- **Failure Analysis** — Pareto ranking of failure components and categories
- **Heatmap Analysis** — Component × vehicle-model failure intensity
- **Cost Decomposition** — Parts vs labour, by model, region and dealer
- **Forecasting** — Exponential smoothing for a 6-month claims outlook
- **Seasonality Analysis** — Monthly and quarterly claim patterns
- **Repeat Claims Analysis** — Vehicles with multiple claims and watch-lists
- **Dealer Benchmarking** — Claim volume and cost comparison across dealers

## 💡 Key Findings
1. **Titan-X2 and Voyager-V1** have the highest claim volumes across the fleet.
2. **Engine & Drivetrain** is the top failure category.
3. A **65% repeat claim rate** indicates recurring issues on the same vehicles.
4. Warranty cost averages **0.58% of revenue**, peaking at **1.6% for Cruiser-C2**.
5. Claims show a clear **Q3 seasonal peak**.
6. Forecast: **23–25 claims per month** expected in H1 2026.

## 📸 Dashboard Screenshots
### 1. Executive Overview
![Executive Overview](screenshots/01_executive_overview.png)

### 2. Warranty Cost Analysis
![Warranty Cost Analysis](screenshots/02_warranty_cost_analysis.png)

### 3. Failure & Component Analysis
![Failure & Component Analysis](screenshots/03_failure_component_analysis.png)

### 4. Vehicle & Regional Performance
![Vehicle & Regional Performance](screenshots/04_vehicle_regional_performance.png)

### 5. Trend & Forecast
![Trend & Forecast](screenshots/05_trend_forecast.png)

### 6. Repeat Claims & Insights
![Repeat Claims & Insights](screenshots/06_repeat_claims_insights.png)

## 🚀 How to View
1. Download or clone this repository
2. Open `dashboard/index.html` in any modern browser
3. Or visit the live version on GitHub Pages (link in the repository About section)

## ⚠️ Data Disclaimer
This project uses a **sample dataset** with **generic vehicle model names**
(Titan-X1, Voyager-V1, Atlas-A1, Cruiser-C1, Ranger-R1, etc.). It is created for
learning, skill development and portfolio purposes only and is **not affiliated
with any company or organization**.

## 👤 Author
**Saravanan C**
📧 sarankmrgn173@gmail.com

⭐ If you found this project useful, please give it a star!
