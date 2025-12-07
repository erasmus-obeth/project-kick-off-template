
---

## **Phase 1: Requirements (REQ-)**

**Single Document:** SRS (Software Requirements Specification)

| Issue | Input | Output | Format | Tips & Guidance |
|-------|-------|--------|--------|-----------------|
| **REQ-Define Problem Statement** | Idea, rough notes, stakeholder discussion | Problem statement document | `.md`, `.docx` | Write 1-3 sentences focusing on "what" and "why". Ask "why" at least 3 times for relevance. Keep it simple and clear. |
| **REQ-List Functional Requirements** | Problem statement | Bullet list of must-have (MVP) and nice-to-have features | `.md`, spreadsheet | Prioritize ruthlessly. MVP first, everything else is secondary. Use action verbs (Users can..., System prevents...). |
| **REQ-List Non-Functional Requirements** | Problem statement | Performance metrics, security criteria, usability goals | `.md`, spreadsheet | Make measurable: Response time <2sec, 99.9% uptime, OAuth login. Don't be vague. Numbers matter. |
| **REQ-Identify Stakeholders / Users** | Problem statement | Stakeholder map, user personas with roles & pain points | `.md`, diagram, PDF | Create personas: name, role, goals, pain points. Who pays? Who uses? Who benefits? Be specific. |
| **REQ-List Constraints** | Problem statement | Platform, budget, regulatory, timeline, tech stack limits | `.md`, spreadsheet | List ALL hard constraints upfront. This prevents late-stage surprises. Be exhaustive. |
| **REQ-Define Success Criteria** | Requirements | Measurable outcomes (specific numbers/thresholds) | `.md`, spreadsheet | Examples: 90% conflict reduction, user satisfaction ≥4/5, <100ms latency. Make it testable. |

**Output/Deliverable:** Single SRS document containing all above items  
**Key Tip:** Use Markdown or Google Docs for collaborative editing. Keep one source-of-truth document.

---

## **Phase 2: Design (DES-)**

**Single Document:** SDS (Software Design Specification)

| Issue | Input | Output | Format | Tips & Guidance |
|-------|-------|--------|--------|-----------------|
| **DES-High-Level Architecture** | Approved requirements | Architecture diagram showing components & interactions | draw.io, Lucidchart, PNG, PDF | Draw boxes (components) and arrows (communication). Keep it simple. Client ↔ API ↔ DB is a good start. Show data flow. |
| **DES-Low-Level Module Design** | High-level architecture | Class/function design with signatures, pseudocode | `.md`, pseudocode, PDF | Define what each class/function does. Include method names, parameters, return types. Use pseudocode for complex logic. |
| **DES-Database / Data Model** | Requirements + low-level design | ER diagrams, table definitions, relationships | dbdiagram.io, draw.io, PDF | List tables, columns, primary/foreign keys, constraints. Think about data integrity. Reference the requirements for each table. |
| **DES-Technology Stack** | Requirements + constraints | Selected languages, frameworks, libraries, platforms | `.md`, spreadsheet | Backend: Python 3.10 + Django 4.0. Frontend: React 18. DB: PostgreSQL 14. Document your choices and why. |
| **DES-Interfaces & APIs** | Module design + requirements | API endpoints, request/response formats, data structures | OpenAPI/Swagger, `.md` | REST: POST /api/bookings, GET /api/bookings/{id}. Include parameter types, status codes. Use OpenAPI for completeness. |
| **DES-UI/UX Mockups** | Functional requirements | Wireframes, screen layouts, user flows | Figma, Adobe XD, PNG | Sketch or use tools to show screens. Include user flows. Booking form → Calendar → Confirmation. Visual clarity matters. |
| **DES-Security & Scalability Plan** | Requirements + design | Authentication, encryption, access control, load targets | `.md`, PDF | JWT auth, bcrypt passwords, max 10K concurrent users. Define horizontal vs vertical scaling strategy. Think ahead. |

**Output/Deliverable:** SDS document + diagrams folder  
**Key Tip:** Use visual diagrams wherever clarity matters. Simple ASCII diagrams are fine if tools aren't available. Link each design to a requirement (traceability).

---

## **Phase 3: Implementation / Build (DEV-)**

