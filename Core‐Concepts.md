# Core SQL Concepts

Before diving into writing SQL queries, let's understand some fundamental concepts:

1.  **Database (DB):** An organized collection of data, typically stored electronically. Think of it as a container holding related information. Example: A database for an online store might contain information about products, customers, and orders.

2.  **Database Management System (DBMS):** Software that allows users to create, manage, and interact with databases. Relational DBMS (RDBMS) examples include MySQL, PostgreSQL, SQL Server, Oracle, SQLite. SQL is the language used to communicate with these systems.

3.  **Table:** The primary structure within a database used to store data. Tables organize data into rows and columns, similar to a spreadsheet. Example: A `Customers` table, a `Products` table, an `Orders` table.

4.  **Column (or Field/Attribute):** Represents a specific piece of information within a table. Each column has a name and a data type (e.g., text, number, date). Example: In a `Customers` table, columns might be `CustomerID`, `FirstName`, `LastName`, `Email`, `City`.

5.  **Row (or Record/Tuple):** Represents a single entry or item within a table. Each row contains values for the columns defined in that table. Example: A single row in the `Customers` table would represent one specific customer with their ID, name, email, city, etc.

6.  **Query:** A request sent to the database to retrieve, modify, or manage data. SQL is the language used to write these queries. Example: A query to find all customers living in 'London'.

7.  **Primary Key (PK):** A column (or set of columns) in a table that uniquely identifies each row. Values in the primary key column must be unique and cannot be empty (NULL). Example: `CustomerID` in the `Customers` table.

8.  **Foreign Key (FK):** A column (or set of columns) in one table that refers to the Primary Key of another table. Foreign keys establish relationships between tables. Example: An `Orders` table might have a `CustomerID` column that refers to the `CustomerID` in the `Customers` table, linking an order to a specific customer.

Understanding these terms is crucial for writing and understanding SQL queries.

---

## Related Topics
*   [[Home|What is SQL?]]
*   [[Relational Database Basics]]
*   [[SELECT and FROM]]