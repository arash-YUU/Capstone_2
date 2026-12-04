# Capstone 2 | EmporiUm In-Store Sales Analysis

**Sayaeed Arashullah Akrami**  
Year Up United · Python Capstone

## Project overview

For my Python capstone, I compared EmporiUm’s in-store sales in Texas and Maine from January 2022 through December 2025. I wanted to see which stores and product categories performed best and use those results to recommend where EmporiUm should focus its marketing next quarter.

| Territory | Region | Territory Manager |
| --- | --- | --- |
| Texas | South | Jeff "Howdy" Richards |
| Maine | Northeast | Erbayne Middleton |

## Questions answered in this capstone.

1. Who are the territory managers for the sales territories assigned? What are the store IDs and cities for the stores in each assigned sales territory?
2. What is monthly total revenue for in-store sales in each of the two sales territories, over the full period covered by the data?
3. How would you rank the sales performance of each store in each sales territory? Which are the top-performing stores?
4. Comparing the customer ID from the customer list data with the rewards ID from the sales data, who were the top customers in each sales territory?
5. What is the number of transactions per month by product category in each assigned territory? What is total sales revenue per month by category? What might this tell you about the most popular products, and where could there be opportunity for growth?
6. What is your recommendation for where to focus marketing attention in the next quarter?

### Tools used in this capstone.

- **Python** to write the analysis.
- **Jupyter Notebook** to run my code and show the results.
- **pandas** to clean the CSV files, match records, add up revenue, and count sales rows.
- **Matplotlib** to make charts for monthly revenue, top stores, and revenue by product category.

## Key findings

| Finding | Texas | Maine |
| --- | --- | --- |
| Total in-store revenue | $3.42 million | $1.88 million |
| Highest-revenue month | October 2025 | October 2025 |
| Highest-revenue store | Beaumont | South Portland |
| Revenue share from Technology & Accessories | 71.5% | 72.4% |
| Category with the most sales rows | Stationery and Supplies (5,396) | Technology & Accessories (2,848) |

## Recommendation

I’d test a **stationery and tech accessories bundle in Beaumont, Texas**. Beaumont had the most revenue of any Texas store. Across Texas, stationery appeared in the most sales rows, and tech brought in the most dollars.

In **South Portland, Maine**, I’d feature **Technology & Accessories**. South Portland was Maine’s top store by revenue, and the category led Maine in both revenue and sales rows.

I’d track weekly revenue and sales counts for the promoted categories and compare the results with a similar store running its usual promotions before expanding either offer.

## Notebook and video

- Jupyter notebook: _akrami_sales_analysis.ipynb_
- 10-minute video walkthrough: [https://drive.google.com/file/d/1W3IcdWJtSWOTzkGKMRcB6vGbrnM9vIyf/view?usp=sharing]

To run the analysis, keep `StoreSales.csv`, `StoreDetail.csv`, `Products.csv`, `ProductCategories.csv`, and `customer_list.csv` in the same folder as the notebook. Open the notebook in Jupyter and run all cells from top to bottom. The project uses Python, pandas, and Matplotlib.
