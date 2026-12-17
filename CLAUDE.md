# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

**Spendly** is a personal expense tracker (amounts in rupees, ₹) built with Flask, Jinja2 templates, plain CSS and vanilla JS. It is a step-by-step course project: many features are stubs labelled with the step that will implement them (e.g. `"coming in Step 7"` in `app.py`, the comment block in `database/db.py`). Implement a step only when asked, and keep the other placeholders as they are.

## Commands

Windows, with the virtualenv in `venv/` (Python 3.14):

```powershell
.\venv\Scripts\Activate.ps1          # Git Bash: source venv/Scripts/activate
pip install -r requirements.txt
python app.py                        # dev server with debug/reload at http://127.0.0.1:5001
pytest                               # all tests
pytest tests/test_x.py::test_name    # a single test
```

`pytest` and `pytest-flask` are in the requirements, but there are no tests or `conftest.py` yet. pytest-flask needs an `app` fixture in `conftest.py` that returns the Flask app. No linter or formatter is set up.

## Architecture

- **`app.py`** holds the whole app: one module-level `app = Flask(__name__)`, with every route defined in it. There are no blueprints, app factory or config files. Pages that work: `/`, `/register`, `/login`, `/terms`, `/privacy`. The routes `/logout`, `/profile` and `/expenses/add|<id>/edit|<id>/delete` return placeholder strings.
- **`database/db.py`** is the SQLite data layer, with no ORM:
  - `get_db()` returns a new connection (rows as `sqlite3.Row`, foreign keys on). The caller must close it.
  - `init_db()` and `seed_db()` run when `app.py` is imported. Both are idempotent: `seed_db()` does nothing if any user exists.
  - Tables: `users`, `categories` and `expenses`. Default categories are inserted by `init_db()`; `seed_db()` adds the demo login `demo@spendly.com` / `demo1234`.
  - Amounts are REAL rupees. Dates are ISO `YYYY-MM-DD` text.
  - The database file is `expense_tracker.db` in the project root, gitignored. Delete it to reset to fresh seed data.
- **Auth forms come before their backends.** `login.html` and `register.html` already `POST` to `/login` and `/register` and render `{{ error }}` when it is passed, but those routes accept only GET for now.
- **Templates** all extend `templates/base.html`. It provides the navbar, the footer (Terms/Privacy links) and the blocks `title`, `head`, `content` and `scripts`. Build links with `url_for('<view function name>')`, never hard-coded paths.
- **Styling** all lives in the one stylesheet `static/css/style.css`; there is no per-page CSS file. It is split into banner-comment sections (Variables, Navbar, Hero, Buttons, Video modal, Auth pages, Legal pages, Footer, Responsive…). Add new styles in the matching section, and use the `:root` design tokens (`--ink*`, `--paper*`, `--accent*`, `--radius-*`, `--font-display` DM Serif Display, `--font-body` DM Sans) rather than new literal colors or fonts.
- **JavaScript** is vanilla only: no frameworks, libraries or build step. Page-specific JS goes inline in that template's `{% block scripts %}`, as an IIFE (see the video modal in `landing.html`). `static/js/main.js` is loaded on every page and is still empty.
- The legal pages (`terms.html`, `privacy.html`) share the `legal-*` CSS classes. Match them when adding similar static pages.

## Conventions

- Commit messages use the form `<area>: <lowercase imperative summary>`, e.g. `landing: add privacy policy page and route`.
- `__MACOSX/` and `.DS_Store` are leftovers from unzipping the project and have nothing to do with the app.
