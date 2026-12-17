# Spec: Profile Page

## Overview
This step replaces the `/profile` placeholder ("Profile page — coming in Step 4") with the signed-in user's home page. Since Step 3, a successful login and a visit to `/login` while signed in both redirect to `/profile`. So this is the first page a user sees after signing in, and right now it is a bare string. After this step, `/profile` is available only to signed-in users. Signed-out visitors are sent to `/login`. The page shows:
- the account details: name, email and "member since" date
- a summary of the user's spending: total spent, number of expenses and top category
- a breakdown of spending per category
- the user's most recent expenses

Everything is read-only and comes from the existing `users` and `expenses` tables. This is the first page that reads expense data. It also gives Steps 7–9 (add, edit and delete expenses) a place to return to after they finish.

## Depends on
- **Step 1: Database.** `database/db.py` provides `get_db()`, the `users` table (`id`, `name`, `email`, `password_hash`, `created_at`) and the `expenses` table (`id`, `user_id`, `amount REAL`, `category TEXT`, `date TEXT` ISO `YYYY-MM-DD`, `description`, `created_at`). `seed_db()` gives the demo user `demo@spendly.com` / `demo123` 8 expenses in April 2026, totalling ₹3,800.00. The code differs from `CLAUDE.md` here, and the code is what counts:
  - There is **no** `categories` table. `category` is free text on each expense.
  - The database file is `spendly.db`.
  - The demo password is `demo123`.
- **Step 2: Registration.** New accounts can be created. A new account has no expenses, which is the empty state on this page.
- **Step 3: Login and Logout.** `session["user_id"]` and `session["user_name"]` are set on sign-in, `login()` redirects to `url_for('profile')`, and the navbar reads `session`. **Step 3 is committed only on `feature/login-logout`, not on `master`.** This branch is based on `feature/login-logout`, so merge Step 3 first.

## Routes
- `GET /profile`: renders `profile.html` with the current user's account details, spending summary, category breakdown and recent expenses. Logged-in only. This replaces the Step 4 placeholder string.
  - Signed out (no `session["user_id"]`): `flash("Please sign in to view your profile.", "error")`, then `redirect(url_for('login'))`.
  - `session["user_id"]` set but no such user (for example after `spendly.db` was deleted): `session.clear()`, the same flash, and the same redirect.

Keep the view function name `profile`, so the existing `url_for('profile')` calls in `login()` keep working. No other new routes.

## Database changes
No database changes. No new tables, columns or constraints. Every value on the page comes from `SELECT`s over the existing `users` and `expenses` tables, filtered by `user_id`.

Add these read-only helpers to `database/db.py`, next to `get_user_by_email()`. Each one opens its own connection with `get_db()` and closes it before returning.

- `get_user_by_id(user_id)`: `SELECT id, name, email, created_at FROM users WHERE id = ?`. Returns the row, or `None`. Don't select `password_hash`, because the page doesn't need it.
- `get_expense_summary(user_id)`: returns a dict:
  - `total`: `COALESCE(SUM(amount), 0)`, a float
  - `count`: `COUNT(*)`, an int
  - `top_category`: the category with the highest summed amount, or `None` if the user has no expenses. On a tie, take the category that comes first alphabetically (`ORDER BY SUM(amount) DESC, category ASC LIMIT 1`).
- `get_category_totals(user_id)`: a list of rows with `category` and `total`, one per category (`GROUP BY category`), ordered by `total DESC, category ASC`.
- `get_recent_expenses(user_id, limit=10)`: a list of rows with `id`, `amount`, `category`, `date` and `description`, ordered by `date DESC, id DESC`, using `LIMIT ?`.

