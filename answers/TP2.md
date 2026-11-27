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
