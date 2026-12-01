English | [العربية](README.ar.md)

# Roqya

A REST API (backend only) for a Roqya sessions platform. Users sign up and find sessions; therapists publish their sessions ("conclaves") with a date, time, duration and price; an admin reviews therapists' documents and sets each account's type.

## Features

- Sign up and sign in with phone/email and password, plus Google and Facebook sign-in (Laravel Socialite).
- Profile: view and edit, change password, upload or delete a profile image (default avatar via laravolt/avatar).
- Therapists: create, edit and delete their sessions (name, image, date, time, duration, price, notes), list their own sessions, and search sessions by name or therapist.
- Documents: a therapist uploads a CV file for review; the admin lists the documents.
- Admin: separate login, list users, and change a user's status (therapist or user). Admins cannot change their own status.
- Ratings table for rating a session (rating + comment).

## Tech stack

- **Stack:** Laravel 10 · PHP 8.1 · Laravel Sanctum · Laravel Socialite · laravolt/avatar · MySQL
- **Pattern:** MVC, API only (controllers return JSON)
- **Main tables:** `users`, `documents`, `conclaves`, `ratings`, `personal_access_tokens`

## Run locally

Requirements: PHP, Composer, MySQL.

```bash
composer install
cp .env.example .env
php artisan key:generate
```

Create a MySQL database and put its name and login in the `DB_*` keys of `.env`, then:

```bash
php artisan migrate
php artisan serve
```

For Google/Facebook sign-in, set `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `FACEBOOK_CLIENT_ID` and `FACEBOOK_CLIENT_SECRET` in `.env` (read by `config/services.php`).

Then open http://127.0.0.1:8000.
