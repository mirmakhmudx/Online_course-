# Online Course Website

Website for a training centre with an admin area for courses, teachers and news.

## Features

- Public pages: home, about, staff, news, gallery, contact
- Login and registration
- Admin area: add, edit and delete courses, teachers and news with images

## Tech stack

PHP 8, Laravel 9, Blade. The page design is based on the Learner template by Untree.co (CC BY 3.0).

## Getting started

```bash
git clone https://github.com/mirmakhmudx/Online_course-.git
cd Online_course-
composer install
cp .env.example .env
php artisan key:generate
# set the DB_* values in .env, then:
php artisan migrate
php artisan serve
```

## Author

Mirmakhmud Kamilov · [GitHub](https://github.com/mirmakhmudx) · [LinkedIn](https://www.linkedin.com/in/mirmakhmud-kamilov-a2bb53335)
