# 📝 Django To-Do List App

A simple and clean **To-Do List web application** built with Python Django. This app allows users to add, complete, and delete tasks through a clean and responsive interface.

---

## 🚀 Features

- ✅ Add new tasks
- ✔️ Mark tasks as completed / uncompleted
- 🗑️ Delete tasks
- 📱 Responsive and clean UI
- 🔒 CSRF protection built-in

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python 3.11, Django 5.x |
| Frontend | HTML5, CSS3 |
| Database | SQLite3 |
| IDE | VS Code |

---

## 📁 Project Structure

```
myproject/
│
├── myproject/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── todo/
│   ├── migrations/
│   ├── templates/
│   │   └── todo/
│   │       └── task_list.html
│   ├── static/
│   │   └── todo/
│   │       └── favicon.ico
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── models.py
│   ├── urls.py
│   └── views.py
│
├── db.sqlite3
└── manage.py
```

---

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/your-username/django-todo-list.git
cd django-todo-list
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # Mac/Linux
```

### 3. Install dependencies

```bash
pip install django
```

### 4. Run migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 5. Start the development server

```bash
python manage.py runserver
```

### 6. Open in browser

```
http://127.0.0.1:8000/
```

---

## 🗄️ Database Model

```python
class Task(models.Model):
    title      = models.CharField(max_length=200)
    completed  = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
```

---

## 📸 Screenshots

> Add your screenshots here after running the project.

| Page | Description |
|------|-------------|
| Home | Task list with add form |
| Task Item | Toggle complete / delete button |

---

## 🔗 URL Routes

| URL | View | Description |
|-----|------|-------------|
| `/` | `task_list` | Show all tasks |
| `/delete/<id>/` | `delete_task` | Delete a task |
| `/toggle/<id>/` | `toggle_task` | Mark task complete |

---

## 👨‍💻 Author

**Dhatchanamoorthy**
- GitHub: https://github.com/sitharam0213
---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
