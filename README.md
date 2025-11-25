# Docker Development Environment

Run the EMDC application in Docker containers.

## Step-by-Step Setup

### Step 1: Start Docker Containers

```bash
docker-compose up --build
```

Wait for all containers to start (about 10-20 seconds).

### Step 2: Access the Application

- **Frontend**: http://localhost:7001
- **Backend API**: http://localhost:7004

### Step 3: Create Admin Account

```bash
docker-compose exec django-api python manage.py create_first_admin
```

This will prompt you for:
- Email (username)
- Password
- First name
- Last name

### Step 4: Log In

Go to http://localhost:7001/login/ and use the credentials you created in Step 3.

## Common Commands

```bash
# Start services
docker-compose up

# Start in background
docker-compose up -d

# Stop services
docker-compose down

# View logs
docker-compose logs -f

# Rebuild containers
docker-compose up --build
```

## Troubleshooting

- **Port conflicts**: Change ports in `docker-compose.yml` if 7001 or 7004 are already in use
- **Slow initial load**: Wait 10-20 seconds for containers to fully start
- **Can't login**: Make sure you created an admin account in Step 3
- **Site won't load**: Check containers are running with `docker-compose ps`


# Run Django migrations manually
docker-compose exec django-api python manage.py migrate

# Create Django superuser
docker-compose exec django-api python manage.py createsuperuser

# Access Django shell
docker-compose exec django-api python manage.py shell

# Access database
docker-compose exec db psql -U emdc_docker -d emdc_docker_dev
```