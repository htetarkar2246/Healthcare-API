# Healthcare API

A Django REST API for a healthcare platform with custom user authentication, appointment booking, and medical form submission.

## Tech Stack

- Django 5
- Django REST Framework
- Simple JWT authentication
- PostgreSQL
- drf-yasg for Swagger and ReDoc documentation

## Project Structure

```text
.
├── healthcare_api/
│   ├── authapp/          # Custom user authentication
│   ├── core/             # Appointment and medical form APIs
│   ├── healthcare_api/   # Django project settings and URLs
│   └── manage.py
└── requirements.txt
```

## Features

- Custom user model using email as the login identifier
- User registration and login with JWT tokens
- Authenticated CRUD APIs for appointments
- Authenticated CRUD APIs for medical forms
- Swagger and ReDoc API documentation
- Email notifications for appointment confirmation and medical form submission

## Requirements

- Python 3.11+ recommended
- PostgreSQL

## Installation

1. Clone the repository and move into the project directory.
2. Create and activate a virtual environment.
3. Install dependencies.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Environment Variables

Create a `.env` file or export these variables in your shell before starting the server:

```bash
SECRET_KEY=your-django-secret-key
DB_NAME=your-database-name
DB_USER=your-database-user
DB_PASSWORD=your-database-password
DB_HOST=localhost
DB_PORT=5432
EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=your-email-app-password
```

## Run The Project

From the repository root:

```bash
cd healthcare_api
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

The API will usually be available at `http://127.0.0.1:8000/`.

## Main Endpoints

### Authentication

- `POST /api/register`
- `POST /api/login`

### Core APIs

- `GET|POST /api/appointment/`
- `GET|PUT|PATCH|DELETE /api/appointment/<id>/`
- `GET|POST /api/medical_form/`
- `GET|PUT|PATCH|DELETE /api/medical_form/<id>/`

### API Docs

- `GET /swagger/`
- `GET /redoc/`

## Authentication

Protected endpoints use Bearer token authentication.

Example header:

```http
Authorization: Bearer <access_token>
```

## Notes

- The app is configured to use PostgreSQL in `healthcare_api/healthcare_api/settings.py`.
- CORS currently allows `http://localhost:3000`.
- Email sending is configured through Gmail SMTP.
- `DEBUG` is currently set to `False` in settings.
