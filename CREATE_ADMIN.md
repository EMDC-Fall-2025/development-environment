# How to Create Admin Account in Docker

You have **3 options** - choose whichever you prefer:

## Option 1: Auto-Create via .env File (Easiest) 

**Best for**: First-time setup, development environments

1. Edit your `.env` file in `development-environment/`:
```env
CREATE_ADMIN_USERNAME=admin@example.com
CREATE_ADMIN_PASSWORD=SecurePassword123!
CREATE_ADMIN_FIRST_NAME=Admin
CREATE_ADMIN_LAST_NAME=User
```

2. Start your containers:
```bash
docker-compose up --build
```

The admin account will be created **automatically** when the container starts (only if it doesn't already exist).

**Pros**: 
- No manual steps needed
- Works every time you start containers
- Great for development

**Cons**: 
- Password is in plain text in `.env` (fine for dev, not production)

---

## Option 2: Use Django Management Command Directly

**Best for**: When you want full control or interactive prompts (works inside and outside Docker)

1. Start your containers:
```bash
docker-compose up
```

2. Run the Django command:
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

**Pros**: 
- Most flexible
- Can use interactively
- Same command works outside Docker too

**Cons**: 
- Longest command to type

---

## Quick Comparison

| Method | When to Use | Command |
|--------|-------------|---------|
| **Option 1** (.env) | First setup, dev environment | Just add to `.env` and start containers |
| **Option 2** (Django cmd) | Full control needed | `docker-compose exec django-api python manage.py create_first_admin` |

---

## Which Should I Use?

- **First time setting up?** → Use **Option 1** (add to `.env`)
- **Already have containers running?** → Use **Option 2** or **Option 3**
- **Want to create multiple admins?** → Use **Option 2** or **Option 3**
- **Production environment?** → Use **Option 3** (don't put passwords in `.env`)

---

## Troubleshooting

**"Admin already exists" error?**
- The command won't overwrite existing admins
- Re-run with `--password` to update:  
  `docker-compose exec django-api python manage_first_admin --username existing@email.com --password NewPassword123!`

**Can't connect to container?**
- Make sure containers are running: `docker-compose ps`
- Wait a few seconds after `docker-compose up` for containers to be ready

