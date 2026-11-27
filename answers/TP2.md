# TP 2 – Answers

## Exercise 1

After `php artisan migrate:fresh --seed` the `/tickets` page shows 8 tickets.

**Question 1.** No, the names are different each time.
- 1st run: Luz, Aurore, Jany, Aniya, Clay, Rosemarie, Jesse, Astrid
- 2nd run: Giovanny, Carolyne, Tyree, Antoinette, Astrid, Bill, Stanton, Jada

`migrate:fresh` drops every table and recreates them, then the seeder calls
`Ticket::factory(8)->create()`. The factory uses Faker (`fake()->firstName()`,
`fake()->sentence()`, `randomElement(...)`), which generates **random** values on every run.
(To always get the same data we could fix the seed with `fake()->seed(1234)`.)

## Exercise 2

**Question 2.** `/tickets/999` answers **404 Not Found**.
Nobody wrote a query in `show()`: it is **route model binding**. Because the route parameter
`{ticket}` has the same name as the controller argument `Ticket $ticket` and is type-hinted with the
model, Laravel's router (the `SubstituteBindings` middleware) looks the ticket up itself, like
`Ticket::where('id', 999)->firstOrFail()`. No ticket has id 999, so a `ModelNotFoundException`
is thrown and turned into a 404 page before `show()` is even called.

## Exercise 3

**Question 3.** `/tickets/create` answers **404 Not Found**.
Routes are checked from top to bottom and the first one that matches wins. The `create` route was
declared *after* `/tickets/{ticket}`, and `{ticket}` matches any single segment – including the
word `create`. So Laravel called `show()` with `{ticket} = "create"`, route model binding searched
for a ticket whose id is `"create"`, found none, and answered 404. The `create` route was never
reached. After moving it above `{ticket}`, the page is found (and then complains that
`tickets.store` is not defined yet, as expected).

## Exercise 4

After submitting the form I am redirected to `/tickets`, the green message
"You are in the queue!" appears once (it is a *flash* message stored in the session for one
request only) and my ticket is the last one in the list.

**Question 4.** Without `@csrf` the submission answers **419 Page Expired**.
`@csrf` adds a hidden field `_token` containing a secret token tied to my session. Laravel's
`VerifyCsrfToken` middleware refuses every POST/PUT/PATCH/DELETE request whose token is missing or
wrong. It protects against **CSRF (Cross-Site Request Forgery)**: another website cannot make my
browser submit a form to our application (using my cookies/session) because it cannot know my
token.

## Exercise 5

| Try | Messages shown |
|-----|----------------|
| 1. empty form | "The name field is required." and "The topic field is required." (description is `nullable`, so no message) |
| 2. name filled, no topic | "The topic field is required." |
| 3. option changed to `Cooking` | "The selected topic is invalid." |

**Question 5.** The name I had typed ("Tasnime") is still in the field. When validation fails,
Laravel redirects back to the form and *flashes* the old input to the session. In the view,
`value="{{ old('name') }}"` puts it back in the input (and `@selected(old('topic') === $topic)` /
`{{ old('description') }}` do the same for the other fields).

**Question 6.** Everything in the browser is under the user's control: the HTML can be edited
with the developer tools, and a request can be sent without any form at all (curl, Postman, a
script). The `<select>` only limits what an honest user sees; it guarantees nothing. Only the
server can be trusted, so the rule `Rule::in(Ticket::TOPICS)` checks the value on the server and
refuses `Cooking`. Client-side checks are only for comfort; server-side validation is for
security and data integrity.

## Exercise 6

**Question 7.** The delete form contains two hidden fields:

```html
<input type="hidden" name="_token" value="…(random token)…" autocomplete="off">
<input type="hidden" name="_method" value="DELETE">
```

- `_token` (from `@csrf`): the CSRF token of my session, checked by Laravel to make sure the
  request really comes from a page of our site (protection against CSRF).
- `_method` = `DELETE` (from `@method('DELETE')`): HTML forms can only send GET or POST, so the
  form is sent as POST and Laravel reads `_method` to treat it as a **DELETE** request
  (*method spoofing*). That is how it matches `Route::delete('/tickets/{ticket}', …)`.

## Exercise 7

`php artisan route:list --path=tickets` **before** (five separate routes):

```

 GET|HEAD tickets .. tickets.index › TicketController@index
 POST tickets .. tickets.store › TicketController@store
 GET|HEAD tickets/create .. tickets.create › TicketController@create
 GET|HEAD tickets/{ticket} .. tickets.show › TicketController@show
 DELETE tickets/{ticket} .. tickets.destroy › TicketController@destroy

 Showing [5] routes
```

**After** `Route::resource('tickets', TicketController::class)->only([...])`:

```

 GET|HEAD tickets .. tickets.index › TicketController@index
 POST tickets .. tickets.store › TicketController@store
 GET|HEAD tickets/create .. tickets.create › TicketController@create
 GET|HEAD tickets/{ticket} .. tickets.show › TicketController@show
 DELETE tickets/{ticket} .. tickets.destroy › TicketController@destroy

 Showing [5] routes
```

**Question 8.** The result is the same: the same 5 routes, with the same HTTP methods, URLs, names
(`tickets.index`, `tickets.create`, `tickets.store`, `tickets.show`, `tickets.destroy`) and
controller methods. Only the way they are written changed: one line instead of five. (`create`
is automatically placed before `{ticket}`, so the order problem of exercise 3 cannot happen.)
`Route::resource` works without any other change because our controller already follows
Laravel's **resource conventions**: the methods are named `index`, `create`, `store`, `show`,
`destroy`, the URLs are `/tickets` and `/tickets/{ticket}`, and the route names are
`tickets.<method>`. The parameter is called `{ticket}` (singular of `tickets`), which still matches
the `Ticket $ticket` argument, so route model binding keeps working.

## Bonus

`/tickets?topic=Git` now shows only the Git tickets. In `index(Request $request)`,
`$request->query('topic')` reads the value; if it is one of `Ticket::TOPICS` the query gets
`->where('topic', $topic)` (with `when()`, so `/tickets` without a filter still shows everything,
and an unknown topic is ignored). Above the list there is one link per topic
(`route('tickets.index', ['topic' => $topic])` → `/tickets?topic=Git`) and an "All" link.

## Final questions

**1. Why did `/tickets/create` answer 404 before its route was moved?** Laravel tests routes from
top to bottom. `/tickets/{ticket}` was first and its parameter matches any segment, so `create`
was taken as a ticket id. Route model binding looked for the ticket `create`, found nothing and
answered 404. A fixed URL like `/tickets/create` must be declared before a route with a parameter
at the same position (`Route::resource` does this automatically).

**2. What does `@csrf` protect against, and which error do you get without it?** It protects
against Cross-Site Request Forgery: a malicious site making the user's browser send a request
(POST, DELETE…) to our application with the user's session. `@csrf` adds a hidden `_token` field
that the attacker cannot know; without it Laravel refuses the request with **419 Page Expired**.

**3. Why must validation run on the server?** Because the browser is not under our control: the
user can modify the HTML (as with `Cooking`), disable JavaScript, or send the request directly
with curl/Postman. Whatever the form allows, the server receives arbitrary data, so only
server-side validation (`$request->validate(...)`) can guarantee that what goes into the database
is correct and safe.
