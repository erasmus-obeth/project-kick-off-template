---
name: Phase 4 - Testing
about: Test implementation against requirements
title: "TEST- [Test Type/Component]"
labels: ["Phase-4", "Testing"]
assignees: []
---

## Phase 4: Testing (TEST-)

**Test Type:** `[ ] Unit  [ ] Integration  [ ] System  [ ] Regression  [ ] UAT  [ ] Bug Report`

---

### Input
*What code or requirements are you testing?*

- [ ] Related DEV- issues complete: DEV-#___
- [ ] Requirements clear: REQ-#___
- [ ] Design documented: DES-#___

---

### Test Scope

**What are you testing?**
(Component, feature, workflow, or bug)

**Test Environment:**
- OS: [ ] Windows  [ ] macOS  [ ] Linux
- Python/Node/Java version: ___
- Database: [ ] Local  [ ] Test server
- Browser (if UI): ___

---

### Test Cases

**Test Case 1: [Happy Path]**
- **Input:** ...
- **Expected Output:** ...
- **Result:** [ ] PASS  [ ] FAIL
- **Notes:**

**Test Case 2: [Edge Case]**
- **Input:** ...
- **Expected Output:** ...
- **Result:** [ ] PASS  [ ] FAIL
- **Notes:**

**Test Case 3: [Error Handling]**
- **Input:** ...
- **Expected Output:** ...
- **Result:** [ ] PASS  [ ] FAIL
- **Notes:**

---

### Automated Tests

**Test File:** `tests/[unit|integration]/test_[component].[ext]`

- [ ] Test script created
- [ ] All tests passing
- [ ] Coverage: ___%
- [ ] CI/CD pipeline successful

**Command to run:**
```bash
pytest tests/unit/test_...
# or
npm test -- test_...
```

---

### Results Summary

**Tests Run:** ___  
**Passed:** ___  
**Failed:** ___  
**Skipped:** ___  
**Coverage:** ___%

---

### Bugs Found

`[ ] No bugs  [ ] Bugs found (see below)`

| Bug ID | Description | Severity | Status |
|--------|-------------|----------|--------|
| BUG-001 | [Description] | Critical/High/Medium/Low | [ ] Open  [ ] Fixed |
| BUG-002 | [Description] | Critical/High/Medium/Low | [ ] Open  [ ] Fixed |

---

### Linked Issues
- Tests: DEV-#___, DEV-#___
- Tests requirements: REQ-#___
- Bugs found: (create separate BUG- issues)

---

### Deliverable
**Output:** Test results, bug reports

**Files:**
- Test scripts: `tests/[unit|integration]/test_*.py`
- Results: Link to CI/CD logs
- Bug reports: (link to BUG- issues)

---

### Checklist
- [ ] Test cases defined
- [ ] Tests automated
- [ ] All tests passing
- [ ] Code coverage ≥ 80%
- [ ] Bugs documented
- [ ] Results recorded
- [ ] Ready for next phase

