# IT15-LabExam — TechCore Solutions Employee & Payroll System

A CRUD-based ASP.NET Core MVC web application for managing employee records and payroll transactions.

## Tech Stack
- **Framework:** ASP.NET Core 8 MVC
- **Language:** C#
- **Database:** MySQL (XAMPP / phpMyAdmin) or SQL Server
- **ORM:** Entity Framework Core 8
- **UI:** Razor Views (no frontend frameworks)

---

## Setup Instructions

### Prerequisites
- [.NET 8 SDK](https://dotnet.microsoft.com/download)
- XAMPP (with MySQL running) **or** SQL Server

---

### 1. Clone the Repository
```bash
git clone https://github.com/YOUR_USERNAME/IT15-LabExam-Lastname.git
cd IT15-LabExam-Lastname/TechCore.Web
```

---

### 2. Configure Database Connection

Open `appsettings.json` and update the connection string:

#### For XAMPP / phpMyAdmin (MySQL):
```json
{
  "DatabaseProvider": "MySql",
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Port=3306;Database=TechCoreDB;User=root;Password=;"
  }
}
```
> If your XAMPP MySQL has a password, set it in `Password=yourpassword;`

#### For SQL Server:
```json
{
  "DatabaseProvider": "SqlServer",
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=TechCoreDB;Trusted_Connection=True;"
  }
}
```

---

### 3. Apply Database Migrations

Make sure your MySQL/SQL Server is running, then run:

```bash
dotnet ef database update
```

This will:
- Create the `TechCoreDB` database automatically
- Create `Employees` and `Payrolls` tables
- Seed 2 sample employees

---

### 4. Run the Application

```bash
dotnet run
```

Then open your browser at: **https://localhost:5001** or **http://localhost:5000**

---

## Features

### Employee Module
| Feature | Route |
|---|---|
| View All Employees | `/Employees` |
| Add Employee | `/Employees/Create` |
| Edit Employee | `/Employees/Edit/{id}` |
| Delete Employee | `/Employees/Delete/{id}` |

### Payroll Module
| Feature | Route |
|---|---|
| View All Payroll | `/Payroll` |
| Payroll by Employee | `/Payroll/ByEmployee/{id}` |
| Add Payroll | `/Payroll/Create` |
| Edit Payroll | `/Payroll/Edit/{id}` |
| Delete Payroll | `/Payroll/Delete/{id}` |

---

## Business Logic
- **Gross Pay** = Days Worked × Daily Rate (auto-computed)
- **Net Pay** = Gross Pay − Deduction (auto-computed)
- Validates: no negative values, deduction cannot exceed gross pay
- Cascade delete: deleting an employee removes all their payroll records

---

## Database Schema

### Employees
| Column | Type | Notes |
|---|---|---|
| EmployeeId | INT | PK, Auto-increment |
| FirstName | VARCHAR(50) | Required |
| LastName | VARCHAR(50) | Required |
| Position | VARCHAR(100) | Required |
| Department | VARCHAR(100) | Required |
| DailyRate | DECIMAL(18,2) | Required, > 0 |

### Payrolls
| Column | Type | Notes |
|---|---|---|
| PayrollId | INT | PK, Auto-increment |
| EmployeeId | INT | FK → Employees |
| Date | DATETIME | Required |
| DaysWorked | INT | 0–31 |
| GrossPay | DECIMAL(18,2) | Auto-computed |
| Deduction | DECIMAL(18,2) | ≥ 0 |
| NetPay | DECIMAL(18,2) | Auto-computed |

---

## Troubleshooting

**Migration fails / cannot connect:**
- Make sure XAMPP MySQL is running (port 3306)
- Check `appsettings.json` credentials

**`dotnet ef` not found:**
```bash
dotnet tool install --global dotnet-ef
```

**SSL certificate error on first run:**
```bash
dotnet dev-certs https --trust
```
