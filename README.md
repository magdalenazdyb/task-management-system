# Full-Stack Task Management Application

A decoupled, API-driven task management system built using **Python (Django)** for the backend API, **Vanilla JavaScript (Fetch API)** for the dynamic frontend, and **MySQL** for relational database management.

This project is developed as part of the professional development portfolio for the FdSc Computing programme at the Elizabeth School of London.

---

## Key Features

- **Secure User Authentication:** Session-based user registration, secure login, and logout functionalities managed by Django Auth.
- **Dynamic CRUD Operations:** Create, Read, Update (toggle completion status), and Delete tasks seamlessly in real-time without reloading the page.
- **Categorization:** Organize tasks under different categories (e.g., General, Work, Personal).
- **Asynchronous Communication:** The frontend communicates with the backend asynchronously using the browser's native **Fetch API** with JSON payload.
- **Responsive UI:** Clean, minimalist, and responsive user dashboard designed with custom CSS.

---

##  Tech Stack

- **Backend:** Django 4.2 LTS (Python)
- **Frontend:** HTML5, CSS3, Vanilla JavaScript (Fetch API / DOM Manipulation)
- **Database:** MySQL (Xamp)
- **Version Control:** Git & GitHub

---

##  Installation & Local Setup

Follow these steps to set up and run the project locally on your machine:

### 1. Prerequisites
Ensure you have the following installed:
- [Python 3.8+](https://www.python.org/downloads/)
- [XAMPP](https://www.apachefriends.org/) (for MySQL Server)
- Git

### 2. Clone the Repository
https://github.com/magdalenazdyb/task-management-system.git


3. Create and Activate Virtual Environment

# Create Virtual Environment
python -m venv venv

# Activate on Windows
.\venv\Scripts\activate
4. Install Dependencies
pip install django mysqlclient
5. Database Configuration
Open XAMPP Control Panel and start Apache and MySQL.
Go to http://localhost/phpmyadmin/ and create a database named task_db.
Verify your database connection settings in core/settings.py:
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'task_db',
        'USER': 'root',
        'PASSWORD': '',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}
6. Run Database Migrations
Create the necessary relational tables in your MySQL database:
python manage.py makemigrations
python manage.py migrate
7. Create Superuser (Admin Account)
To create an administrator account for logging into the dashboard:
python manage.py createsuperuser
8. Start the Development Server
python manage.py runserver
Open your browser and navigate to http://127.0.0.1:8000/ to test the application!
📁 Project Structure


├── core/                # Django project settings and URLs
├── tasks/               # Core application logic
│   ├── templates/       # HTML Frontend templates
│   │   ├── registration/# Login template
│   │   └── tasks/       # Dashboard template (index.html)
│   ├── models.py        # Database models (Task schema)
│   ├── views.py         # RESTful JSON API Views
│   └── urls.py          # App URLs and API endpoints
├── manage.py            # Django command-line utility
└── .gitignore           # Ignores venv/ and local caches
