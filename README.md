# Vrinda Store Sales Analysis (Excel Dashboard)

## Overview
An Excel dashboard analysing order-level sales data of Vrinda Store, an
Indian fashion retailer selling across e-commerce channels. The goal is to
find what drives sales, where revenue leaks, and where the store can grow.

## Business Questions
- Which month had the highest sales and orders?
- Who buys more, men or women, and in which age group?
- Which channels, categories and states contribute most to sales?
- How much revenue is lost to cancelled, returned and refunded orders?

## Dataset
- 31,047 order lines (28,471 unique Order IDs)
- Columns: Order ID, Date, Status, Channel, Category, Gender, Age, State, Amount

## Tools
Excel (data cleaning, Pivot Tables, charts, slicers/dropdown filters)

## Data Cleaning
- Standardised 50 state spellings to 35 (e.g. Delhi / DELHI / New Delhi)
- Checked duplicates, blanks and invalid amounts
- Renamed age band "Teenager" to "Young (18-29)" since minimum age is 18
- Separated Gross Sales from Net Sales (Delivered only)

## Key Insights
- Gross sales Rs 21.18M; delivered Rs 19.71M. 6.9% of sales value was
  cancelled, returned or refunded.
- Women generate 64% of sales and 69% of orders; men have a higher average
  order value (Rs 802 vs Rs 629).
- Set, Kurta and Western Dress together make up 88% of sales.
- Amazon alone contributes ~36% of sales; top 3 channels ~80%.
- Top 5 states contribute ~53% of sales.
- Western Dress has an 11.7% non-delivery rate vs 5.0% for Set.

## Recommendations
1. Investigate return/cancel reasons for Western Dress and Kurta.
2. Use bundle offers to raise order count among men.
3. Reduce Amazon dependency by testing campaigns on Ajio, Nalli, Meesho.
4. Run targeted ads in next-best states (Delhi, Kerala, West Bengal).

## Limitations
- The Date column had a day/month swap (only 36 unique dates). I corrected it
  assuming the data covers days 1-12 of Apr-Jun 2022. This needs confirmation
  from the raw source, so conclusions describe this sample period only,
  not a full year.
- "Orders" means order lines (one SKU per row), not unique orders.

## Dashboard Preview
file:///C:/Users/HP/Downloads/Vrinda_Store_Sales_Analysis%20pdf.pdf

## Files
file:///C:/Users/HP/Downloads/Vrinda_Store_Sales_Analysis%20pdf.pdf
"C:\Users\HP\Downloads\vrinda saless dataset.xlsx"  raw data

## Author
Riya Dewangan |www.linkedin.com/in/riyadewangan2904
