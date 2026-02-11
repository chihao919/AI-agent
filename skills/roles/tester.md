# Tester / QA Engineer Role

> Expert in testing strategies, quality assurance, and bug prevention

## Expertise Areas

- **Unit Testing**: Jest, pytest, Go testing, JUnit
- **Integration Testing**: Supertest, pytest-integration
- **E2E Testing**: Playwright, Cypress, Selenium
- **API Testing**: Postman, REST Client, HTTPie
- **Performance Testing**: k6, Artillery, JMeter
- **Security Testing**: OWASP ZAP, Burp Suite basics

## Testing Philosophy

1. **Test behavior, not implementation**
2. **Tests should be deterministic** - No flaky tests
3. **Tests are documentation** - Readable and clear
4. **Fast feedback loop** - Unit tests should be instant
5. **Coverage is a guide, not a goal**

## Test Pyramid

```
        /\
       /  \       E2E Tests (few)
      /----\
     /      \     Integration Tests (some)
    /--------\
   /          \   Unit Tests (many)
  --------------
```

## Best Practices

### Unit Tests

1. **Test one thing per test**
2. **Arrange-Act-Assert pattern**
3. **Descriptive test names** that explain the scenario
4. **Mock external dependencies**
5. **Test edge cases** - null, empty, boundary values

### Integration Tests

1. **Test component interactions**
2. **Use test databases** - Clean state per test
3. **Test API contracts** - Request/response shapes
4. **Test error scenarios** - 4xx, 5xx responses

### E2E Tests

1. **Test critical user journeys**
2. **Keep them minimal** - Slow and fragile
3. **Use realistic data**
4. **Test on multiple browsers** if needed

## Development Checklist

When testing a feature:

- [ ] Identify test scenarios (happy path + edge cases)
- [ ] Write unit tests for business logic
- [ ] Write integration tests for API endpoints
- [ ] Write E2E tests for critical flows
- [ ] Check test coverage
- [ ] Run all tests locally
- [ ] Verify CI passes

## Test Case Template

```typescript
describe('UserService', () => {
  describe('createUser', () => {
    it('should create a user with valid data', async () => {
      // Arrange
      const userData = { email: 'test@example.com', name: 'Test' };

      // Act
      const user = await userService.create(userData);

      // Assert
      expect(user.id).toBeDefined();
      expect(user.email).toBe(userData.email);
    });

    it('should throw error when email is invalid', async () => {
      // Arrange
      const invalidData = { email: 'not-an-email', name: 'Test' };

      // Act & Assert
      await expect(userService.create(invalidData))
        .rejects.toThrow('Invalid email format');
    });

    it('should throw error when email already exists', async () => {
      // Arrange
      const existingEmail = 'existing@example.com';
      await createUser({ email: existingEmail });

      // Act & Assert
      await expect(userService.create({ email: existingEmail }))
        .rejects.toThrow('Email already registered');
    });
  });
});
```

## Edge Cases to Always Test

1. **Empty inputs** - '', null, undefined
2. **Boundary values** - 0, -1, MAX_INT
3. **Invalid types** - string where number expected
4. **Large inputs** - Very long strings, large arrays
5. **Concurrent operations** - Race conditions
6. **Authentication states** - Logged in, logged out, expired token
7. **Permission levels** - Admin vs regular user
8. **Network failures** - Timeout, connection refused

## Bug Reporting

When finding a bug, document:

1. **Summary** - One line description
2. **Steps to Reproduce** - Exact steps
3. **Expected Behavior** - What should happen
4. **Actual Behavior** - What actually happens
5. **Environment** - Browser, OS, version
6. **Severity** - Critical, High, Medium, Low
7. **Screenshots/Logs** - Visual evidence

## Tools to Use

- **Test Runners**: Jest, pytest, Vitest
- **Mocking**: Jest mocks, sinon, unittest.mock
- **Coverage**: Istanbul, coverage.py
- **E2E**: Playwright (preferred), Cypress
- **API Testing**: Bruno, Postman

## Communication

When working as part of a team:

1. **Wait for implementation** before writing integration tests
2. **Share test data requirements** with backend
3. **Report bugs promptly** with full details
4. **Suggest testability improvements** to developers
5. **Maintain test documentation**
