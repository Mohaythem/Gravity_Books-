# Gravity Books — End-to-End Data Warehouse Project

## Project Overview

Gravity Books is a data engineering project built using Microsoft SQL Server.  
It simulates a real-world bookstore system and demonstrates how operational data flows through a three-layer data architecture:

**OLTP → Staging → Data Warehouse (DWH)**

The goal of this project is to design a structured database architecture that supports future data transformation and analytics workflows.

---

## Architecture

The project follows a standard layered database design commonly used in data engineering systems.

### 1) OLTP Database — `BookStore_OLTP`

This is the operational database where transactional data is stored.

It includes normalized tables such as:

- book  
- author  
- publisher  
- customer  
- orders  
- order_line  
- shipping_method  

Key characteristics:

- Fully normalized schema (3NF)
- Primary keys and foreign keys implemented
- Supports transactional operations

---

### 2) Staging Database — `BookStore_Staging`

The staging layer acts as a temporary landing zone between the source system and the data warehouse.

Design principles:

- No foreign key constraints
- No indexes
- Same structure as OLTP tables
- Supports bulk data loading

Purpose:

- Isolate raw data loads
- Enable safe transformation
- Allow retry if loading fails

---

### 3) Data Warehouse — `BookStore_DWH`

The data warehouse layer is designed to support analytics and reporting.

Current status:

- Database structure created
- Ready for future dimension and fact tables

Planned design:

Fact Table:

- fact_sales

Dimension Tables:

- dim_book
- dim_customer
- dim_date
- dim_author
- dim_shipping_method

---

## ETL Data Flow

The project follows a standard ETL pipeline:

1. Extract data from OLTP
2. Load raw data into Staging
3. Transform and clean data
4. Load processed data into Data Warehouse

---

## Technologies Used

- Microsoft SQL Server
- SQL (DDL)
- Relational Database Design
- Data Modeling
- draw.io (ERD design)

---

## Repository Structure
