---

# **Universal SDLC Master Template**

**Your guaranteed path from idea → working software. For beginners and experts.**

This document is your single source of truth for any software project. Follow it step-by-step and you will always produce working software.

---

## **Phase 1: Requirements (REQ-)**

**Goal:** Define what your software must do and the criteria for success.

**Input:** Idea, problem statement, rough notes, stakeholder discussions.

**Duration:** 1-2 weeks (depending on project complexity)

### Deliverables Checklist

| Item | Description | How to Do It | Example | Format |
|------|-------------|-------------|---------|--------|
| **Problem Statement** | Summarize the problem your software solves | Write 1–3 sentences, focus on the "what" and "why" | "We want an automated scheduling system for university lab equipment to reduce conflicts and idle time." | `.md`, `.docx` |
| **Functional Requirements** | Features your software MUST provide | List as bullet points. Prioritize must-have (MVP) vs nice-to-have | - Users can book equipment<br>- System prevents double-booking<br>- Admins can override bookings | `.md`, spreadsheet |
| **Non-Functional Requirements** | Standards software must meet (performance, security, usability) | List measurable criteria with numbers | - Response time <2 sec<br>- 99.9% uptime<br>- OAuth secure login<br>- Accessible on mobile & desktop | `.md`, spreadsheet |
| **Stakeholders / Users** | Who benefits from this software | Create user personas with roles & pain points | Students, lab managers, IT admins | `.md`, diagram |
| **Constraints** | Limits: tech stack, budget, regulations, timeline | List ALL limitations | Runs on Windows & Linux, budget $5K, must use free tools | `.md` |
| **Success Criteria** | How you KNOW the project succeeded | Define measurable, testable outcomes | 90% reduction in scheduling conflicts, user satisfaction ≥4/5, <100ms API latency | `.md`, spreadsheet |

**Output:** `requirements.md` or `SRS.md` (Software Requirements Specification) containing all above items.

**Tips:**
- Ask "why" at least 3 times for each requirement.
- Include user stories: "As a [user], I want [feature], so that [benefit]"
- Create diagrams or wireframes if helpful for clarity.
- Get stakeholder sign-off before moving to Phase 2.

---

## **Phase 2: Design (DES-)**

**Goal:** Plan how the software will be structured, and what components it needs.

**Input:** Approved requirements from Phase 1.

**Duration:** 1-3 weeks (depending on complexity)

### Deliverables Checklist

| Item | Description | How to Do It | Example | Format |
|------|-------------|-------------|---------|--------|
| **High-Level Architecture** | Overall system structure & main components | Draw boxes (components) and arrows (interactions) | Client App ↔ REST API ↔ Database ↔ Notification Service | draw.io, Lucidchart, PNG |
| **Low-Level Module Design** | Detailed design of each component/class/function | Define classes, functions, methods, and data structures | `class BookingManager { addBooking(), removeBooking(), checkConflicts() }` | `.md`, pseudocode, PDF |
| **Database / Data Model** | How data is organized and stored | Draw tables, keys, relationships, and constraints | Tables: Users, Equipment, Bookings, Notifications | draw.io, dbdiagram.io, ER diagram |
| **Technology Stack** | Languages, frameworks, libraries, tools | Decide based on requirements and constraints | Backend: Python 3.10 + Django 4.0; Frontend: React 18; DB: PostgreSQL 14 | `.md`, spreadsheet |
| **Interfaces & APIs** | How components communicate with each other | Define endpoints, request/response formats, data structures | REST API: `POST /api/bookings`, `GET /api/bookings/{id}` with JSON bodies | OpenAPI/Swagger, `.md` |
| **UI/UX Mockups** | Visual representation of user interface | Sketch screens, layouts, and user flows | Booking form, calendar view, admin dashboard | Figma, Adobe XD, PNG |
| **Security & Scalability Plan** | How to protect the system and handle growth | Define authentication, encryption, access control, load targets | JWT auth, bcrypt passwords, max 10K concurrent users, horizontal scaling | `.md`, PDF |

**Output:** `design.md` or `SDS.md` (Software Design Specification) + diagrams folder.

**Tips:**
- Keep diagrams simple and focused.
- Use pseudocode to clarify complex logic.
- Think about what happens when the system fails or gets slow.
- Link each design item back to a requirement (traceability).

---

## **Phase 3: Implementation / Build (DEV-)**

**Goal:** Convert design into working code, with quality and maintainability.

