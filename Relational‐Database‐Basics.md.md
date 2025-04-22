# Relational Database Basics

SQL is most commonly used with **Relational Databases**. Understanding the relational model is key to using SQL effectively.

## What is a Relational Database?

A relational database organizes data into one or more **tables** (or "relations"). Each table consists of **columns** and **rows**.

The key characteristic is the **relationship** established between tables using **keys**:

*   **Primary Key (PK):** Uniquely identifies each row *within* a table (e.g., `ProductID` in a `Products` table).
*   **Foreign Key (FK):** A column in one table that links to the Primary Key of another table (e.g., `ProductID` in an `OrderItems` table links to the `ProductID` in the `Products` table).

## Why Use Relationships?

1.  **Reduce Redundancy:** Instead of storing all customer details with every order they place, you store customer details once in a `Customers` table and link orders to customers using a `CustomerID` (Foreign Key). This saves space and avoids inconsistencies.
2.  **Data Integrity:** Relationships help ensure data accuracy. For example, you can set rules so that an order cannot be created for a `CustomerID` that doesn't exist in the `Customers` table.
3.  **Flexibility:** You can combine data from related tables easily using `JOIN` operations in SQL to answer complex questions (e.g., "Show me all products ordered by customers in London").

## Example Structure:

Imagine an online store:

*   **`Customers` Table:**
    *   `CustomerID` (PK)
    *   `Name`
    *   `Email`
*   **`Products` Table:**
    *   `ProductID` (PK)
    *   `ProductName`
    *   `Price`
*   **`Orders` Table:**
    *   `OrderID` (PK)
    *   `OrderDate`
    *   `CustomerID` (FK referencing `Customers.CustomerID`)
*   **`OrderItems` Table (links Orders and Products):**
    *   `OrderItemID` (PK)
    *   `OrderID` (FK referencing `Orders.OrderID`)
    *   `ProductID` (FK referencing `Products.ProductID`)
    *   `Quantity`

This structure allows you to store information efficiently and query it flexibly using SQL.

---

## Related Topics
*   [[Core Concepts]]
*   [[Understanding Joins]]
*   [[Constraints]]