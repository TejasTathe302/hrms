# HRMS Lite

A lightweight Human Resource Management System for managing employee records and tracking attendance.

## Tech Stack

- **Frontend:** React.js, Axios, React Router
- **Backend:** Python FastAPI
- **Database:** PostgreSQL

## Project Structure

```
HRMS/
├── backend/
│   ├── main.py              # FastAPI application entry point
│   ├── database.py          # Database connection & session
│   ├── models.py            # SQLAlchemy ORM models
│   ├── schemas.py           # Pydantic validation schemas
│   ├── requirements.txt     # Python dependencies
│   └── routes/
│       ├── employees.py     # Employee API endpoints
│       └── attendance.py    # Attendance API endpoints
├── frontend/
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── index.js         # React entry point
│   │   ├── index.css        # Global styles
│   │   ├── App.js           # App with routing
│   │   ├── api.js           # Axios instance
│   │   ├── components/
│   │   │   ├── EmployeeForm.js
│   │   │   ├── EmployeeTable.js
│   │   │   └── AttendanceForm.js
│   │   └── pages/
│   │       ├── DashboardPage.js
│   │       ├── EmployeePage.js
│   │       └── AttendancePage.js
│   └── package.json
└── README.md
```

## Prerequisites

- **Python 3.9+**
- **Node.js 16+**
- **PostgreSQL** running locally

## Setup Instructions

### 1. Database Setup

Create a PostgreSQL database named `hrms`:

```sql
CREATE DATABASE hrms;
```

Update the database connection string in `backend/database.py` if your credentials differ from the defaults:

```python
DATABASE_URL = "postgresql://postgres:postgres@localhost:5432/hrms"
```

### 2. Backend Setup

```bash
cd backend

# Create a virtual environment
python -m venv venv

# Activate the virtual environment
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run the server
uvicorn main:app --reload --port 8000
```

The backend API will be available at `http://localhost:8000`.  
API docs (Swagger UI) at `http://localhost:8000/docs`.

### 3. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Start the development server
npm start
```

The frontend will be available at `http://localhost:3000`.

## API Endpoints

### Employees

| Method | Endpoint           | Description              |
|--------|--------------------|--------------------------|
| POST   | /employees         | Create a new employee    |
| GET    | /employees         | Get all employees        |
| DELETE | /employees/{id}    | Delete an employee       |

### Attendance

| Method | Endpoint                  | Description                        |
|--------|---------------------------|------------------------------------|
| POST   | /attendance               | Mark attendance for an employee    |
| GET    | /attendance/{employee_id} | Get attendance for an employee     |
| GET    | /attendance               | Get all attendance records         |

**Query parameter:** `?date=YYYY-MM-DD` to filter attendance by date.

## Features

### Core
- Add, view, and delete employees
- Mark attendance (Present/Absent) for any employee
- View attendance records per employee or for all employees

### Bonus
- Dashboard with Total Employees, Present Today, Absent Today
- Attendance filtering by date
- Total present days count per employee
