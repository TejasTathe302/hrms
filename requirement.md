HRMS Lite – Full Stack Coding Assignment
1. Introduction

The goal of this assignment is to design and develop a lightweight Human Resource Management System (HRMS Lite) that allows an administrator to manage employee records and track employee attendance.

This project is intended to evaluate full-stack development skills, including:

Frontend development

Backend API design

Database modeling

Data validation and error handling

Code structure and modular design

The application should simulate a basic internal HR tool used by an organization to manage employee information and daily attendance records.

2. Technology Stack

The application will be implemented using the following technologies.

Frontend

React.js

JavaScript

CSS / Component styling

Axios (for API communication)

Backend

Python – FastAPI

RESTful API architecture

Database

PostgreSQL

This stack ensures a modern, scalable, and modular full-stack architecture.

3. System Overview

The HRMS Lite system is designed for a single administrator who can perform the following operations:

Manage employee records

Track employee attendance

The system focuses on core HR functionalities and excludes complex modules such as payroll, leave management, and authentication.

4. System Modules

The application consists of two primary modules:

Employee Management

Attendance Management

Each module provides specific functionalities that allow the administrator to manage employee data efficiently.

5. Employee Management Module
5.1 Description

The Employee Management module enables the administrator to create, view, and remove employee records from the system.

This module serves as the central registry of employees, storing basic information required for attendance tracking and administrative purposes.

5.2 Employee Data Fields

Each employee record must contain the following information:

Field	Description
Employee ID	Unique identifier for the employee
Full Name	Complete name of the employee
Email Address	Official email address of the employee
Department	Department in which the employee works
Example Employee Record
Employee ID	Full Name	Email	Department
EMP001	Tejas Tathe	tejas@test.com	IT
5.3 Employee Management Features

The system must provide the following capabilities:

Add Employee

The administrator can add a new employee by providing:

Employee ID

Full Name

Email

Department

Validation must ensure that the Employee ID remains unique.

View Employee List

The administrator should be able to view all employees in a structured table format displaying:

Employee ID

Full Name

Email

Department

Actions (Delete)

Delete Employee

The administrator must be able to remove an employee record from the system.

Deleting an employee removes their record from the employee registry.

6. Attendance Management Module
6.1 Description

The Attendance Management module allows the administrator to record and track the daily attendance status of employees.

This module ensures that employee presence or absence is recorded for each working day.

6.2 Attendance Data Fields

Each attendance record should include:

Field	Description
Employee ID	Reference to the employee
Date	Date of attendance
Status	Attendance status

The status field must support two values:

Present

Absent

Example Attendance Record
Employee	Date	Status
Tejas Tathe	2026-03-12	Present
6.3 Attendance Management Features
Mark Attendance

The administrator can record attendance for an employee by selecting:

Employee

Date

Status (Present / Absent)

The system should store the attendance record in the database.

View Attendance Records

The administrator should be able to view attendance history for employees.

Attendance records should display:

Employee Name

Date

Status

7. Backend System Design

The backend of the application will be implemented using FastAPI, which provides high performance and automatic API documentation.

The backend is responsible for:

Handling HTTP requests

Validating incoming data

Communicating with the PostgreSQL database

Returning structured responses

8. REST API Design

The backend should expose RESTful APIs to support the application functionality.

Employee APIs
Create Employee

Creates a new employee record.

POST /employees

Example request body:

{
  "employee_id": "EMP001",
  "full_name": "Tejas Tathe",
  "email": "tejas@test.com",
  "department": "IT"
}
Get All Employees

Retrieves the list of all employees.

GET /employees
Delete Employee

Deletes an employee record.

DELETE /employees/{id}
Attendance APIs
Mark Attendance

Creates an attendance record for an employee.

POST /attendance

Example request:

{
  "employee_id": 1,
  "date": "2026-03-12",
  "status": "Present"
}

Note: employee_id here is the integer primary key (id) from the Employees table, not the string employee_id like "EMP001".

Get Attendance Records

Retrieves attendance records for an employee.

GET /attendance/{employee_id}

Note: {employee_id} here refers to the integer primary key (id) of the employee in the Employees table.
9. Database Design

The application requires two primary tables in PostgreSQL.

Employees Table
Column	Description
id	Primary key
employee_id	Unique employee identifier
full_name	Employee name
email	Employee email
department	Employee department
Attendance Table
Column	Description
id	Primary key
employee_id	Foreign key referencing employee
date	Attendance date
status	Present / Absent

The employee_id field in the Attendance table is a foreign key that references the id (integer primary key) of the Employees table — not the string employee_id field like "EMP001".

10. Data Validation

Server-side validation must be implemented to ensure data integrity.

Required Fields

The system must validate that mandatory fields are provided.

Examples:

Employee name cannot be empty

Email must be provided

Employee ID must be provided

Email Format Validation

The email address must follow a valid email format.

Example of valid email:

user@example.com
Duplicate Employee Handling

The system must prevent creation of employees with duplicate Employee IDs.

If a duplicate is detected, the API should return an appropriate error response.

11. Error Handling

The backend must gracefully handle errors and invalid requests.

Examples include:

Missing required fields

Invalid email format

Attempt to delete non-existing employee

Duplicate employee ID

Appropriate HTTP status codes should be returned, such as:

400 – Bad Request

404 – Not Found

409 – Conflict

Error responses should include clear and meaningful messages.

12. Frontend Application Design

The frontend application will be built using React.js.

The frontend is responsible for:

Displaying data

Capturing user input

Communicating with backend APIs

Providing a smooth user experience

13. User Interface Requirements

The application interface should resemble a clean and professional production-ready system.

UI expectations include:

Clean layout

Proper spacing

Consistent typography

Intuitive navigation

The design should focus on simplicity and usability rather than visual complexity.

14. Reusable Components

The frontend should use reusable React components to maintain code modularity.

Examples of reusable components include:

Employee Table Component

Employee Form Component

Attendance Form Component

Navigation Header

Reusable components help maintain a clean and scalable codebase.

15. UI States

The frontend should display appropriate UI states to improve user experience.

Loading State

Displayed when data is being fetched from the backend.

Example:

Loading employees...
Empty State

Displayed when no data exists.

Example:

No employees found
Error State

Displayed when an API request fails.

Example:

Something went wrong. Please try again.
16. Code Quality Expectations

The codebase should follow good software engineering practices.

Code should be

Clean and readable

Modular

Well structured

Developers should avoid unnecessary complexity and focus on maintainability and clarity.

16.1 Code Simplicity Guideline

IMPORTANT: Keep the code as simple as possible. Do NOT over-engineer or add unnecessary complexity.

This means:

Do not use advanced design patterns unless absolutely required

Do not create extra layers of abstraction that are not needed

Write straightforward, easy-to-read code that any junior developer can understand

Avoid using too many third-party libraries — use only what is necessary

Focus on getting the core functionality working cleanly rather than building a complex architecture

The goal is a simple, working application — not an enterprise-grade system.

17. Optional Enhancements (Bonus Features)

After completing the core functionality, additional features may be implemented.

Examples include:

Attendance Filtering

Allow filtering attendance records by date.

Total Present Days

Display the total number of days an employee was present.

Example:

Tejas Tathe – 18 days present
Dashboard Summary

A simple dashboard displaying HR metrics such as:

Total Employees

Present Today

Absent Today

These features are optional and should only be implemented after core functionality is stable.