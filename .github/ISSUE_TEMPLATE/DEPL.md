---
name: Phase 5 - Deployment
about: Deploy tested code to production
title: "DEPL- [Deployment Task]"
labels: ["Phase-5", "Deployment"]
assignees: []
---

## Phase 5: Deployment (DEPL-)

**Deployment Task:** `[ ] Strategy  [ ] Environment Setup  [ ] Execute  [ ] Verify  [ ] Release Notes  [ ] Rollback`

---

### Input
*What code and testing is complete?*

- [ ] Phase 4 (Testing) complete
- [ ] All tests passing
- [ ] UAT signed off
- [ ] Release version: v_.__.__

---

### Deployment Details

**Release Version:** v_.__.__  
**Release Date:** ___  
**Environment:** `[ ] Development  [ ] Staging  [ ] Production`

**Changes Included:**
(Summary of new features, bug fixes)

---

### Deployment Checklist

**Pre-Deployment:**
- [ ] Code review complete
- [ ] All tests passing
- [ ] Database migrations ready (if applicable)
- [ ] Environment variables configured
- [ ] Backup taken
- [ ] Rollback plan documented

**Deployment:**
- [ ] Code deployed
- [ ] Database migrations applied (if needed)
- [ ] Dependencies installed
- [ ] Configuration loaded
- [ ] Services started

**Post-Deployment:**
- [ ] Health checks passing
- [ ] API responding
- [ ] Database connected
- [ ] Logs being recorded
- [ ] Monitoring active

---

### Deployment Strategy

**Approach:** `[ ] Full Release  [ ] Staged Rollout  [ ] Blue-Green  [ ] Feature Flags  [ ] Other: ___`

**Rollout Timeline:**
1. Deploy to staging (test environment)
2. Run smoke tests
3. Deploy to prod Phase 1: [group] (__ users, __ hours)
4. Monitor for issues
5. Deploy to prod Phase 2: [group] (__ users, __ hours)
6. Full production deployment

---

### Environment Setup

**Infrastructure:**
- [ ] Server/Cloud provisioned
- [ ] Database configured
- [ ] SSL certificates installed
- [ ] Firewall rules applied
- [ ] Load balancer configured

**Configuration:**
- Deployed to: [URL/IP]
- Database: [connection details]
- API base URL: [URL]

---

### Verification

**Smoke Tests:**
- [ ] Application starts
- [ ] Login works
- [ ] Main features accessible
- [ ] API responding
- [ ] Database queries work
- [ ] Logs available

**Results:**
- [ ] All checks PASSED
- [ ] Issues found (see below)

**Issues:** (if any)
| Issue | Impact | Resolution |
|-------|--------|-----------|
| [Issue] | [Impact] | [Fixed/Investigating] |

---

### Release Notes

**File:** `RELEASE_NOTES.md` or `CHANGELOG.md`

```markdown
## v_.__.__  - [Release Date]

### New Features
- Feature 1
- Feature 2

### Bug Fixes
- Fixed issue 1
- Fixed issue 2

### Breaking Changes
(if any)

### Migration Guide
(if breaking changes)

### Known Issues
(if any)
```

---

### Rollback Plan

**If issues occur:**
1. Halt deployment immediately
2. Run: `./scripts/rollback.sh`
3. Restore database snapshot
4. Verify system is operational
5. Investigate issue

**Rollback Tested:** `[ ] Yes  [ ] No`

---

### Linked Issues
- Based on tests: TEST-#___
- Based on code: DEV-#___
- Based on requirements: REQ-#___

---

### Deliverable
**Output:** Deployed production system, release notes

**Files:**
- Deployment scripts: `deployments/scripts/deploy.sh`
- Rollback script: `deployments/scripts/rollback.sh`
- Release notes: `RELEASE_NOTES.md`
- Config: `deployments/environments/production.env`

---

### Checklist
- [ ] Pre-deployment checklist complete
- [ ] Code deployed successfully
- [ ] Post-deployment verification passed
- [ ] Monitoring & alerts active
- [ ] Release notes published
- [ ] Users notified
- [ ] Rollback plan ready

