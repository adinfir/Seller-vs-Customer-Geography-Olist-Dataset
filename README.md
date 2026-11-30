# Olist E-Commerce — Seller vs Customer Geography Analysis

## Project Overview

This project explores the geographical relationship between sellers and customers in the Olist Brazilian E-Commerce dataset. The analysis focuses on comparing seller and customer locations at the state level to understand how geographical distance relates to order distribution and delivery performance.

Through this analysis, I aim to understand the differences between intra-state and inter-state deliveries, evaluate their average delivery times, and identify the states that receive the highest number of orders from sellers located outside their state.

## Business Objectives

This project covers three business cases to evaluate geographical order distribution and delivery performance:

### Business Case 1: Seller and Customer Location Comparison

**Objective:** Analyze the number of orders where sellers and customers are located in the same state (Intra-State) versus different states (Inter-State).

### Business Case 2: Delivery Time by Geographic Type

**Objective:** Examine whether orders shipped within the same state have shorter delivery times compared to orders shipped across different states.

### Business Case 3: Inter-State Delivery Destinations

**Objective:** Identify the states receiving the highest number of inter-state orders from sellers located in other states.

## Dataset

This project uses the Olist Brazilian E-Commerce Public Dataset from Kaggle.

**Main Tables Used:**

- `orders_dataset` — Provides order information and delivery timestamps used to calculate actual delivery duration.
- `customers_dataset` — Provides customer location information, including city and state.
- `sellers_dataset` — Provides seller location information, including city and state.
- `order_items_dataset` — Connects orders with sellers through `order_id` and `seller_id`.

**Data Scope:**

- The analysis focuses on orders with `order_status = 'delivered'`.
- Seller and customer locations are compared at the state level.
- Orders are classified as Intra-State when the seller and customer are in the same state, and Inter-State when they are in different states.
- Delivery time analysis uses orders with valid actual delivery dates.
- Inter-State destination analysis only includes orders classified as Inter-State.

## Tools & Technologies

- **Python** — Main programming language for data analysis.
- **Pandas** — Data cleaning, transformation, data merging, and aggregation.
- **NumPy** — Numerical operations and data processing.
- **Matplotlib** — Data visualization.
- **Seaborn** — Statistical data visualization.
- **Matplotlib Ticker** — Chart axis formatting.
- **Jupyter Notebook** — Interactive environment for analysis and documentation.
- **Tableau** — Dashboard development and data visualization.

## Analysis Workflow

1. **Import Libraries** — Import the required Python libraries for data processing, analysis, and visualization.
2. **Data Gathering** — Load the orders, customers, sellers, and order items datasets.
3. **Data Understanding** — Review dataset structures, columns, data types, and sample records to understand the available information.
4. **Data Quality Assessment & Cleaning** — Check data quality and prepare the datasets for analysis.
5. **Data Preparation** — Merge the required tables, filter delivered orders, and classify orders based on seller and customer state locations.
6. **Exploratory Data Analysis (EDA)** — Analyze geographical order distribution, compare average delivery times, and identify the most common inter-state destinations.
7. **Key Insights** — Summarize the main findings from each business case.
8. **Business Implications** — Translate the findings into considerations for logistics evaluation, fulfillment planning, and seller selection.

## Key Findings

### Business Case 1: Seller and Customer Location Comparison

- A total of **70,331 orders** are classified as Inter-State, where sellers and customers are located in different states.
- Meanwhile, **39,866 orders** are classified as Intra-State, where sellers and customers are located in the same state.
- Inter-State orders represent the larger share of the analyzed order distribution.

### Business Case 2: Delivery Time by Geographic Type

- Intra-State deliveries have an average delivery time of **7.92 days**.
- Inter-State deliveries take an average of **15.05 days**.
- On average, Inter-State deliveries take almost twice as long as Intra-State deliveries.

### Business Case 3: Inter-State Delivery Destinations

- **Rio de Janeiro (RJ)** is the most common destination for Inter-State orders, with **13,059 orders**.
- **Minas Gerais (MG)** follows with **11,247 orders**.
- These two states represent the leading destinations for orders shipped from sellers located outside the customer's state.

## Dashboard Preview

The dashboard presents an overview of seller and customer geographical distribution, compares delivery performance between Intra-State and Inter-State orders, and highlights the states receiving the highest number of Inter-State orders.

### Interactive Dashboard

**[View the Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/adin4572/viz/DashboardSellervsCustomerGeography/DashboardSellervsCustomerGeography)**

### Dashboard Screenshot

![Seller vs Customer Geography Dashboard](Dashboard/Dashboard_Seller_vs_Customer_Geography.png)

## Business Implications

- **Evaluate Inter-State delivery performance:** Inter-State orders have a considerably longer average delivery time, making these delivery routes important areas for logistics evaluation.
- **Prioritize high-volume destinations:** RJ and MG receive the highest number of Inter-State orders, making them relevant areas for reviewing delivery capacity and logistics performance.
- **Optimize fulfillment and seller selection:** Seller locations can be considered when assigning orders to help improve delivery efficiency, particularly for orders involving different states.
- **Improve delivery planning:** Understanding the geographical relationship between sellers and customers can support better delivery planning and more realistic operational expectations.

## Repository Structure

```text
Seller-vs-Customer-Geography-Olist-Dataset/
│
├── Seller vs Customer Geography.ipynb
│
└── Dashboard/
    └── Dashboard_Seller_vs_Customer_Geography.png
```

## Conclusion

This analysis shows that Inter-State orders account for a larger portion of the analyzed order distribution than Intra-State orders. However, delivery duration differs considerably between the two categories, with Inter-State deliveries taking almost twice as long on average.

Rio de Janeiro and Minas Gerais are the leading destinations for Inter-State orders. These findings highlight the importance of considering geographical factors in logistics evaluation, fulfillment planning, and seller selection.

## Project Category

**Data Analysis | E-Commerce | Geographical & Logistics Analysis**

**Dataset:** Olist Brazilian E-Commerce Public Dataset
