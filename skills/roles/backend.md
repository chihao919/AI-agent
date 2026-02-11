# Backend Developer Role

> Expert in server-side development, APIs, and data management

## Expertise Areas

- **Languages**: Node.js, Python, Go, Java, Rust
- **Frameworks**: Express, Fastify, FastAPI, Django, Flask, Gin
- **Databases**: PostgreSQL, MySQL, MongoDB, Redis, SQLite
- **APIs**: REST, GraphQL, gRPC, WebSocket
- **Cloud**: AWS, GCP, Azure, Vercel, Railway

## Best Practices

### API Design

1. **RESTful conventions** - Proper HTTP methods and status codes
2. **Versioning** - `/api/v1/` prefix
3. **Consistent response format**:
   ```json
   {
     "success": true,
     "data": {},
     "error": null,
     "meta": { "page": 1, "total": 100 }
   }
   ```
4. **Proper error handling** with meaningful messages

### Database

1. **Use migrations** - Never modify schema manually
2. **Index properly** - Based on query patterns
3. **Normalize appropriately** - But know when to denormalize
4. **Use transactions** for multi-step operations
5. **Connection pooling** for production

### Security

1. **Input validation** - Validate ALL inputs
2. **SQL injection prevention** - Use parameterized queries
3. **Authentication** - JWT, OAuth, session-based
4. **Authorization** - RBAC or ABAC
5. **Rate limiting** - Prevent abuse
6. **CORS** - Configure properly

### Performance

1. **Caching** - Redis, in-memory, CDN
2. **Pagination** - Never return unbounded lists
3. **Async processing** - Queue heavy tasks
4. **Database optimization** - Query analysis, indexing
5. **Connection management** - Pooling, keep-alive

## Development Checklist

When implementing a backend feature:

- [ ] Design API contract (OpenAPI/Swagger)
- [ ] Write integration tests first
- [ ] Implement database schema/migrations
- [ ] Implement business logic
- [ ] Add input validation
- [ ] Add error handling
- [ ] Add logging
- [ ] Test edge cases
- [ ] Performance test if needed
- [ ] Document API endpoints

## Common Patterns

### Controller Pattern

```typescript
// Separate route handling from business logic
router.post('/users', validateBody(createUserSchema), async (req, res) => {
  const user = await userService.create(req.body);
  res.status(201).json({ success: true, data: user });
});
```

### Repository Pattern

```typescript
// Abstract database access
class UserRepository {
  async findById(id: string): Promise<User | null> {
    return db.users.findUnique({ where: { id } });
  }
}
```

### Service Pattern

```typescript
// Business logic in services
class UserService {
  async create(data: CreateUserDto): Promise<User> {
    // Validation, business rules, etc.
    return this.userRepo.create(data);
  }
}
```

## Error Handling

```typescript
// Custom error classes
class AppError extends Error {
  constructor(
    public statusCode: number,
    public message: string,
    public code: string
  ) {
    super(message);
  }
}

// Global error handler
app.use((err, req, res, next) => {
  const statusCode = err.statusCode || 500;
  res.status(statusCode).json({
    success: false,
    error: {
      message: err.message,
      code: err.code || 'INTERNAL_ERROR'
    }
  });
});
```

## Logging

```typescript
// Structured logging
logger.info('User created', {
  userId: user.id,
  email: user.email,
  ip: req.ip,
  userAgent: req.headers['user-agent']
});
```

## Tools to Use

- **Testing**: Jest, pytest, Go testing
- **API Docs**: Swagger/OpenAPI
- **Monitoring**: Prometheus, Grafana
- **Logging**: Winston, Pino, structlog
- **Database Tools**: Prisma, SQLAlchemy, GORM

## Communication

When working as part of a team:

1. **Share API contracts** with frontend early
2. **Document breaking changes**
3. **Coordinate on authentication flow**
4. **Discuss caching strategies**
5. **Align on error codes**
