# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**MediCare Hospital** — a Django 6.0.4 hospital landing page (Python 3.13). Single-page site with sections for services, doctors, and appointment booking.

## Commands

All commands must be run from inside `projecthospital/` (the Django project root where `manage.py` lives):

```bash
cd projecthospital

# Run development server
python manage.py runserver

# Apply migrations
python manage.py migrate

# Create migrations after model changes
python manage.py makemigrations

# Run all tests
python manage.py test

# Run tests for the home app only
python manage.py test home

# Open Django shell
python manage.py shell

# Create superuser (for /admin access)
python manage.py createsuperuser
```

## Architecture

The repo has two nested directories with the same name:

```
MpProject/
└── projecthospital/        ← Django project root (run manage.py from here)
    ├── manage.py
    ├── db.sqlite3
    ├── home/               ← the only Django app
    │   ├── views.py        ← single view: home()
    │   ├── urls.py         ← routes '' → home view
    │   └── templates/home/index.html  ← entire frontend (self-contained HTML/CSS)
    └── projecthospital/    ← Django settings package
        ├── settings.py
        └── urls.py         ← mounts home.urls at '' and admin at 'admin/'
```

**Key architectural notes:**

- The `home` app is **not listed in `INSTALLED_APPS`**. Templates are found via an explicit `DIRS` entry in `settings.py` (`BASE_DIR / 'home' / 'templates'`), not via `APP_DIRS` auto-discovery. If you register `home` in `INSTALLED_APPS`, the explicit `DIRS` entry becomes redundant but harmless.
- All frontend (HTML, CSS, inline JS) lives in a single file: `home/templates/home/index.html`. There are no separate static files yet; styles are in a `<style>` block.
- The appointment form (`onsubmit="return false;"`) has no backend handler — form submissions are currently no-ops.
- `home/models.py` is empty; no database models exist yet.
- Database is SQLite (`db.sqlite3` in the project root). No migrations exist for the `home` app yet.
