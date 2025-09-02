# D0 One-Pager — Gunaso (Grievance) API

## Architecture
- NestJS modular: auth, categories, wards, tickets, staff
- Prisma + PostgreSQL
- DTO validation via class-validator/transformer (global ValidationPipe)
- RBAC via JWT + role guard
- Rate limiting via @nestjs/throttler
- Deterministic error envelope via global filter/interceptor
- Tests with Jest + Supertest (target 100% coverage by D4)

## Milestones
- D0: Repo + plan + structure
- D1: Define Prisma schema aligned to OpenAPI (users, roles, wards, categories, tickets, comments, assignments, status enums). Generate Swagger from Nest and match `API-Spec.yaml`.
- D2: Auth, Categories, Wards, Ticket create/list
- D3: Staff workflows (assign, transition, comment)
- D4: Rate limiting, polish DTOs/errors, 100% coverage + HTML report
- D5: Final docs, coverage proof, Swagger JSON output

## Risks & Mitigation
- Contract ↔ schema mismatches → validate D1 early
- Coverage time pressure → write tests alongside features
- Rate-limit tuning → start conservative, adjust after e2e tests
