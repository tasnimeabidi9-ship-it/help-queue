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
