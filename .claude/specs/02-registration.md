# Spec: Registration

## Overview
This step turns the existing sign-up form into a working registration flow. Right now `/register` only renders `register.html`, and the form `POST`s to a route that accepts GET only. After this step a visitor can submit their name, email and password. The input is validated, the password is hashed and a new row is stored in `users` through the existing `create_user()` helper. The visitor is then redirected to the sign-in page with a success message. Registration is the first feature that writes user data, and Step 3 (login/logout) needs accounts to exist before anyone can sign in.

## Depends on
- **Step 1: Database.** `database/db.py` provides `get_db()`, `init_db()` (with the `users` table: `id`, `name`, `email UNIQUE`, `password_hash`, `created_at`), `create_user(name, email, password)` and `get_user_by_email(email)`. All of these are already on this branch.
- The existing `templates/register.html` and `templates/login.html` auth pages and the `.auth-*` styles in `static/css/style.css`.

## Routes
- `GET /register`: renders the empty registration form. Public. Already exists; keep it.
- `POST /register`: validates the form, creates the user and redirects to `/login` with a success flash. On a validation error it re-renders `register.html` with `error` and the submitted `name`/`email`. Public.

Implement both as a single view function, `register()`, with `methods=["GET", "POST"]`, so `url_for('register')` keeps working everywhere.

## Database changes
No database changes. The `users` table and the `create_user()` / `get_user_by_email()` helpers in `database/db.py` already cover registration. The `UNIQUE` constraint on `users.email` is the final guard against duplicates.

## Templates
- **Create:** none
- **Modify:**
  - `templates/register.html`:
    - Change `action="/register"` to `action="{{ url_for('register') }}"` (CLAUDE.md rule: no hard-coded paths).
    - Re-fill the `name` and `email` inputs after a failed submit (`value="{{ name or '' }}"`, `value="{{ email or '' }}"`). Never re-fill the password.
    - Add `minlength="8"` to the password input so the browser check matches the server rule.
  - `templates/login.html`: above the form inside `.auth-card`, show flashed messages using `get_flashed_messages(with_categories=true)`. Messages in the `success` category render in a `.auth-success` box.

## Files to change
- `app.py`: import `request`, `redirect`, `url_for`, `flash`, `os` and `sqlite3`. Set `app.secret_key` from the `SECRET_KEY` env var with a dev-only fallback. Make `register()` handle GET and POST, and import `create_user` and `get_user_by_email` from `database.db`.
- `templates/register.html`: see Templates.
- `templates/login.html`: see Templates.
- `static/css/style.css`: add an `.auth-success` rule in the **Auth pages** section, next to `.auth-error`. Use `var(--accent-light)` for the background and `var(--accent)` for the text and border.

## Files to create
- `.claude/specs/02-registration.md` (this file). No application files are created.

## New dependencies
No new dependencies. `werkzeug` (password hashing) and `flask` (sessions/flash) are already in `requirements.txt`.

## Rules for implementation
- No SQLAlchemy or ORMs. Use the `sqlite3` helpers in `database/db.py`.
- Parameterised queries only, never string-formatted SQL.
- Passwords hashed with werkzeug (`generate_password_hash`, which `create_user()` already calls). Never store or log the plain password.
- Use CSS variables and never hardcode hex values (including the new `.auth-success` border).
- All templates extend `base.html`.
- Keep the routes in `app.py`: no blueprints or app factory.
- Build every link and form action with `url_for()`.
- Server-side validation, checked in this order, with the first failure returned as `error`:
  1. All three fields are present after `.strip()` → otherwise "All fields are required."
  2. Email contains a single `@` with a `.` in the domain part → otherwise "Please enter a valid email address."
  3. Password is at least 8 characters → otherwise "Password must be at least 8 characters."
  4. `get_user_by_email(email)` returns nothing → otherwise "An account with that email already exists."
- Normalise the email with `.strip().lower()` before checking and storing it. Strip the name, but don't strip the password.
- Wrap `create_user()` in `try/except sqlite3.IntegrityError` and show the duplicate-email error if it fires (race-condition guard).
- On success, `flash("Account created — please sign in.", "success")` and `redirect(url_for('login'))` (Post/Redirect/Get). Do **not** log the user in. Sessions belong to Step 3.
- Leave the Step 3–9 placeholder routes (`/logout`, `/profile`, `/expenses/...`) and `/login`'s GET-only behaviour untouched.

## Definition of done
- [ ] `python app.py` starts without errors and `GET /register` shows the form.
- [ ] Submitting a new name, email and 8+ character password redirects to `/login`, which shows the green "Account created — please sign in." message.
- [ ] Refreshing `/login` after that makes the success message disappear (one-time flash).
- [ ] The new user appears in `spendly.db` (`SELECT name, email, password_hash FROM users`), with a lowercase email and a werkzeug hash (e.g. `scrypt:...`), never the plain password.
- [ ] Registering again with the same email (any letter case, e.g. `Demo@Spendly.com`) shows "An account with that email already exists." and creates no new row.
- [ ] A password shorter than 8 characters (with the browser `minlength` bypassed through dev tools) shows "Password must be at least 8 characters."
- [ ] Blank or whitespace-only fields show "All fields are required."
- [ ] After any error, the name and email fields keep what was typed and the password field is empty.
- [ ] The form's `action` in the page source is built by `url_for` and still resolves to `/register`.
- [ ] The new `.auth-success` rule in `style.css` contains no hex colour values, only `var(--…)` tokens.
- [ ] `/`, `/login`, `/terms` and `/privacy` still render, and the placeholder routes still return their "coming in Step N" strings.
