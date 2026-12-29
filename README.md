# Classic Models Sales Analysis with SQL & Power BI

**English** | [Espa?ol](README.es.md)

![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-JOINs%20%C2%B7%20CTEs%20%C2%B7%20Window%20Functions-336791)

![Classic Models dashboard summary](images/dashboard-resumen.png)

End-to-end analysis of the **Classic Models** sample database (a scale-model distributor): exploration and cleaning in **MySQL**, followed by an interactive **Power BI** dashboard. The project covers revenue **$9.60M** across 326 orders, product lines, customer concentration, seasonality, delivery performance and data-quality issues.

---

## Business problem & KPIs

The distributor wants a clear view of where revenue comes from, who its best customers are, how seasonal demand behaves and whether operations deliver on time.

| KPI | Why it matters |
|---|---|
| Revenue, orders, active customers | Business size and customer activity |
| Revenue by product line | Portfolio focus and inventory planning |
| Customer concentration (top 10 share) | Account risk and key-account management |
| Payment seasonality | Cash flow and Q4 inventory planning |
| Days between orders | Repurchase cadence and churn risk |
| Late deliveries | Service-level performance |

**Data:** the 8-table Classic Models sample database (customers, orders, orderdetails, products, productlines, payments, employees, offices). The database script is **not included**; it is linked from its original source below.

---

## Results at a glance

| Metric | Value |
|---|---:|
| Dashboard revenue | **$9.60M** |
| Orders / active customers | **326 / 98** (of 122 total customers) |
| Customers without orders | **24 (~20%)** |
| Top 3 product lines | **~70.5%** of revenue |
| Classic Cars line | **~40%** ($3.85M) |
| Top customer (Euro+ Shopping Channel) | **8.55%** of revenue |
| Top 10 customers | **27.9%** of revenue |
| Payments growth 2003 → 2004 | **+32.7%** |
| Nov–Dec share of payments | **~47%** (2003) and **~39%** (2004) |
| Late deliveries | **1 of 312 shipped orders (0.32%)** — order 10165, 56 days late |
| Average days between customer orders | **~211 days** (median 224) |

---

## Findings & recommendations

### Revenue and product mix

- **Classic Cars ≈ 40%** of revenue; **Vintage Cars 18.7%** and **Motorcycles 11.7%** bring the top three to **~70.5%**. **Trains** is the smallest line at **~2%**.
- **Recommendation:** protect stock and margin on the top three lines; review the Trains range for rationalisation or targeted niche marketing.

### Customers and accounts

- **Euro+ Shopping Channel (8.55%)** and **Mini Gifts Distributors (6.16%)** are the largest accounts; the **top 10 generate 27.9%** of revenue.
- **24 of 122 customers (~20%) have never ordered**, and **22 customers have no assigned sales representative**. Each rep currently handles 5–10 accounts.
- **Customers come back every ~211 days** on average (median 224); the largest accounts buy far more often: **Euro+ every ~34 days**, **Mini Gifts every ~50 days**.
- **Recommendation:** assign the 22 unassigned customers and run a win-back campaign for the 24 inactive accounts; build account plans and repurchase reminders for top accounts; replicate the top accounts' cadence (assortment/terms) for mid-tier customers.

### Seasonality and operations

- Payments grew **+32.7%** from 2003 to 2004, with strong seasonality: **November–December = ~47% of 2003 payments and ~39% of 2004**.
- **1 of 312 shipped orders** arrived late (0.32%): order **10165**, **56 days late**. The single case may be a data anomaly, but it should be investigated.
- **Recommendation:** plan inventory, cash and fulfillment capacity ahead of Q4; verify the late-delivery record; monitor on-time % monthly.

### Data quality

- Grouping customers by country showed **Norway twice**: some rows had trailing spaces (`"Norway  "` = 8 characters vs `"Norway"` = 6), so SQL treated them as different countries.
- Fixed with **`TRIM(country)` in SQL** and **Trim in Power Query** before loading in Power BI.
- **Recommendation:** add whitespace/integrity checks to the SQL or ETL pipeline.

### Best-selling product

- The **1992 Ferrari 360 Spider red** is the best-selling product by units (**1,808**), a useful hero item for merchandising and stock planning.

---

## SQL analysis

[`ClassicModels/Consultas_ClassicModels.sql`](ClassicModels/Consultas_ClassicModels.sql) contains the commented queries by business question; results are saved in [`ClassicModels/Resultados_Consultas.txt`](ClassicModels/Resultados_Consultas.txt). Techniques include `JOIN`s across the 8 tables, subqueries, CTEs, window functions, `TRIM` for cleaning and date arithmetic for repurchase intervals.

## Power BI dashboard

The dashboard includes summary cards (revenue, orders, active customers, average ticket, cost, margin), monthly revenue trend and revenue by product line. Totals were validated against SQL: **$9.60M revenue, 326 orders and 98 active customers**.

> The Power BI file is stored at `images/classicmodels.pbix` in this repository.

---

## Repository structure

```text
classicmodels-sql-powerbi/
├── ClassicModels/
│   ├── Consultas_ClassicModels.sql
│   └── Resultados_Consultas.txt
├── images/
│   ├── classicmodels.pbix
│   └── dashboard-resumen.png
└── README.md
```

## How to reproduce

1. Download the Classic Models database script from [mysqltutorial.org](https://www.mysqltutorial.org/) (*MySQL Sample Database*).
2. Run it in MySQL Workbench (*File → Run SQL Script*).
3. Execute `ClassicModels/Consultas_ClassicModels.sql` to reproduce the analysis.
4. Open `images/classicmodels.pbix` in Power BI Desktop, point it to your MySQL instance and refresh.

## Limitations & notes

- **Payments vs orders:** the SQL trend analysis uses the **payments** table ($8.85M), while dashboard revenue is calculated from **orders** ($9.60M); the gap may come from cancelled, on-hold or unpaid orders.
- **Incomplete last month:** June 2005 is incomplete, so its drop does not represent a real decline.
- **Credit limit:** the comparison uses total historical purchases, not the outstanding balance, so it does not identify customers “in arrears”.
- **Late deliveries:** a single case may be a data anomaly.
- **Order statuses:** totals include orders in all statuses (including cancelled and on hold).
- **Sample database:** results describe the Classic Models sample, not a live company; there is no marketing, inventory or customer-satisfaction data.
- **Next steps:** reconcile payments vs orders by status, add product-line margin analysis, cohort/repurchase analysis and a Q4 demand forecast.

## Author

**Edwin Mejía** — [@EdwinMejiaMarin](https://github.com/EdwinMejiaMarin) · [LinkedIn](https://www.linkedin.com/in/edwin-andres-mejia-marin-6a3646368/) · edwinandresmejiamarin@gmail.com · edwin.mejia@utp.edu.co
