# RepoReef API

> REST API powering RepoReef — open-source project discovery, contributor onboarding, and team collaboration.

![Language](https://img.shields.io/badge/Go-1.26-00ADD8?logo=go&logoColor=white)
![Status](https://img.shields.io/badge/status-active-brightgreen)
[![CI](https://github.com/eraygdev/reporeef-api/actions/workflows/ci.yml/badge.svg)](https://github.com/eraygdev/reporeef-api/actions/workflows/ci.yml)

[![Stars](https://img.shields.io/github/stars/eraygdev/reporeef-api?style=flat)](https://github.com/eraygdev/reporeef-api/stargazers)
[![Forks](https://img.shields.io/github/forks/eraygdev/reporeef-api?style=flat)](https://github.com/eraygdev/reporeef-api/network/members)
[![Pull Requests](https://img.shields.io/github/issues-pr/eraygdev/reporeef-api?label=PRs%20open)](https://github.com/eraygdev/reporeef-api/pulls)
[![Closed PRs](https://img.shields.io/github/issues-pr-closed/eraygdev/reporeef-api?label=PRs%20closed)](https://github.com/eraygdev/reporeef-api/pulls?q=is%3Apr+is%3Aclosed)

---

## Overview

RepoReef API is the backend service for [reporeef.com](https://reporeef.com), built in Go 1.26 with Gin and PostgreSQL (`pgx/v5`). It handles GitHub OAuth 2.0 authentication, stateless JWT sessions with onboarding enforcement, project publishing, multi-criteria discovery, and contributor approval workflows.

The service is designed for production resilience and low operational overhead: database calls are wrapped in a `gobreaker` circuit breaker, static lookups (categories, public repo checks, and dynamic XML sitemaps) are cached in memory, and public ingress is isolated behind a Cloudflare Tunnel with strict OWASP security headers and IP-based rate limiting.

## Architecture

Requests enter through Cloudflare Edge and `cloudflared` directly to the Gin HTTP server (`127.0.0.1:8080`), passing through panic recovery, Sentry sampling, structured `slog` logging (`X-Request-ID`), token-bucket rate limiting, a 1 MB body cap, security headers, and CORS before reaching handlers and PostgreSQL.

```text
Client (reporeef.com)
  │
  ▼
Cloudflare Edge ──▶ cloudflared (Docker) ──▶ Gin Server (:8080)
                                               │
        ┌──────────────────────────────────────┼──────────────────────────────────────┐
        ▼                                      ▼                                      ▼
  Middlewares                             In-Memory Caches                       PostgreSQL (Neon)
  - Recovery + Sentry (20% sample)        - Categories (5m TTL)                  - gobreaker Circuit Breaker
  - RequestLogger (slog + X-Request-ID)   - GitHub Public Repo Check (5m TTL)    - Pooled Runtime Role (CRUD)
  - Rate Limiter (5 req/s, burst 10)      - Sitemap XML (24h TTL)                - Direct Owner Role (Migrations)
  - Body Limit (1 MB) & OWASP Headers
```

## Features

- **GitHub OAuth & Onboarding Gate** — Authenticates users via GitHub OAuth 2.0 with single-use CSRF state tokens, issues 7-day HS256 JWTs (supporting zero-downtime `JWT_SECRET_PREVIOUS` rotation), and enforces initial username onboarding with a 48-hour rename cooldown.
- **Project Discovery & Hot Ranking** — Supports escaped `ILIKE` search, `AND`/`OR` multi-category filtering, pagination, and `hot` (gravity time-decay), `trending` (24h stars), `popular`, and `newest` sorting.
- **Transactional Limits & Contributor Workflows** — Uses PostgreSQL advisory locks (`pg_advisory_xact_lock`) for per-user project limits (max 10), `FOR UPDATE` row locks for contributor slot enforcement (`5/10/20/50`), premium join messages, 6-hour throttled `last_seen_at` tracking, and owner-managed WhatsApp invite links.
- **Input Validation & Abuse Protection** — Combines bilingual (Turkish/English + leet-speak) exact-word profanity filtering, HTML/script sanitization, GitHub public repository verification (`git-upload-pack`), and 2 MB GitHub image size validation.
- **Observability & Automated Security** — Emits structured JSON logs (`slog`), captures sampled Sentry events, writes DB `audit_logs`, and runs CI (`go test -race`, `golangci-lint`, `gosec` SARIF upload) alongside scheduled weekly OWASP ZAP DAST scans.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Language | Go 1.26 |
| Framework | Gin (`v1.12.0`) |
| Database | PostgreSQL (Neon) via `pgx/v5` & `golang-migrate` |
| Cache | In-memory (`sync.RWMutex` for categories, repo checks, and `sitemap.xml`) |
| Resilience & Monitoring | `sony/gobreaker/v2`, `golang.org/x/time/rate`, `log/slog`, Sentry |
| Container | Docker (`alpine:3.20` multi-stage, non-root) & `cloudflare/cloudflared` |
| Testing & Security | Go `testing` (`-race`), `golangci-lint v2.15`, `gosec`, OWASP ZAP |

## Quick Start

### Prerequisites

- Go `1.26+`
- PostgreSQL database (pooled runtime role + direct owner role for migrations)
- `golang-migrate` CLI (for schema migrations)
- Docker & Docker Compose (optional, for containerized deployment with `cloudflared`)
- `jq` (optional, for filtered `make logs-*` commands)

### Installation

```bash
# Clone
git clone https://github.com/eraygdev/reporeef-api.git
cd reporeef-api

# Environment
cp .env.example .env
# Edit .env with your database URLs, JWT_SECRET, and GitHub OAuth credentials

# Apply database migrations (001 through 008)
make migrate-up

# Download dependencies and build binary
make build

# Run locally
make run
```

The service is now running at:

- API: <http://localhost:8080>
- Liveness probe: <http://localhost:8080/ping>
- Readiness probe: <http://localhost:8080/ready>

## Configuration

All configuration is managed via environment variables (see `.env.example`).

| Variable | Description | Default |
| --- | --- | --- |
| `PORT` | HTTP server listening port | `8080` |
| `ENV` | Runtime mode (`development` or `production`); controls log level, HSTS, trusted proxies, and `CF-Connecting-IP` | `development` |
| `DATABASE_URL` | Pooled PostgreSQL connection string for runtime CRUD operations (no DDL privileges) | `required` |
| `MIGRATE_DATABASE_URL` | Direct PostgreSQL owner connection string used by `make migrate-*` targets | `DATABASE_URL` |
| `JWT_SECRET` | Secret key used to sign and verify 7-day HS256 JWTs | `required` |
| `JWT_SECRET_PREVIOUS` | Optional previous JWT secret accepted during key rotation | `""` |
| `GITHUB_CLIENT_ID` | GitHub OAuth App client ID | `required` |
| `GITHUB_CLIENT_SECRET` | GitHub OAuth App client secret | `required` |
| `GITHUB_OAUTH_REDIRECT_URL` | GitHub OAuth callback URL | `required` |
| `FRONTEND_URL` | Primary frontend URL for OAuth redirects and CORS | `http://localhost:5173` |
| `ALLOWED_ORIGINS` | Comma-separated list of additional CORS allowed origins | `""` |
| `SENTRY_DSN` | Sentry DSN for error tracking and 10% trace sampling (disabled if empty) | `""` |
| `CLOUDFLARE_TUNNEL_TOKEN` | Cloudflare Zero Trust tunnel token for `cloudflared` in Docker Compose | `required` (Docker) |

## Usage

### API

```bash
# Health checks
curl -s http://localhost:8080/ping
# {"status":"ok"}

curl -s http://localhost:8080/ready
# {"db":"up","status":"healthy"}

# List projects (hot ranking)
curl -s "http://localhost:8080/api/v1/projects?sort=hot&limit=10"
# {"hasMore":false,"projects":[...]}

# Fetch categories and validation limits
curl -s http://localhost:8080/api/v1/categories
curl -s http://localhost:8080/api/v1/config

# Create a project (requires onboarded JWT)
curl -s -X POST http://localhost:8080/api/v1/projects \
  -H "Authorization: Bearer <YOUR_JWT_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "RepoReef API",
    "description": "Open-source project collaboration backend built with Go and PostgreSQL.",
    "githubUrl": "https://github.com/eraygdev/reporeef-api",
    "categoryIds": [3, 5, 19],
    "maxContributors": 10
  }'
```

## Project Structure

```text
reporeef-api/
├── cmd/
│   └── server/                 # Main entrypoint, Sentry setup, background cleanups, graceful shutdown
├── internal/
│   ├── app/                    # Router, handlers, middlewares, DB circuit breaker, caches, validation
│   └── profanity/              # Bilingual (TR/EN) exact-word and leet-speak profanity filter
├── migrations/                 # Sequential PostgreSQL up/down migrations (001–008)
├── .github/
│   ├── workflows/              # CI (build, vet, race tests, golangci-lint, gosec) & OWASP ZAP DAST
│   └── dependabot.yml          # Weekly gomod and GitHub Actions dependency updates
├── .dockerignore               # Excludes secrets, tests, and docs from Docker build context
├── .env.example                # Environment variable template
├── docker-compose.yml          # Backend + cloudflared tunnel stack
├── Dockerfile                  # Multi-stage static Alpine build (non-root appuser)
├── Makefile                    # Docker, jq log filtering, quality checks, and migration tasks
└── go.mod                      # Go 1.26 module dependencies
```

## Development

Common workflow commands from `Makefile`:

```bash
make check           # Run build + go vet + golangci-lint + race tests
make up              # Build and start backend + cloudflared via Docker Compose
make down            # Stop the Docker Compose stack
make restart         # Restart the backend container
make logs-errors     # Stream ERROR-level JSON logs via jq
make logs-slow       # Stream requests slower than 500ms via jq
make lint            # Run golangci-lint
make tidy            # Run go mod tidy
make migrate-up      # Apply pending SQL migrations
make migrate-version # Check active database migration version
```

## Testing

Unit tests cover validation rules, URL normalization, profanity filtering, HTML sanitization, contributor limits, and username cooldown logic (`internal/app/*_test.go` and `internal/profanity/*_test.go`):

```bash
make test            # Run: go test ./internal/... -race -coverprofile=coverage.out
make cover           # Print function-level coverage from coverage.out
```

## Deployment

The repository ships a multi-stage `Dockerfile` (`CGO_ENABLED=0`, stripped static binary on `alpine:3.20` running as non-root `appuser`) and a `docker-compose.yml` stack:

- `backend` binds strictly to `127.0.0.1:8080` with a `/ping` healthcheck and rotating JSON logs (`10m`, max 3 files).
- `cloudflared` connects outbound over HTTP/2 to Cloudflare Zero Trust using `CLOUDFLARE_TUNNEL_TOKEN`, exposing `https://api.reporeef.com` without opening public host ports.
- In `ENV=production`, Gin trusts RFC1918/loopback Docker peers and resolves real client IPs from `CF-Connecting-IP`.
- Database schema changes are applied separately via `make migrate-up` using `MIGRATE_DATABASE_URL`, keeping DDL permissions isolated from the runtime `DATABASE_URL` role.

```bash
docker compose up -d --build
```

## Roadmap

- [x] GitHub OAuth 2.0 flow, JWT secret rotation, and onboarding gate (`005_github_username_onboarding`)
- [x] Rate limiting, `gobreaker` DB circuit breaker, `gosec` SARIF, and weekly OWASP ZAP baseline scans
- [x] Contributor capacity limits, `last_seen_at` tracking, and project WhatsApp group links (`008_contributors_social`)
- [ ] Add HTTP handler integration tests with a test PostgreSQL instance

## License

No `LICENSE` file is currently included in this repository.

## Contact

Open an issue at [github.com/eraygdev/reporeef-api/issues](https://github.com/eraygdev/reporeef-api/issues).