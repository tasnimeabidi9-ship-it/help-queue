# TP 1 – Answers

## Exercise 1

**Question 1.** `.env` and `vendor/` are listed in `.gitignore`, so Git never tracks them.
- `.env` holds the configuration of *this* machine, including secrets (`APP_KEY`, database
  passwords, API keys). It must never be published; each developer creates their own from
  `.env.example`.
- `vendor/` only contains the packages downloaded by Composer. It is large and can be rebuilt
  at any time with `composer install` from `composer.json` / `composer.lock`, so there is no
  reason to store it in Git.

## Exercise 2

| File | Information |
|------|-------------|
| `routes/web.php` | `Route::get('/', function () { return view('welcome'); });` – the line is `return view('welcome');` inside the `/` route |
| `.env` | `DB_CONNECTION=sqlite` |
| `database/migrations/` | 3 migrations (`create_users_table`, `create_cache_table`, `create_jobs_table`) |
| `app/Models/User.php` | `#[Fillable(['name', 'email', 'password'])]` → `name`, `email`, `password` |

## Exercise 3

**Question 2.** `/helo` answers **404 Not Found**. Laravel compares the URL with every route
declared in `routes/web.php`; no route matches `/helo` (only `/` and `/hello` exist), so the
router throws a `NotFoundHttpException`, which is rendered as a 404 page.