**Repository:** Git repository with structured folders

| Issue | Input | Output | Format | Tips & Guidance |
|-------|-------|--------|--------|-----------------|
| **DEV-Project Setup** | Design documents + tech stack | Git repo, folder structure (/src, /tests, /docs), .gitignore, README | Git repo, Markdown | Initialize Git. Create folders per PROJECT-STRUCTURE.md. First commit: "Initial project setup". Test locally before commit. |
| **DEV-[ModuleName]** | Low-level design for that module | Implemented functions/classes with unit tests | `.py`, `.js`, `.java` (language-specific) | Follow the design exactly. Add docstrings/comments. Write tests as you go. One module per issue. Keep functions small (<50 lines). |
| **DEV-Unit Tests** | Module code | Automated test scripts covering normal + edge cases | Pytest, Jest, unittest | Test happy path, edge cases, error handling. Aim for 80%+ coverage. Run tests locally before committing. |
| **DEV-CI/CD Setup** | Codebase | Automated build & test pipelines | GitHub Actions YAML, GitLab CI | Run tests on every push. Auto-deploy on merge to main. Set up notifications for failures. Test your CI/CD locally first. |
| **DEV-Code Review** | Code + tests | Reviewed code with comments, approved PRs | GitHub PRs, Markdown | Create PR with description. Require at least 1 approval. Tests must pass. Code must follow style guide. Leave constructive comments. |

**Output/Deliverable:** Git repository with working code, tests, documentation, and CI/CD pipeline  
**Key Tip:** Commit frequently with clear messages. Test as you go. Refactor regularly. Don't wait until the end to test.

---

## **Phase 4: Testing (TEST-)**

**Single Document:** TEST-RESULTS.md

| Issue | Input | Output | Format | Tips & Guidance |
|-------|-------|--------|--------|-----------------|
| **TEST-Unit Tests** | Module code from DEV phase | Unit test scripts + results | Pytest, Jest, unittest | Test each function in isolation. Include edge cases. Document what you're testing. Run: pytest tests/unit/ -v |
| **TEST-Integration Tests** | Multiple modules combined | Integration test scripts + results | Test scripts, `.md`, CSV | Test workflows: booking creation → DB update → notification sent. Verify modules work together correctly. |
| **TEST-System Tests** | Complete codebase | End-to-end test results for all user scenarios | Manual tests, `.md`, CSV | Full user workflows: login → book → cancel → view history. Test on staging environment closest to production. |
| **TEST-Regression Tests** | Updated code after each change | Regression test results confirming no breakage | Test scripts, CI/CD logs | Re-run all tests after changes. Automated is better. Document any new issues discovered. |
| **TEST-UAT (User Acceptance Testing)** | Tested code + requirements | User feedback report + acceptance sign-off | Feedback `.md`, PDF | Demo to end users. Ask: "Does this meet your needs?" Collect feedback. Get stakeholder sign-off before deployment. |
| **TEST-Bug Tracking & Fixing** | Test results + UAT feedback | Bug reports + fixed commits | GitHub issues, Git commits | Document each bug with: steps to reproduce, expected vs actual, severity. Fix critical bugs first. Re-test after fix. |

**Output/Deliverable:** Test suite, test results report, bug fixes, UAT sign-off  
**Key Tip:** Automate tests where possible. Track all results for compliance. Test in production-like environments. Don't deploy with critical bugs.

---

## **Phase 5: Deployment / Release (DEPL-)**

**Deployed System:** Live application

