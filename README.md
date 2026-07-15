# College Admission Management System (Django)

Production-ready Django 5+ scaffold for a College Admission Management System.

## Quick start (development)
1. (Optional) Create/activate virtual environment.
2. Install deps:
   - `python -m pip install -r requirements.txt`
3. Run migrations:
   - `python manage.py makemigrations`
   - `python manage.py migrate`
4. Create admin user:
   - `python manage.py createsuperuser`
5. Start server:
   - `python manage.py runserver`

## Notes
- Role-based access scaffolding is enabled via Django Groups.
- Student routes should be gated by `ROLE_STUDENT`; admin routes by `ROLE_ADMIN`.

