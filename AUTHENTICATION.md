# Authentication & CSRF in Docker

## How Authentication Works

This application uses **session-based authentication** with cookies and CSRF protection:

1. **CSRF Token**: The frontend fetches a CSRF token from `/api/auth/csrf/` on startup
2. **Login**: When you log in, Django creates a session and sets an HttpOnly cookie
3. **Requests**: All POST/PUT/DELETE requests include the CSRF token in the `X-CSRFToken` header
4. **Session**: The session cookie is automatically sent with each request

## CSRF in Docker

### How It Works

1. **Frontend** (running on `localhost:7001`):
   - Automatically fetches CSRF token from `http://localhost:7004/api/auth/csrf/` on page load
   - Stores the token in a cookie (`csrftoken`)
   - Includes the token in all POST/PUT/DELETE requests

2. **Backend** (running in `django-api` container):
   - Sets CSRF cookie with `SameSite=Lax` and `HttpOnly=False` (so JavaScript can read it)
   - Validates the `X-CSRFToken` header on all state-changing requests
   - Trusts origins listed in `CSRF_TRUSTED_ORIGINS`

### Configuration

The Django settings are configured for Docker development:

```python
# Cookies work across localhost:7001 (frontend) and localhost:7004 (backend)
CSRF_TRUSTED_ORIGINS = [
    "http://localhost:7001",
    "http://localhost:7004",
    "http://127.0.0.1:7001",
    "http://127.0.0.1:7004",
]

CORS_ALLOWED_ORIGINS = [
    "http://localhost:7001",
    "http://127.0.0.1:7001",
]

CORS_ALLOW_CREDENTIALS = True
```

## Creating Your First Admin Account

### Option 1: Automatic Creation (Recommended for Development)

Add these to your `.env` file:

```env
CREATE_ADMIN_USERNAME=admin@example.com
CREATE_ADMIN_PASSWORD=SecurePassword123!
CREATE_ADMIN_FIRST_NAME=Admin
CREATE_ADMIN_LAST_NAME=User
```

The admin account will be created automatically when the container starts (only if it doesn't already exist).

### Option 2: Manual Creation After Startup

After starting the containers:

```bash
# Create admin interactively
docker-compose exec django-api python manage.py create_first_admin

# Or with command-line arguments
docker-compose exec django-api python manage.py create_first_admin \
    --username admin@example.com \
    --password SecurePassword123! \
    --first-name Admin \
    --last-name User
```

### Option 3: Using the Django Management Command

```bash
# Start containers (if not already running)
docker-compose up -d

# Interactive mode (will prompt for username, password, etc.)
docker-compose exec django-api python manage.py create_first_admin

# Or with all arguments
docker-compose exec django-api python manage.py create_first_admin \
  --username admin@example.com \
  --password SecurePassword123! \
  --first-name Admin \
  --last-name User
```

## Creating Other User Types

After logging in as an admin, you can create other users through the web interface:

- **Organizers**: Admin dashboard → Create Organizer
- **Judges**: Admin dashboard → Create Judge
- **Coaches**: Admin dashboard → Create Coach

### Shared Passwords for Judges/Organizers

Judges and Organizers use **shared passwords** (not individual passwords):

1. Log in as admin
2. Go to Admin dashboard
3. Set the shared password for Judges or Organizers
4. All judges/organizers can then log in with that shared password

## Troubleshooting

### CSRF Token Errors

If you see `403 Forbidden (CSRF token missing or incorrect)`:

1. **Check browser console**: Make sure the CSRF token is being fetched
2. **Check network tab**: Verify `/api/auth/csrf/` returns 200 OK
3. **Clear cookies**: Try clearing browser cookies and refreshing
4. **Check CORS**: Ensure `CORS_ALLOWED_ORIGINS` includes your frontend URL

### Session Not Persisting

If you get logged out immediately:

1. **Check cookie settings**: Ensure cookies aren't being blocked
2. **Check domain**: Make sure both frontend and backend are on the same domain (localhost)
3. **Check browser settings**: Disable "Block third-party cookies" for localhost

### Can't Create Admin Account

If admin creation fails:

1. **Check database**: Ensure migrations ran successfully
2. **Check logs**: `docker-compose logs django-api`
3. **Try manual creation**: Use Option 2 above
4. **Check if admin exists**: The script won't overwrite existing admins

## Security Notes

⚠️ **For Production**:

1. Set `CSRF_COOKIE_SECURE = True` (requires HTTPS)
2. Set `SESSION_COOKIE_SECURE = True` (requires HTTPS)
3. Use strong `DJANGO_SECRET_KEY`
4. Remove auto-admin creation from environment variables
5. Use proper domain names in `CSRF_TRUSTED_ORIGINS` and `CORS_ALLOWED_ORIGINS`