## Templates
- **Create:**
  - `templates/profile.html`: extends `base.html`. Set the `title` block to `{{ user.name }} — Spendly`. Build the page as one `<section class="profile-section">` holding a `.profile-container`, in this order:
    1. **Header** (`.profile-header`):
       - a `.hero-badge` that says "Your profile"
       - an `<h1 class="profile-title">` with the user's name
       - a `.profile-meta` line: `email · Member since <date>`. The date is `user.created_at[:10]`, because `created_at` is `YYYY-MM-DD HH:MM:SS`.
       - an "Add expense" button: `<a href="{{ url_for('add_expense') }}" class="btn-primary">`. It still lands on the Step 7 placeholder; that is expected.
    2. **Summary** (`.profile-stats`): three `.stat-card`s, each with a `.stat-label` and a `.stat-value`:
       - "Total spent": `{{ summary.total|rupees }}`
       - "Expenses": `{{ summary.count }}`
       - "Top category": `{{ summary.top_category or '—' }}`
    3. **By category** (`.profile-card`, with an `<h2>` that says "Spending by category"): one `.category-row` per category, showing:
       - the name
       - the total, using `|rupees`
       - a `.category-bar` track holding a `.category-bar-fill`. Its width is the category's share of the total, set with `style="width: {{ pct }}%"`. Compute `pct` in the view or the template, rounded to a whole number. Guard against division by zero.
    4. **Recent expenses** (`.profile-card`, with an `<h2>` that says "Recent expenses"): a `<table class="expense-table">` with the columns Date, Description, Category and Amount, up to 10 rows.
       - Show the category as a `.category-pill`.
       - Right-align the amount and format it with `|rupees`.
       - If `description` is empty or NULL, show `—`.
       - Don't add edit or delete links. Those belong to Steps 8–9, and delete must not be a GET link.
    - **Empty state.** When `summary.count == 0`, replace both the "By category" card and the "Recent expenses" card with a single `.profile-card` that contains a `.profile-empty` message: "No expenses yet. Add your first one to see your spending here." Include the "Add expense" link in it.
- **Modify:**
  - `templates/base.html`: in the signed-in branch of `.nav-links`, change `<span class="nav-user">Hi, {{ session.user_name }}</span>` to `<a href="{{ url_for('profile') }}" class="nav-user">Hi, {{ session.user_name }}</a>`, so the greeting links to the profile. Leave the signed-out branch unchanged.

## Files to change
- `app.py`:
  - Add `from functools import wraps`.
  - Add a `login_required` decorator in a small "Helpers" block above the routes. It does the signed-out flash and redirect described under Routes, and uses `@wraps(view)`. Apply it to `profile()` only; the expense routes get it in their own steps.
  - Register a `rupees` template filter with `@app.template_filter("rupees")`. It formats a number as `₹1,234.50`, using `"₹{:,.2f}".format(value or 0)`.
  - Replace the body of `profile()`:
    - Load the user with `get_user_by_id(session["user_id"])`. If it returns `None`, clear the session and redirect (see Routes).
    - Otherwise call the three expense helpers and `render_template("profile.html", user=..., summary=..., categories=..., recent=...)`.
  - Move `profile()` out of the "Placeholder routes" section, up next to `logout()`.
  - Import the new helpers from `database.db`.
- `database/db.py`: add `get_user_by_id`, `get_expense_summary`, `get_category_totals` and `get_recent_expenses` (see Database changes).
- `templates/base.html`: see Templates.
- `static/css/style.css`:
  - Add a new banner-comment section, `/* Profile page */`, between the **Legal pages** and **Footer** sections, for these classes:
    - `.profile-section`, `.profile-container`, `.profile-header`, `.profile-title`, `.profile-meta`
    - `.profile-stats`, `.stat-card`, `.stat-label`, `.stat-value`
    - `.profile-card`, `.category-row`, `.category-bar`, `.category-bar-fill`
    - `.expense-table`, `.category-pill`, `.profile-empty`
  - Match the look of the legal pages:
    - section padding similar to `.legal-section`
    - `.profile-card` styled like `.legal-card`: `var(--paper-card)` background, `var(--border)` border, `var(--radius-lg)`
    - `var(--font-display)` for `.profile-title` and `.stat-value`
    - `var(--accent)` for `.category-bar-fill`
    - `var(--paper-warm)` for the bar track
    - `var(--accent-light)` and `var(--accent)` for `.category-pill`
  - `.profile-stats` is a 3-column grid.
  - In the **Navbar** section, add `text-decoration: none` to `.nav-user`, plus a hover colour of `var(--accent)`.
  - In the **Responsive** section, stack `.profile-stats` into one column at `max-width: 600px`. At the same breakpoint, let `.expense-table` scroll sideways inside its card (`overflow-x: auto` on a wrapper), and shrink the card padding the way `.legal-card` does.

