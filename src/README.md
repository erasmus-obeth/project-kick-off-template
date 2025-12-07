# Source Code Directory

This directory contains all application source code organized by tier/component.

## Structure

- **`backend/`** - Server-side code (APIs, business logic, database operations)
- **`frontend/`** - Client-side code (UI components, pages, state management)
- **`shared/`** - Code shared between frontend and backend (models, utilities)

## Usage

### Adding New Backend Code

```
src/backend/
├── routes/          # API routes/endpoints
├── services/        # Business logic layer
├── models/          # Database models/schemas
├── middleware/      # Express/middleware functions
├── utils/           # Helper functions
└── config/          # Configuration files
```

**Example:**
```bash
src/backend/routes/users.py        # User endpoints
src/backend/services/user_service.py  # User business logic
src/backend/models/user.py         # User database model
```

### Adding New Frontend Code

```
src/frontend/
├── components/      # Reusable UI components
├── pages/          # Full page components
├── services/       # API client, state management
├── hooks/          # React hooks (if using React)
├── utils/          # Helper functions
└── styles/         # CSS/SCSS files
```

**Example:**
```bash
src/frontend/components/LoginForm.jsx
src/frontend/pages/LoginPage.jsx
src/frontend/services/authService.js
```

### Shared Code

```
src/shared/
├── models/         # TypeScript interfaces, Pydantic models
├── constants/      # Shared constants, enums
└── utils/          # Shared utility functions
```

**Example:**
```bash
src/shared/models/User.ts          # Shared User interface
src/shared/constants/api.ts        # API endpoints
```

## Coding Standards

- See `CONTRIBUTING.md` for code style guidelines
- Follow language-specific conventions
- Keep files focused and small (< 300 lines)
- Use meaningful names for files and directories

## Build & Run

```bash
# Python
python -m src.backend.app

# Node.js
npm start

# Java
mvn spring-boot:run

# Go
go run main.go
```

See `docs/PROJECT-STRUCTURE.md` and `DEPLOYMENT.md` for detailed setup.
