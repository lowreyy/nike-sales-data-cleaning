# nike-sales-data-cleaning

This project involves the end-to-end cleaning and preparation of a synthetic Nike sales dataset. The data represents transaction-level line items, where each row corresponds to a specific product within a customer order.

---

## Project Overview
The primary objective was to transform a "messy" raw dataset into a structured format suitable for Exploratory Data Analysis (EDA) and business intelligence reporting. 

### Key Objectives:
*   Standardize inconsistent data types and formats
*   Handle significant null values and logical errors
*   Prepare the data for time-series and aggregate revenue analysis

---

## Identified Data Issues
During the initial assessment, several critical data integrity issues were identified

*   **Temporal Errors**: Inconsistent date formats and missing timestamps (approx. 25% of rows)
*   **Missing Values**: High null counts in `size`, `units_sold`, `mrp`, `discount_applied`, and `order_date`
*   **Logical Inconsistencies**: Negative values across columns, revenue miscalculations, and discount percentages exceeding 100%
*   **Structural Ambiguity**: Duplicate `Order_ID` values that did not link chronologically, suggesting they should be unique per item
*   **Data Noise**: Typos and naming variations in the `Region` column.

## Data Cleaning & Transformation Logic

### 1. Feature Engineering & Column Removal
*   **Size**: This column was removed due to high null counts and inconsistent data types (mixing numeric footwear sizes with categorical apparel sizes). Removing it prevents the introduction of fabricated data while maintaining the integrity of the primary revenue analysis
*   **Revenue**: All revenue figures were recalculated using the formula:  
    `Revenue = (MRP - (MRP * Discount_Applied)) * Units_Sold`.

### 2. Imputation Strategies
*   **Units Sold**: Based on the assumption that each `Order_ID` represents a completed purchase, missing or negative values were corrected to a minimum of one unit sold.
*   **MRP (Price)**: Missing prices were imputed based on a combination of `Product_Name` and `Gender_Category`. This reflects real-world pricing where kids' items are generally lower-priced than adult items.
*   **Discounts**: Created diverse, spontaneous discount values to provide more realistic results for the project simulation.

### 3. Standardization & Handling Nulls
*   **Regional Data**: Typos in the `Region` column were unified into a single naming convention.
*   **Temporal Data**: Rows with missing dates were **retained** for aggregate revenue and product-level metrics to avoid distorting total business performance, but were **flagged for exclusion** from time-series analysis.

