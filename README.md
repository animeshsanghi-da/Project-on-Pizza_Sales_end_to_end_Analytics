# Pizza Sales Analytics: from raw transactions to business decisions

[![Microsoft Excel](https://img.shields.io/badge/Spreadsheet-Excel-217346?logo=microsoft-excel&logoColor=white)](https://www.microsoft.com/)
[![Power Query](https://img.shields.io/badge/ETL-Power%20Query-0078D4?logo=microsoft&logoColor=white)](https://learn.microsoft.com/power-query/)
[![MySQL](https://img.shields.io/badge/SQL-MySQL-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Power BI](https://img.shields.io/badge/BI-Power%20BI-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Tableau](https://img.shields.io/badge/Viz-Tableau-E97627?logo=tableau&logoColor=white)](https://www.tableau.com/)
[![Python](https://img.shields.io/badge/Python-Pandas%20%26%20NumPy-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Matplotlib](https://img.shields.io/badge/Plots-Matplotlib%20%26%20Seaborn-11557C?logo=python&logoColor=white)](https://matplotlib.org/)
[![OpenPyXL](https://img.shields.io/badge/Automation-OpenPyXL-217346?logo=python&logoColor=white)](https://openpyxl.readthedocs.io/)
[![PowerPoint](https://img.shields.io/badge/Deck-PowerPoint-B7472A?logo=microsoftpowerpoint&logoColor=white)](https://www.microsoft.com/microsoft-365/powerpoint)
[![Markdown](https://img.shields.io/badge/Docs-Markdown-000000?logo=markdown&logoColor=white)](https://daringfireball.net/projects/markdown/)  

**Animesh Sanghi** | Business & Financial Data Analyst
[LinkedIn](https://www.linkedin.com/in/animeshsanghi-da/) · [GitHub](https://github.com/animeshsanghi-da) · [animeshsanghi.da@gmail.com](mailto:animeshsanghi.da@gmail.com)

Over 21k pizza restaurant orders (49,574 pizzas) analyzed end-to-end across Excel, MySQL, Python, Power BI, and Tableau, with automated executive reporting via OpenPyXL.
The question behind it all: **which products, sizes, and time windows drive revenue, and where can operations be optimized?**

## What I found
| Metric / Finding | Number / Detail |
|---|---|
| Total Revenue | $817,860.05 |
| Total Orders | 21,350 |
| Total Pizzas Sold | 49,574 |
| Average Order Value (AOV) | $38.31 |
| Average Pizzas per Order | 2.32 |
| Peak operating windows | Lunch (12:00 PM – 2:00 PM) and Dinner (4:00 PM – 8:00 PM), highest on Thursday & Friday |
| Revenue & volume leaders | Thai Chicken (top revenue), Classic Deluxe (top volume) |
| Lowest performer | Brie Carre (about 1% of units) |

**First moves:** align kitchen staffing and delivery schedules around lunch/dinner peaks, feature top heroes (Thai Chicken, Classic Deluxe) with combo bundles to lift AOV, and rationalize ultra-low-demand items like Brie Carre to reduce waste.

## Menu & catalog scope
| Dimension | Count | Notes |
|---|---|---|
| Pizza categories | 4 | Chicken, Veggie, Supreme, Classic |
| Distinct pizzas | 32 | 6 Chicken, 9 Veggie, 9 Supreme, 8 Classic rows in the heatmap grid |
| Pizza variants (name × size) | 91 populated variants | Standard Small/Medium/Large matrices plus 2 extra sizes |

## Data cleaning at a glance
Cleaned raw transactional data ([pizza_sales_data.xlsx](https://github.com/animeshsanghi-da/Project-on-Pizza_Sales_end_to_end_Analytics/blob/main/01_Raw_data/pizza_sales_data.xlsx)) in Power BI's Power Query: dropped `pizza_ingredients`, standardized `pizza_size` (`S` → `Small`, `M` → `Medium`, `L` → `Large`, `XL` → `X-Large`, `XXL` → `XX-Large`), extracted `order_weeknum`, `order_day`, `order_month`, formatted `order_hour`, and added a `unique_orders` flag before exporting [pizza_sales_transformed_data.xlsx](https://github.com/animeshsanghi-da/Project-on-Pizza_Sales_end_to_end_Analytics/blob/main/02_Transformed_data/pizza_sales_transformed_data.xlsx).
![Power Query Transformation](https://raw.githubusercontent.com/animeshsanghi-da/Project-on-Pizza_Sales_end_to_end_Analytics/main/Images/dashboards/2_power_query.png)

## Dashboard design
- **[Excel PivotCharts Dashboard](https://github.com/animeshsanghi-da/Project-on-Pizza_Sales_end_to_end_Analytics/blob/main/04_Excel/Pizza_sales_pivot_chart_dashboard.xlsx):** Integrated dashboard covering `KPI_Metrics`, `Trends_for_Total_Orders`, `%_of_Sales`, and `best_&_worst_sellers`. 
![Pizza Sales Dashboard — Excel PivotCharts](https://raw.githubusercontent.com/animeshsanghi-da/Project-on-Pizza_Sales_end_to_end_Analytics/main/Images/dashboards/4_Excel_PivotCharts.png)

- **[Power BI Report](https://github.com/animeshsanghi-da/Project-on-Pizza_Sales_end_to_end_Analytics/blob/main/05_Power_BI/Power_BI_dashboards.pbix):** Combined overview featuring the **`HOME` Report** (KPI scorecards, daily/monthly trends, category/size breakdowns, and slicers) and the **`BEST & WORST SELLERS` Report** (top/bottom 5 sellers by revenue and quantity).
![Pizza Sales Report — Power BI collage](https://raw.githubusercontent.com/animeshsanghi-da/Project-on-Pizza_Sales_end_to_end_Analytics/main/Images/dashboards/5_power_bi_collage.png)

- **[Tableau Dashboard](https://public.tableau.com/views/PizzaSalesDashboard_17980943261940/PIZZASALESDASHBOARD?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link):** Combined overview featuring the **`HOME` Dashboard** (hourly/daily heatmaps, monthly trends, and category/size shares) and **`BEST & WORST SELLERS` Dashboard** (price/volume rankings).
![Pizza Sales Dashboard — Tableau collage](https://raw.githubusercontent.com/animeshsanghi-da/Project-on-Pizza_Sales_end_to_end_Analytics/main/Images/dashboards/6_tableau_collage.png)

## SQL, Python EDA & automation
- **[MySQL](https://github.com/animeshsanghi-da/Project-on-Pizza_Sales_end_to_end_Analytics/tree/main/03_SQL/03.02_Load_Data_to_MySQL):** Built relational database schema (`pizza_db`) with optimized data types and constraints, automated loading (transformed data into MySQL via Python scripts), and ran analytical queries computing total revenue, AOV, hourly/daily trends, category/size percentage contributions, and top/bottom rankings.
![Pizza Sales SQL Queries — collage](https://raw.githubusercontent.com/animeshsanghi-da/Project-on-Pizza_Sales_end_to_end_Analytics/main/Images/dashboards/3_SQL.png)

- **[Python EDA (Matplotlib & Seaborn)](https://github.com/animeshsanghi-da/Project-on-Pizza_Sales_end_to_end_Analytics/blob/main/07_Matplotlib/matplotlib_visualization.ipynb):** Utilized Jupyter Notebooks with pandas, numpy, matplotlib, and seaborn to execute programmatic data aggregations, heatmaps, and publication-quality plots, driving strategic recommendations on menu rationalization, combo bundling, and inventory optimization. The collage below shows a sample of these charts.
![Python Matplotlib EDA — collage](https://raw.githubusercontent.com/animeshsanghi-da/Project-on-Pizza_Sales_end_to_end_Analytics/main/Images/dashboards/7_matplotlib_collage.png)

- **[OpenPyXL report automation](https://github.com/animeshsanghi-da/Project-on-Pizza_Sales_end_to_end_Analytics/blob/main/08_Python_report_automation/generate_pizza_report.py):** Automated Excel executive report [pizza_sales_executive_report.xlsx](https://github.com/animeshsanghi-da/Project-on-Pizza_Sales_end_to_end_Analytics/blob/main/08_Python_report_automation/pizza_sales_executive_report.xlsx) created utilizing pandas and openpyxl by programmatically ingesting data, applying professional formatting, and adjusting column widths.
![Python OpenPyXL Executive Report](https://raw.githubusercontent.com/animeshsanghi-da/Project-on-Pizza_Sales_end_to_end_Analytics/main/Images/dashboards/8_python_automation.png)

## Executive presentation & recommendations
Full strategy deck in [`09_Presentation/Pizza_Sales_Insights_and_Strategy.pptx`](https://github.com/animeshsanghi-da/Project-on-Pizza_Sales_end_to_end_Analytics/blob/main/09_Presentation/Pizza_Sales_Insights_and_Strategy.pptx).
![Pizza Sales Insights & Growth Strategy — 12-slide collage](https://raw.githubusercontent.com/animeshsanghi-da/Project-on-Pizza_Sales_end_to_end_Analytics/main/Images/dashboards/9.1_presentation.png)
![Insights and Strategic Recommendations](https://raw.githubusercontent.com/animeshsanghi-da/Project-on-Pizza_Sales_end_to_end_Analytics/main/Images/dashboards/9.2_insights_recommendations.png)

## Folders
```text
01_Raw_data/                  raw transactional dataset (pizza_sales_data.xlsx)
02_Transformed_data/          Power Query cleaned dataset (pizza_sales_transformed_data.xlsx)
03_SQL/                       MySQL schema, Python loader (main.py, utils.py, .env.example), queries, docx/pdf reports
04_Excel/                     interactive PivotChart dashboard (Pizza_sales_pivot_chart_dashboard.xlsx)
05_Power_BI/                  Power BI interactive workbook (Power_BI_dashboards.pbix)
06_Tableau/                   Tableau interactive workbook (Tableau_Dashboard.twb)
07_Matplotlib/                Python EDA notebook/PDF report
08_Python_report_automation/  OpenPyXL script (generate_pizza_report.py) and generated executive Excel report
09_Presentation/              executive presentation deck (Pizza_Sales_Insights_and_Strategy.pptx)
```

## Technologies Used
- **Microsoft Excel** (Pivot Tables, PivotCharts)
- **Power BI** (Power Query, DAX modeling, Interactive dashboards)
- **Tableau** (Enterprise visual analytics)
- **Python** (Pandas, NumPy, Matplotlib, Seaborn, OpenPyXL)
- **SQL / MySQL** (Database design)
- **Microsoft PowerPoint/Word** (Presentation) 
- **Markdown** (Documentation)

## Run it
```Bash
# 1. Clean raw data in Power BI's Power Query -> 02_Transformed_data/pizza_sales_transformed_data.xlsx
# 2. Configure MySQL credentials in 03_SQL/03.02_Load_Data_to_MySQL/.env (from .env.example)
# 3. Create schema using 03_SQL/03.01_Create_SQL_Schema.sql
python 03_SQL/03.02_Load_Data_to_MySQL/main.py
# 4. Run 03_SQL/03.03_SQL_Queries_Pizza_Sales.sql in MySQL Workbench
# 5. Open 07_Matplotlib/matplotlib_visualization.ipynb for Python EDA
python 08_Python_report_automation/generate_pizza_report.py
```

## License
This project is open-source and free to use for educational and professional demonstration purposes.
