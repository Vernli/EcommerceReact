# 🛒 E-Commerce Store (React + Django + MySQL + Docker)

The online store is running in a Docker environment and consists of three main components: Frontend (React), Backend (Django), and Database (MySQL).
After a successful launch, users and administrators have access to the following interfaces:

# Application Access

User Interface (Frontend): http://localhost:3000

Admin Interface (Django Admin Panel): http://localhost:8000/admin

# Application Management

To make the application work correctly and to manage it, perform the following operations inside the application container (malpka-app):

## Database Migration: Required to create and update tables (e.g., auth_user) in the database after model changes. Use:
python3 manage.py migrate

## Create Administrator Account: Necessary to gain access to the administrative panel (/admin). Use:
python3 manage.py createsuperuser

# Direct Database Access

It is also possible to connect directly to the MySQL database (port 3306 on localhost) using external tools (e.g., DBeaver). Login credentials:
User: malpka
Password: malpka
Database: malpka
Host: localhost
Port: 3306
