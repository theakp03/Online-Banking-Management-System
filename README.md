# Online Banking Management System

A full-stack web application that simulates the core workflows of an online banking platform. Customers can manage banking activities, while banking staff, managers, and administrators access role-specific operations through a permission-based interface.

> **Project status:** Academic / portfolio project. This application is intended for learning and demonstration; it is not connected to a real bank and must not be used to process real money or store real financial data.

## Overview

The Online Banking Management System is built with **React** on the frontend, **Django** on the backend, and **MySQL** for persistent data storage. The frontend communicates with the backend through REST APIs. Authentication uses token-based sessions, and access to protected functionality is controlled by user roles.

## Key Features

### Authentication and access control
- User registration and login.
- Token-based authentication with access-token refresh and logout support.
- Protected frontend routes.
- Role-based access for customers, banking staff, managers, and administrators.

### Customer banking
- View account information and account-related activity.
- Submit account creation requests.
- Transfer funds between accounts.
- Apply for loans and view loan-related information.
- View transaction and payment history.
- Receive notifications for relevant banking activity.

### Banking staff
- Review and process pending account requests.
- Access staff-specific workflows for customer banking operations.

### Manager
- Access management-level views and banking activity information.

### Administrator
- View system-level statistics.
- View and manage users.
- Update user roles.
- Access administrator-only functionality.

*Available actions depend on the authenticated user's role and the permissions enforced by the backend.*

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, JavaScript, Vite |
| Backend | Python, Django, Django REST Framework |
| Database | MySQL |
| Authentication | Token-based authentication, JWT |
| UI | React component-based interface, CSS / UI libraries |
| Development tools | Git, GitHub, VS Code, MySQL Workbench |

## Architecture

```text
Online-Banking-Management-System/
├── backend/             # Django project and API applications
│   ├── users/
│   ├── accounts/
│   ├── transactions/
│   ├── loans/
│   ├── payments/
│   ├── notifications/
│   ├── administration/
│   └── ...
│
├── frontend/            # React + Vite application
│   ├── src/
│   ├── public/
│   └── package.json
│
└── README.md
```

The exact files and app layout may evolve as the project develops.

## Getting Started

### Prerequisites

Install the following before running the project:

- Python 3.10+ (use the version supported by the backend dependencies).
- Node.js and npm.
- MySQL Server.
- Git.

### 1. Clone the repository

```bash
git clone https://github.com/theakp03/Online-Banking-Management-System.git
cd Online-Banking-Management-System
```

### 2. Configure the database

1. Start your MySQL server.
2. Create a database for the application:

```sql
CREATE DATABASE online_banking;
```

3. Configure the database name, username, password, host, and port in the Django database settings (or the environment variables used by your local configuration).
4. Do not commit database passwords, secret keys, or other credentials to GitHub.

### 3. Set up the Django backend

Open a terminal in the project root:

```bash
cd backend
python -m venv venv
```

Activate the virtual environment.

**Windows PowerShell**
```powershell
.\venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source venv/bin/activate
```

Install backend dependencies:

```bash
pip install -r requirements.txt
```

Apply database migrations and start the development server:

```bash
python manage.py migrate
python manage.py runserver
```

The Django development server normally runs at:

```text
http://127.0.0.1:8000/
```

If the repository does not yet contain a `requirements.txt`, install the backend packages listed in the project's Django settings and dependency setup.

### 4. Set up the React frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Vite will print the local frontend URL in the terminal (commonly `http://localhost:5173/`).

If your frontend uses an environment variable for the API base URL, configure it in the frontend's local environment file according to the variable name expected by the application. Do not commit local environment files containing secrets.

## User Roles

| Role | Typical access |
| --- | --- |
| Customer | Personal account information, transfers, loans, payments, transaction history |
| Banking Staff | Staff workflows, including review of pending account requests |
| Manager | Management-level dashboard and activity views |
| Administrator | System statistics, user management, and role administration |

The backend is responsible for enforcing authorization. Hiding a page or button in the frontend alone is not a security boundary.

## Security Notes

- Keep Django's secret key and database credentials outside source control.
- Use environment-specific settings for development and deployment.
- Keep debug mode disabled in production.
- Configure allowed hosts, CORS, and trusted origins for the deployment environment.
- Use HTTPS in production.
- Never use real customer credentials or financial information while testing.
- Review authorization checks on every protected API endpoint.

## Screenshots

The following screenshots show the main dashboards and workflows available to each user role. All images are stored in the repository's `Documents/` folder.

### Authentication

The application provides dedicated login and registration screens for users to securely access the banking platform and create an account.

<p align="center">
  <img src="Documents/login.png" alt="Online banking login page" width="850">
</p>

<p align="center">
  <img src="Documents/register.png" alt="Online banking user registration page" width="850">
</p>

### Customer Dashboard

Customers can view their account balances, linked accounts, recent transactions, and access common banking services such as transfers, account requests, loan applications, and bill payments.

<p align="center">
  <img src="Documents/Customer1.png" alt="Customer dashboard overview" width="850">
</p>

<p align="center">
  <img src="Documents/Customer2.png" alt="Customer banking services" width="850">
</p>

### Banking Staff Dashboard

Banking staff can monitor account requests and review loan applications, including approving or rejecting pending applications.

<p align="center">
  <img src="Documents/staff1.png" alt="Banking staff dashboard and customer account requests" width="850">
</p>

<p align="center">
  <img src="Documents/staff2.png" alt="Banking staff loan application management" width="850">
</p>

### Manager Dashboard

Managers get an overview of banking operations, account statistics, customer balances, and loan applications, with controls for reviewing pending loans.

<p align="center">
  <img src="Documents/manager1.png" alt="Manager banking overview" width="850">
</p>

<p align="center">
  <img src="Documents/manager2.png" alt="Manager account and loan management" width="850">
</p>

### Administrator Dashboard

Administrators can monitor system-wide statistics and manage registered users and their assigned roles.

<p align="center">
  <img src="Documents/admin1.png" alt="Administrator system overview" width="850">
</p>

<p align="center">
  <img src="Documents/admin2.png" alt="Administrator user and role management" width="850">
</p>

## Future Improvements

- Add automated backend and frontend tests.
- Improve audit logging and transaction traceability.
- Add stronger validation and error handling across API workflows.
- Improve accessibility and responsive behavior.
- Add production deployment documentation and monitoring.

## Contributing

Contributions and suggestions are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`.
3. Commit your changes with a clear message.
4. Push the branch and open a Pull Request.

## Author

**Akash Pandey**

- GitHub: [@theakp03](https://github.com/theakp03)

---

If you find this project useful, consider giving the repository a ⭐.
