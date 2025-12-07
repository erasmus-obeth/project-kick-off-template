# Contributing Guide

Welcome! This guide explains how to contribute to this project and follow our development workflow.

## Table of Contents

1. [Code of Conduct](#code-of-conduct)
2. [Getting Started](#getting-started)
3. [Development Workflow](#development-workflow)
4. [Making Changes](#making-changes)
5. [Testing](#testing)
6. [Submitting Changes](#submitting-changes)
7. [Code Review Process](#code-review-process)
8. [Coding Standards](#coding-standards)

---

## Code of Conduct

- Be respectful and constructive in all interactions
- Assume good intent from fellow contributors
- Report inappropriate behavior to maintainers
- Focus on the code, not the person

---

## Getting Started

### Prerequisites

- Git installed and configured
- GitHub account
- Project dependencies installed (see README.md or DEPLOYMENT.md)

### Setup Development Environment

1. **Fork the repository** on GitHub
2. **Clone your fork locally:**
   ```bash
   git clone https://github.com/YOUR-USERNAME/project-name.git
   cd project-name
   ```
3. **Add upstream remote:**
   ```bash
   git remote add upstream https://github.com/ORIGINAL-OWNER/project-name.git
   ```
4. **Install dependencies** (see project-specific instructions in docs/)
5. **Verify setup** by running tests:
   ```bash
   npm test        # or pytest / mvn test / go test
   ```

---

## Development Workflow

### 1. Create Issue from PROJECT-BOARD.csv

All work should be tracked as GitHub Issues. Use the templates:

- **Requirements:** Use `REQ.md` template
- **Design:** Use `DES.md` template
- **Implementation:** Use `DEV.md` template
- **Testing:** Use `TEST.md` template
- **Deployment:** Use `DEPL.md` template
- **Bug Reports:** Use `BUG.md` template

### 2. Create Feature Branch

Always work on a feature branch, never on `main` or `develop`:

```bash
git checkout develop
git pull upstream develop

# Feature branches
git checkout -b feature/DEV-123-login-page

# Bugfix branches
git checkout -b bugfix/DEV-456-auth-error

# Hotfix branches (only for production bugs)
git checkout -b hotfix/DEV-789-security-patch
```

**Branch Naming Convention:**
- `feature/ISSUE-ID-brief-description`
- `bugfix/ISSUE-ID-brief-description`
- `hotfix/ISSUE-ID-brief-description`

### 3. Work on Your Feature

- Make small, logical commits
- Write meaningful commit messages
- Test frequently
- Don't mix unrelated changes

**Commit Message Format:**
```
ISSUE-ID: Brief summary (50 chars max)

Detailed explanation of what changed and why (if needed).
Reference related issues: Relates to #123
```

Example:
```
DEV-123: Implement user login form

- Added login component with email/password fields
- Added form validation with error messages
- Connected to backend API endpoint
- Added unit tests for validation logic

Fixes #123
```

---

## Making Changes

### Follow Project Structure

See `docs/PROJECT-STRUCTURE.md` for folder organization:

- `src/` → Application source code
- `tests/` → Test files (unit, integration)
- `docs/` → Documentation

### Follow Coding Standards

- **Variable/function names:** Clear, descriptive, no abbreviations
  - ✅ `validateUserEmail()`
  - ❌ `valEm()` or `check_user_email_field_validation()`

- **Avoid:**
  - Hardcoded values (use config files instead)
  - Commented-out code (use Git history)
  - Console.log/print for debugging (use logging)
  - Deeply nested code (extract functions)

- **Do:**
  - Write self-documenting code
  - Add comments for "why", not "what"
  - Keep functions small and focused
  - Use type hints (Python/TypeScript)

### Handle Different Tech Stacks

Choose the relevant section and follow its guidelines:

#### Python
```python
# Use virtual environment
python -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run tests
pytest tests/ -v --cov=src
```

#### Node.js
```bash
# Install dependencies
npm install

# Run tests
npm test

# Linting
npm run lint
```

#### Java
```bash
# Build
mvn clean package

# Run tests
mvn test

# Code style
mvn spotless:check
```

#### Go
```bash
# Run tests
go test ./...

# Format code
go fmt ./...

# Lint
golangci-lint run ./...
```

---

## Testing

### Write Tests for All Changes

**Minimum Requirements:**
- ✅ Unit tests for new functions/methods
- ✅ Integration tests for API endpoints
- ✅ 80%+ code coverage

**Test Naming:**
```python
def test_validate_email_with_valid_input():
def test_validate_email_with_invalid_input():
def test_validate_email_edge_cases():
```

### Run Tests Before Committing

```bash
# Full test suite
npm test            # or pytest / mvn test / go test

# Specific test file
npm test LoginForm  # or pytest tests/test_auth.py

# With coverage
npm test -- --coverage
```

### Test Types Required

| Type | When | Example |
|------|------|---------|
| **Unit** | For every function | `test_calculateDiscount()` |
| **Integration** | API endpoints & module interactions | `test_login_endpoint_with_db()` |
| **System** | End-to-end user flows | `test_user_registration_flow()` |
| **Regression** | When fixing bugs | `test_fixed_bug_still_works()` |

---

## Submitting Changes

### Before Submitting: Pre-Commit Checklist

- [ ] Code written and tested locally
- [ ] Tests pass (npm test / pytest / etc.)
- [ ] No console.log/print statements (except logging)
- [ ] No hardcoded values
- [ ] No commented-out code
- [ ] Commit messages are clear
- [ ] Branch is up-to-date with `develop`

### Step 1: Sync with Upstream

```bash
git fetch upstream
git rebase upstream/develop
```

### Step 2: Push to Your Fork

```bash
git push origin feature/DEV-123-login-page
```

### Step 3: Create Pull Request

1. Go to GitHub and click **"Compare & pull request"**
2. Fill out the PR template completely:
   - **Type of change** (bug fix, feature, etc.)
   - **What does this PR do?** (clear description)
   - **Related issue** (link to GitHub issue)
   - **Tests** (what was tested)
   - **Screenshots** (if UI change)
   - **Breaking changes** (if any)
   - **Deployment notes** (if any)

### PR Template Sections

Every PR must include:

```markdown
## Type of change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation

## Related Issue
Fixes #123

## Testing
- Unit tests: ✅ Passed
- Integration tests: ✅ Passed
- Coverage: 85%

## Checklist
- [ ] Tests pass
- [ ] No hardcoded values
- [ ] Code follows style guide
- [ ] PR reviewed before merge
```

---

## Code Review Process

### For Authors

1. **Respond to feedback promptly**
2. **Don't take criticism personally** - focus on improving code quality
3. **Push review changes to same branch** (don't create new PR)
4. **Request re-review** after making changes
5. **Address all comments** before approval

### For Reviewers

1. **Check code quality** - style, clarity, logic
2. **Verify tests** - do they cover the changes?
3. **Look for edge cases** - what could break?
4. **Ask questions** - if code is unclear
5. **Approve once satisfied**

### Approval Requirements

- ✅ Minimum 1 reviewer approval
- ✅ All tests passing
- ✅ No conflicts with `develop` branch
- ✅ Code review comments addressed

### Merging

- Maintainers handle merging (usually via "Squash and Merge")
- Branch is deleted after merge
- Linked issue is closed automatically

---

## Coding Standards

### Style Guide by Language

#### Python
```python
# PEP 8 compliant
def validate_user_email(email: str) -> bool:
    """Check if email format is valid."""
    if not email or "@" not in email:
        return False
    return True

# Use type hints
name: str = "John"
age: int = 25
users: List[dict] = []
```

#### JavaScript/TypeScript
```typescript
// Use camelCase for variables/functions
const validateUserEmail = (email: string): boolean => {
  return email.includes("@");
};

// Use PascalCase for classes/components
class UserValidator {}
const UserProfile = (props) => {};

// Use meaningful names
const isEmailValid = validateUserEmail(email);
```

#### Java
```java
// Use PascalCase for classes, camelCase for methods
public class UserValidator {
    public boolean validateEmail(String email) {
        return email.contains("@");
    }
}

// Clear variable names
private String userEmail;
private boolean isEmailVerified;
```

#### Go
```go
// Use CamelCase (capital for exported, lowercase for private)
func ValidateEmail(email string) bool {
    return strings.Contains(email, "@")
}

func validateEmail(email string) bool {
    // private function
}

// Clear variable names
var userName string
var isEmailValid bool
```

### Error Handling

**Don't:**
```python
try:
    result = risky_operation()
except:
    pass  # ❌ Silently swallow errors
```

**Do:**
```python
try:
    result = risky_operation()
except ValueError as e:
    logger.error(f"Invalid value: {e}")
    return None
except Exception as e:
    logger.exception(f"Unexpected error: {e}")
    raise
```

---

## Common Issues & Solutions

### My branch has conflicts

```bash
git fetch upstream
git rebase upstream/develop
# Resolve conflicts in your editor
git add .
git rebase --continue
git push origin feature/my-feature --force
```

### I committed to wrong branch

```bash
git reset HEAD~1  # Undo last commit (keep changes)
git checkout correct-branch
git commit -m "message"
```

### Tests fail locally but pass in CI/CD

- Check environment variables (`.env` file)
- Verify database setup
- Check Node/Python version matches CI
- Clear caches: `npm cache clean` / `pip cache purge`

### How do I add a new test?

See `docs/SDLC-MASTER.md` Phase 4 (Testing) for detailed guidance.

---

## Questions?

- **Documentation:** Check `docs/SDLC-MASTER.md`, `docs/PROJECT-STRUCTURE.md`, `BEGINNER-GUIDE.md`
- **Project Board:** See `docs/PROJECT-BOARD.csv` for task examples
- **Issues:** Create a GitHub issue or comment on existing ones
- **Chat:** Contact maintainers (see README.md)

**Thank you for contributing!** 🎉

