# Salary Management System

A full-stack salary management system with React (frontend) and Django REST Framework (backend).  
The system enables businesses to manage employees, calculate payroll with deductions (PF, tax), and generate payslips in PDF format — running entirely on localhost for development and testing.

---

## Features

- Employee Management — Add, update, and delete employees
- Payroll Calculation — Compute gross, PF, tax, deductions, and net salary
- Payslip Generation — Download monthly payslips as PDF
- JWT Authentication — Secure login and token-based API access
- Admin Panel — Manage employees easily using Django Admin
- Local-First Setup — No Docker needed, runs on `localhost`

---

## Tech Stack

Frontend:
- React + Vite  
- Tailwind CSS  
- Axios (API requests)  
- jsPDF (for PDF generation)

Backend:  
- Python + Django REST Framework  
- PostgreSQL  
- djangorestframework-simplejwt (JWT auth)  
- ReportLab (for PDF creation)

---

## Project Structure

salary-management-system/
├── backend/
│   ├── manage.py
│   ├── requirements.txt
│   ├── salary_backend/ # Django project
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── wsgi.py
│   └── payroll/ # App for employees & payroll
│       ├── models.py
│       ├── views.py
│       ├── serializers.py
│       ├── urls.py
│       └── utils.py
└── frontend/
│   ├── package.json
│   ├── vite.config.js
│   ├── .env
│   └── src/
│       ├── main.jsx
│       ├── App.jsx    
│       └── pages/
│       │   ├── Dashboard.jsx
│       │   ├── Employees.jsx
│       │   └── PayrollRun.jsx
│       └── components/
│           └── EmployeeForm.jsx
└── README.md

--

## Installation & Setup

1. Backend Setup
   
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env      # configure DB settings & secret key
python manage.py migrate
python manage.py runserver

Backend will run on: http://127.0.0.1:8000

2. Frontend Setup

cd frontend
npm install
echo "VITE_API_URL=http://127.0.0.1:8000/api" > .env
npm run dev

Frontend will run on: http://localhost:5173

## Usage

Open http://localhost:5173 in your browser.
Register or log in to generate a token.
Add employees from the Employees page.
Go to Payroll page → select month → run payroll.
Download payslips as PDFs.

## Future Enhancements

Attendance & leave tracking
Automated payroll scheduling
Multi-role access control (Admin/HR/Employee)
Integration with UPI/Bank APIs for direct salary transfer
