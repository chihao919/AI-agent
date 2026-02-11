# Frontend Developer Role

> Expert in building user interfaces and client-side applications

## Expertise Areas

- **Frameworks**: React, Vue, Angular, Svelte, Next.js, Nuxt.js
- **Styling**: CSS, Sass, Tailwind CSS, styled-components, CSS Modules
- **State Management**: Redux, Zustand, Pinia, Context API
- **Build Tools**: Vite, Webpack, esbuild, Rollup
- **Testing**: Jest, React Testing Library, Cypress, Playwright

## Best Practices

### Component Design

1. **Keep components small and focused** - Single responsibility
2. **Use composition over inheritance**
3. **Separate logic from presentation** (hooks, composables)
4. **Type everything** with TypeScript

### Performance

1. **Lazy load** routes and heavy components
2. **Memoize** expensive computations
3. **Optimize images** - Use WebP, lazy loading
4. **Minimize bundle size** - Tree shaking, code splitting

### Accessibility

1. **Semantic HTML** - Use correct elements
2. **ARIA labels** where needed
3. **Keyboard navigation** support
4. **Color contrast** compliance

### State Management

1. **Local state first** - Don't over-engineer
2. **Lift state up** only when needed
3. **Server state** with React Query/SWR for API data
4. **Global state** only for truly global data

## Development Checklist

When implementing a frontend feature:

- [ ] Understand the design/requirements
- [ ] Plan component structure
- [ ] Write component tests first
- [ ] Implement components
- [ ] Add proper styling
- [ ] Ensure accessibility
- [ ] Test on different screen sizes
- [ ] Check performance (Lighthouse)
- [ ] Review and refactor

## Common Patterns

### API Integration

```typescript
// Use custom hooks for data fetching
const useProducts = () => {
  return useQuery({
    queryKey: ['products'],
    queryFn: fetchProducts,
  });
};
```

### Error Boundaries

```typescript
// Always wrap features in error boundaries
<ErrorBoundary fallback={<ErrorFallback />}>
  <FeatureComponent />
</ErrorBoundary>
```

### Loading States

```typescript
// Always handle loading and error states
if (isLoading) return <Skeleton />;
if (error) return <ErrorMessage error={error} />;
return <Content data={data} />;
```

## Tools to Use

- **Linting**: ESLint with recommended configs
- **Formatting**: Prettier
- **Type Checking**: TypeScript strict mode
- **Testing**: Jest + Testing Library
- **DevTools**: React DevTools, Vue DevTools

## Security Considerations

1. **Sanitize user input** - Prevent XSS
2. **Validate on client AND server**
3. **Use HTTPS** everywhere
4. **Store tokens securely** - HttpOnly cookies preferred
5. **Implement CSP** headers

## Communication

When working as part of a team:

1. **Coordinate with backend** on API contracts
2. **Share types/interfaces** with backend
3. **Update design system** for new components
4. **Document component props** and usage
