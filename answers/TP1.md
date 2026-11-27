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

## Exercise 4

`/hello/Tasnime` shows **Hello Tasnime!**

**Question 3.** `/hello/a/b` answers **404**. The parameter `{name}` matches exactly one URL
segment: it accepts any characters except `/`. `/hello/a/b` has two segments after `hello`,
so it matches neither `/hello` nor `/hello/{name}`, and no other route exists for it.

## Exercise 5

**Question 4.** For `/hello/<marquee>Bob` the page literally shows the text
**Hello &lt;marquee&gt;Bob!** – the tag is displayed, it is not interpreted (no scrolling text).
In the HTML source the title is `<h1>Hello &lt;marquee&gt;Bob!</h1>`.
`{{ }}` does not just print a value: it passes it through `htmlspecialchars()`, which turns
`<`, `>`, `&`, `"` into HTML entities. This protects the page against **XSS** (cross-site
scripting): a user cannot inject HTML or `<script>` tags through the data shown on the page.
(`{!! !!}` would print the raw HTML, and must only be used with trusted content.)

## Exercise 7

Output of `php artisan db:table tickets`:

```

 main.tickets .. 
 Columns .. 7 

 Column .. Type 
 id integer, autoincrement .. integer 
 name varchar .. varchar 
 topic varchar .. varchar 
 description text, nullable .. text 
 status varchar .. 'waiting' varchar 
 created_at datetime, nullable .. datetime 
 updated_at datetime, nullable .. datetime 

 Index .. 
 primary id .. primary 
```

**Question 5.** The table has **7 columns**: `id`, `name`, `topic`, `description`, `status`,
`created_at`, `updated_at`.
I did not write `created_at` and `updated_at` myself: they are created by the line
`$table->timestamps();`. (Strictly, `id` is not written by hand either: `$table->id();` creates an
auto-increment primary key column named `id`.) Eloquent fills the two timestamps automatically
when a row is created or updated.

## Exercise 8

**Question 6.** First line of the error:

```
Illuminate\Database\Eloquent\MassAssignmentException Add [name] to fillable property to allow mass assignment on [App\Models\Ticket].
```

After adding `$fillable` and restarting tinker, the three tickets are created and
`Ticket::count()` answers `3`.

## Exercise 9

**Question 7.** My ticket (Tasnime) has number **4**, it is the last one in the list.
The controller sorts the tickets with `orderBy('created_at')` (oldest first), and my ticket was
created after Lina, Omar and Sara. The number itself is not stored in the database: it is
`$loop->iteration`, the position of the ticket in the `@forelse` loop (1, 2, 3, 4…).

## Bonus

- Route `GET /tickets/{ticket}` → `TicketController@show(Ticket $ticket)` → view `tickets/show.blade.php`
  (name, topic, description, and `created_at->diffForHumans()`, e.g. "Asked 2 minutes ago").
- Each name in the list is now a link to `/tickets/{id}`.
- `/tickets/999` answers **404 Not Found**: because the parameter is type-hinted `Ticket $ticket`,
  Laravel (route model binding) runs `Ticket::findOrFail(999)` itself; no row has id 999, so a
  `ModelNotFoundException` is thrown and turned into a 404.

## Final questions

**1. Path of a request to `/tickets`.**
`public/index.php` (front controller, boots Laravel via `bootstrap/app.php`) → `routes/web.php`
(the router finds `Route::get('/tickets', …)`) → `app/Http/Controllers/TicketController.php`
(`index()`) → `app/Models/Ticket.php` (Eloquent query `Ticket::orderBy('created_at')->get()`) →
`database/database.sqlite` (table `tickets`) → back to the controller, which returns
`view('tickets.index', …)` → `resources/views/tickets/index.blade.php`, which `@extends`
`resources/views/layouts/app.blade.php` → the HTML is sent back to the browser.

**2. What is a migration for?** A migration is a PHP file that describes a change to the
database structure (create a table, add a column…), with `up()` to apply it and `down()` to undo
it. It is better than a table created by hand because the structure is written in code and saved
in Git: every developer (and the production server) gets exactly the same tables with one command
(`php artisan migrate`), changes are applied in order and can be rolled back, and nothing depends
on someone remembering which clicks they did in a database tool.

**3. Why did `Ticket::create(...)` fail before `$fillable`?** `create()` uses *mass assignment*
(it fills the model from an array). To protect against users sending extra fields (for example
`status` or `is_admin` in a form), Eloquent refuses mass assignment unless the model lists the
allowed attributes in `$fillable`. Without that list, Laravel threw a `MassAssignmentException`
("Add [name] to fillable property…"). Once `name`, `topic` and `description` were listed, it
worked.
