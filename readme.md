**Superstore Sales Analysis (SQL Project)**



Project Overview



This project analyzes Superstore sales data using PostgreSQL to uncover insights at the Product, Customer, Order, and Return levels.

The objective is to understand sales performance, profitability, customer behavior, and return patterns to support data-driven business decisions with the anlaysis done.



**Dataset Description**



* Source: Superstore Sales Dataset (CSV)
* Database: PostgreSQL
* Table Name: store
* Geography: United States
* Time Period: Multi-year transactional data



**Key Columns**



* Order Details: Order\_ID, Order\_Date, Ship\_Date, Ship\_Mode
* Customer Details: Customer\_ID, Customer\_Name, Segment, Customer\_Duration
* Product Details: Product\_ID, Category, Sub\_Category, Product\_Name
* Sales Metrics: Sales, Quantity, Discount, Discount\_Amount, Profit
* Return Information: Returned\_Items, Return\_Reason
* Location: City, State, Postal\_Code, Region





Data Preparation \& Setup



1\. Table Creation



* Created the store table with appropriate data types.
* Removed unnecessary columns like Row\_ID to optimize the dataset.



2\. Data Import



* Imported CSV data using COPY command.
* Set encoding to avoid character issues.



3\. Data Validation



* Verified:
* Row count
* Column count
* Data types
* Null values (No missing values found)



**Analysis Breakdown**



The analysis is divided into four major sections:





**Product-Level Analysis**



Business Questions Answered



* What product categories and sub-categories exist?
* Which products are ordered most frequently?
* Which products generate the highest and lowest profits?
* Which sub-categories are underperforming?
* Where can the business reduce losses?



Key SQL Checks Performed



* Count of products per category and sub-category
* Top 10 most frequently ordered products
* Cost calculation per product



Insights Generated



* Identified low-performing sub-categories with below-average sales and profits
* Highlighted loss-making products for further business evaluation





Customer-Level Analysis



Business Questions Answered



* How many unique customers does the store have?
* Who are the most frequent customers?
* Which customers generate the highest profit?
* Which regions have the highest number of customers?
* Are specific states or cities more profitable?



Key SQL Checks Performed



* Unique customer count
* Order frequency by customer
* Top 10 customers by number of orders
* Top 20 most profitable customers
* Regional and state-level customer distribution
* Insights Generated
* Identified high-value customers
* Recognized regions contributing most to revenue
* Supported customer segmentation strategies



Order-Level Analysis



Business Questions Answered



* How many unique orders exist?
* What is the total sales value of the store?
* How long does it take to ship orders?
* How does sales and profitability change year over year?
* Key SQL Checks Performed
* Count of unique orders
* Total sales calculation
* Delivery duration (Ship\_Date − Order\_Date)
* Year-wise sales and profit impact
* Top vs worst-selling categories and sub-categories



Insights Generated



* Identified slow delivery orders
* Highlighted year-wise sales trends
* Found best and worst-performing categories





Return-Level Analysis

Business Questions Answered



* How many orders are returned?
* Which products and categories are returned most frequently?
* Which customers return items most often?
* Which states and cities have higher return rates?
* Do new or existing customers return more items?
* What are the top reasons for returns?
* Key SQL Checks Performed
* Count of returned orders
* Top returned categories and sub-categories
* Customers with highest return frequency
* Geographic return analysis
* Customer duration vs returns
* Return reason analysis



Insights Generated



* Identified high-return products and regions
* Found key reasons for product returns
* Highlighted customer behavior patterns related to returns





Key Business Value



* Helps identify profit-draining products
* Improves inventory and pricing decisions
* Supports customer retention strategies
* Reduces return-related losses
* Provides a structured SQL analytics framework

