# Shelfly

A multi-page inventory and equipment tracking web application built with **Flask**, **SQLite**, and custom responsive **CSS**.

## Features
- **Multi-Page Navigation:** Dedicated views for Inventory (`/`), Add Item (`/add`), and Low Stock Alerts (`/low-stock`).
- **Inventory Management:** Add items with category, quantity, low-stock threshold, status (`متاح`, `قيد الاستخدام`, `صيانة`), and notes.
- **Quick Controls:** Adjust stock quantities (`+1` / `-1`), update item status, and delete items with persistent SQLite storage.
- **Search & Filtering:** Search across item names, categories, and notes, or filter by status.

## Tech Stack
- **Backend:** Python, Flask
- **Database:** SQLite (`sqlite3`)
- **Frontend:** HTML5, CSS3, Jinja2

## Run Locally
pip install -r requirements.txt
python app.py

Open `[http://127.0.0.1:5000](http://127.0.0.1:5000)` in your browser.
