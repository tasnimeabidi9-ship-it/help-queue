# TP 3 – Answers

## Exercise 1

On a waiting ticket, **Start helping** sends `PATCH /tickets/{id}` with `status=helping`; the page
comes back with "Status updated." and the button becomes **Mark as done**. After clicking it the
status is `done` and the form is no longer displayed.

**Question 1.** With the hidden field changed to `sleeping`, the update is refused: I am sent
back to the ticket page and the status does not change. The validation message is
**"The selected status is invalid."** (rule `Rule::in(Ticket::STATUSES)`). The page does not
display it because `show.blade.php` has no `@error('status')` block, but it is in the session's
error bag (`$errors->first('status')`) – again, the server refuses a value the form never offered.

## Exercise 2

After starting to help another ticket, the queue shows it under **Being helped**, the ticket
finished in exercise 1 is no longer listed, and the page says **1 solved so far.**

**Question 2.** `Ticket::waiting()->toSql()` gives:

```sql
select * from "tickets" where "status" = ? order by "id" asc
```

The scope produces `SELECT * FROM tickets WHERE status = ? ORDER BY id ASC`: the `?` is a
bound parameter that receives the value `'waiting'` when the query runs (prepared statement,
which also protects against SQL injection). `scopeWaiting` is called as `Ticket::waiting()`:
Laravel removes the `scope` prefix and passes the query builder as `$query`.

## Exercise 3

**Question 3.** My ticket page says **6 people ahead of you.**
Check: the *Waiting* section of the queue shows **Waiting (7)**, and my ticket is the last
one, number 7 – so there are 7 − 1 = 6 tickets before mine. The number counts the
tickets that are still `waiting` and have a smaller id than mine; tickets being helped or done
are not counted.

## Exercise 4

After `php artisan migrate:fresh --seed`, `Ticket::first()->topic->name` prints `Blade`.

**Question 4.** The badges now contain **JSON**, for example:

```html
<span class="topic">{&quot;id&quot;:3,&quot;name&quot;:&quot;Blade&quot;,&quot;created_at&quot;:&quot;2026-11-27T21:46:41.000000Z&quot;,&quot;updated_at&quot;:&quot;2026-11-27T21:46:41.000000Z&quot;}</span>
```

The `topic` column was dropped and replaced by `topic_id`. In the view, `$ticket->topic` no longer
reads a text column: Eloquent sees there is no attribute `topic` and calls the relationship
method `topic()`, so it returns the whole related **Topic model**. When `{{ }}` echoes an object,
the model is converted to a string with `toJson()`, so the badge shows all its fields
(`id`, `name`, `created_at`, `updated_at`) as escaped JSON. We need `$ticket->topic->name`.

## Exercise 5

The badges show the topic names again and the form offers the 5 topics from the database
(Blade, Database, Git, Laravel, Setup – sorted by name).

**Question 5.** With an option changed to `99`, the form comes back with
**"The selected topic id is invalid."** It is produced by the rule **`exists:topics,id`**: Laravel
runs a query on the `topics` table to check that a row with `id = 99` exists; there is none, so
the value is refused. ("topic id" comes from the field name `topic_id` – see the bonus.)

## Exercise 6

**Question 6.** I clicked the badge of the first ticket in the queue: the page `/topics/3`
shows "Topic: Blade 3 tickets". The topic has **3** ticket(s). The seeder gives each of the 8 tickets a random topic, so
this number changes after every `migrate:fresh --seed`. The list is `$topic->tickets()` – the `hasMany` relationship, i.e.
`SELECT * FROM tickets WHERE topic_id = ? ORDER BY id`.

## Exercise 7

`/` now redirects to `/tickets`.

**Question 7.** `/queue.json` contains **9 items** – the tickets whose status is `waiting`
(the 8 seeded tickets plus the one I created in exercise 5), ordered by id. Laravel turns the
Eloquent collection returned by the route into JSON automatically (`Content-Type:
application/json`). One item looks like this:

```json
{
    "id": 1,
    "name": "Shanelle",
    "description": "Nihil corrupti quis officia voluptates.",
    "status": "waiting",
    "created_at": "2026-11-27T21:46:41.000000Z",
    "updated_at": "2026-11-27T21:46:41.000000Z",
    "topic_id": 3,
    "topic": {
        "id": 3,
        "name": "Blade",
        "created_at": "2026-11-27T21:46:41.000000Z",
        "updated_at": "2026-11-27T21:46:41.000000Z"
    }
}
```

The `topic` object of each item contains the fields **id, name, created_at, updated_at** – all the columns of the
`topics` table, loaded by `with('topic')`.
A program other than a browser that could use this data: a **mobile app** showing the queue, a
**display screen / dashboard** in the classroom refreshing every few seconds, a **Discord or Slack
bot** announcing who is next, or simply `curl`, Postman, or a Python/JavaScript script.

## Exercise 8

`README.md` now contains the installation steps, in the required order (`git clone`,
`cd`, `composer install`, `npm install`, `cp .env.example .env`, `php artisan key:generate`,
`php artisan migrate --seed`, `composer run dev`), plus a note that `migrate` offers to create the
SQLite file (answer yes) and the Windows equivalent of `cp`.

**Question 8.** I cloned the project into a new folder and followed the README step by step: the
project started, `/` redirected to the queue and the 8 seeded tickets were there. Nothing was
missing. The steps that are easy to forget (and that make a clone fail) are `cp .env.example .env`
+ `php artisan key:generate` (without them: "No application encryption key has been specified")
and creating/migrating the database (the `.sqlite` file is ignored by Git), which is why they are
in the README.

## Bonus

- **Field name in messages.** `validate()` receives a third argument (custom attribute names):
  `$request->validate([...], [], ['topic_id' => 'topic']);`. The messages are now
  "The topic field is required." and "The selected topic is invalid." instead of "topic id".
- **Tickets per topic.** `index()` sends `Topic::withCount('tickets')->orderBy('name')->get()`.
  `withCount` adds a `tickets_count` attribute computed by a sub-query (no extra query per topic).
  Above the queue, each topic badge links to its page with its count, e.g. **Git (3)**.

## Final questions

**1. What does `Ticket::waiting()` do, and why is a scope better than repeating the `where`?**
It calls the local scope `scopeWaiting()`, which adds `where('status', 'waiting')->orderBy('id')`
to the query; it returns a query builder, so it can be chained (`Ticket::with('topic')->waiting()
->get()`, `->where('id', '<', …)->count()`). A scope gives a *name* to a business rule ("the
waiting queue") and keeps it in one place, in the model. It is used in `index()`, `show()` and
`/queue.json`: if the rule changes (another order, a new status…) we change one method instead of
hunting for every copy of the `where`, and the code reads like the domain.

**2. Which table holds the `topic_id` column, and why on that side?** The **`tickets`** table.
The relationship is *one topic has many tickets / one ticket belongs to one topic*. Each ticket
has exactly one topic, so one column in `tickets` is enough to store it. Putting it on the
`topics` side would require storing a list of ticket ids in one cell, which a relational database
cannot do properly. The foreign key always goes on the "many" side (`belongsTo`), and
`constrained()` makes the database check that the id really exists in `topics`.

**3. Who, besides a browser, could use `/queue.json`?** Any program that speaks HTTP and reads
JSON: a mobile application, a JavaScript front-end (Vue/React) refreshing the queue without
reloading the page, a screen in the lab showing who is next, a Discord/Slack/Telegram bot, a
script that computes statistics (average waiting time per topic), or tools like curl and Postman.
