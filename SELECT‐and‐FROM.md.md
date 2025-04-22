```markdown
# SELECT and FROM: Retrieving Columns

The most fundamental task in SQL is retrieving data. This is done using the `SELECT` and `FROM` clauses.

*   `SELECT`: Specifies the columns you want to retrieve.
*   `FROM`: Specifies the table from which to retrieve the data.

---

## Syntax

**To select specific columns:**

```sql
SELECT column1, column2, ...
FROM table_name;
```

**To select all columns:**

```sql
SELECT *
FROM table_name;
```

*   `column1, column2, ...`: The names of the columns you want to see.
*   `*`: A wildcard representing "all columns".
*   `table_name`: The name of the table containing the data.

---

## Examples

Assume we have a `Products` table:

| ProductID | ProductName      | Category | Price |
| :-------- | :--------------- | :------- | :---- |
| 1         | Laptop           | Tech     | 1200  |
| 2         | Keyboard         | Tech     | 75    |
| 3         | Coffee Mug       | Home     | 15    |
| 4         | Ergonomic Chair  | Office   | 250   |

**1. Select specific columns (ProductName and Price):**

```sql
SELECT ProductName, Price
FROM Products;
```

**Result:**

| ProductName      | Price |
| :--------------- | :---- |
| Laptop           | 1200  |
| Keyboard         | 75    |
| Coffee Mug       | 15    |
| Ergonomic Chair  | 250   |

**2. Select all columns:**

```sql
SELECT *
FROM Products;
```

**Result:** (The entire `Products` table shown above)

---

## Important Notes

*   SQL keywords like `SELECT` and `FROM` are typically written in uppercase by convention, but are usually case-insensitive (depending on the specific database system).
*   Table and column names might be case-sensitive depending on the database system and configuration.
*   Separate multiple column names in the `SELECT` list with commas.
*   The query always ends with a semicolon (`;`), although it's sometimes optional in certain SQL tools.

---

## Related Topics
*   [[Core Concepts]]
*   [[WHERE Clause|WHERE: Filtering Rows]]
*   [[Aliases (AS)]]
*   [[DISTINCT]]
```