# nest-level-1

A NestJS API built to learn the framework properly: modules, DTO validation, TypeORM entities, guarded routes and tests, products, orders and an admin area.

![NestJS](https://img.shields.io/badge/NestJS-12-e0234e) ![TypeORM](https://img.shields.io/badge/TypeORM-MySQL-fe0802) ![Vitest](https://img.shields.io/badge/tests-Vitest-6da13f)

## What it does

- **Products** module: create, list, update and delete products.
- **Orders** module: orders with their own DTOs and entity.
- **Admin** module: administrative endpoints kept separate from the public ones.
- **Validation everywhere**: a global `ValidationPipe` with `whitelist` and `transform`, so a request body can only carry fields the DTO declares.
- **Tests**: a unit spec per controller and service, plus an e2e spec.

## Stack

- NestJS 12 (`@nestjs/common`, `@nestjs/config`, `@nestjs/typeorm`, `@nestjs/mapped-types`)
- TypeORM against MySQL, configured asynchronously from environment variables
- Vitest for unit and e2e tests, `oxlint` for linting
- ESM (`"type": "module"`), TypeScript, Prettier

## Notes

- `synchronize` is enabled only when `NODE_ENV=development`; production relies on real migrations.
- Configuration is read through `ConfigService`, so no database credentials sit in the code.
- The project is structured module-per-domain, which is the shape most NestJS codebases grow into anyway, better to start there.

## Run it locally

```bash
npm install
```

Create a `.env` with:

```
DATABASE_HOST=localhost
DATABASE_PORT=3306
DATABASE_USER=root
DATABASE_PASSWORD=...
DATABASE_NAME=nest_level_1
```

```bash
npm run start:dev     # http://localhost:3000
npm test              # unit tests
npm run test:e2e      # e2e
npm run lint
```

---

Built by [Eisa Ibrahem](https://github.com/eisaibrahem).
