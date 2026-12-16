# Sales Performance & Profitability Dashboard

## Project Overview

This project focuses on analyzing sales performance and profitability using the Sample Superstore dataset.

The objective is to explore sales trends, product performance, regional sales distribution, and profitability patterns to identify meaningful business insights.

The project involves data preparation and analysis using Microsoft Excel, followed by interactive dashboard development using Microsoft Power BI.

It demonstrates an end-to-end data analysis workflow, from data preparation to visualization and business insights.

## Business Questions

The analysis focuses on answering the following business questions:

1. What is the overall sales performance and total profit?
2. Which product categories generate the highest sales?
3. Which sub-categories contribute the most to sales?
4. Which region generates the highest sales?
5. How do sales change over time?
6. How do different discount levels affect profitability?
7. Which product sub-categories are generating losses?

## Tools & Technologies

- **Microsoft Excel:** Data cleaning, preparation, analysis, and dashboard creation.
- **Microsoft Power BI:** Data visualization, DAX measures, interactive dashboards, and report development.
- **Power Query:** Data loading and preparation in Power BI.
- **DAX (Data Analysis Expressions):** Creating calculated measures for sales, profit, profit margin, and orders.

## Dataset Information

- **Dataset:** Sample Superstore
- **Source:** Tableau Public Sample Data
- **Format:** Excel (.xls)

The Sample Superstore dataset contains information about sales transactions, including:

- Order and shipping details
- Customer information
- Product categories and sub-categories
- Sales and quantity
- Discounts and profits
- Regional information

## Data Cleaning & Preparation

Data cleaning and preparation was done in Microsoft Excel

- Reviewing the dataset structure and column headers.
- Checking for missing values.
- Checking for duplicate records.
- Verifying and correcting data formats.
- Ensuring date columns were recognized as dates.
- Ensuring numerical columns such as Sales, Profit, and Quantity had appropriate data formats.
- Preparing the dataset for analysis and visualization.

The prepared dataset was used for further analysis and dashboard development in both Microsoft Excel and Microsoft Power BI.

## Analysis & Dashboard Development

### Microsoft Excel

Data analysis and dashboard development were performed in Microsoft Excel.

The work included:

- Analyzing overall sales and profitability.
- Comparing sales performance across product categories and sub-categories.
- Analyzing regional sales performance.
- Examining the relationship between discounts and profitability.
- Identifying loss-making product sub-categories.
- Analyzing sales trends over time.
- Creating an interactive Excel dashboard to present key findings.

### Microsoft Power BI

Power BI was also used to analyze sales performance and profitability, and to develop an interactive dashboard presenting the key findings through visualizations and interactive filters.

The work included:

- Importing the prepared dataset using Power Query.
- Creating DAX measures for Total Sales, Total Profit, Profit Margin, and Total Orders.
- Creating KPI cards.
- Creating charts for category, sub-category, region, discount, and time-based analysis.
- Adding Year and Region dropdown slicers for interactive filtering.
- Designing and formatting the final dashboard.
- Exporting the dashboard as a PDF report.

## Key Insights


- **Overall Sales:** Total sales amounted to ₹23,26,534.35.
- **Overall Profit:** The business generated a total profit of ₹2,92,296.81.
- **Profit Margin:** The overall profit margin was 12.56%.
- **Total Orders:** A total of 1,242 orders were recorded.
- **Regional Performance:** The West region recorded the highest sales, amounting to ₹7,39,813.61.
- **Category Performance:** Technology was the highest-selling product category.
- **Sub-Category Performance:** Chairs recorded the highest sales among all sub-categories.
- **Loss-Making Sub-Categories:** Tables, Bookcases, and Supplies generated negative profits.
- **Discount Analysis:** At an 80% discount level, the profit margin was approximately -180%, indicating significant losses at this discount level.

## Project Structure

The project is organized into the following folders:

```text
Project_02/
│
├── data/
│
├── Excel/
│
├── PowerBI/
│
├── screenshots/
│
└── README.md
```

### Folder Description

- **data/** – Contains the dataset used for the project.
- **Excel/** – Contains the Excel workbook with data analysis and dashboard.
- **PowerBI/** – Contains the Power BI report and exported PDF.
- **screenshots/** – Contains dashboard screenshots.
- **README.md** – Provides an overview of the project, tools, analysis, and key findings.

## Conclusion

The analysis of the Sample Superstore dataset revealed that the business generated total sales of ₹23,26,534.35 and a total profit of ₹2,92,296.81, with an overall profit margin of 12.56%.

The West region recorded the highest sales, while Technology was the leading product category and Chairs was the highest-selling sub-category.

The analysis also identified Tables, Bookcases, and Supplies as loss-making sub-categories. Additionally, the 80% discount level was associated with a significantly negative profit margin of approximately -180%.

These findings highlight differences in sales performance and profitability across regions, product categories, and discount levels, providing useful insights into areas of strong performance and potential opportunities for improvement.


## Dashboard Preview


### Excel Dashboard

![Excel Dashboard](../Screenshots/Excel_Dashboard.png)

### Power BI Dashboard

![Power BI Dashboard](../Screenshots/PowerBI_Dashboard.png)

### Power BI Dashboard - Region Filter

![Power BI Region Filter](../Screenshots/PowerBI_Region_Filter.png)
