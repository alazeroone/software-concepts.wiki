# SQL Queries

## Table of Contents

1. [Introduction](#introduction)
2. [Basic SQL Queries](#basic-sql-queries)
   - [SELECT Statement](#select-statement)
   - [WHERE Clause](#where-clause)
   - [INSERT Statement](#insert-statement)
   - [UPDATE Statement](#update-statement)
   - [DELETE Statement](#delete-statement)
3. [Advanced SQL Queries](#advanced-sql-queries)
   - [JOIN Operations](#join-operations)
     - [INNER JOIN](#inner-join)
     - [LEFT JOIN](#left-join)
     - [RIGHT JOIN](#right-join)
     - [FULL JOIN](#full-join)
     - [JOIN Performance and Use Cases](#join-performance-and-use-cases)
   - [GROUP BY and HAVING](#group-by-and-having)
   - [ORDER BY](#order-by)
   - [Subqueries](#subqueries)
4. [SQL Functions](#sql-functions)
   - [Aggregate Functions](#aggregate-functions)
   - [String Functions](#string-functions)
   - [Date Functions](#date-functions)
5. [Data Definition Language (DDL)](#data-definition-language-ddl)
   - [CREATE](#create)
   - [ALTER](#alter)
   - [DROP](#drop)
6. [Data Manipulation Language (DML)](#data-manipulation-language-dml)
   - [INSERT](#insert)
   - [UPDATE](#update)
   - [DELETE](#delete)
7. [Access Control Queries](#access-control-queries)
   - [GRANT](#grant)
   - [REVOKE](#revoke)
8. [Performance Optimization](#performance-optimization)
9. [Conclusion](#conclusion)
10. [Further Reading](#further-reading)

## Introduction

Structured Query Language (SQL) is a powerful tool for managing and manipulating relational databases. SQL allows you to perform a variety of operations on the data, from simple data retrieval to complex transactions. This page provides an overview of SQL queries, ranging from basic to advanced, and includes tips for optimizing query performance.

## Basic SQL Queries

### SELECT Statement

The `SELECT` statement is used to retrieve data from a database.

**Syntax:**
```sql
SELECT column1, column2, ...
FROM table_name;
```

**Example:**
```sql
SELECT first_name, last_name
FROM employees;
```

### WHERE Clause

The `WHERE` clause is used to filter records.

**Syntax:**
```sql
SELECT column1, column2, ...
FROM table_name
WHERE condition;
```

**Example:**
```sql
SELECT first_name, last_name
FROM employees
WHERE department = 'Sales';
```

### INSERT Statement

The `INSERT` statement is used to add new records to a table.

**Syntax:**
```sql
INSERT INTO table_name (column1, column2, ...)
VALUES (value1, value2, ...);
```

**Example:**
```sql
INSERT INTO employees (first_name, last_name, department)
VALUES ('John', 'Doe', 'Sales');
```

### UPDATE Statement

The `UPDATE` statement is used to modify existing records.

**Syntax:**
```sql
UPDATE table_name
SET column1 = value1, column2 = value2, ...
WHERE condition;
```

**Example:**
```sql
UPDATE employees
SET department = 'Marketing'
WHERE last_name = 'Doe';
```

### DELETE Statement

The `DELETE` statement is used to remove existing records.

**Syntax:**
```sql
DELETE FROM table_name
WHERE condition;
```

**Example:**
```sql
DELETE FROM employees
WHERE last_name = 'Doe';
```

## Advanced SQL Queries

### JOIN Operations

JOIN operations are used to combine rows from two or more tables based on a related column.

#### INNER JOIN

**Syntax:**
```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

**Example:**
```sql
SELECT employees.first_name, departments.department_name
FROM employees
INNER JOIN departments
ON employees.department_id = departments.id;
```

#### LEFT JOIN

**Syntax:**
```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```

**Example:**
```sql
SELECT employees.first_name, departments.department_name
FROM employees
LEFT JOIN departments
ON employees.department_id = departments.id;
```

#### RIGHT JOIN

**Syntax:**
```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```

**Example:**
```sql
SELECT employees.first_name, departments.department_name
FROM employees
RIGHT JOIN departments
ON employees.department_id = departments.id;
```

#### FULL JOIN

**Syntax:**
```sql
SELECT columns
FROM table1
FULL JOIN table2
ON table1.column = table2.column;
```

**Example:**
```sql
SELECT employees.first_name, departments.department_name
FROM employees
FULL JOIN departments
ON employees.department_id = departments.id;
```

### Getting Non-Matching Rows from Right Table

To get all the non-matching rows from the right table when performing a join, you can use a `RIGHT JOIN` combined with a `WHERE` clause to filter out the matching rows.

**Example:**
```sql
SELECT departments.department_name, employees.first_name
FROM employees
RIGHT JOIN departments
ON employees.department_id = departments.id
WHERE employees.department_id IS NULL;
```
This query returns all departments that do not have any employees.

### JOIN Performance and Use Cases

#### Performance Considerations

- **INNER JOIN:** Generally faster because it only returns matching rows. The database engine can optimize this join type more easily.
- **LEFT JOIN and RIGHT JOIN:** Slower than INNER JOIN because they return all rows from one table and matched rows from the other. The database engine has to process more rows, especially if there are many unmatched rows.
- **FULL JOIN:** Usually the slowest because it returns all rows when there is a match in one of the tables. It has to handle all rows from both tables, including all unmatched rows.

#### Performance Table

| Join Type  | Performance   | When to Use                                   |
|------------|---------------|-----------------------------------------------|
| INNER JOIN | Fastest       | When you need only the rows that have matching values in both tables. |
| LEFT JOIN  | Slower        | When you need all rows from the left table and the matched rows from the right table. |
| RIGHT JOIN | Slower        | When you need all rows from the right table and the matched rows from the left table. |
| FULL JOIN  | Slowest       | When you need all rows from both tables, regardless of whether there is a match. |

#### When to Use Which JOIN

- **INNER JOIN:** Use when you need only the rows that have matching values in both tables.
  - **Example:** Retrieving employees and their respective departments when you need only those who are assigned to a department.

- **LEFT JOIN:** Use when you need all rows from the left table and the matched rows from the right table. If there is no match, NULL values are returned for columns from the right table.
  - **Example:** Retrieving all employees and their respective departments, including those who are not assigned to any department.

- **RIGHT JOIN:** Use when you need all rows from the right table and the matched rows from the left table. If there is no match, NULL values are returned for columns from the left table.
  - **Example:** Retrieving all departments and their respective employees, including departments that do not have any employees.

- **FULL JOIN:** Use when you need all rows from both tables, regardless of whether there is a match.
  - **Example:** Retrieving all employees and departments, including those employees not assigned to any department and departments without any employees.

### GROUP BY and HAVING

The `GROUP BY` statement groups rows that have the same values into summary rows. The `HAVING` clause is used to filter groups.

**Syntax:**
```sql
SELECT column1, aggregate_function(column2)
FROM table_name
GROUP BY column1
HAVING condition;
```

**Example:**
```sql
SELECT department, COUNT(*)
FROM employees
GROUP BY department
HAVING COUNT(*) > 5;
```

### ORDER BY

The `ORDER BY` clause is used to sort the result set.

**Syntax:**
```sql
SELECT column1, column2, ...
FROM table_name
ORDER BY column1 [ASC|DESC], column2 [ASC|DESC], ...;
```

**Example:**
```sql
SELECT first_name, last_name
FROM employees
ORDER BY last_name ASC;
```

### Subqueries

Subqueries are nested queries used within a main query.

**Syntax:**
```sql
SELECT column1, column2, ...
FROM table_name
WHERE column IN (SELECT column FROM table WHERE condition);
```

**Example:**
```sql
SELECT first_name, last_name
FROM employees
WHERE department_id IN (SELECT id FROM departments WHERE location = 'New York');
```

## SQL Functions

### Aggregate Functions

Aggregate functions perform a calculation on a set of values and return a single value.

**Examples:**
```sql
SELECT COUNT(*), AVG(salary), MAX(salary), MIN(salary), SUM(salary)
FROM employees;
```

### String Functions

String functions perform operations on string values.

**Examples:**
```sql
SELECT CONCAT(first_name, ' ', last_name) AS full_name
FROM

 employees;
```

### Date Functions

Date functions perform operations on date values.

**Examples:**
```sql
SELECT NOW(), CURDATE(), CURTIME(), DATE_ADD(NOW(), INTERVAL 1 DAY)
FROM employees;
```

## Data Definition Language (DDL)

DDL statements are used to define and manage database schema.

### CREATE

The `CREATE` statement is used to create a new table, database, index, or view.

**Syntax:**
```sql
CREATE TABLE table_name (
    column1 datatype constraints,
    column2 datatype constraints,
    ...
);
```

**Example:**
```sql
CREATE TABLE employees (
    id INT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    department VARCHAR(50)
);
```

### ALTER

The `ALTER` statement is used to modify an existing database object.

**Syntax:**
```sql
ALTER TABLE table_name
ADD column_name datatype constraints;
```

**Example:**
```sql
ALTER TABLE employees
ADD email VARCHAR(100);
```

### DROP

The `DROP` statement is used to delete an existing database object.

**Syntax:**
```sql
DROP TABLE table_name;
```

**Example:**
```sql
DROP TABLE employees;
```

## Data Manipulation Language (DML)

DML statements are used to manage data within schema objects.

### INSERT

The `INSERT` statement is used to add new records to a table.

**Syntax:**
```sql
INSERT INTO table_name (column1, column2, ...)
VALUES (value1, value2, ...);
```

**Example:**
```sql
INSERT INTO employees (first_name, last_name, department)
VALUES ('John', 'Doe', 'Sales');
```

### UPDATE

The `UPDATE` statement is used to modify existing records.

**Syntax:**
```sql
UPDATE table_name
SET column1 = value1, column2 = value2, ...
WHERE condition;
```

**Example:**
```sql
UPDATE employees
SET department = 'Marketing'
WHERE last_name = 'Doe';
```

### DELETE

The `DELETE` statement is used to remove existing records.

**Syntax:**
```sql
DELETE FROM table_name
WHERE condition;
```

**Example:**
```sql
DELETE FROM employees
WHERE last_name = 'Doe';
```

## Access Control Queries

Access control queries are used to manage database security and permissions.

### GRANT

The `GRANT` statement is used to give users access privileges to the database.

**Syntax:**
```sql
GRANT privilege_type ON object TO user;
```

**Example:**
```sql
GRANT SELECT, INSERT ON employees TO 'username';
```

### REVOKE

The `REVOKE` statement is used to remove access privileges from users.

**Syntax:**
```sql
REVOKE privilege_type ON object FROM user;
```

**Example:**
```sql
REVOKE SELECT, INSERT ON employees FROM 'username';
```

## Performance Optimization

- **Indexes:** Use indexes to speed up data retrieval.
- **Query Optimization:** Write efficient SQL queries to reduce the load on the database.
- **Normalization:** Normalize database schema to eliminate redundancy and improve integrity.
- **Caching:** Use caching to reduce the frequency of database access.

## Conclusion

SQL is a powerful language for managing and manipulating relational databases. By mastering both basic and advanced SQL queries, you can effectively retrieve and manipulate data to meet your application's needs. Understanding the performance characteristics and appropriate use cases for different types of joins, as well as how to manage database schema and access control, can help you write more efficient and secure queries.

## Further Reading

- [SQL for Data Analysis by Udacity](https://www.udacity.com/course/sql-for-data-analysis--ud198)
- [SQL Tutorial - W3Schools](https://www.w3schools.com/sql/)
- [SQL Performance Tuning by Grant Fritchey](https://example.com)
- [SQL JOIN Types and Performance](https://example.com)
- [Advanced SQL Queries and Techniques](https://example.com)

---
