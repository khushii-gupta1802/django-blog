# Django Blog Project

A modern, feature-rich blogging platform built with Django, designed to demonstrate real-world web application development practices. This project covers authentication, role-based access control, content management, dashboards, media handling, and deployment.

---

## 📌 Overview

This Django Blog Project is a complete blogging system developed using industry-standard Django practices. It provides a scalable architecture suitable for learning, portfolio projects, and production-ready applications.
The application supports multiple user roles, content management, comment moderation, search functionality, and administrative dashboards, making it an excellent example of a full-stack Django application.

---

## 🚀 Features

### User Management

* User Registration & Authentication
* Login & Logout Functionality
* Role-Based Access Control
* Django Groups & Permissions Integration

### Blog Management

* Create, Read, Update, and Delete (CRUD) Operations
* Category Management
* Automatic Unique Slug Generation
* Featured and Recent Posts

### Comment System

* Authenticated User Comments
* Post-wise Comment Management

### Dashboards

* Admin Dashboard
* Manager Dashboard
* Editor Dashboard
* Author Access Controls
* Statistics and Content Summaries

### Search & Navigation

* Blog Search Functionality
* Pagination Support
* Search Query Retention

### Media & Static Files

* Image Upload Support
* Media File Management
* Static File Configuration

### Security & Permissions

* Custom Permission Checks
* Role-Based View Restrictions
* Group-Based Access Management

### Deployment

* Production Deployment Ready
* PythonAnywhere Deployment Support
* Deployment Checklist Included

---

## 🛠️ Technologies Used

* Python 3.10+
* Django 4.x+
* HTML5
* CSS3
* Bootstrap
* SQLite (Development)
* PostgreSQL / MySQL (Production)

---

## 📂 Project Structure

```text
Blog/
│
├── blog_main/
├── blogs
├── assignments/
├── dashboards/
├── templates/
├── .gitignore
├── db.sqlite3
├── media/
├── requirements.txt
├── manage.py
└── README.md
```

---

## 📚 Learning Outcomes

This project demonstrates:

* Django Project Architecture
* Django Models & Relationships
* Forms and Form Validation
* Authentication & Authorization
* Django Admin Customization
* CRUD Operations
* File Upload Handling
* Search & Pagination
* Role-Based Access Control
* Production Deployment

---

## ⚙️ Installation

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Virtual Environment

#### Windows

```bash
venv\Scripts\activate
```

#### Linux / macOS

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Apply Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### Create Superuser

```bash
python manage.py createsuperuser
```

### Run Development Server

```bash
python manage.py runserver
```

Open your browser and visit:

```text
http://127.0.0.1:8000/
```

---

## 👥 User Roles

| Role    | Permissions                 |
| ------- | --------------------------- |
| Admin   | Full System Access          |
| Manager | Manage Content & Users      |
| Editor  | Edit and Manage Posts       |
| Author  | Create and Manage Own Posts |

---

## 🔒 Permission System

The application uses:

* Django Authentication System
* Django Groups
* Django Permissions
* Custom Decorators
* Role-Based View Restrictions

---

## 🖼️ Media Configuration

The project supports:

* Blog Featured Images
* User Uploaded Media
* Media Storage Configuration
* Static Asset Management

---

## 🚀 Deployment

This project can be deployed on:

* PythonAnywhere
* VPS Servers
* AWS EC2
* DigitalOcean
* Render
* Railway

Before deployment:

* Set `DEBUG = False`
* Configure `ALLOWED_HOSTS`
* Configure Database Settings
* Configure Static and Media Files
* Set Secret Key via Environment Variables

---

## 📋 Requirements

* asgiref==3.11.1
* crispy-bootstrap4==2026.2
* Django==5.2.13
* django-crispy-forms==2.6
* packaging==26.2
* pillow==12.2.0
* sqlparse==0.5.5
* typing_extensions==4.15.0
* tzdata==2026.2
* python_verison<"3.10.11"
---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push the branch
5. Open a Pull Request

---

## 📄 License

This project is intended for educational and learning purposes. Feel free to modify and extend it according to your needs.

---
