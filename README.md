# 📝 Cognevance Blog — Personal Blog Website

> **Level 1 Project** | Cognevance Technologies — Python Full Stack Developer Tasks

A full-featured personal blogging platform built with **Django** and **SQLite**, featuring user authentication, blog CRUD, comments, search, and category filtering.

---

## 🌐 Live Demo

> _Deploy to Render and paste the link here_

---

## 📸 Features

| Feature | Description |
|---|---|
| 🔐 Authentication | Register, Login, Logout, Profile management |
| ✍️ Blog CRUD | Create, Read, Edit, Delete blog posts |
| 💬 Comments | Authenticated users can comment on posts |
| 🔍 Search | Search posts by title, content, or tags |
| 🗂️ Categories | Filter posts by category |
| 📄 Pagination | Posts paginated (6 per page) |
| 👁️ View Counter | Tracks post view count |
| 🏷️ Tags | Comma-separated tags per post |
| 🖼️ Cover Image | Optional cover image upload per post |
| 📱 Responsive | Mobile-friendly Bootstrap 5 design |
| ⚙️ Admin Panel | Django admin for full site management |

---

## 🛠️ Technologies Used

**Backend**
- Python 3.12
- Django 6.x
- SQLite (database)
- Pillow (image handling)

**Frontend**
- HTML5, CSS3, JavaScript
- Bootstrap 5.3
- Font Awesome 6.4
- Google Fonts (Playfair Display, Inter)

**Deployment**
- Render.com
- Gunicorn (WSGI server)
- WhiteNoise (static files)

---

## 📁 Project Structure

```
cognevance_blog/
├── cognevance_blog/       # Project settings & URLs
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── blog/                  # Blog app
│   ├── models.py          # Post, Category, Comment models
│   ├── views.py           # All blog views
│   ├── forms.py           # PostForm, CommentForm
│   ├── urls.py            # Blog URL patterns
│   └── admin.py           # Admin configuration
├── accounts/              # Authentication app
│   ├── views.py           # Register, Login, Logout, Profile
│   ├── forms.py           # RegisterForm, LoginForm
│   └── urls.py            # Auth URL patterns
├── templates/             # HTML templates
│   ├── base.html          # Base layout with navbar/footer
│   ├── blog/
│   │   ├── home.html      # Post listing + search
│   │   ├── post_detail.html
│   │   ├── post_form.html # Create/Edit
│   │   ├── my_posts.html
│   │   └── category.html
│   └── accounts/
│       ├── login.html
│       ├── register.html
│       └── profile.html
├── static/
│   ├── css/style.css
│   └── js/main.js
├── requirements.txt
├── build.sh               # Render deployment script
├── render.yaml            # Render config
└── manage.py
```

---

## ⚙️ Local Setup

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/cognevance_blog.git
cd cognevance_blog
```

### 2. Create virtual environment
```bash
python -m venv venv
source venv/bin/activate        # Linux/Mac
venv\Scripts\activate           # Windows
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Run migrations
```bash
python manage.py migrate
```

### 5. Create superuser (admin)
```bash
python manage.py createsuperuser
```

### 6. Run the development server
```bash
python manage.py runserver
```

Visit: http://127.0.0.1:8000

---

## 🚀 Deploy to Render

1. Push this project to a GitHub repository
2. Go to [render.com](https://render.com) → New → Web Service
3. Connect your GitHub repository
4. Configure:
   - **Build Command:** `./build.sh`
   - **Start Command:** `gunicorn cognevance_blog.wsgi:application`
5. Add Environment Variables:
   - `SECRET_KEY` → (generate a strong key)
   - `DEBUG` → `False`
6. Click **Create Web Service**

---

## 🔑 Default Credentials (Sample Data)

| Role | Username | Password |
|---|---|---|
| Admin | admin | admin123 |
| User | krishna | krishna123 |

> ⚠️ Change these credentials before deploying to production!

---

## 📌 API Endpoints (URL Routes)

| Method | URL | Description |
|---|---|---|
| GET | `/` | Home — post listing & search |
| GET | `/post/<slug>/` | Post detail page |
| GET/POST | `/post/create/` | Create new post (login required) |
| GET/POST | `/post/<slug>/edit/` | Edit post (author only) |
| POST | `/post/<slug>/delete/` | Delete post (author only) |
| GET | `/my-posts/` | Logged-in user's posts |
| GET | `/category/<slug>/` | Posts by category |
| GET/POST | `/accounts/register/` | Register |
| GET/POST | `/accounts/login/` | Login |
| GET | `/accounts/logout/` | Logout |
| GET/POST | `/accounts/profile/` | User profile |
| GET | `/admin/` | Django admin panel |

---

## 👩‍💻 Developer

**Krishna Kumari Gaji**
- GitHub: [github.com/krishnakumarigaji](https://github.com/krishnakumarigaji)
- Submitted for: Cognevance Technologies — Python Full Stack Developer Tasks
- Contact: support@cognevance.online

---

## 📜 License

This project is submitted as part of the Cognevance Technologies internship/training task.
