# Cookie Sales Interactive Dashboard (Excel)

An interactive Excel dashboard that shows which countries and cookie products make the most profit, and how units sold change month by month.

## Business problem

A sales team struggled to see which markets drive the most profit and which products are seasonal. The dashboard answers three questions at a glance:

1. **Profitability:** which countries and products generate the highest profit?
2. **Volume:** how are units sold trending month over month?
3. **Strategy:** where should marketing effort be focused, based on past performance?

## Dashboard preview

![Profit by country and cookie type](Screenshots/profit-by-country.png)

![Units sold by month](Screenshots/units-by-month.png)

![Slicers for filtering by country, product and date](Screenshots/dashboard-slicers.png)

## What the dashboard shows

| View | Chart type | Question it answers |
| --- | --- | --- |
| Profit by month | Trend line | When do profits rise and fall? |
| Units sold each month | Bar chart | How does sales volume change over time? |
| Profit by country and cookie type | Stacked / comparison charts | Which country and product combinations earn the most? |

The dashboard is built from roughly 700 transaction records.

## Key findings

> Fill these in from your dashboard before sharing this repo. Use exact figures.

- Most profitable country: **[add country and profit]**
- Most profitable cookie type: **[add product and profit]**
- Peak sales period: **[add month or quarter and units sold]**
- Highest-volume product vs highest-profit product: **[add comparison]**

## How I built it

**1. Prepared the data**
- Imported the raw sales records.
- Standardized date formats and currency fields.
- Checked for duplicates and missing values.

**2. Modeled the data**
- Created relationships between the raw data and lookup tables.
- Built pivot tables for profit by month and units sold by month.

**3. Built the interactive dashboard**
- Created pivot charts from the pivot tables.
- Added slicers so the whole dashboard can be filtered by country, product or date range.

## Repository contents

| File | Description |
| --- | --- |
| `Excel Interactive Dashboard.xlsx` | The finished interactive dashboard |
| `Screenshots/` | Images of the dashboard |
| `cookie_per_country.png` | Profit by country and cookie type |

> **Note:** the raw data files this project was built from (for example `Data.csv`) are not in this repository. Add them, or link to the data source, so others can reproduce the work.

## How to use it

1. Download `Excel Interactive Dashboard.xlsx`.
2. Open it in Microsoft Excel (2016 or later recommended).
3. Use the slicers to filter by country or product and watch the charts update.

## Tools

Microsoft Excel (pivot tables, pivot charts, slicers), Git/GitHub