| Issue | Input | Output | Format | Tips & Guidance |
|-------|-------|--------|--------|-----------------|
| **DEPL-Deployment Strategy** | Tested code + requirements | Rollout plan (full release, staged, blue-green, feature flags) | `.md`, diagram, PDF | Staged: Deploy to admins first (48h), then general users (72h). Monitor at each stage. Have rollback ready. |
| **DEPL-Environment Setup** | Deployment plan | Production infrastructure (servers, DB, SSL, monitoring) | Scripts, `.md`, YAML | Configure: AWS EC2 + RDS with auto-backup. SSL certificates. Firewall rules. Database backups. Monitoring alerts. Test everything. |
| **DEPL-Release Execution** | Code + deployment scripts | Live deployment to production | Bash/Python scripts, logs | Run deploy script. Apply DB migrations. Verify all services running. Monitor logs for errors. Document deployment time & status. |
| **DEPL-Verification** | Deployed code | Smoke test results + sanity checks | Manual tests, logs, screenshots | Test: login works, main features accessible, API responding, DB connected, no errors in logs. Document results. |
| **DEPL-Release Notes** | Release changes | User instructions + technical documentation | Markdown, PDF | Document: what changed, new features, bug fixes, breaking changes, migration guide. Notify users formally. |
| **DEPL-Rollback Plan** | Deployment plan | Backup & rollback scripts (tested) | Bash scripts, `.md` | Database snapshot + code version backup. Test rollback BEFORE you need it. Document exact steps. Keep it simple. |

**Output/Deliverable:** Deployed production system, release notes, monitoring alerts  
**Key Tip:** Automate deployments to reduce human error. Include monitoring from day 1. Have rollback tested before deployment. Announce release to users.

---

## **Phase 6: Maintenance / Operation (MAIN-)**

**Ongoing System:** Continuously improving

| Issue | Input | Output | Format | Tips & Guidance |
|-------|-------|--------|--------|-----------------|
| **MAIN-Monitoring & Logging** | Production system | Dashboards for uptime, latency, errors, user activity | Grafana, CloudWatch, logs, CSV/JSON | Monitor: API latency, DB load, error rates, user counts. Set alerts for anomalies (>5% errors, >2s latency). Be proactive. |
| **MAIN-Bug Fixing** | User reports + production issues | Fixed code + updated tests | Git commits, PRs | Prioritize: critical → high → medium → low. Fix and re-test immediately. Deploy as v1.0.1 patch. Notify users. |
| **MAIN-Updates / New Features** | User feedback + backlog | New code + tests + release notes | Code, tests, Markdown | Gather feedback: "What would make this better?" Plan v1.1.0, v1.2.0. Use sprints or milestones. Keep users engaged. |
| **MAIN-Refactoring & Optimization** | Existing code | Cleaned/optimized code | Code commits, tests | Remove duplication. Optimize slow queries. Upgrade dependencies. Improve performance 10-20%. Reduce technical debt gradually. |
| **MAIN-Documentation Update** | New features + fixes | Updated README, API docs, user guides | Markdown, PDF | Keep docs in sync with code. Document new features. Update API docs. Maintain FAQ. Good docs = fewer support tickets. |
| **MAIN-Feedback Loop** | Production usage + user input | Feedback summary + action plan | Reports, `.md`, PDF | Surveys, usage analytics, support tickets. Analyze patterns: "40% use recurring bookings" → prioritize that. Iterate continuously. |

**Output/Deliverable:** Updated code, release notes, monitoring dashboards, updated documentation  
**Key Tip:** Monitor before users complain. Keep a backlog of improvements. Schedule periodic reviews. Engage with users regularly. Plan next major version.

---

## **Summary: Quick Reference**

| Phase | Single Document | Key Deliverable | Input → Output |
|-------|-----------------|-----------------|-----------------|
| 1 | SRS | Requirements spec | Idea → Problem Statement + Features + Success Criteria |
| 2 | SDS | Design spec | Requirements → Architecture + DB Model + API Spec |
| 3 | Git Repo | Source code | Design → Working Code + Tests |
| 4 | TEST-RESULTS.md | Test results | Code → Verified Working Software |
| 5 | Deployed App | Live system | Tested Code → Production |
| 6 | Updated Docs | Monitored system | Production → Improved Software |

---

## **Why This Hybrid Works**

✅ **Structure of `sdlc-io1.md`** (table format) → Clear issues and dependencies  
✅ **Guidance of `sdlc-io.md`** (narrative tips) → Context and learning  
✅ **Actionable** → Each row is a GitHub issue you can create  
✅ **Educational** → Tips column explains the "why"  
✅ **Maintainable** → One unified source, no duplication  
✅ **Team-friendly** → Planners use tables, learners read tips  

---

**Status:** Ready for integration into SDLC-MASTER.md when approved  
**Recommendation:** Use this as the definitive I/O reference document
