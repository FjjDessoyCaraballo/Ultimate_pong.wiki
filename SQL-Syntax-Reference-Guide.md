# Types of command

- **Data Query Language (DQL)** - Commands for retrieving data like SELECT, WHERE, JOIN, and GROUP BY
- **Data Manipulation Language (DML)** - Commands for modifying data like INSERT, UPDATE, and DELETE
- **Data Definition Language (DDL)** - Commands for defining database structure like CREATE TABLE and ALTER TABLE
- **Data Control Language (DCL)** - Commands for access control like GRANT and REVOKE
- **Transaction Control** - Commands for managing transactions like COMMIT and ROLLBACK
- **Operators and Functions** - Common operators and functions used in SQL queries
- **Advanced Topics** - CTEs, subqueries, and best practices
## Tips for Writing Effective SQL

1. Use proper indentation and formatting for readability
2. Use meaningful table and column aliases
3. Write queries that filter data as early as possible
4. Use appropriate indexes for performance
5. Consider using Common Table Expressions (CTEs) for complex queries instead of nested subqueries
6. Use parameters/prepared statements to prevent SQL injection
7. Comment your complex SQL queries for future reference

___
## Data Query Language (DQL)

| Keyword      | Usage                                                                            | Example                                                                                                                |
| ------------ | -------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `SELECT`     | Retrieves data from a database                                                   | `SELECT first_name, last_name FROM employees;`                                                                         |
| `FROM`       | Specifies which table to query                                                   | `SELECT * FROM customers;`                                                                                             |
| `WHERE`      | Filters records based on a condition                                             | `SELECT * FROM products WHERE price > 50;`                                                                             |
| `ORDER BY`   | Sorts the result set                                                             | `SELECT * FROM students ORDER BY last_name ASC;`                                                                       |
| `GROUP BY`   | Groups rows with the same values                                                 | `SELECT department, COUNT(*) FROM employees GROUP BY department;`                                                      |
| `HAVING`     | Filters groups based on a condition                                              | `SELECT department, AVG(salary) FROM employees GROUP BY department HAVING AVG(salary) > 50000;`                        |
| `JOIN`       | Combines rows from multiple tables                                               | `SELECT orders.order_id, customers.name FROM orders JOIN customers ON orders.customer_id = customers.id;`              |
| `INNER JOIN` | Returns records with matching values in both tables                              | `SELECT employees.name, departments.name FROM employees INNER JOIN departments ON employees.dept_id = departments.id;` |
| `LEFT JOIN`  | Returns all records from the left table and matched records from the right table | `SELECT customers.name, orders.order_id FROM customers LEFT JOIN orders ON customers.id = orders.customer_id;`         |
| `RIGHT JOIN` | Returns all records from the right table and matched records from the left table | `SELECT orders.order_id, customers.name FROM orders RIGHT JOIN customers ON orders.customer_id = customers.id;`        |
| `FULL JOIN`  | Returns all records when there is a match in either table                        | `SELECT employees.name, departments.name FROM employees FULL JOIN departments ON employees.dept_id = departments.id;`  |
| `UNION`      | Combines the result sets of two or more SELECT statements                        | `SELECT name FROM employees UNION SELECT name FROM customers;`                                                         |
| `LIMIT`      | Constrains the number of rows returned                                           | `SELECT * FROM products ORDER BY price DESC LIMIT 10;`                                                                 |
| `OFFSET`     | Specifies where to start returning rows                                          | `SELECT * FROM products ORDER BY id LIMIT 10 OFFSET 20;`                                                               |
| `DISTINCT`   | Returns only unique values                                                       | `SELECT DISTINCT category FROM products;`                                                                              |
___
## Data Manipulation Language (DML)

| Keyword | Usage | Example |
|---------|-------|---------|
| `INSERT INTO` | Adds new records to a table | `INSERT INTO employees (first_name, last_name, salary) VALUES ('John', 'Doe', 50000);` |
| `UPDATE` | Modifies existing records | `UPDATE products SET price = 29.99 WHERE id = 123;` |
| `DELETE` | Removes records from a table | `DELETE FROM orders WHERE order_date < '2023-01-01';` |
| `MERGE` | Performs insert, update, or delete operations based on conditions | `MERGE INTO target_table USING source_table ON (condition) WHEN MATCHED THEN UPDATE SET column1 = value1 WHEN NOT MATCHED THEN INSERT (columns) VALUES (values);` |
___
## Data Definition Language (DDL)

| Keyword           | Usage                                    | Example                                                                                     |
| ----------------- | ---------------------------------------- | ------------------------------------------------------------------------------------------- |
| `CREATE TABLE`    | Creates a new table                      | `CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(100), email VARCHAR(100));`       |
| `ALTER TABLE`     | Modifies an existing table               | `ALTER TABLE employees ADD COLUMN hire_date DATE;`                                          |
| `DROP TABLE`      | Deletes a table                          | `DROP TABLE outdated_logs;`                                                                 |
| `CREATE INDEX`    | Creates an index for faster queries      | `CREATE INDEX idx_last_name ON employees (last_name);`                                      |
| `DROP INDEX`      | Deletes an index                         | `DROP INDEX idx_last_name;`                                                                 |
| `TRUNCATE TABLE`  | Removes all records from a table         | `TRUNCATE TABLE temp_data;`                                                                 |
| `CREATE VIEW`     | Creates a virtual table based on a query | `CREATE VIEW high_value_customers AS SELECT * FROM customers WHERE lifetime_value > 10000;` |
| `DROP VIEW`       | Deletes a view                           | `DROP VIEW high_value_customers;`                                                           |
| `CREATE DATABASE` | Creates a new database                   | `CREATE DATABASE company_data;`                                                             |
| `DROP DATABASE`   | Deletes a database                       | `DROP DATABASE old_company_data;`                                                           |
___
## Data Control Language (DCL)

