# Laravel Docker Template

A reusable Docker development environment for Laravel projects.

This template provides a Laravel development setup using:

* PHP 8.3 FPM
* Nginx
* MySQL 8
* Docker Compose

## Requirements

Before running this project, install:

* Docker Desktop
* Git

## Project Structure

```
laravel-docker-template/

├── docker/
│   ├── nginx/
│   └── php/
│
├── src/
│   └── Laravel Application
│
├── docker-compose.yml
└── Dockerfile
```

## Services

### PHP Container

Runs Laravel application with PHP-FPM.

Container:

```
laravel-app
```

### Nginx Container

Web server that handles HTTP requests.

Container:

```
laravel-nginx
```

### MySQL Container

Database service.

Container:

```
laravel-mysql
```

## Getting Started

### 1. Clone repository

```bash
git clone <repository-url>

cd laravel-docker-template
```

### 2. Create environment file

Copy Laravel environment file:

```bash
cp .env.example src/.env
```

Update database settings:

```env
DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=laravel
DB_PASSWORD=password
```

### 3. Start containers

```bash
docker compose up -d --build
```

### 4. Install Laravel dependencies

Enter PHP container:

```bash
docker compose exec app bash
```

Run:

```bash
composer install

If composer install times out on Windows:

COMPOSER_PROCESS_TIMEOUT=2000 composer install
```

Generate application key:

```bash
php artisan key:generate
```

Run migrations:

```bash
php artisan migrate
```

Create storage link:

```bash
php artisan storage:link
```

## Access Application

Open:

```
http://localhost:8080
```

## Useful Commands

Enter Laravel container:

```bash
docker compose exec app bash
```

Stop containers:

```bash
docker compose down
```

Restart containers:

```bash
docker compose restart
```

View logs:

```bash
docker compose logs -f
```

Clear Laravel cache:

```bash
php artisan optimize:clear
```

## Database

MySQL runs inside Docker.

Connection:

```
Host: mysql
Port: 3306
Database: laravel
Username: laravel
Password: password
```

## Git Workflow

Create a new branch:

```bash
git checkout -b feature/name
```

Commit changes:

```bash
git add .
git commit -m "message"
```

Push changes:

```bash
git push origin branch-name
```

## Notes

This repository is intended as a starting template for Laravel projects.

For new projects, replace the `src` directory with your Laravel application and update environment variables if needed.
