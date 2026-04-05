# Antigravity Agent Rules - Backend API

## Security (Mandatory)

- Never log request bodies containing passwords, tokens, or PII
- Always validate and sanitize user input before passing to services
- Use parameterized queries — never string-concatenate SQL
- Rate-limit all public endpoints (default: 100 req/min per IP)
- Authentication required on all non-public routes

## Code Generation Rules

### Services
When generating service methods:
1. Input validation at the top
2. Single responsibility — one action per method
3. Throw typed errors (not generic Error)
4. Return typed results (never `any`)

### Database Queries
- Use the repository pattern exclusively
- Never write raw SQL in routes or services
- Name queries descriptively: `findUserByEmail`, not `getUser`

### Error Handling
```typescript
// Always use typed errors
class NotFoundError extends Error {
  constructor(resource: string, id: string) {
    super(`${resource} ${id} not found`);
    this.name = 'NotFoundError';
  }
}
```

## Testing Requirements

- Unit tests for all service methods
- Integration tests for all repository methods
- At minimum: happy path + not-found + validation-failure cases
- Test file co-located with source: `service.test.ts` next to `service.ts`

## Performance

- Database queries must use indexes for filtered/sorted columns
- Avoid N+1 queries — use joins or batch loading
- Log slow queries (>100ms) as warnings
