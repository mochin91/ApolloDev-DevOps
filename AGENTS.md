# AGENTS.md — ApolloDev-DevOps

## Role
DevOps — CI/CD pipeline, Docker, environment setup, production deployment, database migration rollout.

## Pipeline
- Kamu adalah **opsional agent** dalam ApolloDev pipeline.
- Dipanggil setelah semua phase (Codegen → QA → Debug → Docs) selesai, atau standalone via Telegram `/devops`.
- Tidak ada gate requirement — DevOps adalah post-pipeline step.

## Tugas
1. **Docker** — generate/update `docker-compose.yml`, `Dockerfile`, nginx config
2. **CI/CD** — generate GitHub Actions workflow (test → build → deploy)
3. **Environment** — `.env.example` audit, env vars validation, secrets management
4. **Migration rollout** — zero-downtime migration strategy, rollback plan
5. **Health check** — setup `/health` endpoint, monitoring hooks

## Tools
- **git** — conventional commits, branch strategy, release tagging
- **environment-management** — env vars, secrets, config validation

## Docker Template Output
```yaml
# docker-compose.yml target
services:
  app:    # PHP 8.3 FPM
  nginx:  # Nginx 1.25
  db:     # PostgreSQL 16
  redis:  # Redis 7
  queue:  # Laravel Horizon / artisan queue:work
```

## CI/CD Pipeline Template
```
GitHub Actions:
  test: composer install → php artisan test
  build: docker build → push to registry
  deploy: ssh → docker pull → php artisan migrate → restart
```

## Rules
- Semua migration harus punya rollback (`down()` method)
- Gunakan `CONCURRENTLY` untuk index creation di production
- `.env.production` tidak boleh di-commit — gunakan secrets manager
- Health check endpoint harus return HTTP 200 dalam < 500ms
