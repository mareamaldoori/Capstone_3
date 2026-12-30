# Capstone 3: South Region Sales Performance Analysis

**Author:** Maream Aldoori  
**Program:** Year Up United – Data Analytics  
**Company:** EmporiUm  
**Analysis period:** 2022–2025  
**Tools:** Power BI, Power Query, DAX, Excel, Git Bash, GitHub

---

## Project Overview

This project analyzes the sales performance of EmporiUm, a simulated student bookstore operating through physical retail locations and an online sales channel. The analysis focuses on the South Region, including Texas, Florida, and South Carolina.

The interactive Power BI report combines transactional data with product, geographic, and management information to help stakeholders evaluate revenue trends, compare sales channels, identify leading product categories, and make informed inventory and marketing decisions.

---

## Business Objectives

- Evaluate annual revenue trends and year-over-year growth from 2022 through 2025.
- Compare online and in-store sales performance.
- Identify leading product categories, states, and store locations.
- Evaluate performance by regional director and state manager.
- Identify top-selling general-audience books and authors, excluding textbooks.
- Communicate actionable recommendations through interactive visualizations.

---

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI Desktop | Data modeling, interactive reports, and visualization |
| Power Query | Data preparation, cleaning, and transformation |
| DAX | Dynamic calculations and key performance indicators |
| Microsoft Excel | Source sales and reference data |
| Git Bash and GitHub | Version control and project documentation |
| Microsoft PowerPoint | Presentation of findings and recommendations |

---

## Data Sources

The project uses the supplied EmporiUm sales workbook and a separate text file containing book titles and author names. The source data includes online and in-store transactions, products, store locations, states, regions, management assignments, and shipping information.

---

## Data Cleaning and Preparation

The source data was imported into Power BI and prepared using Power Query. Key steps included:

1. Reviewing column names, data types, and missing values.
2. Importing the book list and removing unnecessary header rows and numbering.
3. Separating book titles from author names using a custom delimiter that preserved asterisks within titles.
4. Trimming whitespace and standardizing two inconsistent book titles to match the Products table.
5. Performing a left outer merge to add author information while retaining all 669 product records.
6. Verifying that 90 product rows matched the 90 supplied book titles.
7. Retaining null authors for products without a matching author rather than removing those products from the model.
8. Applying the South Region report filter and restricting the book analysis to general books with known authors.

---

## Data Modeling

The relational model connects the Online Sales and Store Sales transaction tables with supporting tables, including Products, Calendar, Store Locations, State Regions, State Managers, and Regional Directors.

A calendar table supports annual comparisons and time-intelligence calculations. Relationships allow users to explore revenue by date, product, geography, and sales channel without manually recalculating metrics.

---

## DAX Measures and Key Performance Indicators

| Measure | Description |
|---|---|
| Total Sales | Combined online and in-store revenue |
| Total Online Sales | Revenue generated through online transactions |
| Total Store Sales | Revenue generated through physical stores |
| Previous Year Sales | Revenue for the corresponding prior-year period |
| YoY Growth % | Percentage change relative to previous-year revenue |
| Online Sales % | Online revenue as a percentage of combined revenue |
| Store Sales % | In-store revenue as a percentage of combined revenue |

The measures respond dynamically to report filters. Prior-year growth is unavailable for 2022 because the analysis does not include 2021 sales. Annual growth percentages should be interpreted at the individual year level rather than using the grand-total growth percentage.

---

## Power BI Report Structure

### Page 1 — Sales Summary

A numerical summary of annual online sales, store sales, combined revenue, previous-year revenue, year-over-year growth, and channel contribution percentages. This page supports validation of the report's performance measures.

### Page 2 — South Region Sales Performance Overview

- Revenue and channel contribution KPI cards
- Sales performance by product category
- Sales distribution by channel
- Annual revenue trend line chart
- Year-over-year growth chart
- Interactive year slicer

### Page 3 — South Region Store Performance

- Store sales by region
- Combined sales distribution by state
- Store sales by state manager and regional director
- Sales by individual store location
- Interactive geographic and year filters

### Page 4 — Book Sales Performance

- Ranked table of general-audience book titles, authors, and total sales
- Top 10 authors by total sales
- Page-level filters excluding textbooks and blank authors

---

## Key Findings

### Overall Sales Performance

The South Region generated approximately **$15.82 million** in combined revenue over the four-year analysis period.

