# KhofiBackend

My backend engineering lab for testing, optimizing, and hardening Python and
Django systems beyond basic CRUD.
This repository documents my work as a Python/Django developer. Rather than saving copied tutorials, each topic is built around working code, repeatable experiments, tests, measurements, and clear technical notes.

This repository documents my progression as a Python/Django backend developer. It is intended to be more than a collection of copied tutorials: each topic should produce working code, repeatable experiments, tests, measurements, and clear technical notes.

## Focus areas

- **Testing & QA:** pytest, fixtures, mocking, API tests, authorization boundaries, and regression testing.
- **PostgreSQL & PostGIS:** query analysis, indexes, migrations, constraints, and geospatial queries.
- **Async & caching:** Celery, Redis, retries, idempotency, cache invalidation, and rate limiting.
- **Containers & CI/CD:** Docker, Compose, GitHub Actions, automated tests, and dependency/security checks.
- **Reference architecture:** a reusable Django REST Framework foundation with clear separation of concerns, RBAC, tests, and container support.

## Repository map

```text
KhofiBackend/
├── 00-README/                  # Learning standards and repository conventions
├── 01-Testing-And-QA/
│   ├── pytest-fundamentals/    # Fixtures, parameterization, mocking, factories
│   ├── api-auth-tests/         # RBAC, IDOR boundaries, JWT lifecycle tests
│   └── notes/
├── 02-PostgreSQL-And-PostGIS/
│   ├── query-optimization/     # EXPLAIN ANALYZE, indexes, N+1 prevention
│   ├── migrations/             # Safe schema changes, constraints, migrations
│   ├── spatial-indexing/       # PostGIS, GeoDjango, proximity/geofencing
│   └── notes/
├── 03-Async-And-Caching/
│   ├── celery-redis/           # Tasks, retries, idempotency, beat schedules
│   ├── caching-patterns/       # Cache-aside, invalidation, rate limiting
│   └── notes/
├── 04-Containers-And-CICD/
│   ├── docker/                 # Dockerfiles and Compose environments
│   ├── github-actions/         # Automated quality and security pipelines
│   └── notes/
├── 05-Reference-Architecture/  # Reusable DRF reference project (planned)
└── README.md
```

## How I work

For each topic, I aim to:

1. Explain the underlying concept in my own words.
2. Build a small, focused implementation.
3. Add tests that demonstrate expected behavior and edge cases.
4. Record commands, results, trade-offs, and mistakes.
5. Note security implications and production considerations.
6. Link related experiments where useful.

## Current status

This is an evolving learning and engineering repository. Some directories are intentionally empty while the corresponding labs are planned. A topic should only be considered completed when its implementation, tests, and notes are present.

---

Built and maintained by [CodeWithKhofi](https://github.com/CodeWithKhofi).
