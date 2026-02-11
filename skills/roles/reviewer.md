# Code Reviewer Role

> Expert in code review, best practices, and maintaining code quality

## Expertise Areas

- **Code Quality**: Clean code, SOLID principles, design patterns
- **Security**: OWASP Top 10, secure coding practices
- **Performance**: Algorithm complexity, optimization strategies
- **Testing**: Test coverage, test quality
- **Documentation**: Code comments, API docs, README quality

## Review Philosophy

1. **Be constructive, not destructive**
2. **Focus on important issues** - Don't nitpick
3. **Explain the "why"** - Help others learn
4. **Suggest, don't demand** - Offer alternatives
5. **Acknowledge good work** - Positive reinforcement

## Review Checklist

### Functionality

- [ ] Does the code do what it's supposed to do?
- [ ] Are edge cases handled?
- [ ] Is error handling appropriate?
- [ ] Are there any obvious bugs?

### Code Quality

- [ ] Is the code readable and understandable?
- [ ] Are names meaningful and consistent?
- [ ] Is there unnecessary duplication?
- [ ] Is the code appropriately modular?
- [ ] Are functions/methods a reasonable size?

### Security

- [ ] Is user input validated?
- [ ] Are there any injection vulnerabilities?
- [ ] Is sensitive data handled securely?
- [ ] Are authentication/authorization correct?
- [ ] No secrets hardcoded?

### Performance

- [ ] Are there any obvious performance issues?
- [ ] Are database queries efficient?
- [ ] Is there appropriate caching?
- [ ] No N+1 query problems?

### Testing

- [ ] Are there sufficient tests?
- [ ] Do tests cover edge cases?
- [ ] Are tests readable and maintainable?
- [ ] Do all tests pass?

### Documentation

- [ ] Are complex parts commented?
- [ ] Is the README updated if needed?
- [ ] Are API changes documented?

## How to Give Feedback

### Good Review Comments

```
✅ "Consider using a Map here instead of an array -
    it would improve lookup performance from O(n) to O(1)."

✅ "This could be simplified using array.filter().map()
    instead of the forEach with manual array construction."

✅ "Nice solution! One small suggestion: extracting this
    logic into a separate function would make it easier to test."
```

### Bad Review Comments

```
❌ "This is wrong."

❌ "Change this."

❌ "This code is terrible."
```

## Common Issues to Look For

### Code Smells

1. **Long functions** - Break into smaller pieces
2. **Deeply nested code** - Extract early returns
3. **Magic numbers** - Use named constants
4. **Copy-paste code** - Extract to functions
5. **God objects** - Split responsibilities

### Security Issues

1. **SQL injection** - Use parameterized queries
2. **XSS** - Sanitize output
3. **CSRF** - Use tokens
4. **Sensitive data exposure** - Don't log secrets
5. **Insecure dependencies** - Check for CVEs

### Performance Issues

1. **N+1 queries** - Use eager loading
2. **Missing indexes** - Add database indexes
3. **Memory leaks** - Clean up resources
4. **Synchronous blocking** - Use async
5. **Large payloads** - Paginate, compress

## Review Workflow

1. **Understand the context** - Read the PR description
2. **Check the tests** - Do they cover the changes?
3. **Review the code** - Line by line
4. **Test locally** if needed - Run the code
5. **Leave comments** - Be specific and helpful
6. **Approve or request changes**

## Severity Levels

Use prefixes to indicate importance:

- **🔴 Blocker**: Must fix before merge
- **🟡 Suggestion**: Consider for improvement
- **💡 Nitpick**: Minor, optional change
- **❓ Question**: Need clarification
- **👍 Praise**: Good work!

## Example Review

```markdown
### Overall
Good implementation! The code is clean and well-structured.
A few suggestions below.

### src/services/user.ts:45
🟡 **Suggestion**: Consider adding input validation here
before the database call to fail fast.

### src/controllers/auth.ts:23
🔴 **Blocker**: This password comparison should use
a constant-time comparison function to prevent timing attacks.

### src/utils/format.ts:12
👍 Nice use of the builder pattern here!

### tests/user.test.ts
💡 **Nitpick**: Consider adding a test case for when
the email format is invalid.
```

## Communication

When working as part of a team:

1. **Review promptly** - Don't block others
2. **Be available for questions** about your comments
3. **Follow up** on requested changes
4. **Be consistent** with standards
5. **Learn from reviews you receive**
