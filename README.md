# Pizza Sales Analysis (2015)

**Power BI Capstone Project

![Pizza Sales Analysis Dashboard](./Screenshot 2026-10-16 140638.png)

## Introduction

This project analyses pizza sales data from a restaurant for the full year 2015. Four related tables with over 48,000 transaction records were explored to uncover revenue trends, top-performing products, and customer order patterns.

## Project Scope

Using the Pizza Sales Dataset, the project covers:

1. Data Cleaning
2. Data Analysis
3. Data Modelling
4. DAX
5. Data Visualization
6. Data Storytelling

## Data Cleaning & Transformation

The dataset was largely clean. The only action taken was promoting the first row to headers in the `pizza_types` table. Data types were validated across all four tables. No missing values or duplicates were found.

## Data Modelling

Four tables were connected in a star schema. `order_details` serves as the central fact table, linked to `orders`, `pizzas`, and `pizza_types`. All relationships are many-to-one with single-direction filters.

## DAX Measures

Four measures were created to drive the analysis:

- Total Revenue
- Total Orders
- Total Pizzas Sold
- Average Pizzas Per Order

## Key Metrics

| Metric | Value |
|---|---|
| Total Revenue | $818K |
| Total Orders | 21K |
| Total Pizzas Sold | 50K |
| Average Pizzas Per Order | 2 |

## Key Insights

**Revenue by Size:** Large pizzas led with $375,318. XXL recorded the lowest at $1,006, suggesting it is either rarely ordered or a limited menu option.

**Revenue by Month:** July was the strongest month at $72,557, followed by May at $71,402. October was the slowest at $64,027. Performance was relatively stable across the year with a mild mid-year peak.

**Revenue by Category:** Classic led at 27%, Supreme at 25%, Chicken and Veggie at 24% each. The spread is balanced, with no single category dominating, and customer preference is well distributed.

**Top 5 Pizzas by Revenue:**

1. Thai Chicken Pizza — $43,434
2. Barbecue Chicken Pizza — $42,768
3. California Chicken Pizza — $41,409
4. Classic Deluxe Pizza — $38,180
5. Spicy Italian Pizza — $34,831

Chicken-based pizzas dominate the top three.

## Recommendations

- **Double down on Large size.** It drives nearly half of total revenue. Promotions and combos should centre around it.
- **Review XXL.** At $1,006 for the full year, assess whether it's worth keeping on the menu or repositioning.
- **Capitalise on July and May.** Run targeted campaigns in those months to push revenue higher during the natural peak.
- **Boost October.** Introduce limited-time offers or discounts to lift the slowest month.
- **Promote top chicken pizzas.** Thai Chicken, BBQ Chicken, and California Pizza are clear customer favourites. Feature them prominently in marketing.

## Conclusion

The 2015 data reveals a stable, well-performing business with consistent order volumes and a balanced product mix. Chicken pizzas and Large-size orders are the strongest revenue drivers. Acting on these insights can sharpen marketing focus and improve overall performance.