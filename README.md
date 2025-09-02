# Gunaso API (NestJS + Prisma)

## Stack
NestJS 10+, Prisma (PostgreSQL), Jest + Supertest, @nestjs/throttler

## Day 0 (Kickoff)
- Repo scaffolded with modules: auth, categories, wards, tickets, staff
- Prisma initialized; `.env.sample` added
- Global validation enabled
- One-pager plan included in `/docs/D0-one-pager.md`

## Run (will be finalized D2)
```bash
npm i
cp .env.sample .env # fill values
npm run start:dev
