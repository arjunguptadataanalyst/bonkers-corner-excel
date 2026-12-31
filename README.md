# Bonkers Corner retail dashboard in Excel

**Arjun Gupta · [Arjun Analyst](https://arjunguptadataanalyst.github.io/) · [Read the Excel case study](https://arjunguptadataanalyst.github.io/bonkers-corner-excel.html)**

How much profit did each ₹100 of net sales generate? In this simulation, regular sales earned **₹47.03** and Black Friday sales earned **₹31.04**. I compared all eight campaigns to see whether the gap was unusual.

![Regular sales earned a 47.0% margin. Black Friday earned 31.0%. Weekend Offer led the promotions at 38.0%.](preview.svg)

## What I found

| Campaign | Transactions | Net sales | Profit | Profit margin | Transactions with a loss |
| --- | ---: | ---: | ---: | ---: | ---: |
| Regular | 45,449 | ₹98,509,744.75 | ₹46,325,566.43 | 47.03% | 42 |
| Weekend Offer | 2,049 | ₹3,816,244.20 | ₹1,449,429.89 | 37.98% | 6 |
| Black Friday | 8,290 | ₹14,866,539.10 | ₹4,614,667.79 | 31.04% | 180 |

Black Friday generated the most net sales of the seven promotions. It also recorded 180 loss-making transactions, or 2.17% of its volume. The rate for regular sales was 0.09%. I would check which product categories contributed the most losses before changing discount levels. The product mix and duration of each campaign could also affect these results.

## Dashboard screenshot

This screenshot shows the Excel dashboard with all four slicers visible. Open the workbook to change the selection.

![Bonkers Corner Excel dashboard showing ₹149.99 million in net revenue, a 42.09% profit margin and sales by month, product and state.](bonkers-corner-excel-sales-dashboard.png)

## Explore the dashboard

1. Open [Bonkers Project.xlsx](Bonkers%20Project.xlsx) in desktop Excel and select **Dashboard**. Clear the Year, Product Size, Quarter and Customer Gender slicers.
2. Check the totals across 74,625 simulated transactions in 2024 and 2025. Net sales were ₹149,991,476.65 and profit was ₹63,132,390.58. The overall margin was 42.09%.
3. Select a year and quarter. Compare revenue by month, product category, time of day and state. Then use the platform and campaign charts to examine the same selection.
4. Open **Pivot Tables** for the 12 summaries behind the six charts and headline figures. **Raw Data** contains the transaction records.

## Practise with the raw data

This workbook is the finished project. To do the whole job yourself, [download the Bonkers Corner raw data on Kaggle](https://www.kaggle.com/datasets/arjunguptadatanalyst/bonkers-corner-sales-dataset-excel-dashboard). It has the 75,000 uncleaned rows with duplicates, gaps and untidy text, plus the cleaned file and this dashboard, so you can clean the data first and then check your totals against mine. If you get stuck, [this Python notebook](https://www.kaggle.com/code/arjunguptadatanalyst/bonkers-corner-clean-raw-sales-data-in-python) cleans the raw file step by step and reaches the same totals. The [dataset page](https://arjunguptadataanalyst.github.io/bonkers-corner-sales-dataset.html) explains every column and what to check first. More [free practice datasets](https://arjunguptadataanalyst.github.io/datasets.html) are on my portfolio.

## Reproduce the campaign comparison

The chart above is a separate calculation from the workbook rows. The dashboard's campaign chart measures total discount. Its product chart averages transaction margins. To measure profit per rupee of sales for each campaign, I divided **total profit by total net sales** within each group.

Create a PivotTable from `'Raw Data'!A1:AA74626`. Put **Campaign** in Rows, then sum **Net Sales** and **Profit** in Values. Divide each campaign’s profit total by its net sales total. To count losses, filter **Transaction Status** to **Loss-Making** and count the rows in each campaign. [campaigns.csv](campaigns.csv) contains all eight results for comparison.

This personal project uses simulated Indian retail transactions. The figures describe the exercise and make no claim about the brand’s actual financial performance. The public workbook preserves the dashboard, source rows and PivotTables with local folder metadata removed.

## How to cite

Gupta, A. (2026). *Bonkers Corner Sales Dataset + Excel Dashboard* [Data set]. Kaggle. https://www.kaggle.com/datasets/arjunguptadatanalyst/bonkers-corner-sales-dataset-excel-dashboard
