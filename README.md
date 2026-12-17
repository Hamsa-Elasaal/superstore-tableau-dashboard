# Superstore Customers Dashboard

A Tableau workbook on four years of US retail orders, rebuilt as a single interactive HTML page: what a customer is worth, how often customers come back, and what a discount costs.

![Overview page of the report](sales-overview.jpg)

*The dashboard, exported from Tableau.*

## The question

A revenue chart ranks customers and products the same way: by how much they bring in. This dashboard asks the next question. With 5,009 orders from 793 customers across four years, which accounts actually make money, how often does a customer come back, and at what discount does a sale stop being worth making.

## Try it

`index.html` is an HTML adaptation of the workbook. Same figures, same questions, rebuilt so the filters work without Tableau installed. It is not a published Tableau view: every counter and chart is recalculated in the browser from the same extract, so one filter moves the page.

Filters: year, customer segment and region. The state, product and customer tables cover all years and say so on their cards.

The page uses a navy and green pairing on a light ground, with red reserved for negative profit.

## What the numbers say

1. **Almost every customer repeats.** 781 of 793 customers place more than one order, so 98.5% repeat, and the average customer places 6.3 orders. In a table where nearly everyone repeats, repeat rate tells you nothing; 464 customers place six orders or more.
2. **The biggest customer is not the best one.** The top account by revenue, 25,043 across five orders, shows a profit of -1,981. Seven of the ten largest accounts by revenue earn less than 6,000 of profit, and one is negative.
3. **Discount is where the profit goes.** Undiscounted lines earn 320,988 across 4,798 lines. Lines at 21% discount or more lose money, and the band above 50% loses 76,559 on 856 lines.
4. **Category revenue hides category margin.** Technology sells 836,154 and Furniture 742,000, less than a fifth apart, but Technology earns 145,509 of profit and Furniture 18,454. That is a factor of seven.
5. **Two states carry a large share of the profit, and five lose money.** California earns 76,436 and New York 73,979; Texas loses 25,684, Ohio 16,963 and Pennsylvania 15,571.
6. **Returns are steady at order level.** 296 orders carry at least one returned line, 5.9% of orders, with an average of 3.96 days from order to shipment.

## Data

9,994 order lines forming 5,009 orders and 793 customers, 2014 to 2017, with a separate returns table keyed on order number. The workbook also carries a people table mapping four regional managers to regions.

What this repository publishes is the page and its aggregates. No customer name, order identifier or row-level record is published. The workbook names its top customers and its regional managers; the page anonymises the customers and leaves the managers out, and the original workbook stays private.

## Source

The order table is the widely used Superstore sample dataset, with fictional customers and products. What is her own work is everything after the raw file: her workbook holds the orders and returns tables, and her SQL file builds the cleaned tables and the queries behind this dashboard's figures. The raw file carries no licence statement, so nothing here is presented as a real retailer's result.

**Note on overlap:** this workbook and the Power BI profitability report in the same portfolio use the same Superstore order table. They ask different questions, one about products and margin, this one about customers, frequency and discount, but the totals are identical. If both are published, say so plainly rather than letting a reader discover it.

## Tools

Tableau Desktop for the workbook: 34 worksheets across five dashboards and a story, on an embedded extract. The web adaptation is HTML, CSS and vanilla JavaScript, one file with no external requests.

## What I would add next

- A profit ranking of customers next to the revenue ranking, since the two lists disagree.
- A discount ceiling per sub-category rather than one rule for the catalogue.
- Cohort retention by first order year, which the four years of data can support.

## Files

- `index.html` the interactive page
- `README.md` this file
- `sales-overview.jpg` the original dashboard page, exported from the tool that built it