**Input:** Design documents from Phase 2.

**Duration:** 4-12 weeks (depending on scope)

### Deliverables Checklist

| Item | Description | How to Do It | Example | Format |
|------|-------------|-------------|---------|--------|
| **Project Setup** | Version control, folder structure, build config | Initialize Git, create `/src`, `/tests`, `/docs`, `/deployments` folders; add `.gitignore` and `README.md` | `git init`, create folder structure, commit initial setup | Git repo, Markdown |
| **Module Implementation** | Write code for each component/feature | Follow design, use coding standards, add comments/docstrings | Implement `BookingManager.addBooking()` with validation and error handling | `.py`, `.js`, `.java`, etc. |
| **Unit Tests** | Automated tests for individual functions/classes | Write tests that cover normal cases + edge cases | Test `addBooking()` with valid bookings, conflicts, invalid inputs | `.py`, `.js`, Pytest, Jest |
| **Code Documentation** | Explain how to use modules and APIs | Inline comments, docstrings, and comprehensive README | README describes setup, how to run tests, API endpoints | Markdown, PDF |
| **CI/CD Setup** | Automate building, testing, and deployment | Configure GitHub Actions, GitLab CI, or Jenkins | Run tests on every commit, auto-deploy to staging on merge | YAML, GitHub Actions |
| **Code Review** | Peer review for quality assurance | Use Pull Requests, review for style/logic/tests | PR must have tests passing + 1 approval before merge | GitHub PRs, Markdown |

**Output:** Git repository with working code, tests, documentation, and CI/CD pipeline.

**Tips:**
- Commit frequently with clear messages.
- Test as you go; don't wait until the end.
- Follow your language's style guide and conventions.
- Refactor regularly to keep code clean.
- Use version numbers for releases (v1.0.0, v1.1.0, etc).

---

## **Phase 4: Testing (TEST-)**

**Goal:** Verify software works correctly and meets all requirements.

**Input:** Code and unit tests from Phase 3.

**Duration:** 2-4 weeks (overlaps with Phase 3)

### Deliverables Checklist

| Item | Description | How to Do It | Example | Format |
|------|-------------|-------------|---------|--------|
| **Unit Testing** | Verify each function/class works in isolation | Write automated tests for every module | Test `BookingManager.addBooking()` for valid/invalid inputs, edge cases | Pytest, Jest, unittest |
| **Integration Testing** | Verify components work together correctly | Test workflows that combine multiple modules | Test booking creation → DB update → notification sent | Test scripts, `.md` |
| **System Testing** | Test the complete system end-to-end | Run full user scenarios: book, update, cancel, view | User books equipment → calendar updates → confirmation sent | Manual + automation, `.md` |
| **Regression Testing** | Verify new changes don't break existing features | Re-run all tests after each change | After adding notifications, verify booking still works | Test scripts, CI/CD |
| **User Acceptance Testing (UAT)** | Validate with real end users | Demo or beta release; collect feedback | Lab managers test booking workflow and approve | Feedback report, `.md` |
| **Bug Tracking & Fixing** | Find and fix errors | Use GitHub Issues or bug tracker; prioritize critical bugs | Bug: "Double-booking still possible on 9am slots" → Fixed + tested | GitHub issues, Git commits |

**Output:** Test suite, test results report, bug fixes, UAT sign-off.

**Tips:**
- Automate tests as much as possible (saves time in the long run).
- Track all test results for compliance and future reference.
- Test in environments close to production (same OS, DB version, etc).
- Don't deploy until critical bugs are fixed and UAT passes.

---

## **Phase 5: Deployment / Release (DEPL-)**

**Goal:** Deliver working software to users safely and reliably.

**Input:** Tested code from Phase 4, UAT sign-off.

**Duration:** 1-2 weeks

### Deliverables Checklist

| Item | Description | How to Do It | Example | Format |
|------|-------------|-------------|---------|--------|
| **Deployment Strategy** | Decide HOW to release software | Choose: full release, staged rollout, feature flags, blue-green deployment | Deploy to admins first (48h), then general users (72h), monitor | `.md`, diagram |
| **Environment Setup** | Production-ready infrastructure | Configure servers, databases, networking, security | AWS EC2 + RDS with auto-backup, SSL certs, firewall rules | Scripts, `.md` |
| **Release Execution** | Push code to production | Run deployment scripts, apply DB migrations, verify all systems | `./deploy-prod.sh`, confirm API is responding | Bash/Python scripts |
| **Verification** | Ensure deployment succeeded | Run smoke tests and sanity checks | Test login, booking creation, API latency, DB integrity | Manual tests, logs |
| **Release Notes** | Document changes for users & admins | Write user instructions and technical changes | "v1.0.0 released: Added equipment booking, fixed calendar sync" | Markdown, PDF |
| **Rollback Plan** | How to recover if deployment fails | Keep backups and rollback scripts ready | Restore DB snapshot + previous code version | Scripts, `.md` |

