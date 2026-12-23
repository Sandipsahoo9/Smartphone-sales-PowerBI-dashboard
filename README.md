
# 📱 Smartphone Sales Dashboard (Power BI)

An interactive Power BI dashboard analysing 3,835 mobile phone transactions across 19 Indian cities, from 9 October 2021 to 8 October 2024.

![Dashboard overview](screenshots/01-dashboard-overview-all-data.png)

🎥 [Watch the interactive demo](dashboard-interactive-demo.mp4)

**Jump to:** [Insights](#key-insights) · [Features](#features) · [Data](#data) · [Screenshots](#screenshots) · [Icons](#icons-and-illustration) · [How to run](#how-to-run)

## Headline numbers

| Total Sales | Transactions | Units Sold | Average Unit Price |
|---|---|---|---|
| 769M | 3,835 | 19,150 | 40.1K |

## Key insights

- **Apple** leads brand sales (161.6M, about 21%), closely followed by Samsung (160.0M).
- **iPhone SE** (59.6M), **OnePlus Nord** (57.9M) and **Galaxy Note 20** (56.0M) are the top three models by sales.
- **Delhi** (203.9M) and **Mumbai** (127.2M) are the largest markets, together about 43% of sales.
- **UPI** is the most used payment method (1,011 transactions, about 26%).

## Features

- Slicers for month, payment method, mobile model, brand and day name
- Cross-filtering between visuals
- Drill-down from month to day in the quantity trend
- KPI cards, map of sales by city and brand summary table

| Visual | Shows | Scope |
|---|---|---|
| Line chart | Quantity by month and day | All models |
| Map | Sales by city | All models |
| Table | Sales, quantity and transactions by brand | All models |
| Funnel | Transactions by customer rating | **Top 3 models** |
| Bar chart | Sales by mobile model | **Top 3 models** |
| Pie chart | Transactions by payment method | **Top 3 models** |
| Area chart | Sales by day name | **Top 3 models** |

> **Note:** The visuals marked *Top 3 models* use a Top N filter based on Total Sales, so their totals are lower than the KPI cards. The top three can change with your slicer selections.

## Data

Source file: `Mobile_Sales_Data.xlsx` (`Sheet1`, one row per transaction).

| Column | Description |
|---|---|
| Transaction ID | Unique transaction number |
| Day, Month, Year, Day Name | Date of sale |
| Brand, Mobile Model | Product sold (5 brands, 15 models) |
| Units Sold, Price Per Unit | Quantity and unit price |
| Customer Name, Customer Age | Customer details |
| City | City of sale |
| Payment Method | UPI, Debit Card, Credit Card or Cash |
| Customer Ratings | Rating from 1 to 5 |

**Power Query steps:** the day, month and year columns are combined into a `Date` column, and `Day Name` is rebuilt from it. This fixes the mix of short and full names (`Sat`, `Saturday`) in the source.

## DAX measures

```DAX
Total Sales = SUMX(Salse_Data, Salse_Data[Units Sold] * Salse_Data[Price Per Unit])
Total Quantity = SUM(Salse_Data[Units Sold])
Total Transactions = COUNTROWS(Salse_Data)
Average Price = AVERAGE(Salse_Data[Price Per Unit])
```

## Screenshots

Click a title to open or close it. Click an image to view it full size.

<details open>
<summary><b>1. Overview: all data</b></summary>
<br>

The full dashboard with no filters applied.

![Overview: all data](screenshots/01-dashboard-overview-all-data.png)

</details>

<details>
<summary><b>2. Filter: March, Galaxy A51, Debit Card</b></summary>
<br>

Three filters combined, showing 6 transactions.

![Filter: March, Galaxy A51, Debit Card](screenshots/02-dashboard-filtered-march-galaxy-a51-debit.png)

</details>

<details>
<summary><b>3. Drill-down: July daily trend</b></summary>
<br>

Quantity sold on each day of July.

![Drill-down: July daily trend](screenshots/03-dashboard-drilldown-july-daily-trend.png)

</details>

<details>
<summary><b>4. Filter: October with Day Name slicer</b></summary>
<br>

October figures with the day name list open.

![Filter: October with Day Name slicer](screenshots/04-dashboard-filtered-october-day-slicer.png)

</details>

<details>
<summary><b>5. Brand slicer</b></summary>
<br>

The five brands available to filter by.

![Brand slicer](screenshots/05-dashboard-brand-slicer-dropdown.png)

</details>

<details>
<summary><b>6. Cross-filter: iPhone SE</b></summary>
<br>

Selecting a model bar updates the other visuals.

![Cross-filter: iPhone SE](screenshots/06-dashboard-cross-filter-iphone-daily-trend.png)

</details>

<details>
<summary><b>7. Cross-filter: 5-star rating</b></summary>
<br>

Sales behind the 5-star ratings (top 3 models scope applies to the funnel).

![Cross-filter: 5-star rating](screenshots/07-dashboard-cross-filter-5-star-rating.png)

</details>

<details>
<summary><b>8. Cross-filter: UPI payments</b></summary>
<br>

Figures for UPI transactions.

![Cross-filter: UPI payments](screenshots/08-dashboard-cross-filter-upi-payment.png)

</details>

## Icons and illustration

<details>
<summary><b>Phone illustration (dashboard header)</b></summary>
<br>

<img src="assets/phone_png.png" alt="Phone illustration (dashboard header)" width="250">

</details>

<details>
<summary><b>Total Sales icon</b></summary>
<br>

<img src="assets/Average_2.png" alt="Total Sales icon" width="120">

</details>

<details>
<summary><b>Total Transactions icon</b></summary>
<br>

<img src="assets/Transactions.png" alt="Total Transactions icon" width="120">

</details>

<details>
<summary><b>Total Quantity icon</b></summary>
<br>

<img src="assets/Quanity.png" alt="Total Quantity icon" width="120">

</details>

<details>
<summary><b>Average Price icon</b></summary>
<br>

<img src="assets/Average.png" alt="Average Price icon" width="120">

</details>

## How to run

1. Clone or download this repository.
2. Open `Smart_Phone_Seals_Dashboard.pbix` in Power BI Desktop.
3. To refresh the data, go to **Transform data → Data source settings → Change Source** and select your local copy of `Mobile_Sales_Data.xlsx`.

## Project structure

```
├── README.md
├── Smart_Phone_Seals_Dashboard.pbix
├── Mobile_Sales_Data.xlsx
├── dashboard-interactive-demo.mp4
├── screenshots/      # 01–08 dashboard images
└── assets/           # icons and phone illustration
```

## Tools used

Power BI Desktop · Power Query · DAX · Microsoft Excel
