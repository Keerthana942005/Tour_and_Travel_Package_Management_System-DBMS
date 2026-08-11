# Tour_and_Travel_Package_Management_System-DBMS
PostgreSQL-based relational database system for managing tour packages, customers, bookings, and business analytics using normalized schema design and advanced SQL.

# Tour and Travel Package Management System

A relational database management system designed to manage **tour packages, customers, bookings, payments, destinations, and travel operations**.

The project focuses on database design, normalization, SQL analytics, and query optimization using PostgreSQL.

## Objectives

The system is designed to:

* Manage tour packages and destinations
* Store customer information
* Manage bookings and reservations
* Track payments
* Maintain travel package information
* Generate business-oriented analytical reports

## Database Design

The database follows a structured relational design with a normalized schema.

The schema was normalized up to **BCNF** where applicable to reduce:

* Data redundancy
* Update anomalies
* Insert anomalies
* Delete anomalies

## ER Model

```text
Customers
    │
    │
    ↓
Bookings ─────── Tour Packages
    │                 │
    ↓                 ↓
Payments          Destinations
    │
    ↓
Booking Details
```

The complete ER diagram is included in the repository.

## Technologies

* PostgreSQL
* SQL
* ER Modeling
* Relational Database Design
* Database Normalization

## Database Concepts Demonstrated

### Normalization

The database design applies:

* First Normal Form (1NF)
* Second Normal Form (2NF)
* Third Normal Form (3NF)
* Boyce-Codd Normal Form (BCNF)

### SQL

The project includes queries using:

* SELECT
* WHERE
* GROUP BY
* HAVING
* ORDER BY
* INNER JOIN
* LEFT JOIN
* Aggregate Functions
* Subqueries
* Correlated Subqueries

## Business Queries

The database can answer questions such as:

* Which tour packages generate the highest revenue?
* Who are the highest-paying customers?
* Which destinations are most popular?
* Which packages have the highest booking volume?
* What are the monthly booking trends?
* Which packages have low demand?

## Query Optimization

Query optimization principles were considered to improve the efficiency of analytical queries.

Areas considered include:

* Appropriate joins
* Filtering before aggregation
* Indexing
* Query execution plans
* Reducing unnecessary data retrieval

## Project Structure

```text
Tour-Travel-DBMS/
│
├── README.md
├── schema.sql
├── tables.sql
├── queries.sql
├── normalization.md
├── ER-diagram.png
└── screenshots/
```

## Key Learning Outcomes

This project demonstrates practical understanding of:

* Relational database systems
* Data modeling
* ER diagrams
* Database normalization
* SQL
* Query optimization
* Business data analysis

## Skills Demonstrated

**DBMS | PostgreSQL | SQL | Relational Database Design | Normalization | ER Modeling | Query Optimization | Data Modeling**

## Author

**Keerthana Nellyeri**
B.Tech Computer Science and Engineering (Artificial Intelligence)
Amrita Vishwa Vidyapeetham
