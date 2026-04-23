# Docker Laravel with PostgreSQL

This repository is designed to make running a Laravel app with PostgreSQL easy and reproducible in any environment using Docker.

## Purpose

- Provide a minimal Docker-based Laravel environment
- Use PostgreSQL as the database backend
- Keep app code isolated in `./app`
- Avoid platform differences by using Docker images for PHP and PostgreSQL

## Repository structure

- `docker-compose.yml` — defines the app and database services
- `Dockerfile` — builds a PHP app image with Composer and PostgreSQL PHP extensions
- `.dockerignore` — excludes unnecessary files from Docker build context
- `app/` — mounted Laravel project directory

## How it works

### App service

- Builds from the provided `Dockerfile`
- Mounts `./app` into the container at `/var/www`
- On first start, if `./app` is empty, it bootstraps a fresh Laravel project
- Copies `.env.example` to `.env` when needed
- Generates an application key automatically
- Runs `php artisan serve --host=0.0.0.0 --port=8000`

### DB service

- Uses the official `postgres:15` image
- Exposes port `5432`
- Persists data in a named Docker volume `db_data`
- Uses environment variables to create a default database and user

## Run the stack

From the repository root:

```bash
docker compose up --build
```

Then visit:

```text
http://localhost:8000
```

## Notes

- If `./app` is empty, Docker will create a new Laravel project there.
- If you already have an existing Laravel project, place it inside `./app` before running `docker compose up`.
- Existing files in `./app` will not be overwritten.

## When using an existing Laravel project

1. Move your Laravel app into `app/`.
2. Confirm `app/.env` exists, or let the container copy `app/.env.example`.
3. Run:

```bash
docker compose up --build
```

If your project is already in the root and you want to keep it there, the current compose file is not configured for that. It is intentionally designed to isolate the Laravel application into `./app` so the repository can contain only infrastructure files.

## Customization

### Change PHP version

Edit `Dockerfile` and replace `FROM php:8.3-cli` with a different supported PHP CLI image.

### Change PostgreSQL version

Edit `docker-compose.yml` and replace `image: postgres:15` with a newer or older PostgreSQL image.

### Add Laravel packages

Install packages from inside the running container, or add them to `app/composer.json` and rebuild if needed.

## Cleanup

To stop and remove containers, networks, and volumes created by this compose file:

```bash
docker compose down -v
```

## Recommended workflow

- Add your Laravel app code to `app/`
- Keep database data in Docker volume `db_data`
- Use `docker compose up --build` for first start
- Use `docker compose up` for subsequent starts

## Troubleshooting

- If Laravel fails to start because `app/` is not empty, ensure the directory contains a valid Laravel project.
- If the database service fails, inspect logs with:

```bash
docker compose logs db
```

- If the app container fails, inspect logs with:

```bash
docker compose logs app
```

---

This repository is intentionally minimal so you can run Laravel with PostgreSQL on any machine that supports Docker.