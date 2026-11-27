# TP 2 – Manual tests

- [x] php artisan migrate:fresh --seed gives 8 tickets
- [x] joining the queue adds a ticket at the end, with the green message
- [x] an empty form shows two error messages
- [x] a refused form keeps the name I typed
- [x] Details opens the right ticket; /tickets/999 answers 404
- [x] deleting asks for confirmation and shows Ticket removed.

Notes:
- after the seed, `Ticket::count()` → 8
- submitting the form → redirected to `/tickets`, "You are in the queue!", last ticket = Tasnime
- empty form → "The name field is required." / "The topic field is required."
- name kept after a refused form → `value="Tasnime"` (thanks to `old('name')`)
- `/tickets/3` → 200 with the right name, `/tickets/999` → 404
- Remove → `confirm('Remove this ticket?')` dialog, then "Ticket removed."
