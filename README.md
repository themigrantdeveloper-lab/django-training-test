# django-training-test

A Python and Django web application developed as a hands-on engineering exercise during Whitebridge training.

## Key Features
- **Django MVT Architecture:** Implements Django models, views, URL routing, and templates.
- **Database & Admin Integration:** Configured with Django ORM and built-in administrative interface workflows.
- **Modular App Structure:** Organized around standard Django project and application conventions for maintainability and testing.

## Tech Stack
- **Language:** Python 3
- **Framework:** Django
- **Database:** SQLite (default local development database)

## Getting Started

### Prerequisites
- [Python 3.x](https://www.python.org/) and `pip`

### Setup & Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/themigrantdeveloper-lab/django-training-test.git
   cd django-training-test
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install Django (and any `requirements.txt` dependencies if present):
   ```bash
   pip install django
   # Or: pip install -r requirements.txt
   ```

4. Apply database migrations:
   ```bash
   python manage.py migrate
   ```

5. Start the development server:
   ```bash
   python manage.py runserver
   ```

6. Open `http://127.0.0.1:8000/` in your browser to view the application.