**Output:** Deployed production system, release notes, monitoring alerts.

**Tips:**
- Automate deployments (reduces human error).
- Include monitoring from day 1 (catch issues early).
- Have rollback plan tested BEFORE you need it.
- Announce release to users and gather early feedback.

---

## **Phase 6: Maintenance / Operation (MAIN-)**

**Goal:** Keep software running smoothly, fix bugs, and improve over time.

**Input:** Deployed production system, user feedback.

**Duration:** Ongoing (continuous)

### Deliverables Checklist

| Item | Description | How to Do It | Example | Format |
|------|-------------|-------------|---------|--------|
| **Monitoring & Logging** | Track system health and errors | Set up dashboards for uptime, latency, errors, user activity | Monitor API latency, DB load, error rates; set alerts for >5% failures | Grafana, CloudWatch, logs |
| **Bug Fixing** | Fix reported issues quickly | Prioritize: critical bugs → user-facing bugs → technical debt | Fix: "Booking notifications arrive 30min late" → Deploy v1.0.1 | Git commits, GitHub PRs |
| **Updates & New Features** | Add improvements iteratively | Use sprints or milestones; gather user feedback | "Users request weekly recurring bookings" → Add feature in v1.1.0 | Code, tests, release notes |
| **Refactoring & Optimization** | Improve code quality and performance | Remove duplication, optimize slow queries, upgrade dependencies | Rewrite BookingManager for 20% faster performance | Code commits, tests |
| **Documentation Update** | Keep manuals and docs current | Update README, API docs, user guides as software changes | Document new recurring booking feature in API docs | Markdown, PDF |
| **Feedback Loop** | Incorporate user suggestions | Surveys, analytics, support tickets, usage data | Analyze that 40% of bookings are recurring → prioritize that feature | Reports, `.md` |

**Output:** Updated code, release notes, monitoring dashboards, updated documentation.

**Tips:**
- Monitor before users complain (be proactive).
- Keep a backlog of improvements and technical debt.
- Schedule periodic performance and security reviews.
- Engage with users regularly for feedback.
- Plan for the next major version release while maintaining current one.

---

## **Quick Reference: Inputs → Outputs by Phase**

| Phase | Prefix | Input | Output | Key Milestone |
|-------|--------|-------|--------|---------------|
| 1 | REQ- | Idea + notes | Requirements spec | Stakeholder sign-off |
| 2 | DES- | Requirements | Design spec + diagrams | Design review complete |
| 3 | DEV- | Design + tech stack | Working code + tests | Code review complete |
| 4 | TEST- | Code + requirements | Test results + bug fixes | UAT sign-off |
| 5 | DEPL- | Tested code | Production system | Release deployed |
| 6 | MAIN- | Production system | Updates + monitoring | Ongoing improvement |

---

## **For Beginners: Start Here**

1. Read Phase 1 and fill out `requirements.md` with your project
2. Read Phase 2 and create simple diagrams in draw.io
3. Follow Phase 3: start with `src/main.py` and basic functions
4. Follow Phase 4: write tests as you code
5. Follow Phase 5: deploy to a free service (Heroku, Replit, etc)
6. Follow Phase 6: monitor and gather user feedback

**That's it! You've built software.**

---

## **For Experts: Use This as a Checklist**

- Adapt phases to your Agile sprints (1 week per phase, parallel where possible)
- Use this with DevOps practices (automate everything)
- Pair with your team's definition of "done"
- Customize issue templates and CI/CD pipelines as needed

---

## **Tips for Success**

✅ **Do:**
- Follow phases in order (even if compressed)
- Document as you go (saves time later)
- Test continuously (catch bugs early)
- Keep stakeholders informed
- Review and refine based on feedback

❌ **Don't:**
- Skip testing phase
- Deploy without a rollback plan
- Ignore non-functional requirements
- Forget to monitor production
- Stop gathering user feedback after launch

---

**Last Updated:** December 2025  
**Next Review:** After 5 projects using this template
