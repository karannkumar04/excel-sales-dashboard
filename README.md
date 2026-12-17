# Excel Sales Dashboard

A six-page interactive sales dashboard built in Microsoft Excel, with the full workflow behind it: raw data, cleaning, analysis and a written report.

**The data is synthetic.** It was generated for this project and does not describe a real company or real customers.

![Overview page](images/overview.png)

The same page with one click on **South**:

![Overview page filtered to the South region](images/overview-filtered-south.png)

## What it shows

Figures are for 2024, compared with 2023.

- **Sales:** ₹12.05 crore, up 18.6%, from 15,632 orders. This is 112% of target.
- **Profit:** ₹2.81 crore, up 21.4% (23.4% margin).
- **Categories:** electronics sells the most but keeps only 15.8% as profit. Clothing earns the most profit, at a 32.1% margin.
- **Regions:** North sells the most. South grew fastest (25.7%) and Central slowest (6.6%).
- **Products:** 6 of 47 products sold less than the year before.

Sales means booked orders, including pending (4%) and cancelled (2%) orders.

## Use it

You need desktop Excel 2021 or Microsoft 365 on Windows.

1. Download this repository (**Code > Download ZIP**) and unzip it.
2. Open `Professional Sales Dashboard.xlsx` and choose **Enable Editing** if Excel asks.
3. Click the slicers on the right: year, month, region, category and sales channel. Hold **Ctrl** to pick several.
4. Click or drag across the timeline to choose quarters.
5. Use the menu on the left to change page.

The slicers and timeline control all six pages together. There are no macros.

## Files

| File | What it is |
|---|---|
| `Professional Sales Dashboard.xlsx` | The dashboard. Open this one |
| `Raw Sales Data.xlsx` | 29,833 messy rows, left untouched |
| `Cleaned Sales Data.xlsx` | 29,478 clean orders, with a log of every filled or corrected value |
| `Sales Analysis.xlsx` | Formulas for growth, regions, products, customer segments and top 10 lists |
| `Business Insights Report.xlsx` | Findings and recommendations |

## How it was built

- **Cleaning:** Power Query removes 330 duplicates and 25 test rows, fixes four date formats and many spelling variants, and fills or corrects wrong numbers. A wrong sales, profit, price or quantity is found by checking which one breaks the sales and profit equations.
- **Dashboard:** 17 PivotTables on one shared cache, five slicers, a timeline, and formulas for the cards, growth rates and written insights.
- **Checks:** filtered totals were recalculated outside Excel and matched.

To run the cleaning again, keep `Raw Sales Data.xlsx` and `Cleaned Sales Data.xlsx` in the same folder, click **Enable Content**, then **Data > Refresh All**.

## More pages

| | |
|---|---|
| ![Sales page](images/sales.png) | ![Products page](images/products.png) |
| ![Customers page](images/customers.png) | ![Regions page](images/regions.png) |
