# CLAUDE.md — blog-users

## Project Overview

A Flask-based blog application with user authentication, blog post CRUD, and a comment system. The admin user (id=1) has exclusive write access to posts; any authenticated user can comment.

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.8+ |
| Web framework | Flask 1.1.2 |
| ORM | Flask-SQLAlchemy 1.3.19 |
| Database | SQLite (`blog.db`) |
| Forms | Flask-WTF + WTForms 2.3.3 |
| Rich text editor | Flask-CKEditor 0.4.4.1 |
| Auth | Flask-Login 0.5.0 |
| Avatars | Flask-Gravatar 0.5.0 |
| UI | Bootstrap 4, jQuery, Font Awesome Free |
| Templates | Jinja2 |
| Dependency mgmt | Poetry (`pyproject.toml`) + `requirements.txt` |

## Repository Structure

```
blog-users/
├── main.py              # Flask app, DB models, all routes
├── forms.py             # WTForms form classes
├── requirements.txt     # Pinned Python dependencies
├── pyproject.toml       # Poetry project config
├── poetry.lock
├── blog.db              # SQLite database (committed — development only)
├── templates/
│   ├── header.html      # Navbar / page header (included in all pages)
│   ├── footer.html      # Footer with social links + JS imports
│   ├── index.html       # Homepage — lists all blog posts
│   ├── post.html        # Individual post + comments form
│   ├── login.html       # Login form
│   ├── register.html    # Registration form
│   ├── make-post.html   # Create / edit post form
│   ├── about.html       # About page
│   └── contact.html     # Contact page (client-side only)
└── static/
    ├── css/             # Custom CSS (clean-blog.css / .min.css)
    ├── scss/            # SCSS sources
    ├── img/             # Background images
    ├── js/              # Custom JS + contact_me.js + jqBootstrapValidation
    └── vendor/          # Bootstrap 4, jQuery, Font Awesome (vendored)
```

## Database Models

All three models live in `main.py`.

### User
```
users table
  id          INTEGER PK
  email       VARCHAR(100) UNIQUE
  password    VARCHAR(100)            -- pbkdf2:sha256 hash
  name        VARCHAR(100)
  posts       → BlogPost[]            -- back_populates="author"
  comments    → Comment[]             -- back_populates="comment_author"
```

### BlogPost
```
blog_posts table
  id          INTEGER PK
  author_id   INTEGER FK users.id
  title       VARCHAR(250) UNIQUE NOT NULL
  subtitle    VARCHAR(250) NOT NULL
  date        VARCHAR(250) NOT NULL
  body        TEXT NOT NULL
  img_url     VARCHAR(250) NOT NULL
  author      → User                  -- back_populates="posts"
  comments    → Comment[]             -- back_populates="parent_post"
```

### Comment
```
comments table
  id          INTEGER PK
  post_id     INTEGER FK blog_posts.id
  author_id   INTEGER FK users.id
  text        TEXT NOT NULL
  parent_post → BlogPost              -- back_populates="comments"
  comment_author → User              -- back_populates="comments"
```

## Routes

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/` | Public | List all posts |
| GET/POST | `/register` | Public | Create account |
| GET/POST | `/login` | Public | Sign in |
| GET | `/logout` | Login required | Sign out |
| GET/POST | `/post/<int:post_id>` | GET public; POST requires login | View post + submit comment |
| GET | `/about` | Public | About page |
| GET | `/contact` | Public | Contact page |
| GET/POST | `/new-post` | Admin only | Create post |
| GET/POST | `/edit-post/<int:post_id>` | Admin only | Edit post |
| GET | `/delete/<int:post_id>` | Admin only | Delete post |

Admin access is enforced by the `@admin_only` decorator in `main.py`, which aborts with 403 when `current_user.id != 1`.

## Forms (`forms.py`)

- **CreatePostForm** — title, subtitle, img_url, body (CKEditor)
- **RegisterForm** — email, password, name
- **LoginForm** — email, password
- **CommentForm** — comment_text (CKEditor)

## Development Setup

```bash
# Install dependencies (choose one)
pip install -r requirements.txt
# or
poetry install

# Run the dev server
python main.py
# App available at http://127.0.0.1:5000
```

The first user to register automatically becomes admin (id=1) and gains post-management privileges.

## Key Conventions

- **Single-file backend**: All routes, models, and app factory logic live in `main.py`. Keep additions there unless the file grows large enough to warrant splitting.
- **Templates**: Use `header.html` / `footer.html` includes for consistent layout. Bootstrap 4 grid (`col-lg-8 col-md-10`) is the standard column width for content.
- **Admin guard**: Use the existing `@admin_only` decorator for any new admin-only routes — don't add ad-hoc id checks inline.
- **Password hashing**: Use `generate_password_hash` / `check_password_hash` from `werkzeug.security` — never store plaintext passwords.
- **Forms**: Always use Flask-WTF forms for any new input handling to retain CSRF protection.

## Known Issues / Technical Debt

- **Hardcoded secret key** — `app.secret_key` is a literal string in `main.py`. Move to an environment variable before any production deployment.
- **Contact form is client-side only** — `contact_me.js` has no server-side handler; emails are not sent.
- **No test suite** — no pytest or any other test framework is present.
- **Pinned to old versions** — Flask 1.1.2, SQLAlchemy 1.3.x, Werkzeug 1.0.1 are all significantly out of date.
- **Admin by id=1** — fragile; if the first user is deleted, there is no admin.
- **`blog.db` committed** — the SQLite database file is tracked by git, which is fine for development but must be excluded in production.
- **No email verification** on registration.

## What Does Not Exist Yet

- Tests (unit or integration)
- CI/CD pipeline
- Docker / containerisation
- Environment-variable configuration
- Production WSGI server setup (Gunicorn, uWSGI, etc.)
- Password strength validation
- Rate limiting or brute-force protection
