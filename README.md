# Secure Task Manager API 🔐

A secure and scalable REST API built using Django and Django REST Framework with JWT authentication. This project allows users to register, authenticate, and manage their own tasks with full CRUD operations.

---

## 🚀 Features

- JWT Authentication (Login / Refresh / Logout)
- User-based task isolation (each user sees only their own tasks)
- Create, Read, Update, Delete (CRUD) operations
- Filtering tasks by completion status
- Search tasks by title and description
- Pagination for optimized data handling
- Object-level permissions (secure access control)

---

## 🛠️ Tech Stack

- Python
- Django
- Django REST Framework
- Simple JWT
- SQLite (default database)

---

## 🔐 Authentication

This API uses JWT (JSON Web Token) authentication.

### Example Header:
Authorization: Bearer <access_token>

---

## 📌 API Endpoints

### Authentication
POST /api/token/
POST /api/token/refresh/

### Tasks
GET /api/tasks/
POST /api/tasks/
GET /api/tasks/{id}/
PUT /api/tasks/{id}/
DELETE /api/tasks/{id}/

### Advanced Features
- Filtering: /api/tasks/?is_completed=true  
- Search: /api/tasks/?search=keyword  
- Pagination: /api/tasks/?page=2  

---

## 📦 Setup Instructions

1. Clone repository  
2. Create virtual environment  
3. Install dependencies: pip install -r requirements.txt  
4. Run migrations  
5. Start server: python manage.py runserver  

---

## 🎯 Purpose

This project was built to practice:
- REST API development
- JWT authentication
- Django permissions system
- Real-world backend architecture

---

## 📌 Author

Backend Practice Project (Django REST Framework)
