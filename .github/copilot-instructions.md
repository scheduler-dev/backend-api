# GitHub Copilot Instructions - Backend API

## Stack
Node.js 20+ with TypeScript 5, Express.js, PostgreSQL (pg), Vitest for testing.

## Patterns to Follow

### Route Handler Pattern
```typescript
router.post('/users', authenticate, validate(createUserSchema), async (req, res, next) => {
  try {
    const user = await userService.create(req.body);
    res.status(201).json({ data: user });
  } catch (err) {
    next(err);  // Always pass to error middleware
  }
});
```

### Service Pattern
```typescript
export class UserService {
  constructor(private readonly userRepo: UserRepository) {}

  async create(input: CreateUserInput): Promise<User> {
    // Validate business rules
    const existing = await this.userRepo.findByEmail(input.email);
    if (existing) throw new ConflictError('User', 'email', input.email);

    // Delegate to repository
    return this.userRepo.create(input);
  }
}
```

### Repository Pattern
```typescript
export class UserRepository {
  async findByEmail(email: string): Promise<User | null> {
    const { rows } = await db.query(
      'SELECT * FROM users WHERE email = $1 LIMIT 1',
      [email]  // Always parameterized
    );
    return rows[0] ?? null;
  }
}
```

## Testing
Use Vitest. Mock repositories in service tests. Use real DB (test DB) in repository tests.

## Error Codes
Use consistent error codes: `NOT_FOUND`, `CONFLICT`, `VALIDATION_ERROR`, `UNAUTHORIZED`, `FORBIDDEN`
