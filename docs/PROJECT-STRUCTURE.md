---

# **Recommended Project Folder Structure**

Use this structure for ANY software project (Python, JavaScript, Java, Go, Rust, etc).

---

## **Universal Structure (Works for All Projects)**

```
project-name/
│
├── README.md                           # Project overview & quick start
├── CHANGELOG.md                        # Version history & releases
├── LICENSE                             # MIT, Apache, GPL, etc
├── .gitignore                          # Files to ignore in Git
│
├── docs/                               # Documentation (all phases)
│   ├── requirements.md                 # Phase 1: Requirements spec
│   ├── design.md                       # Phase 2: Design spec
│   ├── architecture.png                # Architecture diagram
│   ├── API.md                          # API documentation (OpenAPI/Swagger)
│   ├── DEPLOYMENT.md                   # Phase 5: Deployment procedures
│   ├── USER-GUIDE.md                   # Instructions for end users
│   └── TROUBLESHOOTING.md              # Common issues & solutions
│
├── src/                                # Source code (Phase 3)
│   ├── __init__.py / index.js          # Language-specific init file
│   ├── main.py / main.js               # Entry point
│   ├── config/                         # Configuration (API keys, env vars)
│   │   └── settings.py / config.js
│   ├── models/                         # Data models / database schemas
│   │   ├── user.py / user.js
│   │   ├── booking.py / booking.js
│   │   └── equipment.py / equipment.js
│   ├── services/                       # Business logic / core functions
│   │   ├── booking_service.py / bookingService.js
│   │   ├── notification_service.py / notificationService.js
│   │   └── auth_service.py / authService.js
│   ├── routes/ / api/                  # API endpoints (REST, GraphQL, etc)
│   │   ├── booking_routes.py / bookingRoutes.js
│   │   ├── user_routes.py / userRoutes.js
│   │   └── __init__.py / index.js
│   ├── middleware/                     # Auth, logging, error handling
│   │   ├── auth.py / auth.js
│   │   └── error_handler.py / errorHandler.js
│   └── utils/                          # Helper functions
│       ├── validators.py / validators.js
│       └── helpers.py / helpers.js
│
├── tests/                              # Automated tests (Phase 3 & 4)
│   ├── __init__.py / index.js
│   ├── unit/                           # Unit tests
│   │   ├── test_booking_service.py / test_bookingService.js
│   │   ├── test_user_model.py / test_userModel.js
│   │   └── test_validators.py / test_validators.js
│   ├── integration/                    # Integration tests
│   │   ├── test_booking_flow.py / test_bookingFlow.js
│   │   └── test_api.py / test_api.js
│   ├── conftest.py / setup.js          # Test configuration & fixtures
│   └── coverage/                       # Code coverage reports (auto-generated)
│
├── migrations/                         # Database migrations (if applicable)
│   ├── 001_init_tables.sql
│   ├── 002_add_notifications.sql
│   └── README.md
│
├── deployments/                        # Deployment scripts & configs (Phase 5)
│   ├── docker/
│   │   ├── Dockerfile
│   │   └── docker-compose.yml
│   ├── k8s/                            # Kubernetes configs (if using K8s)
│   │   ├── deployment.yaml
│   │   └── service.yaml
│   ├── scripts/
│   │   ├── deploy.sh
│   │   ├── rollback.sh
│   │   └── backup.sh
│   └── environments/
│       ├── dev.env
│       ├── staging.env
│       └── production.env
│
├── .github/                            # GitHub-specific files
│   ├── workflows/                      # CI/CD pipelines
│   │   ├── ci.yml                      # Run tests on every push
│   │   ├── deploy.yml                  # Deploy on merge to main
│   │   └── security-scan.yml           # Security scanning
│   ├── ISSUE_TEMPLATE/
│   │   ├── REQ.md                      # Requirements issue template
│   │   ├── DES.md                      # Design issue template
│   │   ├── DEV.md                      # Development issue template
│   │   ├── TEST.md                     # Testing issue template
│   │   ├── DEPL.md                     # Deployment issue template
│   │   └── BUG.md                      # Bug report template
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── dependabot.yml                  # Automated dependency updates
│
├── requirements.txt / package.json     # Dependencies
├── setup.py / package-lock.json        # Build configuration
├── Makefile / scripts.json             # Common commands
│
└── .env.example                        # Example environment variables (NO secrets!)
```

---

## **Language-Specific Adaptations**

### **Python Project**
```
src/
├── __init__.py
├── main.py
├── requirements.txt          # pip dependencies
├── setup.py / pyproject.toml
├── poetry.lock               # if using poetry
├── pytest.ini                # pytest configuration
└── [structure above]
```

**Commands:**
```bash
python -m venv venv           # Create virtual environment
source venv/bin/activate      # Activate (Linux/Mac)
pip install -r requirements.txt
pytest tests/                 # Run tests
```

### **JavaScript/Node.js Project**
```
src/
├── index.js / main.js
├── package.json
├── package-lock.json
├── .babelrc / .eslintrc       # Transpiler & linter config
├── jest.config.js             # Jest test config
└── [structure above]
```

