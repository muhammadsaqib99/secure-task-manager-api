# Secure Task Manager API

## Features
- JWT Authentication
- User-based task management
- CRUD operations
- Object-level permissions

## Tech Stack
- Django
- Django REST Framework
- Simple JWT

## API Endpoints

### Auth
POST /api/token/
POST /api/token/refresh/

### Tasks
GET /api/tasks/
POST /api/tasks/
GET /api/tasks/{id}/
PUT /api/tasks/{id}/
DELETE /api/tasks/{id}/

## How to Run

1. Clone repo
2. Create virtual environment
3. Install requirements
4. Run server

## Advanced Features

- Filtering: /api/tasks/?is_completed=true
- Search: /api/tasks/?search=keyword
- Pagination: /api/tasks/?page=2