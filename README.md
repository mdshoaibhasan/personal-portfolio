# Personal Portfolio (Django)

A dynamic personal portfolio site built with Django. The owner manages their profile, projects, skills, work experience and education from forms, and visitors can send a message through a contact form.

## Features

- Registration and login for the site owner
- Personal info: name, profession, short bio, about, contact details and photo
- Projects with description, image, technologies used, GitHub link and live demo link
- Skills with a level and an icon
- Work experience and education entries
- Contact form that sends an email through Django's SMTP mail backend

## Tech stack

- Python, Django
- SQLite
- Django templates with Bootstrap
- Pillow for images

## Getting started

```bash
git clone https://github.com/mdshoaibhasan/personal-portfolio.git
cd personal-portfolio
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install django pillow
python manage.py migrate
python manage.py runserver
```

To send contact emails, set your own SMTP account in `personal_portfolio/settings.py` (`EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD`) and the sender and receiver addresses in `portfolioApp/views.py`. Keep real credentials out of the repository.

## Project structure

```
personal_portfolio/   Django project settings and URLs
portfolioApp/         App: models, forms, views, templates
```

## Author

MD Shoaib Hasan ([@mdshoaibhasan](https://github.com/mdshoaibhasan))
