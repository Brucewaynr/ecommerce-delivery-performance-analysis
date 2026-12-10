# E-commerce Delivery Performance Analysis

## Project Objective
To use data analysis to identify operational patterns, interpret business problems, and develop data-driven recommendations for improving e-commerce delivery performance.

## Project Overview
An exploratory data analysis project focused on understanding e-commerce delivery performance using Python. The project investigates delivery delays, seller dispatch patterns, delivery-stage durations, and regional differences to identify operational issues and generate business recommendations.

## Business Problem
Late deliveries can affect customer experience and operational efficiency. This project analyzes historical e-commerce order data to understand where delivery delays occur and identify patterns that may help businesses improve their delivery operations.

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset
This project uses the Brazilian E-Commerce Public Dataset by Olist.

The dataset contains information about orders, customers, sellers, order items, and delivery timestamps.
Source: [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

## Analysis Performed
1. Data loading, cleaning, and preprocessing.
2. Order status and missing-value analysis.
3. Customer delivery performance analysis.
4. State-wise delivery delay analysis.
5. Delivery-stage duration analysis.
6. Seller order-volume analysis.
7. Seller dispatch performance analysis.
8. Comparison of dispatch delays and customer delivery outcomes.

## Key Findings
- Analyzed approximately 99,000 e-commerce orders.
- Identified an overall late-delivery rate of approximately 8.11%.
- Orders classified as having late dispatch had a 24.40% late-delivery rate, compared with 6.49% for orders with on-time or early dispatch.
- Identified transit as the longest delivery stage, with a median duration of approximately 7.10 days.
- Observed differences in late-delivery rates across customer destination states.
## Visualizations

### 1. Order Status Distribution
![Order Status Distribution](visuals/order_status_distribution.png)

### 2. Customer Delivery Delay
![Customer Delivery Delay](visuals/customer_delivery_delay.png)

### 3. State-wise Late Delivery
![State-wise Late Delivery](visuals/state_wise_late_delivery.png)

### 4. Delivery Stage Duration
![Delivery Stage Duration](visuals/delivery_stage_duration.png)

### 5. Dispatch vs Customer Delivery
![Dispatch vs Customer Delivery](visuals/dispatch_vs_delivery.png)
## Business Recommendations
- Implement seller dispatch monitoring to identify orders at risk of missing shipping deadlines.
- Investigate transit delays and evaluate carrier and route performance.
- Monitor regional delivery performance to identify areas requiring operational investigation.
- Study successful delivery patterns to identify opportunities for process improvement.

## Important Limitations
- The association between dispatch delays and late customer deliveries does not establish causation.
- Carrier handover timestamps are order-level data and may not represent the exact dispatch time of each seller in multi-seller orders.
- The dataset does not contain detailed GPS tracking or route-level information.
- Regional differences require further investigation before assigning specific causes.

## Repository Structure
```text
ecommerce-delivery-performance-analysis/
│
├── notebooks/
│   └── Olist_Data_Analysis_Organized.ipynb
│
├── data/
│   └── README.md
│
├── reports/
│
├── visuals/
 order_status_distribution.png
├── customer_delivery_delay.png
├── state_wise_late_delivery.png
├── delivery_stage_duration.png
└── dispatch_vs_delivery.png
│
├── .gitignore
├── README.md
└── requirements.txt
```
