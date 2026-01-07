# Testing

Pezzottify includes comprehensive testing at multiple levels.

## Catalog Server (Rust)

### Unit Tests

Run all unit tests:

```bash
cd catalog-server
cargo test
```

Run specific test:

```bash
cargo test <test_name>
```

### Test Structure

Tests are organized by module:

```
catalog-server/
├── tests/
│   ├── api/           # API endpoint tests
│   ├── auth/          # Authentication tests
│   ├── catalog/       # Catalog operations tests
│   └── search/        # Search tests
└── src/
    └── *_test.rs      # Unit tests alongside code
```

### Integration Tests

Higher-level tests that verify multiple components working together:

```bash
cargo test --test integration
```

### Test Database

Tests use an in-memory SQLite database for isolation.

### Coverage

Generate code coverage:

```bash
cargo tarpaulin --output-dir coverage
```

## Web Frontend (Vue 3)

### Unit Tests

```bash
cd web
npm test
```

### Component Tests

Vue component tests using Vue Test Utils:

```bash
npm run test:unit
```

### E2E Tests

End-to-end tests using Playwright:

```bash
npm run test:e2e
```

### Linting

```bash
npm run lint       # Run ESLint
npm run format     # Format with Prettier
```

### Test Configuration

```javascript
// vite.config.js
export default defineConfig({
  test: {
    environment: 'jsdom',
    include: ['src/**/*.test.js'],
    coverage: {
      provider: 'istanbul'
    }
  }
})
```

## Android App

### Unit Tests

```bash
cd android
./gradlew test
```

### Integration Tests

```bash
./run-integration-tests.sh
```

Requires Docker (spins up test catalog-server instance)

### Test Structure

```
android/
├── app/src/test/              # Unit tests
├── app/src/androidTest/       # Instrumented tests
└── remoteapi/src/integrationTest/  # API integration tests
```

### Continuous Integration

Tests run on every PR and push to main branch.

## Test Categories

### Unit Tests
- Individual function behavior
- Edge cases and error handling
- Mock external dependencies

### Integration Tests
- API endpoint behavior
- Database operations
- Authentication flow
- WebSocket connections

### E2E Tests
- Complete user flows
- UI interactions
- Cross-component behavior

## CI/CD Pipeline

### GitHub Actions

```yaml
# .github/workflows/ci.yml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run Rust tests
        run: cd catalog-server && cargo test
      - name: Run web tests
        run: cd web && npm test
      - name: Run Android tests
        run: cd android && ./gradlew test
```

### Quality Gates

- All tests must pass
- No new linting errors
- Coverage maintained or improved

## Test Data

### Dummy Catalog

Test data is available in `dummy-catalog/` directory:

```
dummy-catalog/
├── asis.zip                  # Test music files
├── goodbyeswingtime.zip
└── create.sh                 # Script to import test data
```

### Test Users

Pre-defined test users for development:
- Admin user for full access testing
- Regular user for standard testing

## Best Practices

1. **Write tests first**: TDD for new features
2. **Mock external services**: Avoid flaky tests
3. **Test edge cases**: Null values, error conditions
4. **Keep tests fast**: Unit tests < 1 second
5. **Use descriptive names**: Test intent should be clear
6. **Isolate tests**: No shared mutable state
7. **Test behavior, not implementation**: Focus on outputs
8. **Maintain coverage**: Don't decrease test coverage

## Reporting

### Test Reports

- Rust: `cargo test -- --nocapture`
- Web: `npm test -- --coverage`
- Android: HTML reports in `app/build/reports/`

### Coverage Reports

- Rust: `cargo tarpaulin --html`
- Web: `npm test -- --coverage`
- Android: JaCoCo reports
