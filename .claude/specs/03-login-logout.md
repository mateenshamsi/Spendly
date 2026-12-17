# Spec: Login and Logout

## Overview
This step makes the sign-in form work and adds sign-out. Right now `/login` only renders `login.html`, and the form `POST`s to a route that accepts GET only. `/logout` returns the placeholder string "Logout — coming in Step 3". After this step, a registered user can enter their email and password. The password is checked against the stored werkzeug hash, and the user's id and name are stored in Flask's signed session cookie. `/logout` clears that session. The navbar then shows the visitor's state: signed-out visitors see "Sign in" / "Get started", and signed-in users see a greeting and "Sign out". Every later step (profile, adding, editing and deleting expenses) needs a known current user, so login has to come next after registration.

## Depends on
- **Step 1: Database.** `database/db.py` provides `get_db()`, the `users` table (`id`, `name`, `email UNIQUE`, `password_hash`, `created_at`) and `get_user_by_email(email)`. `seed_db()` creates the demo user `demo@spendly.com` with password `demo123`. Note that this is 7 characters, and that `CLAUDE.md` says `demo1234`, but the code is what counts.
- **Step 2: Registration.** Users can register. `app.secret_key` is set, which sessions need. `login.html` already renders flashed messages (`.auth-success` / `.auth-error`) and `{{ error }}`.

## Routes
- `GET /login`: renders the sign-in form. Public. If the user is already signed in, it redirects to `url_for('profile')` instead.
- `POST /login`: checks the credentials. On success it starts the session and redirects to `url_for('profile')`. On failure it re-renders `login.html` with `error` and the submitted `email`, with HTTP status 401. Public.
- `GET /logout`: clears the session, flashes "You've been signed out.", and redirects to `url_for('login')`. Public: it is safe to call when no one is signed in, and does the same thing then. This replaces the Step 3 placeholder string.

Implement `GET` and `POST /login` as one view function, `login()`, with `methods=["GET", "POST"]`. Keep the function names `login` and `logout`, so `url_for('login')` and `url_for('logout')` keep working.

## Database changes
No database changes. Login only reads `users` through the existing `get_user_by_email(email)`, and sessions live in Flask's signed cookie, not in the database.

## Templates
- **Create:** none
- **Modify:**
  - `templates/login.html`:
    - Change `action="/login"` to `action="{{ url_for('login') }}"` (CLAUDE.md rule: no hard-coded paths).
    - Re-fill the email input after a failed submit with `value="{{ email or '' }}"`. Never re-fill the password.
  - `templates/base.html`: make the `.nav-links` block depend on the session.
    - `session.user_id` set: show `<span class="nav-user">Hi, {{ session.user_name }}</span>` and `<a href="{{ url_for('logout') }}" class="nav-cta">Sign out</a>`.
    - Otherwise: keep the current "Sign in" and "Get started" links unchanged.

## Files to change
- `app.py`:
  - Import `session` from `flask` and `check_password_hash` from `werkzeug.security`.
  - Turn `login()` into a GET/POST view (see Routes and the rules below).
  - Replace the body of the `logout()` placeholder with the real logout. Move the function out of the "Placeholder routes" section, up next to `login()`.
- `templates/login.html`: see Templates.
- `templates/base.html`: see Templates.
- `static/css/style.css`: add a `.nav-user` rule in the **Navbar** section, next to `.nav-links a`. Use `color: var(--ink-muted)` and inherit the font size and weight from `.nav-links`. No hex values.

## Files to create
- `.claude/specs/03-login-logout.md` (this file). No application files are created.

## New dependencies
No new dependencies. `flask` (session, flash) and `werkzeug` (`check_password_hash`) are already in `requirements.txt`.

## Rules for implementation
- No SQLAlchemy or ORMs. Use the `sqlite3` helpers in `database/db.py`.
- Parameterised queries only, never string-formatted SQL. If a new DB helper is added at all, it must use `?` placeholders. `get_user_by_email()` is enough for this step.
- Passwords are checked with werkzeug's `check_password_hash(user["password_hash"], password)`. Never compare plain text, and never store or log the plain password.
- Use CSS variables and never hardcode hex values (including the new `.nav-user` rule).
- All templates extend `base.html`.
- Keep the routes in `app.py`: no blueprints, app factory or Flask-Login.
- Build every link and form action with `url_for()`.
- Login validation, checked in this order, with the first failure returned as `error`:
  1. Email and password are both present (email after `.strip()`) → otherwise "Email and password are required."
  2. `get_user_by_email(email)` finds a user **and** `check_password_hash` succeeds → otherwise "Invalid email or password."
- Use the same generic "Invalid email or password." message for an unknown email and for a wrong password, so the form doesn't reveal which emails are registered.
- Normalise the email with `.strip().lower()` before the lookup, to match how Step 2 stores it. Don't strip or otherwise change the password.
- Do **not** enforce the 8-character minimum at login. That is a registration rule, and the seeded demo password `demo123` is only 7 characters.
- On success: call `session.clear()` first (this prevents session fixation), then set `session["user_id"] = user["id"]` and `session["user_name"] = user["name"]`, then `redirect(url_for('profile'))` (Post/Redirect/Get). `/profile` still returns its Step 4 placeholder string. That is expected.
- On logout: `session.clear()`, then `flash("You've been signed out.", "success")`, then `redirect(url_for('login'))`.
- Don't add a `login_required` decorator or protect `/profile` or the `/expenses/...` routes. That belongs to the steps that build those pages.
- Leave the Step 4–9 placeholder routes (`/profile`, `/expenses/...`) and the `/register` behaviour untouched.

## Definition of done
- [ ] `python app.py` starts without errors and `GET /login` shows the form.
- [ ] Signing in as `demo@spendly.com` / `demo123` redirects to `/profile`, which shows "Profile page — coming in Step 4".
- [ ] After that sign-in, `/` shows "Hi, Demo User" and a "Sign out" button in the navbar, and no "Sign in" or "Get started" links.
- [ ] Signing in with `DEMO@Spendly.com ` (mixed case, with a trailing space) also works.
- [ ] A wrong password for `demo@spendly.com` shows "Invalid email or password.", and the email field keeps what was typed while the password field is empty.
- [ ] An unregistered email shows the same "Invalid email or password." message.
- [ ] Submitting with an empty field (with the browser `required` check bypassed through dev tools) shows "Email and password are required."
- [ ] A failed login responds with HTTP 401 (dev tools → Network).
- [ ] Clicking "Sign out" redirects to `/login` with the green "You've been signed out." message, and the navbar shows "Sign in" / "Get started" again.
- [ ] Refreshing `/login` after signing out makes the message disappear (one-time flash).
- [ ] Visiting `/logout` while signed out still redirects to `/login` without an error.
- [ ] Visiting `/login` while signed in redirects to `/profile`.
- [ ] A user registered through `/register` (Step 2) can sign in with their new password.
- [ ] The form's `action` in the page source is built by `url_for` and still resolves to `/login`.
- [ ] The new `.nav-user` rule in `style.css` contains no hex colour values, only `var(--…)` tokens.
- [ ] `/`, `/register`, `/terms` and `/privacy` still render, and `/profile` and `/expenses/...` still return their "coming in Step N" strings.
