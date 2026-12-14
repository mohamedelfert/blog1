# Blog1 (News & Comments API)

An early **Laravel 5.5** learning project built around news items and comments, experimenting with custom middleware, manual authentication, a separate admin guard, and a token-authenticated API.

## What's included

- **News endpoints** — list news, insert a news item, and delete by numeric ID, all behind a custom `news` middleware.
- **Manual user login** — hand-written login form handling (`/manual/login`) alongside Laravel's built-in auth scaffolding.
- **Separate admin guard** — `webAdmin` guard with its own login/logout routes and a protected admin area (`admin/path`).
- **API** — token-authenticated (`auth:api`) endpoints to list all news, fetch a news item with its comments, and add a comment, plus an API login endpoint.
- **Queue tables** — jobs and failed-jobs migrations included.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | PHP 7.0+, Laravel 5.5 |
| Frontend | Blade, Bootstrap 3 (Sass), Vue 2, Laravel Mix 1 |
| Database | MySQL (via Eloquent migrations) |

## Data model

Users, admins, news, and comments, plus password resets and queue tables.

## Getting started

### Requirements

- PHP 7.0 or higher
- Composer
- MySQL
- Node.js and npm

### Installation

```bash
git clone https://github.com/mohamedelfert/blog1.git
cd blog1

composer install
cp .env.example .env
php artisan key:generate
```

Set your database credentials in `.env`, then run:

```bash
php artisan migrate
npm install
npm run dev
php artisan serve
```

## Testing

```bash
vendor/bin/phpunit
```
