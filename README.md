# Superstore Sales and Profit Dashboard (Power BI)

An interactive Power BI dashboard for tracking sales, profit and margin across regions, segments and years.

![Dashboard](dashboard.png)

## Data
Source: [Superstore Dataset on Kaggle](https://kaggle.com/datasets/jacopoferretti/superstore-dataset), with 9,994 rows and 21 columns. Check the dataset's licence before reusing it.

## Data model
- **Sales:** one row per order line, with sales, profit, discount and quantity
- **Customers:** Customer ID, name and segment (793 unique customers)
- **Products:** Product ID, name, category and sub-category (1,862 unique products)
- **Date:** a calendar table built with DAX, linked to Order Date

The tables are connected by one-to-many relationships from each lookup table to Sales.

## Steps
1. Imported the CSV with Power Query, setting the file origin to 1252 and the date locale to English (United States).
2. Split the data into Customers and Products tables, removing duplicates on their IDs.
3. Created a Date table with DAX and sorted Month by Month No.
4. Wrote DAX measures for Total Sales, Total Profit, Profit Margin, Total Orders and Average Order Value.
5. Added slicers for Year, Region and Segment.

## Key findings
- Total sales of **2.30M** and profit of **286.40K**, a margin of **12.47%**.
- **Tables** lose the most (about **-17.7K**), and **Bookcases** also lose money (about **-3.5K**).
- **Central** has the weakest margin (**7.9%**), against **14.9%** in West.
- **Furniture** brings in high sales but only a **2.5%** margin.
- Filtering to **South** gives 391.72K sales and 46.75K profit, which match the pivot table.

## Tools
Power BI Desktop, Power Query, DAX, Excel (pivot tables and XLOOKUP for checks)

## Files
- `Superstore_dashboard.pbix`: the Power BI file, with the data included. Open it in Power BI Desktop.
- `Superstore.xlsx`: Excel workbook with pivot tables (Region, Category) and an XLOOKUP example.
- `dashboard.png`: a screenshot of the dashboard.
