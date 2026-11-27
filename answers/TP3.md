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
