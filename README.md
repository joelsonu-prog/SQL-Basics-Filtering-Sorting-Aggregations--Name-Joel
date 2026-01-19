# Employee Management SQL Database

This repository contains a sample SQL database designed for learning and practicing SQL concepts. 
It includes two main tables: `Employees` and `Departments`. The dataset is fictional and can 
be used to practice queries involving:

- Basic SELECT statements
- WHERE conditions and filtering
- JOIN operations between tables
- GROUP BY and aggregate functions (COUNT, AVG, SUM)
- Date-based queries

## Tables

1. **Departments**
   - DeptID (INT, Primary Key)
   - DeptName (VARCHAR)

2. **Employees**
   - EmpID (INT, Primary Key)
   - Name (VARCHAR)
   - DeptID (INT, Foreign Key referencing Departments)
   - Salary (INT)
   - JoinDate (DATE)

## Sample Queries

- List all employees
- Filter employees with salary above a threshold
- Count employees in each department
- Calculate average salary by department
- Find employees who joined after a specific date

## How to Use

1. Copy the SQL script from this repository.
2. Paste it into any SQL compiler (e.g., SQL Fiddle, MySQL Workbench, PostgreSQL).
3. Run the script to create tables and insert sample data.
4. Practice writing queries on the dataset.
