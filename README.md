# Expense Tracker

A small web app for logging spending in Indian rupees. Record an amount, category, merchant, note and date, then review category breakdowns and recent expenses.

## Features

- Email sign-up and sign-in with Supabase Auth
- Expense entry, deletion and category filtering
- Spending totals and category breakdowns
- Responsive interface built with HTML, CSS and JavaScript

## Run locally

Run `python -m http.server 8000` from the repository root and open `http://localhost:8000/index.html.html`.

The page uses Supabase Auth and REST. For an independent setup, configure your Supabase project URL and browser publishable key in the HTML. The app expects an `expenses` table with `id`, `user_id`, `amount`, `category`, `merchant`, `note`, `spent_at` and `created_at` columns. Enable row-level security and restrict reads, inserts and deletes to the signed-in row owner.
