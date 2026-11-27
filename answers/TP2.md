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
