# Lost & Found

**A web platform that reunites people with their lost belongings.** Users report lost or found items, file claims on each other's listings and talk through built-in messaging; the listing owner or staff approve a claim to close the case.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django%205.2-092E20?style=flat-square&logo=django&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

---

## Features

- **Lost and found listings** with category, date, description, contact details and photo
- **Claims:** a user claims a found item or reports finding a lost one; the listing owner approves it, and staff can approve or reject any claim with notes
- **Resolved items:** an approved claim closes both the listing and the claim and keeps them in a resolved archive
- **Messaging:** a conversation per claim, with file attachments and read status
- **Search** across listings and categories
- **CSV import and export** for lost items, found items and categories
- **Roles:** regular users, staff and administrators
- **Accounts:** registration, login, profile, password change and reset
- Turkish interface and URLs

## Data model

| Model | Purpose |
|---|---|
| `ItemCategory` | Item categories with an icon |
| `LostItem` / `FoundItem` | Listings with status `lost`/`available` → `claimed` → `solved` |
| `Claim` | Ownership claim with status `pending` / `approved` / `rejected` |
| `Message` | Messages tied to a claim, with optional attachment |
| `UserProfile` | User type, phone and department |

## Getting started

```bash
python -m venv venv
venv\Scripts\activate            # Windows
source venv/bin/activate         # macOS / Linux

pip install -r requirements.txt
python manage.py migrate
python manage.py create_default_categories
python manage.py createsuperuser
python manage.py runserver
```

Then open `http://127.0.0.1:8000`.

> The settings are for local development (`DEBUG = True`, placeholder `SECRET_KEY`). Change them before any deployment.

## Project structure

```
Lost-Found/
├── lostfound/          # Django project settings and URLs
├── items/              # Main app
│   ├── models.py       # Categories, listings, claims, messages, profiles
│   ├── views.py        # Listing, claim, messaging, search and CSV views
│   ├── forms.py
│   ├── templates/      # Django templates
│   ├── static/         # CSS and JavaScript
│   └── management/commands/create_default_categories.py
├── manage.py
└── requirements.txt
```

## Team

Team project by [@Kemalyavas](https://github.com/Kemalyavas) and [@numanarif0](https://github.com/numanarif0).
