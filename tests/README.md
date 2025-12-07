# Test Directory

This directory contains all test files organized by type.

## Structure

- **`unit/`** - Unit tests (individual functions/methods)
- **`integration/`** - Integration tests (module-to-module interactions)
- **`e2e/`** - End-to-end tests (full user workflows)

## Test Organization

### Unit Tests

```
tests/unit/
├── backend/
│   ├── test_user_service.py
│   ├── test_auth_utils.py
│   └── test_validators.py
└── frontend/
    ├── test_LoginForm.test.js
    ├── test_authService.test.js
    └── test_validators.test.js
```

**Purpose:** Test individual functions in isolation
**Tools:** Jest (JS), Pytest (Python), JUnit (Java)

### Integration Tests

```
tests/integration/
├── test_user_api.py           # API endpoint tests
├── test_database_queries.py   # Database operation tests
└── test_frontend_backend.py   # Frontend ↔ Backend integration
```

**Purpose:** Test how modules interact together
**Tools:** Pytest with fixtures, Supertest (Node.js)

### End-to-End Tests

```
tests/e2e/
├── user-login-flow.test.js
├── user-registration-flow.test.js
└── profile-update-flow.test.js
```

**Purpose:** Test complete user workflows from start to finish
**Tools:** Cypress, Playwright, Selenium

## Running Tests

### All Tests
```bash
npm test                  # Node.js
pytest tests/             # Python
mvn test                  # Java
go test ./...            # Go
```

### Specific Test Type
```bash
npm run test:unit         # Unit tests only
npm run test:integration  # Integration tests only
npm run test:e2e         # E2E tests only

pytest tests/unit/        # Python unit tests
pytest tests/integration/ # Python integration tests
```

### With Coverage
```bash
npm test -- --coverage    # Generate coverage report
pytest --cov=src tests/   # Python coverage
```

### Watch Mode (for development)
```bash
npm test -- --watch       # Re-run on file change
pytest-watch tests/       # Python watch mode
```

## Writing Tests

### Unit Test Example (Python)

```python
# tests/unit/test_user_service.py

import pytest
from src.backend.services import user_service

def test_validate_email_valid():
    """Test that valid email passes validation."""
    assert user_service.validate_email("user@example.com") == True

def test_validate_email_invalid():
    """Test that invalid email fails validation."""
    assert user_service.validate_email("invalid-email") == False

def test_validate_email_empty():
    """Test that empty email fails validation."""
    assert user_service.validate_email("") == False
```

### Unit Test Example (JavaScript)

```javascript
// tests/unit/test_validators.test.js

import { validateEmail } from '../../src/frontend/utils/validators';

describe('validateEmail', () => {
  it('should return true for valid email', () => {
    expect(validateEmail('user@example.com')).toBe(true);
  });

  it('should return false for invalid email', () => {
    expect(validateEmail('invalid-email')).toBe(false);
  });

  it('should return false for empty string', () => {
    expect(validateEmail('')).toBe(false);
  });
});
```

## Coverage Requirements

- **Minimum:** 80% code coverage
- **Target:** 90%+ code coverage
- **Critical functions:** 100% coverage

```bash
# Generate coverage report
npm test -- --coverage

# View detailed report
open coverage/lcov-report/index.html
```

## Best Practices

1. **One assertion per test** (or closely related assertions)
2. **Clear test names** - describe what is being tested
3. **Use setup/teardown** - `beforeEach()` / `afterEach()`
4. **Mock external dependencies** - don't hit real APIs/databases
5. **Test edge cases** - empty input, null, invalid data
6. **Keep tests fast** - should run in seconds
7. **Don't test implementation details** - test behavior

## Continuous Integration

Tests run automatically on every pull request. See `.github/workflows/` for CI configuration.

**PR Requirements:**
- ✅ All tests pass
- ✅ Coverage ≥ 80%
- ✅ No linting errors

See `CONTRIBUTING.md` for full testing requirements.
