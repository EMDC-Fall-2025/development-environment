# Quick Start Guide - Docker Setup

## Step 1: Start Docker (No .env file required!)

Navigate to the `development-environment` directory and run:

```bash
cd development-environment
docker-compose up --build
```

That's it! All settings have defaults, so you can start immediately.

## Step 2: Customize Settings (Optional)

**Only if you want to change the defaults**, create a `.env` file:

```bash
cp env.example .env
```

Then edit `.env` with your custom settings:
```env
POSTGRES_DB=emdc_docker_dev
POSTGRES_USER=emdc_docker
POSTGRES_PASSWORD=changeme
POSTGRES_PORT=5432
DEBUG=1
ALLOWED_HOSTS=*
DJANGO_SECRET_KEY=your-secret-key-here

# Optional: Auto-create admin account on first startup
CREATE_ADMIN_USERNAME=admin@example.com
CREATE_ADMIN_PASSWORD=SecurePassword123!
CREATE_ADMIN_FIRST_NAME=Admin
CREATE_ADMIN_LAST_NAME=User
```

## Step 3: Build and Run

```bash
docker-compose up --build
```

This will:
- Build the frontend and backend containers
- Start PostgreSQL database
- Run Django migrations automatically
- Create admin account (if configured in `.env`)
- Start all services

## Step 4: Access the Application

- **Frontend**: http://localhost:7001
- **Backend API**: http://localhost:7004
- **Database**: localhost:5433

## Step 5: Create Admin Account (If Not Auto-Created)

If you didn't set `CREATE_ADMIN_USERNAME` in `.env`, you have two options:

**Option A: Run the script**
```bash
docker-compose exec django-api /create_admin.sh admin@example.com SecurePassword123! Admin User
```

**Option B: Use Django command**
```bash
docker-compose exec django-api python manage.py create_first_admin
```

Then log in at http://localhost:7001/login/

> 💡 **See [CREATE_ADMIN.md](./CREATE_ADMIN.md) for all 3 options and detailed instructions**

## How CSRF & Cookies Work in Docker

The application uses **session-based authentication** with CSRF protection:

1. **CSRF Token**: Frontend automatically fetches from `/api/auth/csrf/` on page load
2. **Login**: Creates a session and sets an HttpOnly cookie
3. **Requests**: All POST/PUT/DELETE requests include CSRF token in `X-CSRFToken` header
4. **Session**: Cookie is automatically sent with each request

**Important**: Both frontend (localhost:7001) and backend (localhost:7004) must be on the same domain (localhost) for cookies to work properly.

See [AUTHENTICATION.md](./AUTHENTICATION.md) for more details.

## Useful Commands

```bash
# Stop all containers
docker-compose down

# View logs
docker-compose logs -f

# View logs for specific service
docker-compose logs -f django-api
docker-compose logs -f web

# Rebuild after code changes
docker-compose up --build

# Run commands in containers
docker-compose exec django-api python manage.py createsuperuser
docker-compose exec django-api python manage.py shell

# Create admin account manually
docker-compose exec django-api python manage.py create_first_admin
```

## Troubleshooting

**Port already in use?**
- Change ports in `docker-compose.yml` (lines 24, 37, 52)

**Database connection errors?**
- Wait 10-20 seconds for database to be ready
- Check logs: `docker-compose logs db`

**CORS errors?**
- Make sure `ALLOWED_HOSTS=*` in `.env` for development
- Check Django settings.py has localhost:7001 in CORS_ALLOWED_ORIGINS

**CSRF errors?**
- Clear browser cookies and refresh
- Check browser console for CSRF token fetch errors
- See [AUTHENTICATION.md](./AUTHENTICATION.md) for detailed troubleshooting

