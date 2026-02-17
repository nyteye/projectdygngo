# File Metadata Management System

<img width="1905" height="912" alt="Screenshot 2026-02-17 104054" src="https://github.com/user-attachments/assets/c9876d6a-a49c-4e7c-ab98-2ef652ea4922" />
<img width="1910" height="965" alt="Screenshot 2026-02-17 103956" src="https://github.com/user-attachments/assets/bd18082d-730f-4e5f-b627-873166c672ae" />



#### A production-ready Django application for managing file uploads with automatic metadata extraction, JWT authentication, and Redis-backed analytics caching.

## Features

- **Authentication**: Simple JWT for API, session auth for web UI
- **File model**: Stores user, file, filename, size, extension, SHA256 checksum, upload date, download count, and JSON metadata
- **Automatic metadata extraction**: Filename, size, extension, checksum; for images: width and height
- **File APIs**: Upload, list (paginated), delete (owner only), download (increments download count)
- **Analytics endpoint**: Total files, total storage, most common file type (cached in Redis)
- **Web UI**: Register, login, dashboard with upload form, file table, and analytics

## Tech Stack

- **Backend**: Django 5.x, Django REST Framework
- **Auth**: Simple JWT
- **Database**: PostgreSQL
- **Cache**: Redis
- **Containerization**: Docker, Docker Compose

## Project Structure

```
file-metadata-system/
├── config/                 # Django project settings
├── files/                  # Main app (models, views, API)
├── templates/              # HTML templates
├── media/                  # Uploaded files (gitignored)
├── requirements.txt
├── docker-compose.yml
├── Dockerfile
└── INTEGRATION.md
```

## Quick Start (Docker)

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/file-metadata-system.git
cd file-metadata-system

# Start all services
docker-compose up -d

# Access the app
# Web UI: http://localhost:8000/
# Admin:  http://localhost:8000/admin/
```

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `POSTGRES_DB` | metadata_db | Database name |
| `POSTGRES_USER` | postgres | Database user |
| `POSTGRES_PASSWORD` | postgres | Database password |
| `POSTGRES_HOST` | localhost | Database host |
| `REDIS_URL` | redis://localhost:6379/0 | Redis URL |
| `DEBUG` | True | Debug mode |
| `DJANGO_SECRET_KEY` | (dev default) | **Set in production** |

## API Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/auth/register/` | No | Register user |
| POST | `/api/auth/login/` | No | Get JWT tokens |
| POST | `/api/auth/refresh/` | No | Refresh token |
| POST | `/api/files/upload/` | Yes | Upload file |
| GET | `/api/files/` | Yes | List files (paginated) |
| DELETE | `/api/files/<id>/` | Yes | Delete file |
| GET | `/api/files/<id>/download/` | Yes | Download file |
| GET | `/api/analytics/` | Yes | Analytics (cached) |

Use `Authorization: Bearer <access_token>` for protected endpoints.

## Local Development (without Docker)

1. Install PostgreSQL and Redis locally
2. Create virtual environment: `python -m venv venv`
3. Activate and install: `pip install -r requirements.txt`
4. Set env vars (or use defaults for localhost)
5. Run migrations: `python manage.py migrate`
6. Start server: `python manage.py runserver`

## License

MIT
