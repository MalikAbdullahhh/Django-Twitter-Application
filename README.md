# Django Twitter Clone — Social Media Project with Source Code (Django 5)

**A Twitter-style social media app built with Django 5: users register, log in, post tweets with text and an optional photo, and edit or delete their own tweets. Made by [Abdullah Malik](https://abdullahmalik.work) while following the "Chai aur Code" YouTube Django series.**

> **Source code:** the Django project is on the [`master` branch](https://github.com/MalikAbdullahhh/Django-Twitter-Application/tree/master) (folder `chaiheadq/`). There is no live demo; run it locally in a couple of minutes (see below).

## Features

- User registration (username, email, password) with automatic login after sign-up
- Login and logout with Django's built-in auth views
- Tweet feed, newest first, showing every user's tweets
- Create a tweet with up to 300 characters of text and an optional image upload
- Edit and delete — only the author can change or remove their own tweet (`login_required` + per-user lookups)
- Django admin for managing users and tweets
- Bootstrap 5 templates

## How it works

| Piece | What it does |
| --- | --- |
| `tweet/models.py` | `Tweet` model: `user` (ForeignKey to Django's `User`), `text` (max 300), `image` (ImageField, uploads to `media/photos/`), `created_at`, `updated_at` |
| `tweet/forms.py` | `TweetFrom` ModelForm (text + image) and `UserRegistration` (extends `UserCreationForm` with email) |
| `tweet/views.py` | Function-based views: `tweet_list`, `tweet_create`, `tweet_edit`, `tweet_delete`, `register` |
| `tweet/urls.py` | Routes under `/tweet/`: list, `create/`, `<id>/edit/`, `<id>/delete/`, `register/` |
| `templates/` | `layout.html` base template plus login, logout and register pages |

## Tech stack

Python 3 · Django 5.2 · Pillow (image uploads) · SQLite · Bootstrap 5

## Getting started

```sh
git clone -b master https://github.com/MalikAbdullahhh/Django-Twitter-Application.git
cd Django-Twitter-Application
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cd chaiheadq
python manage.py migrate
python manage.py createsuperuser   # optional, for /admin
python manage.py runserver
```

Open http://127.0.0.1:8000/tweet/ to see the feed, register an account and post a tweet.

> This is a learning project: `DEBUG` is on and the settings use Django's development secret key. Set your own `SECRET_KEY` and `DEBUG = False` before deploying anywhere.

## FAQ

**What is this project?**
A Twitter clone built with Django: a small social media app where users sign up, post short tweets with optional photos, and edit or delete their own posts.

**Where is the source code?**
On the [`master` branch](https://github.com/MalikAbdullahhh/Django-Twitter-Application/tree/master) of this repository, in the `chaiheadq/` folder.

**Which Django concepts does it cover?**
Models with a ForeignKey to `User`, ModelForms, image uploads with `ImageField` and Pillow, function-based views, `login_required`, Django's auth views for login/logout, a custom registration form and template inheritance.

**Is it based on a tutorial?**
Yes. It was built while following the Django series on the "Chai aur Code" YouTube channel.

**Is there a live demo?**
No. Run it locally with the steps above.

## Credits

- Tutorial: the "Chai aur Code" YouTube channel's Django series.
- Built by [Abdullah Malik](https://abdullahmalik.work) ([GitHub](https://github.com/MalikAbdullahhh) · [LinkedIn](https://www.linkedin.com/in/abdullahmalik7/)) · [Fluxwright](https://www.fluxwright.co)
