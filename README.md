# Student-Management-System-SQL
Beginner-friendly Student Management System using SQL Server

## Project Overview
The Student Management System is a beginner-friendly SQL Server project designed to manage student details, course information, and examination marks.

This project demonstrates basic SQL operations and database management concepts using Microsoft SQL Server and SQL Server Management Studio (SSMS).

## Objectives
- Store and manage student information.
- Maintain course details.
- Store student examination marks.
- Retrieve student records using SQL queries.
- Understand relationships between multiple database tables.

## Technologies Used
- Database: Microsoft SQL Server
- Tool: SQL Server Management Studio (SSMS)
- Language: SQL

## Database Name
`StudentManagementDB`

## Database Structure

The project contains three tables:

### 1. Students
Stores student information.

| Column Name | Data Type |
|---|---|
| StudentID | INT (Primary Key) |
| StudentName | VARCHAR(50) |
| Age | INT |
| Gender | VARCHAR(10) |
| Department | VARCHAR(30) |
| Email | VARCHAR(100) |

### 2. Courses
Stores course information.

| Column Name | Data Type |
|---|---|
| CourseID | INT (Primary Key) |
| CourseName | VARCHAR(50) |
| Duration | INT |

### 3. Marks
Stores student examination marks.

| Column Name | Data Type |
|---|---|
| MarkID | INT (Primary Key) |
| StudentID | INT (Foreign Key) |
| CourseID | INT (Foreign Key) |
| Mark | INT |

## SQL Concepts Covered

- CREATE DATABASE
- CREATE TABLE
- INSERT INTO
- SELECT
- WHERE
- UPDATE
- DELETE
- ORDER BY
- Aggregate Functions (MAX, MIN, AVG, COUNT)
- GROUP BY
- INNER JOIN
- Primary Key
- Foreign Key

## Sample SQL Queries

### Display All Students
```sql
SELECT * FROM Students;
```

### Find AI & DS Students
```sql
SELECT * FROM Students
WHERE Department = 'AI & DS';
```

### Find Highest Mark
```sql
SELECT MAX(Mark) AS HighestMark
FROM Marks;
```

### Display Student Marks
```sql
SELECT S.StudentName, C.CourseName, M.Mark
FROM Students S
INNER JOIN Marks M
ON S.StudentID = M.StudentID
INNER JOIN Courses C
ON M.CourseID = C.CourseID;
```

## How to Run the Project

1. Install Microsoft SQL Server.
2. Install SQL Server Management Studio (SSMS).
3. Open SSMS and connect to your SQL Server instance.
4. Create a new query.
5. Copy and execute the SQL scripts.
6. Explore the database tables and practise the queries.

## Learning Outcomes

- Understanding relational databases.
- Creating and managing database tables.
- Performing CRUD operations.
- Understanding primary and foreign keys.
- Retrieving data using SQL JOIN operations.
- Writing SQL queries for real-world applications.

## Future Enhancements

- Add student attendance management.
- Add student fee management.
- Create stored procedures.
- Create views and triggers.
- Generate student performance reports.

## Author
**Sathiya Sri**

B.Tech - Artificial Intelligence and Data Science

## Project Type
Beginner Level - SQL Server Database Project
