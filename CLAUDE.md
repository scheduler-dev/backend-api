# Backend API

Node.js + TypeScript REST API with PostgreSQL.

## Project Structure

```
src/
├── routes/       # Express route handlers
├── services/     # Business logic layer
├── repositories/ # Database access layer
├── middleware/   # Auth, validation, logging
├── types/        # TypeScript type definitions
└── utils/        # Shared helpers
```

## Development

```bash
npm install
npm run dev       # Start with hot reload
npm test          # Run tests
npm run migrate   # Run database migrations
npm run build     # Production build
```

## Architecture Rules

- Routes are thin: validate input, call service, return response
- Services contain business logic; no direct DB access
- Repositories handle all SQL queries
- Never return internal errors to clients — use getUserFriendlyError()
- All endpoints must be authenticated unless explicitly public

## Database

PostgreSQL via node-postgres (`pg`). Migrations in `migrations/`.

```bash
npm run migrate:up     # Apply pending migrations
npm run migrate:down   # Rollback last migration
```

## API Conventions

- REST over HTTP/JSON
- Versioned routes: `/v1/resource`
- Error format: `{ error: string, code: string }`
- Success with data: `{ data: T }`
- Paginated: `{ data: T[], total: number, page: number }`