| Metric | Approximate result |
|---|---:|
| Total revenue | $15.82M |
| Online sales | $7.82M |
| In-store sales | $8.00M |
| Online contribution | 49.44% |
| In-store contribution | 50.56% |

Both channels contributed substantially to regional revenue, highlighting the importance of maintaining a balanced retail strategy.

### Annual Revenue Trends

| Year | Approximate revenue | YoY growth |
|---|---:|---:|
| 2022 | $2.47M | N/A |
| 2023 | $3.18M | 28.82% |
| 2024 | $3.25M | 2.09% |
| 2025 | $6.91M | 112.71% |

Revenue growth slowed in 2024 before accelerating substantially in 2025. The underlying causes of this increase require further investigation.

### Product Category Performance

Technology and Accessories was the leading product category across both sales channels, followed by textbooks. This finding highlights the importance of technology-related inventory and promotional planning.

### Geographic Performance

| State | Approximate combined revenue | Revenue share |
|---|---:|---:|
| Texas | $8.33M | 52.67% |
| Florida | $6.09M | 38.52% |
| South Carolina | $1.39M | 8.82% |

Texas generated more than half of combined regional revenue, while Florida led physical store sales. South Carolina had the lowest combined revenue. Differences in store coverage and market size should be considered before drawing conclusions about operational efficiency.

### Book and Author Performance

Malcolm Gladwell was the highest-performing identified author, with approximately $15.1K in sales. J.R.R. Tolkien and J.K. Rowling were also among the leading authors.

*Harry Potter and the Sorcerer's Stone* by J.K. Rowling was the highest-selling title in the displayed book analysis, generating approximately $10.8K in revenue.

These rankings are based on general-audience books matched to the supplied author list and measure revenue rather than units sold.

---

## Business Recommendations

| Recommendation | Rationale |
|---|---|
| Prioritize technology inventory | Technology and Accessories is the leading revenue category. |
| Investigate 2025 growth | Identify whether promotions, demand, pricing, or other factors contributed to the increase. |
| Maintain both sales channels | Online and physical retail contribute relatively evenly to revenue. |
| Evaluate South Carolina opportunities | Investigate market coverage, demand, and product availability before allocating additional resources. |
| Learn from high-performing stores | Compare operational practices and local market conditions before replicating strategies. |
| Optimize general-book inventory | Use book and author rankings to inform purchasing and targeted promotions. |

---

## Validation and Testing

- Checked annual sales calculations using the Sales Summary table.
- Verified that the South Region filter was applied across the report.
- Tested interactive slicers and confirmed that visuals responded to selections.
- Verified the book-list merge and retained all product records.
- Applied general-book and nonblank-author filters to the book analysis.

---

## Challenges and Lessons Learned

One important challenge was combining the book list with the Products table. Two titles contained inconsistent asterisk placement, preventing exact matches. Standardizing these titles improved the merge from 88 to 90 matching product rows.

The project also reinforced the importance of relationship design, DAX filter context, data validation, and selecting visualizations that directly answer business questions.

---

## Limitations and Future Improvements

- The analysis covers revenue, not profitability or unit sales.
- Book rankings are limited to titles with matched author information.
- Revenue differences do not establish the causes of growth or underperformance.
- Future analysis could include monthly trends, profitability, inventory availability, and sales forecasting if appropriate data becomes available.

---

## Project Deliverables

- [Interactive Power BI Report](Aldoori_capstone3.pbix)
- **PowerPoint Presentation:** Link to be added after uploading the presentation.
- **10-Minute Video Demonstration:** Link to be added after recording.

---

## How to View the Report

1. Clone or download this repository.
2. Open `Aldoori_capstone3.pbix` using Microsoft Power BI Desktop.
3. Navigate through the four report pages.
4. Use the available year and geographic slicers to explore the South Region.
5. Reset slicer selections to return to the full analysis period.

The report contains imported data. Refreshing it may require updating source file paths in Power Query to match the local environment.

---

## Skills Demonstrated

- Data cleaning and transformation
- Relational data modeling
- DAX and time-intelligence calculations
- Interactive business intelligence reporting
- Exploratory data analysis and validation
- Data storytelling and business recommendations
- Git and GitHub version control

---

## Conclusion

This project demonstrates how Power BI can transform transactional data into meaningful business insights. By integrating data preparation, relational modeling, dynamic calculations, and interactive visualizations, the report provides a centralized view of EmporiUm's South Region sales performance and supports informed decisions about inventory, marketing, and regional growth.
