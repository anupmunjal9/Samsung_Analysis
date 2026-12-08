# 📊 Samsung Supply Chain & Logistics Analytics Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Data Modeling](https://img.shields.io/badge/Data%20Modeling-Star%20Schema-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

An interactive, end-to-end **Supply Chain, Inventory, and Logistics Dashboard** built for **Samsung**. This project provides a 360-degree view of business operations—spanning supplier lead times, manufacturing inventory, logistics delays, and customer revenue performance.

---

## 📸 Dashboard Preview

### 1. Overview: Supply Chain & Logistics Dashboard
> *High-level operational health across Suppliers, Manufacturing, Shipments, and Customers.*
![Overview Dashboard](assets/overview_dashboard.png)

### 2. Dashboard: Inventory & Financial Data Analysis
> *Deep-dive analysis into revenue trends, top-performing product categories, and regional profitability.*
![Inventory Analysis Dashboard](assets/inventory_dashboard.png)

*(Note: Upload your two dashboard screenshots into an `assets/` folder in your repository and name them `overview_dashboard.png` and `inventory_dashboard.png` to display them here.)*

---

## 🎯 Key Business Objectives & KPIs

The dashboard tracks critical executive KPIs across two interactive pages:

* **Gross Revenue:** `$186.86M`
* **Net/Total Revenue:** `$176.95M`
* **Total Profit:** `$48.56M` (**27.44%** Profit Margin)
* **Perfect Order Rate:** `75%`
* **Total Shipments:** `8K` (`3M` Shipment Quantity | `187K` Delivered Quantity)
* **Total Procurement Quantity:** `129K`
* **Current Inventory Value:** `160K`

---

## 🗂️ Dataset & Data Model Architecture

The dataset follows a clean **Star Schema** architecture consisting of **5 Dimension Tables** and **3 Fact Tables**, optimized for relational data modeling and DAX calculations.

### Dimension Tables (`dim_*`)
| File Name | Description |
| :--- | :--- |
| `dim_customer.csv` | Customer details, retail platforms (Amazon, Flipkart, Best Buy, etc.), and geographic regions. |
| `dim_date.csv` | Calendar table supporting time-intelligence analysis (Month, Quarter, Year trends). |
| `dim_facility.csv` | Information on manufacturing plants and storage warehouses. |
| `dim_product.csv` | Product catalog including SKU names (Galaxy S24 Ultra, Z Fold5, QLED TVs) and categories. |
| `dim_supplier.csv` | Vendor profiles and supplier metadata (BOE Technology, Sony Semiconductor, SK Hynix, etc.). |

### Fact Tables (`fact_*`)
| File Name | Description |
| :--- | :--- |
| `fact_inventory.csv` | Stock levels, inventory valuation, and warehouse holding metrics. |
| `fact_procurement.csv` | Purchase orders, supplier lead times, and raw material/component quantities. |
| `fact_production.csv` | Manufacturing output, production volumes, and operational efficiency data. |

---

## 🔍 Key Analytical Insights

1. **Top Revenue-Generating Channels:** **Amazon.com Inc.** (`$37M` overall / `$10.1M` direct segment) and **Flipkart** (`$36M`) lead platform sales, closely followed by **Best Buy Co. Inc.** (`$36M`).
2. **Product & Category Dominance:** **Smartphones** account for the overwhelming majority of revenue (~`$26M`), led in volume by the **Galaxy S24 Ultra** (`25K` in stock, `17K` top order volume).
3. **Supplier Lead Time Efficiency:** **Samsung India** and **Samsung Vietnam** maintain the fastest average lead times (`9 days`), outperforming external partners like BOE Technology and SK Hynix (`12 days`).
4. **Logistics Bottlenecks:** **Maersk Line** accounts for the highest number of delayed shipments (`87` delays), followed by **DHL Express** (`66`) and **DB Schenker** (`65`).
5. **Global Profitability Distribution:** Profit margins are evenly balanced across key global markets—**India (`27.59%`)**, **USA (`27.52%`)**, **South Korea (`27.49%`)**, and **Germany (`27.09%`)**.
6. **Seasonal Peaks:** Revenue and profit experience a significant surge in **October**, aligning with Q4 festive and holiday retail demand.

---

## 🛠️ Tools & Technologies Used

* **BI & Visualization:** Power BI Desktop
* **Data Transformation:** Power Query (ETL, data cleaning, schema normalization)
* **Data Modeling:** Star Schema (One-to-Many relationships)
* **Calculations:** DAX (Data Analysis Expressions) for Profit Margin %, Perfect Order %, and YoY/MoM trends

---

## 🚀 How to Use This Repository

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/samsung-supply-chain-dashboard.git
   ```
2. **Explore the Data:** Navigate to the `/dataset` folder to inspect the raw CSV files.
3. **Open the Dashboard:** Open the `.pbix` file in **Power BI Desktop**. *(If relinking data sources, point Power Query to your local `/dataset` directory).*

---

## 📬 Contact

Feel free to connect or reach out if you have any questions or feedback regarding this project!

* **LinkedIn:** [Your LinkedIn Profile](https://linkedin.com/in/your-profile)
* **GitHub:** [@your-username](https://github.com/your-username)