| Keyword | Usage | Example |
|---------|-------|---------|
| `GRANT` | Gives privileges to users | `GRANT SELECT, INSERT ON customers TO user_role;` |
| `REVOKE` | Removes privileges from users | `REVOKE DELETE ON employees FROM temp_users;` |
| `DENY` | Explicitly prevents a user from performing actions | `DENY UPDATE ON financial_data TO junior_analyst;` |
___
## Transaction Control

| Keyword | Usage | Example |
|---------|-------|---------|
| `BEGIN TRANSACTION` | Starts a transaction | `BEGIN TRANSACTION;` |
| `COMMIT` | Saves changes made during transaction | `COMMIT;` |
| `ROLLBACK` | Undoes changes made during transaction | `ROLLBACK;` |
| `SAVEPOINT` | Creates points within a transaction to roll back to | `SAVEPOINT point1;` |
| `SET TRANSACTION` | Specifies transaction characteristics | `SET TRANSACTION ISOLATION LEVEL READ COMMITTED;` |
___
## Operators and Functions

| Category | Examples | Usage |
|----------|----------|-------|
| **Comparison Operators** | `=`, `<>`, `!=`, `>`, `<`, `>=`, `<=` | `WHERE price > 100` |
| **Logical Operators** | `AND`, `OR`, `NOT` | `WHERE category = 'Electronics' AND price < 500` |
| **Arithmetic Operators** | `+`, `-`, `*`, `/`, `%` | `SELECT price * 0.9 AS sale_price FROM products` |
| **String Functions** | `CONCAT()`, `SUBSTRING()`, `UPPER()`, `LOWER()`, `LENGTH()` | `SELECT CONCAT(first_name, ' ', last_name) AS full_name FROM employees` |
| **Date Functions** | `NOW()`, `CURRENT_DATE()`, `DATE_ADD()`, `DATEDIFF()` | `SELECT * FROM orders WHERE order_date > DATE_ADD(CURRENT_DATE(), INTERVAL -30 DAY)` |
| **Aggregate Functions** | `COUNT()`, `SUM()`, `AVG()`, `MIN()`, `MAX()` | `SELECT department, AVG(salary) FROM employees GROUP BY department` |
| **Window Functions** | `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`, `NTILE()` | `SELECT name, salary, RANK() OVER (ORDER BY salary DESC) FROM employees` |
| **Case Expressions** | `CASE WHEN ... THEN ... END` | `SELECT name, CASE WHEN age < 18 THEN 'Minor' ELSE 'Adult' END AS age_group FROM users` |
___
## Common Table Expressions (CTEs)

```sql
WITH employee_counts AS (
    SELECT department_id, COUNT(*) as emp_count
    FROM employees
    GROUP BY department_id
)
SELECT d.name, ec.emp_count
FROM departments d
JOIN employee_counts ec ON d.id = ec.department_id;
```

## Subqueries

```sql
SELECT product_name, price 
FROM products
WHERE price > (SELECT AVG(price) FROM products);
```

___
### Common SQL Data Types

| Category        | Data Type                    | Description                    | Example Usage                        |
| --------------- | ---------------------------- | ------------------------------ | ------------------------------------ |
| **Numeric**     | INT or INTEGER               | Whole numbers                  | Employee IDs, counts                 |
|                 | SMALLINT                     | Small range whole numbers      | Age, small quantities                |
|                 | BIGINT                       | Large whole numbers            | Large IDs, population counts         |
|                 | DECIMAL(p,s) or NUMERIC(p,s) | Fixed precision numbers        | Currency, precise measurements       |
|                 | FLOAT                        | Approximate floating point     | Scientific calculations              |
|                 | REAL                         | Smaller floating point         | When precision isn't critical        |
| **String**      | CHAR(n)                      | Fixed-length strings           | State codes, fixed codes             |
|                 | VARCHAR(n)                   | Variable-length strings        | Names, addresses, descriptions       |
|                 | TEXT                         | Long variable-length strings   | Comments, articles                   |
|                 | NVARCHAR(n)                  | Unicode variable-length        | International text                   |
| **Date/Time**   | DATE                         | Date only                      | Birth dates, holiday dates           |
|                 | TIME                         | Time only                      | Store hours, appointment times       |
|                 | DATETIME or TIMESTAMP        | Date and time                  | Transaction timestamps, event times  |
|                 | INTERVAL                     | Time period                    | Duration calculations                |
| **Boolean**     | BOOLEAN or BOOL              | True/False values              | Flags, status indicators             |
| **Binary**      | BLOB or BINARY LARGE OBJECT  | Binary data                    | Files, images, documents             |
|                 | VARBINARY(n)                 | Variable-length binary         | Small binary objects                 |
| **Specialized** | JSON                         | JSON documents                 | Flexible schema data, configurations |
|                 | XML                          | XML documents                  | Structured document storage          |
|                 | UUID or GUID                 | Universally unique identifiers | Distributed system IDs               |
|                 | ARRAY                        | Arrays of values               | Tags, categories                     |
|                 | ENUM                         | Enumerated values              | Status types, categories             |
|                 | INET                         | IP addresses                   | Network information                  |
|                 | POINT, POLYGON               | Geometric data                 | GIS applications                     |

> **Note**: Support for specific data types varies between database systems (MySQL, PostgreSQL, SQL Server, Oracle, etc.). Always check your database's documentation for exact syntax and limitations.