## Files to create
- `templates/profile.html`
- `.claude/specs/04-profile-page.md` (this file)

## New dependencies
No new dependencies. `flask`, `werkzeug` and the standard-library `sqlite3` and `functools` cover everything.

## Rules for implementation
- No SQLAlchemy or ORMs. Use raw `sqlite3` through `get_db()` in `database/db.py`.
- Parameterised queries only, with `?` placeholders for `user_id` and `limit`. Never use f-strings or `%`/`.format` to build SQL.
- Passwords are hashed with werkzeug. This step never reads, shows or selects `password_hash`.
- Use CSS variables and never hardcode hex values. The only literal values allowed are spacing, sizes and the inline `width: N%` on `.category-bar-fill`.
- All templates extend `base.html`.
- Keep routes in `app.py`: no blueprints, app factory or Flask-Login.
- Build every link with `url_for()` (`profile`, `add_expense`, `login`, `logout`). No hard-coded paths.
- Every expense query is filtered by `WHERE user_id = ?` using the **signed-in** user's id from `session`. Never take a user id from the URL or query string. A user must never see another user's data.
- Close every connection opened in the new helpers, the same way the existing helpers do.
- Format all money with the `rupees` filter (₹, thousands separators, 2 decimals). Don't format amounts by hand in the template.
- Profile editing (changing the name, email or password) and date filters are out of scope. The page is read-only apart from the "Add expense" link.
- Leave the Step 7–9 placeholder routes (`/expenses/add`, `/expenses/<id>/edit`, `/expenses/<id>/delete`) and the existing `/`, `/register`, `/login`, `/logout`, `/terms` and `/privacy` behaviour unchanged.
- No new JavaScript is needed. If any is added, it must be vanilla and go inline in `profile.html`'s `{% block scripts %}`, as an IIFE.

## Definition of done
- [ ] `python app.py` starts without errors.
- [ ] Visiting `/profile` while signed out redirects to `/login` and shows the red "Please sign in to view your profile." message.
- [ ] Signing in as `demo@spendly.com` / `demo123` lands on `/profile`, which shows the heading "Demo User", `demo@spendly.com`, and a "Member since" date in `YYYY-MM-DD` form.
- [ ] The demo user's summary shows Total spent **₹3,800.00**, Expenses **8**, and Top category **Bills** (₹1,200.00).
- [ ] "Spending by category" lists 7 categories in descending order of total:
  1. Bills ₹1,200.00
  2. Shopping ₹800.00
  3. Food ₹630.00
  4. Entertainment ₹500.00
  5. Health ₹350.00
  6. Other ₹200.00
  7. Transport ₹120.00
- [ ] Each category bar's width matches its share of the total. Bills is about 32%, and Transport about 3%.
- [ ] "Recent expenses" lists all 8 demo expenses, newest first. The first row is dated `2026-04-08`, and the last row is "Groceries from D-Mart" on `2026-04-01`.
- [ ] All amounts on the page show `₹` with 2 decimals, and amounts over 999 have a thousands separator (`₹1,200.00`).
- [ ] A user newly registered through `/register` sees ₹0.00, 0, "—" and the "No expenses yet" empty state, with no category or recent-expenses tables and no server error.
- [ ] Two users each see only their own data. A new user's profile shows none of the demo user's expenses.
- [ ] Clicking "Add expense" goes to `/expenses/add`, which still shows "Add expense — coming in Step 7".
- [ ] In the navbar, "Hi, Demo User" is a link to `/profile`. "Sign out" still signs out, and after that, `/profile` redirects to `/login` again.
- [ ] A stale session doesn't crash the page. To test:
  1. Register a new user and stay signed in.
  2. Stop the server, delete `spendly.db`, and restart. Only the demo user is reseeded.
  3. Reload `/profile`. It should clear the session and redirect to `/login` with the sign-in message, without a 500 error.
- [ ] At a window width of 600px or less, the three stat cards stack vertically, and the expense table scrolls sideways instead of overflowing the page.
- [ ] The new Profile page section in `style.css` contains no hex colour values, only `var(--…)` tokens.
- [ ] `/`, `/register`, `/login`, `/terms` and `/privacy` still render, and the `/expenses/...` routes still return their "coming in Step N" strings.
