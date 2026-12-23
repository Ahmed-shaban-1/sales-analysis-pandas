# Sales Analysis with pandas

Exploratory analysis of a sales dataset in a Jupyter notebook: answering business questions with pandas and matplotlib.

## What the notebook covers

- Loading the dataset and inspecting it (`head`, `info`, row count)
- Distinct regions and customer types, minimum and maximum order totals
- Filtering: one salesperson, orders above a unit threshold, a given month and year, corporate orders above a value
- Sorting by total sales
- Groupby aggregations: total sales by region, average units per salesperson, orders per customer type, revenue by product, units per salesperson
- A month column derived from the date, then monthly totals, the best month, average order value per month, and region × month summaries
- Salesperson contribution as a percentage of total sales
- Top product per region
- Daily average sales plotted over time with matplotlib

## Files

- `sales-analysis.ipynb` — the notebook, with outputs saved

## Notes

The notebook reads its data from a local file path, so the CSV is not included here. Point the first cell at your own copy of the sales data to re-run it.

## Tools

Python, pandas, matplotlib.
