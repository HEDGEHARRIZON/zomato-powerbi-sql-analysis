# 🍽️ Zomato Order & Restaurant Analysis using Power BI
### Turning raw order and restaurant data into actionable business intelligence

## 📌 Problem Statement
Analyze and visualize Zomato's restaurant and order data to uncover trends in customer
preferences, restaurant performance, pricing impact, and location-based insights —
transforming raw data into business intelligence for decision-making.

**Scope:** 15,000 orders · 500 restaurants · 5 cities (Mumbai, Bangalore, Delhi, Kolkata, Chennai)

## 🔧 Tools Used
| SQL (MySQL) · Data Cleaning & Joins | | Power BI · Power Query · DAX · Data Modeling
· Interactive Dashboards|

## 🧭 Approach
1. **SQL** — created schema, removed duplicates, checked nulls, joined Orders + Restaurants
2. **Data Export** — transformed dataset exported to Excel
3. **Power BI Modeling** — imported data, built relationships on Restaurant ID
4. **Visualization** — bar/pie/line charts, scatter plots, tree map, heat map, KPI cards
5. **Dashboard Assembly** — combined all visuals into one interactive, slicer-driven dashboard

## 📊 Headline KPIs
| Metric | Value |
|---|---|
| Total Revenue | ₹15.57M |
| Total Profit | ₹3.11M |
| Profit Margin | 20% |
| Total Orders | 15,000 |
| Avg. Order Value | ₹1.04K |
| Average Rating | 3.00 / 5 |

## 💡 Key Insights
- **Rating is the real bottleneck, not price or speed** — the flat 3.00/5 average holds
  steady across delivery times of 35–70 min and across every price tier. Food quality and
  order accuracy are what will move it, not logistics or pricing
- **Supply matches demand almost exactly by city** — order share closely mirrors
  restaurant share everywhere (Mumbai/Bangalore lead, Chennai/Kolkata trail slightly)
- **Revenue is broad-based, not top-heavy** — the top 5 restaurants cluster tightly in a
  ₹48K–51K sales band; no single outlet dominates
- **Demand is seasonal** — April and February are peak months, May and June dip sharply
- **Area_A and Area_B outperform**, while Area_E is the smallest revenue contributor

## ✅ Strategic Recommendations
- Focus on food quality and order accuracy — not delivery speed or pricing — to lift ratings
- Study restaurants rated below 3.0 specifically to find quality/service issues
- Add more restaurants in Chennai and Kolkata to close the supply gap
- Pre-position delivery capacity and promotions ahead of the April/February peak
- Use the top 5 restaurants' practices as a benchmark for underperforming branches
- Investigate whether Area_E's shortfall is from fewer restaurants or lower order value

## 🎯 Business Impact
Identified that Zomato's next growth lever isn't logistics or expansion — it's customer
experience quality — giving leadership a clear, data-backed priority for where to invest
next.

---
## 📁 Project Files
🗄️ [SQL — Data Cleaning & Join](./Zomato_Cleaning___Data_Join.sql)
📊 [Power BI Dashboard (.pbix)](./Zomato_PowerBI.pbix)
📑 [View Full Presentation (PPTX)](./Zomato_Order___Restaurant_Analysis_Using_Power_BI.pptx)
