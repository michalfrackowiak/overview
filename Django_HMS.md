# Django Hotel Management System

A server-rendered hotel booking and management application built with Django. It provides room and room-category administration, date-based availability and booking flows, user accounts, and a room REST API.

## Capabilities

- Manage rooms and room categories through Django's administration site.
- Collect check-in, check-out, and room-category preferences and calculate a booking charge.
- Track bookings and their payment status; staff can view all bookings while other users see their own booking list.
- Support email-based accounts through django-allauth and a custom email-address user model.
- Expose rooms through Django REST Framework at `/rooms/`.
- Provide a Stripe Checkout payment flow and a SendGrid booking-email integration.

## Project structure

- `HMS/` — Django project settings and root URL configuration.
- `hotel/` — room, category, booking, and guest models; booking views, forms, templates, and API.
- `users/` — custom user and profile models.
- `templates/`, `static/` — server-rendered pages and frontend assets.
- `requirements.txt` — pinned Python dependencies.

The application uses SQLite when `DEBUG=True`. With `DEBUG=False`, database configuration is read from `DATABASE_URL`. The repository includes database migrations.

## Getting started

Use a Python version compatible with the pinned dependencies (including Django 3.0.8).

1. Clone the repository and enter its directory:

   ```bash
   git clone https://github.com/michalfrackowiak/Django_HMS.git
   cd Django_HMS
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   # macOS/Linux
   source .venv/bin/activate
   # Windows PowerShell
   .\.venv\Scripts\Activate.ps1
   ```

3. Install dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Set the required development environment variables. `SECRET_KEY` is required; set `DEBUG=True` to use the local SQLite database. For example:

   ```bash
   # macOS/Linux
   export SECRET_KEY="replace-with-a-local-secret"
   export DEBUG=True
   ```

   In Windows PowerShell:

   ```powershell
   $env:SECRET_KEY = "replace-with-a-local-secret"
   $env:DEBUG = "True"
   ```

5. Apply migrations, create an administrator, and start the development server:

   ```bash
   python manage.py migrate
   python manage.py createsuperuser
   python manage.py runserver
   ```

   The site is available at <http://127.0.0.1:8000/>. Sign in to the administration site at <http://127.0.0.1:8000/admin/> and create room categories and rooms before trying the booking flow.

## Main routes

| Path | Purpose |
| --- | --- |
| `/` | Booking search form |
| `/booking_list/` | Current user's bookings, or all bookings for staff |
| `/room/<category>` | Room-category details and availability |
| `/checkout/` | Checkout flow |
| `/accounts/` | django-allauth account pages |
| `/admin/` | Django administration |
| `/rooms/` | Django REST Framework room endpoint |

## Configuration and operational notes

- When running with `DEBUG=False`, provide a valid `DATABASE_URL` and configure `ALLOWED_HOSTS` and other production security settings before deployment.
- The booking email integration reads the SendGrid API key from `SG_KEY`.
- The Stripe integration currently has a test key embedded in `hotel/views.py` rather than reading it from environment configuration. Replace and rotate that key, and review the payment configuration, before using checkout beyond local development. Do not use the current setup for live payments.
- The repository's dependency pins are from an older Django release; plan a compatibility and security upgrade before deploying publicly.

## Tests

Run the Django test runner with:

```bash
python manage.py test
```

The checked-in `hotel/tests.py` currently contains no test cases.

## Technology Stack

- **Language:** Python
- **Framework:** Django 3.x (MVT), Django REST Framework, django-allauth (authentication)
- **Database:** PostgreSQL (psycopg2), dj-database-url, django-environ
- **Payments & email:** Stripe, SendGrid
- **Deployment:** Gunicorn, Whitenoise, django-heroku (Procfile), PyLint/autopep8/isort for code quality
