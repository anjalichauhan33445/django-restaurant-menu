# Restaurant Menu

A digital restaurant menu built with **Django and Bootstrap**. Dishes are grouped by category, each dish has its own detail page, and the owner can add or update items, prices and availability from Django's admin panel. A QR code generator makes the menu easy to open from a phone.

## Application Preview

![Restaurant Menu](screenshots/restaurant-menu.png)

## Features

- **Categorised Menu:** Dishes are grouped into Starters, Salads, Main Dishes and Desserts.
- **Availability Status:** Unavailable dishes are shown struck through on the menu.
- **Dish Detail Pages:** Click any dish to see its description and price.
- **Admin Panel:** Add, edit, search and filter dishes by name, description and status.
- **QR Code Generator:** `qr.py` creates a QR code (`qr.png`) that links to the menu.
- **Responsive UI:** Styled with Bootstrap 5.

## 🌐 Pages

| URL | Description |
| --- | --- |
| `/` | Restaurant menu grouped by category |
| `/item/<id>` | Detail page for a single dish |
| `/admin/` | Admin panel (requires a superuser account) |

## Tech Stack

- **Language:** Python
- **Framework:** Django
- **Database:** SQLite
- **Frontend:** HTML, Bootstrap 5, Django Templates
- **QR Codes:** qrcode (with Pillow)

## Project Structure

```text
project18-Restauraunt-Menu/
│
├── restaurant_menu/
│   ├── migrations/
│   ├── templates/
│   │   ├── base.html
│   │   ├── index.html
│   │   └── menu_item_detail.html
│   ├── admin.py
│   ├── models.py
│   ├── urls.py
│   └── views.py
│
├── mysite/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── screenshots/
│   └── restaurant-menu.png
│
├── manage.py
├── qr.py
├── qr.png
├── .gitignore
├── requirements.txt
└── README.md
```

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/anjalichauhan33445/django-restaurant-menu.git
cd django-restaurant-menu
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

### macOS / Linux**

```bash
source venv/bin/activate
```

### Windows

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

> Django 6 requires **Python 3.12 or newer**.

### 4. Set Up the Database

```bash
python manage.py migrate
```

### 5. Create an Admin Account

Every dish needs an author, so create a superuser first:

```bash
python manage.py createsuperuser
```

### 6. Run the Application

```bash
python manage.py runserver
```

Open **http://127.0.0.1:8000** to see the menu. Go to **http://127.0.0.1:8000/admin**, log in, and open **Items** to add your dishes.

### 7. Generate the QR Code (Optional)

```bash
python qr.py
```

This saves a `qr.png` linking to `http://127.0.0.1:8000`. To share the menu with other devices, replace that address in `qr.py` with your computer's local network address or your deployed site URL.

## Developer

### Anjali Chauhan

- [LeetCode](https://leetcode.com/u/anjalichauhan22/)

---

⭐ If you find this project useful, consider giving the repository a star!
