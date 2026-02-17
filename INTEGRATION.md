# File Metadata Management System – Integration Guide

## Overview

This system provides:

- **Authentication**: Simple JWT for API, session auth for web UI
- **File model**: User, file, filename, size, extension, checksum, metadata_json
- **APIs**: Upload, list, delete, download, analytics (cached in Redis)
- **Web UI**: Register, login, dashboard with upload, file table, analytics

---

## Quick Start (Docker)

1. **Start services**

   ```bash
   docker-compose up -d db redis
   ```

2. **Install dependencies and run migrations** (in web container or locally with venv)

   ```bash
   pip install -r requirements.txt
   python manage.py migrate
   python manage.py createsuperuser  # optional, for admin
   python manage.py runserver 0.0.0.0:8000
   ```

3. **Access**

   - Web UI: http://localhost:8000/
   - Admin: http://localhost:8000/admin/
   - API: http://localhost:8000/api/

---

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `POSTGRES_DB` | metadata_db | Database name |
| `POSTGRES_USER` | postgres | Database user |
| `POSTGRES_PASSWORD` | postgres | Database password |
| `POSTGRES_HOST` | localhost | Database host |
| `POSTGRES_PORT` | 5432 | Database port |
| `REDIS_URL` | redis://localhost:6379/0 | Redis connection URL |
| `DEBUG` | True | Debug mode |
| `ALLOWED_HOSTS` | localhost,127.0.0.1 | Comma-separated hosts |
| `DJANGO_SECRET_KEY` | (dev default) | Secret key for production |

---

## API Endpoints

### Authentication

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/auth/register/` | No | Register new user |
| POST | `/api/auth/login/` | No | Obtain JWT access & refresh tokens |

**Register** (`POST /api/auth/register/`)

```json
{
  "username": "user",
  "email": "user@example.com",
  "password": "secret123",
  "password_confirm": "secret123"
}
```

**Login** (`POST /api/auth/login/`)

```json
{
  "username": "user",
  "password": "secret123"
}
```

Response includes `access` and `refresh` tokens.

**Refresh** (`POST /api/auth/refresh/`)

```json
{
  "refresh": "<refresh_token>"
}
```

### Protected endpoints

Use header: `Authorization: Bearer <access_token>`

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/files/upload/` | Upload file (multipart/form-data) |
| GET | `/api/files/` | List user files (paginated) |
| DELETE | `/api/files/<id>/` | Delete file (owner only) |
| GET | `/api/files/<id>/download/` | Download file (increments download_count) |
| GET | `/api/analytics/` | Global analytics (cached in Redis) |

**Analytics response** (example):

```json
{
  "total_files": 42,
  "total_storage_bytes": 1234567,
  "most_common_extension": "pdf",
  "most_common_count": 15
}
```

---

## JWT Settings (settings.py snippet)

Already configured in `config/settings.py`:

```python
from datetime import timedelta

REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework_simplejwt.authentication.JWTAuthentication',
        'rest_framework.authentication.SessionAuthentication',
    ],
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.IsAuthenticated',
    ],
    'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
    'PAGE_SIZE': 20,
}

SIMPLE_JWT = {
    'ACCESS_TOKEN_LIFETIME': timedelta(hours=1),
    'REFRESH_TOKEN_LIFETIME': timedelta(days=7),
    'ROTATE_REFRESH_TOKENS': True,
    'BLACKLIST_AFTER_ROTATION': True,
}
```

---

## Media Serving

- Development: Media files are served automatically via `django.conf.urls.static` when `DEBUG=True`.
- Production: Serve `MEDIA_ROOT` with Nginx, Apache, or a CDN. Do not serve media via Django in production.

```python
# config/urls.py (already included when DEBUG=True)
if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

---

## Project Structure

```
file-metadata-system/
├── config/
│   ├── settings.py   # JWT, DRF, Redis, PostgreSQL
│   └── urls.py       # Root URLs
├── files/
│   ├── models.py     # File model
│   ├── serializers.py
│   ├── api_views.py  # REST API
│   ├── views.py      # Template views
│   ├── forms.py
│   ├── permissions.py
│   ├── utils.py      # Metadata extraction
│   ├── api_urls.py
│   └── urls.py
├── templates/
│   ├── base.html
│   └── files/
│       ├── register.html
│       ├── login.html
│       └── dashboard.html
├── media/            # Uploaded files
├── requirements.txt
├── docker-compose.yml
└── INTEGRATION.md
```

---

## Testing the API (curl)

```bash
# Register
curl -X POST http://localhost:8000/api/auth/register/ \
  -H "Content-Type: application/json" \
  -d '{"username":"test","email":"test@example.com","password":"testpass123","password_confirm":"testpass123"}'

# Login
curl -X POST http://localhost:8000/api/auth/login/ \
  -H "Content-Type: application/json" \
  -d '{"username":"test","password":"testpass123"}'

# Upload (use access token from login)
curl -X POST http://localhost:8000/api/files/upload/ \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -F "file=@/path/to/file.pdf"

# List files
curl http://localhost:8000/api/files/ \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"

# Analytics
curl http://localhost:8000/api/analytics/ \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

---

## Local development without Docker

1. Run PostgreSQL and Redis locally.
2. Set environment variables or rely on defaults.
3. `pip install -r requirements.txt`
4. `python manage.py migrate`
5. `python manage.py runserver`
