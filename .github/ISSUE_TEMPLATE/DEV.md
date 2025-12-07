---
name: Phase 3 - Development
about: Implement features, write code and unit tests
title: "DEV- [Module/Feature Name]"
labels: ["Phase-3", "Development"]
assignees: []
---

## Phase 3: Implementation (DEV-)

**Component/Feature:** [Module name or feature description]

---

### Input
*What design documents and requirements does this depend on?*

- [ ] Design spec completed: DES-#___
- [ ] Requirements clear: REQ-#___
- [ ] Project setup complete (folder structure, dependencies)

---

### Tasks

**Implementation Checklist:**
- [ ] Implement main functionality
- [ ] Add input validation
- [ ] Handle error cases
- [ ] Add logging/debugging
- [ ] Write inline comments/docstrings
- [ ] Follow coding standards

**Example Functions/Classes:**
```
class/function: [name]
  ├─ [method 1]
  ├─ [method 2]
  └─ [method 3]
```

**File Location:**
- `src/[folder]/[module_name].[ext]`

---

### Unit Tests

**Test File:** `tests/unit/test_[module_name].[ext]`

- [ ] Test normal/happy path
- [ ] Test edge cases
- [ ] Test error handling
- [ ] Test validation

**Example Tests:**
- `test_[function]_valid_input`
- `test_[function]_invalid_input`
- `test_[function]_edge_case`

**Coverage Target:** ≥ 80%

---

### Code Quality

- [ ] Code follows team style guide
- [ ] No hardcoded values (use config)
- [ ] No commented-out code (use Git history)
- [ ] Variable names are clear
- [ ] Functions are small and focused

---

### Linked Issues
- Implements design: DES-#___
- Implements requirements: REQ-#___
- Related: DEV-#___, DEV-#___

---

### Deliverable
**Output:** Working code + unit tests

**Files:**
- Source: `src/[folder]/[module].[ext]`
- Tests: `tests/unit/test_[module].[ext]`
- PR: Link to GitHub Pull Request

---

### Checklist
- [ ] Code written and tested locally
- [ ] Unit tests pass (80%+ coverage)
- [ ] PR created and reviewed
- [ ] PR approved (1+ reviewer)
- [ ] Merged to develop branch
- [ ] CI/CD pipeline passes

---

## Feature-Level Implementation Patterns

For **larger features**, break work across 3 layers. Each gets its own issue:

### Pattern: Feature broken into Layers

**Example: "Login Feature"**
- `DEV-FE-Login` → Frontend UI/components
- `DEV-BE-Auth` → Backend authentication service
- `DEV-DB-Users` → Database schema & queries

All three issues link to each other and the same design doc `DES-UI/UX Mockups`.

---

### DEV-FE- (Frontend Feature)

**Title:** `DEV-FE-[Feature Name]`

**Checklist:**
- [ ] Build feature-specific UI components
- [ ] Implement page(s) and routes
- [ ] Add form validation and error messages
- [ ] Connect to backend API endpoints
- [ ] Match mockup design and behavior
- [ ] Add unit tests for components
- [ ] Test on multiple browsers

**Linked Issues:**
- `DES-UI/UX Mockups`
- `DEV-Global Frontend Setup`
- `DEV-BE-[Corresponding Backend Feature]`

**File Location:** `src/frontend/pages/[feature]/` or `src/components/[feature]/`

---

### DEV-BE- (Backend Feature)

**Title:** `DEV-BE-[Feature Name]`

**Checklist:**
- [ ] Create API routes/endpoints
- [ ] Implement service/business logic
- [ ] Add input validation schemas
- [ ] Implement data access/repository layer
- [ ] Write backend unit tests
- [ ] Add API documentation (comments)
- [ ] Test endpoints with Postman/curl

**Linked Issues:**
- `DES-Interfaces & APIs`
- `DEV-Global Backend Setup`
- `DEV-FE-[Corresponding Frontend Feature]`
- `DEV-DB-[Corresponding Database Feature]`

**File Location:** `src/backend/routes/`, `src/backend/services/`, `src/backend/models/`

---

### DEV-DB- (Database Feature)

**Title:** `DEV-DB-[Feature Name]`

**Checklist:**
- [ ] Create feature-specific tables/columns
- [ ] Define primary/foreign keys and constraints
- [ ] Write database migration script
- [ ] Add seed data if needed
- [ ] Add performance indexes
- [ ] Document schema changes
- [ ] Test migrations locally

**Linked Issues:**
- `DES-Database / Data Model`
- `DEV-Global Database Setup`
- `DEV-BE-[Corresponding Backend Feature]`

**File Location:** `deployments/migrations/` or `src/db/schemas/`

---

### How to Use These Patterns

1. **Start with design:** Create `DES-UI/UX Mockups` and `DES-Interfaces & APIs` first
2. **Link the trio:** Create 3 related DEV issues and link them together
3. **Parallel work:** Frontend, backend, and database can be worked on simultaneously
4. **Integration:** Once all 3 are done, the feature is complete end-to-end

