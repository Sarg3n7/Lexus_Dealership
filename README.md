# 🚗 Vehicle Dealership Feedback System

A full-stack **feedback management system** for a vehicle dealership built with **Flask** as the web framework, **PostgreSQL** as the database, and **Mailtrap.io** for email tracking.  
This application allows customers to submit feedback about their dealership experience and stores the data in a database for analysis.

---

## 📂 Project Structure

```
.
├── static/             # CSS, images
│   ├── logo.png
│   └── style.css
├── templates/          # HTML templates
│   ├── index.html      # Feedback form
│   └── success.html    # Success page
├── app.py              # Main Flask app
├── send_mail.py        # Mail sending logic (Mailtrap)
├── requirements.txt    # Python dependencies
├── runtime.txt         # Runtime configuration (for deployment)
└── .gitignore
```

---

## ⚙️ Features

- Collect feedback from customers (name, dealer, rating, comments).
- Store submissions in a **PostgreSQL** database.
- **Mail integration with Mailtrap.io** for feedback tracking/notifications.
- Simple frontend using **HTML, CSS, Jinja2 templates**.
- Deployment-ready with **Gunicorn**.

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/vehicle-feedback-system.git
cd vehicle-feedback-system
```

### 2. Create a virtual environment & install dependencies
```bash
python -m venv venv
source venv/bin/activate   # On Linux/Mac
venv\Scripts\activate      # On Windows

pip install -r requirements.txt
```

### 3. Configure environment
Update your **database URI** in `app.py`:
```python
app.config["SQLALCHEMY_DATABASE_URI"] = "postgresql://username:password@localhost/lexus"
```

Update **Mailtrap settings** in `send_mail.py` with your credentials.

### 4. Initialize the database
```bash
python
>>> from app import app, db
>>> with app.app_context():
...     db.create_all()
```

### 5. Run the app
```bash
python app.py
```

The app will be available at 👉 `http://127.0.0.1:5000/`

---

## 📸 Screenshots

### Feedback Form
![Feedback Form](static/logo.png)

---

## 🛠️ Tech Stack
- **Backend:** Flask, SQLAlchemy
- **Database:** PostgreSQL
- **Frontend:** HTML, CSS, Jinja2
- **Mailing:** Mailtrap.io

---