**Commands:**
```bash
npm install                   # Install dependencies
npm run dev                   # Start development server
npm test                      # Run tests
npm run build                 # Build for production
```

### **Java Project**
```
src/
├── main/
│   ├── java/com/project/
│   │   ├── Main.java
│   │   ├── models/
│   │   ├── services/
│   │   └── controllers/
│   └── resources/
│       └── application.properties
├── test/
│   ├── java/com/project/
│   │   └── [test classes]
│   └── resources/
├── pom.xml                    # Maven config
└── build.gradle               # Gradle config
```

### **Go Project**
```
src/
├── main.go
├── go.mod
├── go.sum
├── cmd/                       # Executable programs
│   └── app/
│       └── main.go
├── internal/                  # Private packages
│   ├── models/
│   ├── services/
│   └── handlers/
└── [structure above]
```

---

## **File Purposes (Quick Reference)**

| File/Folder | Phase | Purpose |
|-------------|-------|---------|
| `README.md` | 1-6 | Project overview, quick start, badges |
| `CHANGELOG.md` | 6 | Version history & release notes |
| `docs/requirements.md` | 1 | Requirements specification |
| `docs/design.md` | 2 | Design specification & architecture |
| `docs/API.md` | 2 | API endpoints & data formats |
| `src/` | 3 | Source code organized by concern |
| `tests/` | 3-4 | Unit, integration, system tests |
| `migrations/` | 3 | Database schema changes |
| `deployments/` | 5 | Deployment scripts & configs |
| `.github/workflows/` | 3-5 | CI/CD automation |
| `.github/ISSUE_TEMPLATE/` | 1-6 | GitHub issue templates (by phase) |
| `requirements.txt / package.json` | 3 | Dependency management |
| `.env.example` | 3 | Environment variable template (NO secrets!) |

---

## **What Goes Where?**

### **Configuration Files**
- **At root:** `requirements.txt`, `package.json`, `.gitignore`, `.env.example`
- **In src/config:** `settings.py`, `database.py` (internal config)

### **Tests**
- **Unit tests:** `tests/unit/test_*.py` (one per module)
- **Integration tests:** `tests/integration/test_*.py`
- **Test config:** `conftest.py`, `jest.config.js`

### **Documentation**
- **User-facing:** `docs/USER-GUIDE.md`, `docs/API.md`
- **Developer-facing:** `docs/design.md`, `README.md`
- **Operations:** `docs/DEPLOYMENT.md`, `docs/TROUBLESHOOTING.md`

### **Deployment**
- **Docker:** `deployments/docker/Dockerfile`
- **Scripts:** `deployments/scripts/deploy.sh`
- **Config per environment:** `deployments/environments/*.env`

---

## **Git Folder Structure (Branches)**

```
main (production)
  ↑ (merge after testing)
dev (integration final branch)
  ↑ (merge feature branches)

  frontend (frontend integration branch)
  ↑ (merge frontend feature branches)
  backend (backend integration branch)
  ↑ (merge backend feature branches)
  database (database integration branch)
  ↑ (merge database feature branches)

feature/booking-system (developers work here)
feature/notifications

bugfix/double-booking
hotfix/urgent-security-patch
```

**Branch naming:**
- `feature/description` - New feature
- `bugfix/description` - Fix for non-critical bug
- `hotfix/description` - Urgent production fix
- `test/description` - Experimental code

---

## **Initial Setup Script**

Use this to bootstrap a new project:

```bash
#!/bin/bash
# setup-project.sh

PROJECT_NAME=$1

mkdir -p $PROJECT_NAME/{src,tests,docs,deployments,migrations}
mkdir -p $PROJECT_NAME/src/{config,models,services,routes,middleware,utils}
mkdir -p $PROJECT_NAME/tests/{unit,integration,coverage}
mkdir -p $PROJECT_NAME/deployments/{docker,k8s,scripts,environments}
mkdir -p $PROJECT_NAME/.github/workflows
mkdir -p $PROJECT_NAME/.github/ISSUE_TEMPLATE

# Create empty files
touch $PROJECT_NAME/README.md
touch $PROJECT_NAME/CHANGELOG.md
touch $PROJECT_NAME/LICENSE
touch $PROJECT_NAME/.gitignore
touch $PROJECT_NAME/.env.example
touch $PROJECT_NAME/docs/requirements.md
touch $PROJECT_NAME/docs/design.md
touch $PROJECT_NAME/src/__init__.py
touch $PROJECT_NAME/tests/__init__.py

# Initialize Git
cd $PROJECT_NAME
git init
git add .
git commit -m "Initial project structure"

echo "✅ Project '$PROJECT_NAME' created successfully!"
```

**Usage:**
```bash
chmod +x setup-project.sh
./setup-project.sh my-new-project
```

---

## **Checklist: Before Starting Phase 3 (Development)**

- [ ] Folder structure created
- [ ] Git repository initialized
- [ ] `.gitignore` configured
- [ ] `README.md` has project description & setup instructions
- [ ] `requirements.txt` / `package.json` created
- [ ] First commit: "Initial project setup"
- [ ] Development environment tested (can run code locally)

---

**You're ready to start coding!**
