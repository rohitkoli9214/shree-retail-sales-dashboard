# Shree Retail Sales Dashboard

An Excel practice project by Ritik Kumar Koli. Sample data, January to October 2026.

![Dashboard](dashboard.png)

## What this is
I built this to practice the whole Excel workflow that an MIS or data analyst role needs: take a messy sales file, clean it, ask questions of the data, and end up with a dashboard that someone could actually use in a meeting. The company, customers and numbers are all made up, so none of this is real business performance. The process is what I wanted to learn.

## The data
The starting point was a raw sales register with 413 rows, plus separate sheets for customers, products, employees and city targets. Orders run from January 2025 to October 2026. The dashboard only looks at 2026, because the targets sheet only covers that year.

## Cleaning
- Removed three junk rows at the top and five blank rows.
- Removed eight duplicate orders (matched on Order ID).
- Converted text dates (DD/MM/YYYY) to real dates.
- Fixed customer names (extra spaces, mixed capitals) and city names typed 24 different ways that came down to eight real cities.
- Treated blank or N/A discounts as zero.

After this I had 400 unique orders. Sale = Qty x Rate x (1 - Discount). I cross-checked totals (for example SUMPRODUCT against the table total) before building on them.

## What I used
Tables and structured references, XLOOKUP and INDEX-MATCH, SUMIFS and COUNTIFS, SUMPRODUCT, FILTER and SORTBY, conditional formatting, data validation, pivot tables with slicers and a timeline, charts, and shapes linked to cells for KPI cards.

## The dashboard
Six KPI cards (total sales, total profit, orders, average order value, top city, collection rate), a monthly trend line, product share, orders by product, profit by product, city share, and an Actual vs Target chart. City and product slicers plus a timeline control the charts.

## What the data says (2026, Jan to Oct)
- Total sales about Rs 79.4 lakh from 203 orders, average order Rs 39,094. Roughly 54% higher than the same ten months of 2025.
- **Laptops carry the business.** 24 orders (about 12%) brought in 43% of sales. Great when it works, risky when it does not.
- **March was weak** because there was not a single Laptop order that month. Sales were Rs 3.5 lakh, the lowest of the year.
- **September rests on one city.** Best month at Rs 11.25 lakh, but Jaipur made up 49% of it.
- **Keyboards and Mouse sell a lot but earn little in rupees.** 88 orders (about 43%) for under 10% of sales, but with the best margins (about 34% on Mouse, 31% on Keyboard). Bundling with Laptop or Desktop seems worth trying.
- **Sales almost halved from June to July** (Rs 10.65 lakh to Rs 5.40 lakh), mainly Laptop and Desktop orders in Surat and Jaipur.
- **Collection rate is 75%.** About Rs 12 lakh pending, Rs 7.7 lakh overdue.
- **Five of eight cities missed target.** Overall the company reached about 100.7% of target.

## Limits and things I would change
- This is sample data. The reasons behind patterns are my guesses; with a real business I would ask the sales team first.
- KPI cards are linked to cells and do not react to slicers. Only the charts do.
- Targets exist only for 2026, so the Actual vs Target chart ignores the timeline and the product slicer.
- The timeline still shows 2025 greyed out, because Excel does not let you hide it.
- Next I want to redo the cleaning in Power Query and build a second project on a different dataset.

## Files
- [Download the Excel workbook](Shree_Retail_Sales_2026_Analysis.xlsx) (raw sheet, cleaned table, pivot sheet, dashboard)
- [Project README (PDF)](Shree_Retail_Sales_Dashboard_README.pdf)
- [Raw messy dataset] (https://github.com/rohitkoli9214/shree-retail-sales-dashboard/blob/main/Shree_Retail_Sales_Raw_Data.xlsx)
> Download the workbook and open it in desktop Excel. Slicers and the timeline work only in desktop Excel.
