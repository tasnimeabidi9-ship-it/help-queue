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
