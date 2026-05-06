# Pentaho Data Integration - Sales Data Warehouse

## Overview

This repository contains a complete Pentaho Data Integration (PDI) project designed to build a Sales Data Warehouse. The project implements an ETL (Extract, Transform, Load) pipeline that processes raw sales data from various flat files (CSV and Excel) and populates a dimensional data model (Star Schema) within a MySQL database.

## Project Architecture

The architecture follows a standard dimensional modeling approach, consisting of multiple dimension tables and a central fact table.

### 1. Data Sources

The raw source files are located in the `Data Mentah ETL` directory. These files act as the data inputs for the transformations:

* `customers.csv`: Contains customer demographics and details.
* `holidays.xls`: Contains holiday schedules for the date dimension.
* `orders.csv` / `orders_new.csv`: Contains transactional order data.
* `products.csv` / `products_change.csv`: Contains product catalog and historical changes.
* `promotions.csv`: Contains marketing promotion details.
* `salesrep.csv`: Contains sales representative information.

### 2. Transformations

The ETL logic is implemented through several Pentaho transformation files (`.ktr`). They are logically divided into dimension transformations and a fact transformation.

#### Dimension Transformations
These transformations must be executed first to generate the surrogate keys required by the fact table:

* `tf_customers.ktr`: Extracts data from `customers.csv` and populates the `customers_dim` table.
* `tf_date.ktr`: Generates date sequences and integrates holiday data from `holidays.xls` to populate the `date_dim` table.
* `tf_product.ktr`: Extracts and processes product data, handling historical records from `products.csv` and `products_change.csv`, to populate the `product_dim` table.
* `tf_promotion.ktr`: Extracts data from `promotions.csv` and populates the `promotion_dim` table.
* `tf_salesrep.ktr`: Extracts data from `salesrep.csv` and populates the `salesrep_dim` table.

#### Fact Transformation
* `tf_sales_fact.ktr`: The core transformation that processes transactional data from `orders_new.csv`. It performs database lookups against all previously populated dimension tables to resolve surrogate keys (`customer_dim_id`, `product_dim_id`, etc.), calculates key metrics such as total sales amounts, and loads the final records into the `sales_fact` table.

## Prerequisites

To run this project, the following software must be installed and configured:

* **Pentaho Data Integration (PDI / Kettle):** To open and execute the `.ktr` files.
* **MySQL Server:** To host the target Data Warehouse database.
* **Java Runtime Environment (JRE):** Required to run Pentaho Data Integration.
* **MySQL JDBC Driver:** Ensure the MySQL connector `.jar` file is placed in the `lib` directory of your Pentaho installation.

## Configuration and Execution Setup

1. **Database Setup:** 
   Create a new database in your MySQL server named `sales`. The tables (`customers_dim`, `date_dim`, `product_dim`, `promotion_dim`, `salesrep_dim`, `sales_fact`) will be utilized by the transformations.
2. **Connection Configuration:**
   Open any transformation in Pentaho. Edit the database connection named `con-sales`. Update the hostname, port, username (default is `root`), and password to match your local MySQL server credentials.
3. **Execution Order:**
   * **Step 1:** Execute all dimension transformations (`tf_customers.ktr`, `tf_date.ktr`, `tf_product.ktr`, `tf_promotion.ktr`, `tf_salesrep.ktr`). The order among these does not matter, but they must all complete successfully.
   * **Step 2:** Execute the fact transformation (`tf_sales_fact.ktr`). This must be executed last, as it relies on the surrogate keys generated in Step 1.

## Notes

* File paths within the transformations use the internal variable `${Internal.Entry.Current.Directory}` to maintain portability. Ensure the `Data Mentah ETL` folder remains in the same relative directory as the `.ktr` files.
