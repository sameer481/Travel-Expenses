# ✈️ Travel Expenses Management System

## 📌 Project Overview

The **Travel Expenses Management System** is a Django-based web application designed to help users organize trips and track their travel expenses efficiently.

The application allows users to register, log in, create trips, add expenses, manage expense categories, and calculate the total amount spent on each trip.

It replaces traditional manual expense tracking with a centralized web-based system backed by a relational database.

## 🎯 Problem Statement

Managing travel expenses manually can lead to:
- Difficulty tracking multiple trips.
- Errors in calculating total expenses.
- Poor organization of expense records.
- Time-consuming expense management.
- Difficulty maintaining historical travel records.

## 💡 Proposed Solution

This project provides a simple web application that allows users to:
- Manage their travel information in one place.
- Record expenses under different categories.
- Track spending for individual trips.
- Calculate total trip expenses automatically.
- Manage their accounts securely through authentication.

## 🚀 Key Features

### 1. User Authentication
- User registration.
- User login and logout.
- Authentication-based access.
- Admin and staff access controls.

### 2. Trip Management
- Create new trips.
- Enter trip names and travel dates.
- View trips associated with the logged-in user.
- Mark trips as completed.

### 3. Expense Management
- Add expenses to specific trips.
- Enter expense dates, amounts, and descriptions.
- Associate expenses with categories.
- View expenses for individual trips.
- Automatically calculate total trip expenditure.

### 4. Category Management
- Create expense categories.
- Organize expenses based on categories.
- Select categories while adding expenses.

### 5. Database Management
- Store trip information.
- Maintain expense records.
- Establish relationships between trips, categories, and expenses.
- Perform CRUD operations using Django ORM.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Django | Web application framework |
| SQLite | Relational database |
| HTML | Web page structure |
| CSS | Styling and presentation |
| Django ORM | Database operations |
| Git & GitHub | Version control and project hosting |

## 🏗️ Project Architecture

This project follows Django's **Model-View-Template (MVT)** architecture.

### 1. Model
Responsible for database structure and data management.

Main models:
- **Trip:** Stores trip name, start date, end date, user, and status.
- **Category:** Stores expense category information.
- **Expense:** Stores expense date, amount, description, trip, and category.

### 2. View
Responsible for application logic and processing user requests.

Important views include:
- `home()`
- `admin_view()`
- `login_view()`
- `logout_view()`
- `register()`
- `trip_list()`
- `add_trip()`
- `add_expense()`
- `add_category()`
- `expense_list()`
- `finish_trip()`

### 3. Template
Responsible for displaying the application's user interface using HTML and Django Template Language.

## 📂 Project Structure

```text
Travel-Expenses/
│
├── application/
│   ├── migrations/
│   ├── templates/
│   ├── static/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   └── admin.py
│
├── travel_expenses/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── db.sqlite3
├── manage.py
└── README.md
```

*Note: This is a logical project structure. Some files or subfolders may differ in your actual repository.*

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### Step 1: Clone the Repository

```bash
git clone https://github.com/sameer481/Travel-Expenses.git
```

### Step 2: Navigate to the Project Folder

```bash
cd Travel-Expenses
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 4: Activate the Virtual Environment

For Windows:

```bash
venv\Scripts\activate
```

### Step 5: Install Django

```bash
pip install django
```

If your project has a `requirements.txt` file, install its dependencies using:

```bash
pip install -r requirements.txt
```

### Step 6: Apply Database Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### Step 7: Run the Development Server

```bash
python manage.py runserver
```

### Step 8: Open the Application

Visit the following URL in your browser:

```text
http://127.0.0.1:8000/
```

## 🗄️ Database Design

The application uses SQLite as its database.

The primary entities are:

**Trip**
- Trip ID
- User
- Trip Name
- Start Date
- End Date
- Status

**Category**
- Category ID
- Category Name

**Expense**
- Expense ID
- Trip
- Category
- Expense Date
- Amount
- Description

### Database Relationships

- One user can create multiple trips.
- One trip can contain multiple expenses.
- One category can be associated with multiple expenses.
- Each expense belongs to a particular trip and category.

## 🔄 Application Workflow

1. User opens the application.
2. User registers or logs into an account.
3. User creates a new trip.
4. User enters trip details and travel dates.
5. User adds expense categories.
6. User records expenses under the selected trip.
7. The application stores the information in the database.
8. User views the expenses associated with a trip.
9. The application calculates the total expenditure.
10. User can mark the trip as completed.

## 🔑 Important Django Concepts Used

- Django project and application structure.
- Model-View-Template architecture.
- Django models and ORM.
- Database relationships and foreign keys.
- URL routing.
- HTTP requests and responses.
- User authentication.
- Form handling.
- CRUD operations.
- Django template rendering.
- Database migrations.

## 🔮 Future Enhancements

The following features can improve the project in future versions:

1. **Receipt Upload:** Allow users to upload and store expense receipts.
2. **Expense Analytics:** Display charts and reports for spending patterns.
3. **Budget Management:** Allow users to set budgets for individual trips.
4. **PDF Reports:** Generate downloadable expense reports.
5. **Mobile-Friendly Interface:** Improve accessibility on smartphones.
6. **AI-Based Expense Categorization:** Automatically identify expense categories from receipt information.
7. **Notifications:** Notify users about budget limits and trip updates.
8. **Advanced Database:** Support MySQL or PostgreSQL for larger deployments.

## 👨‍💻 My Learning Outcomes

Through this project, I gained practical exposure to:

- Developing backend applications using Python and Django.
- Understanding Django's MVT architecture.
- Creating models and managing relational data.
- Implementing user authentication.
- Performing database CRUD operations.
- Handling application requests through Django views.
- Connecting frontend templates with backend logic.
- Understanding how a full-stack web application works.

## 👤 Author

**Sameer Mohammed**

- GitHub: https://github.com/sameer481
- Project Repository: https://github.com/sameer481/Travel-Expenses

---

⭐ If you find this project useful, feel free to explore the repository and provide feedback.
