-- ==========================
-- 1. Create Departments Table
-- ==========================
CREATE TABLE Departments (
    DeptID INT PRIMARY KEY,
    DeptName VARCHAR(50)
);

-- ==========================
-- 2. Insert Data into Departments
-- ==========================
INSERT INTO Departments (DeptID, DeptName) VALUES
(1, 'HR'),
(2, 'IT'),
(3, 'Finance'),
(4, 'Marketing'),
(5, 'Sales');

-- ==========================
-- 3. Create Employees Table
-- ==========================
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(50),
    DeptID INT,
    Salary INT,
    JoinDate DATE,
    FOREIGN KEY (DeptID) REFERENCES Departments(DeptID)
);

-- ==========================
-- 4. Insert Data into Employees
-- ==========================
INSERT INTO Employees (EmpID, Name, DeptID, Salary, JoinDate) VALUES
(101, 'Alice', 1, 50000, '2020-01-15'),
(102, 'Bob', 2, 60000, '2019-03-22'),
(103, 'Charlie', 3, 55000, '2021-07-10'),
(104, 'David', 2, 65000, '2018-11-05'),
(105, 'Eva', 4, 48000, '2022-05-18'),
(106, 'Frank', 5, 53000, '2020-09-30'),
(107, 'Grace', 1, 52000, '2021-02-14'),
(108, 'Hannah', 3, 58000, '2019-12-01'),
(109, 'Ian', 4, 47000, '2022-08-25'),
(110, 'Jack', 5, 61000, '2018-06-12');

-- ==========================
-- 5. Example Queries
-- ==========================

-- a) Select all employees
SELECT * FROM Employees;

-- b) Employees with salary > 55000
SELECT Name, Salary FROM Employees WHERE Salary > 55000;

-- c) Join Employees with Departments
SELECT e.Name, d.DeptName, e.Salary
FROM Employees e
JOIN Departments d ON e.DeptID = d.DeptID;

-- d) Count of employees in each department
SELECT d.DeptName, COUNT(e.EmpID) AS EmployeeCount
FROM Employees e
JOIN Departments d ON e.DeptID = d.DeptID
GROUP BY d.DeptName;

-- e) Average salary by department
SELECT d.DeptName, AVG(e.Salary) AS AvgSalary
FROM Employees e
JOIN Departments d ON e.DeptID = d.DeptID
GROUP BY d.DeptName;

-- f) Employees who joined after 2020
SELECT Name, JoinDate FROM Employees WHERE JoinDate > '2020-01-01';

