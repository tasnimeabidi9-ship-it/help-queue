# Help Queue

A queue students use to ask for help during practical sessions (Laravel – TP 1 to TP 3).

Features: join the queue with a form (validated on the server), see your position, the teacher
moves tickets from *waiting* → *helping* → *done*, topics with their own page, and the waiting
queue as JSON at `/queue.json`.

## Installation

Requirements: PHP 8.3+, Composer, Node.js and Git (Laravel Herd on Windows/macOS).

```bash
git clone https://github.com/tasnimeabidi9-ship-it/help-queue.git help-queue
cd help-queue
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
composer run dev
```

The database file is not in Git: the `migrate` command offers to create
`database/database.sqlite`, answer **yes**.

On Windows (PowerShell / cmd) use `copy .env.example .env` instead of `cp`.

Then open http://localhost:8000.

## Useful pages

| URL | Page |
|-----|------|
| `/tickets` | the queue (being helped, waiting, solved count) |
| `/tickets/create` | ask for help |
| `/tickets/{id}` | a ticket, its position, status buttons, remove |
| `/topics/{id}` | the tickets of one topic |
| `/queue.json` | the waiting queue as JSON |

Answers to the TP questions are in the [`answers/`](answers) folder.
