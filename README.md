# Superstore Sales MIS Report

This Excel project tracks sales and profit across 9,994 order lines from 2014 to 2017. An order can contain several products, so the row count differs from the order count.

## Regional results

| Region | Sales (USD) | Profit (USD) |
| --- | ---: | ---: |
| Central | 501,239.89 | 39,706.36 |
| East | 678,781.24 | 91,522.78 |
| South | 391,721.91 | 46,749.43 |
| West | 725,457.82 | 108,418.45 |
| **Total** | **2,297,200.86** | **286,397.02** |

The West leads in both sales and profit. The Central region sold more than the South but earned less profit. The sub-category breakdown can help identify where that gap comes from.

## Explore the workbook

Open [Superstore_Sales_MIS_Report.xlsx](Superstore_Sales_MIS_Report.xlsx) in desktop Excel. Start with **Pivot_Tables** to compare regions, categories, sub-categories and months. Expand a year to inspect monthly performance. Red profit cells flag losses.

**Cleaned_Data** contains the Power Query output. The query interprets dates using the US locale, trims text and standardizes capitalization. Raw_Data_Old is an earlier import with inconsistent dates. Use Cleaned_Data for analysis.

## Refresh on another computer

1. Download the workbook from this repository. Get Sample - Superstore.csv separately from the [Kaggle Superstore dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final).
2. In Excel, open Data  Queries & Connections and edit Project1-Superstore.
3. In Applied Steps, select the gear beside Source and browse to the downloaded CSV.
4. Choose Close & Load, then Data  Refresh All. Check that all 9,994 rows have valid order dates.

## Next steps

Build the summary with XLOOKUP, SUMIFS and COUNTIFS. Add a one-page dashboard with sales, profit, distinct orders, profit margin, three charts and interactive filters.