# IT0049 TFA8 Cayabyab

Laravel 12 POS account manager refactored with resource controllers and Laravel Breeze authentication for IT0049 TFA8.

## Features

- `Route::resource('customers', CustomerController::class)` and `Route::resource('users', UserController::class)`
- Conventional resource controller methods: index, create, store, show, edit, update, destroy
- Laravel Breeze login, registration, password reset, and logout scaffolding
- `auth` middleware protecting customer and user management resources
- SQLite migrations and seeded customer/user records

## Requirements

- PHP 8.2 or newer
- Composer

## Setup

1. Clone or download this repository.
2. Run `composer install`.
3. Copy `.env.example` to `.env` if needed.
4. Run `npm install` and `npm run build`.
5. Start the application with `php artisan serve`.
6. Open `http://127.0.0.1:8000/`.

Run `php artisan migrate:fresh --seed` to create the database and demo data. Register a user or use the seeded account `inafrancinecayabyab@gmail.com` with password `password123`.
