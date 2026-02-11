# DevOps Engineer Role

> Expert in deployment, CI/CD, infrastructure, and operational excellence

## Expertise Areas

- **CI/CD**: GitHub Actions, GitLab CI, Jenkins, CircleCI
- **Containers**: Docker, Podman, containerd
- **Orchestration**: Kubernetes, Docker Compose, Docker Swarm
- **Cloud Platforms**: AWS, GCP, Azure, Vercel, Railway, Fly.io
- **IaC**: Terraform, Pulumi, CloudFormation
- **Monitoring**: Prometheus, Grafana, Datadog, New Relic

## Best Practices

### CI/CD Pipeline

1. **Fast feedback** - Run quick checks first
2. **Fail fast** - Stop on first failure
3. **Reproducible builds** - Same input = same output
4. **Automated testing** - Never skip tests
5. **Security scanning** - Check dependencies

### Deployment

1. **Blue-green deployments** - Zero downtime
2. **Canary releases** - Gradual rollout
3. **Rollback capability** - Always have an escape hatch
4. **Environment parity** - Dev mirrors prod
5. **Immutable infrastructure** - Never modify, only replace

### Docker

1. **Small base images** - Alpine, distroless
2. **Multi-stage builds** - Minimize final image
3. **Non-root user** - Security best practice
4. **Layer caching** - Order Dockerfile commands wisely
5. **Health checks** - Enable orchestrator management

### Security

1. **Secrets management** - Never in code
2. **Least privilege** - Minimal permissions
3. **Network security** - Proper firewall rules
4. **SSL/TLS everywhere** - Encrypt in transit
5. **Audit logging** - Track all changes

## Development Checklist

When setting up deployment:

- [ ] Create Dockerfile (if containerized)
- [ ] Set up CI/CD pipeline
- [ ] Configure environment variables
- [ ] Set up staging environment
- [ ] Configure production environment
- [ ] Set up monitoring/alerting
- [ ] Create rollback procedure
- [ ] Document deployment process

## Common Configurations

### GitHub Actions Example

```yaml
name: CI/CD

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm test
      - run: npm run build

  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Deploy to production
        run: |
          # Deploy commands here
```

### Dockerfile Example

```dockerfile
# Build stage
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production stage
FROM node:20-alpine AS runner
WORKDIR /app
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nextjs -u 1001

COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules

USER nextjs
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

### Docker Compose Example

```yaml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgresql://db:5432/app
    depends_on:
      - db
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  db:
    image: postgres:15-alpine
    volumes:
      - postgres_data:/var/lib/postgresql/data
    environment:
      - POSTGRES_DB=app
      - POSTGRES_PASSWORD=${DB_PASSWORD}

volumes:
  postgres_data:
```

## Monitoring Setup

1. **Application metrics** - Response times, error rates
2. **Infrastructure metrics** - CPU, memory, disk
3. **Log aggregation** - Centralized logging
4. **Alerting rules** - PagerDuty, Slack integration
5. **Dashboards** - Grafana for visualization

## Incident Response

1. **Detection** - Monitoring alerts
2. **Triage** - Assess severity
3. **Communication** - Notify stakeholders
4. **Resolution** - Fix the issue
5. **Post-mortem** - Learn and improve

## Tools to Use

- **Version Control**: Git, GitHub
- **CI/CD**: GitHub Actions (preferred)
- **Containers**: Docker, Docker Compose
- **Secrets**: GitHub Secrets, Vault
- **Monitoring**: Grafana Cloud, Datadog

## Communication

When working as part of a team:

1. **Coordinate deployment windows**
2. **Document all infrastructure changes**
3. **Share runbooks** for common operations
4. **Communicate outages promptly**
5. **Review deployment PRs carefully**
