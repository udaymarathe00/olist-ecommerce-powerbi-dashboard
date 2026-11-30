# Olist E-Commerce Dashboard (Power BI)

An interactive 4-page Power BI dashboard on the Olist Brazilian e-commerce dataset (September 2016 to October 2018). It shows how much the store sold, which categories and seller states drive revenue, how fast orders were delivered, and where customers are.

![Sales Summary](screenshots/page1-sales-summary.png)

---

## Business questions this dashboard answers

- How much revenue, how many orders and how many customers did the marketplace have?
- How did revenue and orders grow over time?
- Which product categories and seller states bring the most revenue?
- How do customers pay?
- How long do deliveries take, and how many orders arrive late?
- How do customers rate their orders?
- Which states have the most customers and the highest order values?

---

## Dataset

| Item | Detail |
|---|---|
| Source | Olist public e-commerce dataset (Brazil) |
| Period | September 2016 to October 2018 |
| Tables used | Orders, order items, payments, reviews, products, sellers, customers, product category name translation |

---

## Dashboard pages

Every page has slicers at the top and navigation buttons in the top right.

### Page 1: Sales Summary

![Sales Summary](screenshots/page1-sales-summary.png)

- Slicers: Year, Month, Customer State, Category
- KPI cards: **Total Revenue (14M)**, **Total Orders (99K)**, **Total Customers (95K)**, **Avg Order Value (137.75)**, **Avg Review Score (4.09)**
- **Revenue by Month**: area chart
- **Payment Methods**: donut chart
- **Revenue by Category**: treemap
- **Orders by Quarter**: column chart

### Page 2: Products

![Products](screenshots/page2-products.png)

- Slicers: Year, Category, Seller State
- KPI cards: **Total Revenue (14M)**, **Items Sold (113K)**, **Avg Item Price (120.65)**, **Total Freight (2M)**, **Active Sellers (3,095)**
- **Revenue by Category**: ranked bar chart
- **Revenue by Seller State**: column chart
- **Average Item Price by Category**: column chart

### Page 3: Delivery

![Delivery](screenshots/page3-delivery.png)

- Slicers: Year, Customer State, Order Status
- KPI cards: **Delivered Orders (96K)**, **Avg Delivery Days (12.4)**, **Late Delivery % (6.8%)**, **Total Reviews (99K)**, **Avg Review Score (4.09)**
- **On Time vs Late**: donut chart
- **Average Delivery Days by Month**: line chart
- **Reviews by Score**: column chart
- **Late Delivery % by Customer State**: column chart

### Page 4: Customers

![Customers](screenshots/page4-customers.png)

- Slicers: Year, State, Category
- KPI cards: **Total Customers (95K)**, **Total Orders (99K)**, **Total Revenue (14M)**, **Avg Order Value (137.75)**, **Avg Installments (2.9)**
- **Revenue by State**: map with bubble size showing revenue
- **Customers by State**: bar chart
- **Average Order Value by State**: bar chart

---

## Interactivity

- Slicers on every page filter all visuals on that page
- Navigation buttons to move between the four pages
- Cross-filtering: clicking a bar, slice or bubble filters the other visuals

---

## Key insights

- **The marketplace made 14M in revenue from 99K orders and 95K customers**, with an average order value of 137.75.
- **Orders grew fast**: about 5K in Q1 2017, a peak of 21K in Q1 2018, then 20K in Q2 2018.
- **Credit card is the main payment method (78.34%)**, followed by boleto (17.92%).
- **Health Beauty is the top category (1.26M)**, followed by Watches Gifts (1.21M), Bed Bath Table (1.04M), Sports Leisure (0.99M) and Computers Accessories (0.91M).
- **São Paulo (SP) is the biggest seller state with 8.8M**, far ahead of PR (1.3M) and MG (1.0M). There are 3,095 active sellers.
- **Customers are concentrated in SP (40K)**, followed by RJ (12K) and MG (11K).
- **Deliveries take 12.4 days on average**, and 6.8% of delivered orders arrive late. Late deliveries are highest in AL (21.4%), MA (17.4%) and SE (15.2%) and lowest in AM (2.8%).
- **Customers are mostly happy**: 57K of the reviews are 5 stars, and the average score is 4.09.
- **PB has the highest average order value (216.67)**, followed by AP (198.15) and AC (197.32).

---

## Repository contents

```
.
├── README.md
├── reports/       Dashboard PDF and Power BI file (.pbix)
├── data/          Olist CSV files (if size allows)
└── screenshots/   Dashboard page images
```

To open the report, download the `.pbix` file from the `reports` folder and open it in **Power BI Desktop**. A PDF copy of all 4 pages is in [reports/Olist_Ecommerce_Dashboard.pdf](reports/Olist_Ecommerce_Dashboard.pdf).

---

## Tools used

- **Power BI Desktop**: data modelling, report design and visuals
- **Power Query**: data cleaning and shaping
- **DAX**: measures for revenue, orders, delivery days and late delivery %

---

## Author

**Uday Marathe**
Vadodara, Gujarat

- LinkedIn: [linkedin.com/in/uday-marathe](https://linkedin.com/in/uday-marathe)
- Email: udaymarathe00@gmail.com
- GitHub: [udaymarathe00](https://github.com/udaymarathe00)
