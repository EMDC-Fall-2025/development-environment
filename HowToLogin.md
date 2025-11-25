# How to Login - Quick Guide

## Step 1: Create an Admin Account (If You Haven't)

You need to create an admin account first. Choose one method:

### Method A: Quick Script (Recommended)

```bash
docker-compose exec django-api /create_admin.sh admin@example.com admin123 Admin User
```

This creates:
- **Username/Email:** `admin@example.com`
- **Password:** `admin123`

### Method B: Interactive (You Choose Credentials)

```bash
docker-compose exec django-api python manage.py create_first_admin
```

This will prompt you for:
- Email address (username)
- Password
- First name
- Last name

### Method C: Auto-Create (For Next Time)

Add to your `.env` file:
```env
CREATE_ADMIN_USERNAME=admin@example.com
CREATE_ADMIN_PASSWORD=admin123
CREATE_ADMIN_FIRST_NAME=Admin
CREATE_ADMIN_LAST_NAME=User
```

Then restart: `docker-compose restart django-api`

---

## Step 2: Login

1. Go to: **http://localhost:7001/login/**
2. Enter your credentials:
   - **Email:** `admin@example.com` (or whatever you created)
   - **Password:** `admin123` (or whatever you set)

---

## Default Credentials (If Using Method A)

- **Email:** `admin@example.com`
- **Password:** `admin123`

---

## Troubleshooting

**"Invalid credentials" error?**
- Make sure you created the admin account first
- Check the account was created: `docker-compose logs django-api | grep "admin"`
- Try creating again with Method A above

**Can't access login page?**
- Make sure containers are running: `docker-compose ps`
- Check frontend is up: http://localhost:7001
- Check logs: `docker-compose logs web`

**Forgot your password?**
- Create a new admin with a different email
- Or update existing: `docker-compose exec django-api python manage.py create_first_admin --username admin@example.com --password NewPassword123!`

