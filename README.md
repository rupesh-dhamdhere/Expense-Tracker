# Expense Tracker

A personal expense tracking web application built with Flask, SQLite, Bootstrap, and Chart.js.

## Features

- User registration and login
- Password hashing
- Add and delete expenses
- Categorize expenses
- View total expenditure
- View category spending with a doughnut chart
- Store expenses securely by user account

## Technologies

- Python 3
- Flask
- SQLite
- Bootstrap 5
- Chart.js

## Setup

1. Install Python 3.

2. Open a terminal in the project folder:

```powershell
cd "C:\Users\Rupesh\Desktop\Mini Project\expense_tracker"
```

3. Install Flask:

```powershell
py -m pip install flask
```

4. Start the application:

```powershell
py app.py
```

5. Open <http://127.0.0.1:5000> in a browser.

## Project Structure

```text
expense_tracker/
├── app.py
├── expenses.db
├── README.md
└── templates/
    ├── base.html
    ├── dashboard.html
    ├── login.html
    └── register.html
```

## Database

The application automatically creates `expenses.db` with `users` and `expenses` tables when it starts.

## Security Note

This project is intended for local development and learning. Before deploying publicly, use environment variables for the Flask secret key, configure a production server, and enable stronger session and database protections.
