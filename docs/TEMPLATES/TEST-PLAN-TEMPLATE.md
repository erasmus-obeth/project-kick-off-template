# Test Plan
## [Project Name: Equipment Booking System]

**Document Version:** 1.0  
**Last Updated:** [Date]  
**Author:** [Your Name] (QA Lead)  
**Status:** ☐ Draft | ☑ In Review | ☐ Approved  

---

## 1. Test Overview

### Purpose

This document outlines the comprehensive testing strategy for the Equipment Booking System, including unit, integration, system, and user acceptance testing.

### Scope

**In Scope:**
- ✓ REST API endpoints
- ✓ Frontend React components
- ✓ Database queries and transactions
- ✓ LDAP authentication
- ✓ Email notifications
- ✓ User workflows (booking, cancellation, reporting)
- ✓ Performance and load testing
- ✓ Security vulnerability scanning

**Out of Scope:**
- ✗ Third-party services (LDAP server, SendGrid) - assumed working
- ✗ Browser compatibility (handled by QA team separately)
- ✗ Mobile app testing (not in scope for Phase 1)

### Testing Objectives

1. **Functional Testing:** Verify all features work as designed
2. **Performance Testing:** Ensure system meets response time targets
3. **Security Testing:** Validate security controls and prevent vulnerabilities
4. **Reliability Testing:** Confirm system stability and error recovery
5. **Usability Testing:** Ensure good user experience

---

## 2. Test Strategy & Approach

### Test Pyramid

```
                       ▲
                     /   \
                    /     \  E2E Tests (10 test cases)
                   /       \ - Full user workflows
                  / ─────── \- Login → Book → Confirm
                 /   API    \ - Admin Reports
                /  Integration
               / (50 test   \
              /   cases)     \  Databases, queues
             / ─────────────  \
            /    Unit Tests     \
           /  (150+ test cases)  \
          /  (80% coverage)       \
         /─────────────────────────\
```

### Testing Approach

**Test-Driven Development (TDD):**
1. Developer writes test first (RED)
2. Developer writes minimal code to pass (GREEN)
3. Developer refactors to improve design (REFACTOR)

**Continuous Testing:**
- Tests run on every commit (CI/CD pipeline)
- No code merged without passing tests
- Coverage tracked and reported

**Risk-Based Testing:**
- More tests for critical features (booking, auth)
- Fewer tests for simple features (profile update)

---

## 3. Unit Testing

### Unit Test Coverage

| Module | Test Count | Coverage Target | Assigned to |
|--------|-----------|-----------------|-------------|
| **Auth Service** | 25 | 95% | QA1 + Backend Dev1 |
| **Booking Service** | 45 | 90% | QA1 + Backend Lead |
| **Equipment Service** | 20 | 85% | QA2 + Backend Dev2 |
| **User Service** | 15 | 85% | QA2 + Backend Dev1 |
| **Notification Service** | 12 | 80% | QA1 |
| **Frontend Components** | 40 | 75% | QA3 + Frontend Devs |
| **Utilities & Helpers** | 18 | 85% | QA2 |
| **TOTAL** | 175 | 85% | All |

### Unit Test Examples

#### Test 1: Auth Service - Validate LDAP Credentials

```javascript
// tests/unit/auth.service.test.js
import { validateLDAPCredentials } from '../src/services/auth.service';
import * as ldapClient from '../src/lib/ldap';

jest.mock('../src/lib/ldap');

describe('Auth Service - validateLDAPCredentials', () => {
  
  test('should return user object on valid credentials', async () => {
    // ARRANGE
    ldapClient.authenticate.mockResolvedValue({
      uid: 'jsmith',
      cn: 'John Smith',
      mail: 'jsmith@university.edu'
    });

    // ACT
    const result = await validateLDAPCredentials('jsmith', 'password123');

    // ASSERT
    expect(result).toEqual({
      ldap_id: 'jsmith',
      email: 'jsmith@university.edu',
      name: 'John Smith'
    });
    expect(ldapClient.authenticate).toHaveBeenCalledWith(
      'jsmith',
      'password123'
    );
  });

  test('should return null on invalid credentials', async () => {
    ldapClient.authenticate.mockResolvedValue(null);

    const result = await validateLDAPCredentials(
      'jsmith',
      'wrong-password'
    );

    expect(result).toBeNull();
  });

  test('should throw error if LDAP server unreachable', async () => {
    ldapClient.authenticate.mockRejectedValue(
      new Error('Connection refused')
    );

    await expect(
      validateLDAPCredentials('jsmith', 'password123')
    ).rejects.toThrow('Connection refused');
  });
});
```

#### Test 2: Booking Service - Conflict Detection

```javascript
// tests/unit/booking.service.test.js
import { detectConflict } from '../src/services/booking.service';
import db from '../src/db';

jest.mock('../src/db');

describe('Booking Service - detectConflict', () => {

  test('should return false if no booking exists for time', async () => {
    db.query.mockResolvedValue({ rows: [] });

    const hasConflict = await detectConflict(
      'equip-001',
      new Date('2024-12-10T10:00:00Z'),
      2  // 2 hours
    );

    expect(hasConflict).toBe(false);
  });

  test('should return true if booking overlaps', async () => {
    db.query.mockResolvedValue({
      rows: [
        {
          equipment_id: 'equip-001',
          start_time: '2024-12-10T09:00:00Z',
          duration_hours: 2  // 09:00 - 11:00
        }
      ]
    });

    const hasConflict = await detectConflict(
      'equip-001',
      new Date('2024-12-10T10:00:00Z'),  // 10:00 - 12:00
      2
    );

    expect(hasConflict).toBe(true);  // 10:00-11:00 overlaps
  });

  test('should detect conflict with adjacent booking', async () => {
    db.query.mockResolvedValue({
      rows: [
        {
          equipment_id: 'equip-001',
          start_time: '2024-12-10T10:00:00Z',
          duration_hours: 2  // 10:00 - 12:00
        }
      ]
    });

    const hasConflict = await detectConflict(
      'equip-001',
      new Date('2024-12-10T12:00:00Z'),  // Exactly at 12:00
      2
    );

    expect(hasConflict).toBe(false);  // No overlap, can book at 12:00
  });
});
```

#### Test 3: React Component - Login Form

```javascript
// tests/unit/LoginForm.test.jsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import LoginForm from '../src/components/LoginForm';
import * as authService from '../src/services/authService';

jest.mock('../src/services/authService');

describe('LoginForm Component', () => {

  test('should render login form with username and password fields', () => {
    render(<LoginForm />);
    
    expect(screen.getByLabelText('Username')).toBeInTheDocument();
    expect(screen.getByLabelText('Password')).toBeInTheDocument();
    expect(screen.getByRole('button', { name: 'Login' })).toBeInTheDocument();
  });

  test('should submit login on button click', async () => {
    authService.login.mockResolvedValue({ success: true });
    const { getByLabelText, getByRole } = render(<LoginForm />);

    fireEvent.change(getByLabelText('Username'), { target: { value: 'jsmith' } });
    fireEvent.change(getByLabelText('Password'), { target: { value: 'password123' } });
    fireEvent.click(getByRole('button', { name: 'Login' }));

    await waitFor(() => {
      expect(authService.login).toHaveBeenCalledWith('jsmith', 'password123');
    });
  });

  test('should display error message on login failure', async () => {
    authService.login.mockRejectedValue(new Error('Invalid credentials'));
    render(<LoginForm />);

    fireEvent.change(screen.getByLabelText('Username'), 
      { target: { value: 'jsmith' } });
    fireEvent.change(screen.getByLabelText('Password'), 
      { target: { value: 'wrong' } });
    fireEvent.click(screen.getByRole('button', { name: 'Login' }));

    await waitFor(() => {
      expect(screen.getByText('Invalid credentials')).toBeInTheDocument();
    });
  });

  test('should disable button while loading', async () => {
    authService.login.mockImplementation(
      () => new Promise(resolve => setTimeout(resolve, 1000))
    );
    render(<LoginForm />);

    fireEvent.change(screen.getByLabelText('Username'), 
      { target: { value: 'jsmith' } });
    fireEvent.change(screen.getByLabelText('Password'), 
      { target: { value: 'password123' } });
    
    const submitButton = screen.getByRole('button', { name: 'Login' });
    fireEvent.click(submitButton);

    expect(submitButton).toBeDisabled();
  });
});
```

### Unit Test Metrics

```
Test Execution Report:
═══════════════════════════════════════════════════════════
Total Tests:        175
Passed:            173 (98.9%)
Failed:              2 (1.1%)
Skipped:             0 (0%)
Coverage:           85.2%

Coverage by Module:
- Auth Service:     95% ✓
- Booking Service:  90% ✓
- Equipment Serv:   85% ✓
- Frontend Comp:    75% ⚠ (Target: 75%)
- Utilities:        88% ✓

Failed Tests:
1. Timezone conversion test (DST edge case)
   Status: Known issue, ticket #456
2. Email formatting test (special chars)
   Status: Will fix in sprint 3

Execution Time: 42 seconds
═══════════════════════════════════════════════════════════
```

---

## 4. Integration Testing

### Integration Test Strategy

Integration tests verify multiple components working together:
- API endpoints + Database
- Services + External APIs
- Frontend + Backend API

### Integration Test Plan

| Test Scenario | Steps | Expected Result | Tools |
|---------------|-------|-----------------|-------|
| **Login & Session** | 1. POST login 2. Check JWT token 3. Use in subsequent requests | Token valid, can access protected endpoints | Supertest, jest |
| **Create Booking** | 1. Auth 2. POST booking 3. Verify DB 4. Check email | Booking created, email queued, no conflicts | Supertest, jest, nodemailer |
| **Conflict Detection** | 1. Create booking A 2. Try to create booking B at same time | Booking B rejected with 409 | Supertest |
| **Admin Reports** | 1. Auth as admin 2. GET /admin/reports 3. Verify data | Report generated with accurate data | Supertest |

### Integration Test Examples

#### Test 1: Complete Login Flow

```javascript
// tests/integration/auth.integration.test.js
import request from 'supertest';
import app from '../src/app';
import db from '../src/db';

describe('Auth Integration - Complete Login Flow', () => {

  beforeAll(async () => {
    await db.migrate();
    await db.seed();
  });

  afterAll(async () => {
    await db.close();
  });

  test('should complete login flow and create session', async () => {
    // STEP 1: Login request
    const loginResponse = await request(app)
      .post('/api/auth/login')
      .send({
        username: 'jsmith',
        password: 'university-password'  // From seed data
      });

    // VERIFY: JWT token returned
    expect(loginResponse.status).toBe(200);
    expect(loginResponse.body.token).toBeDefined();
    const jwtToken = loginResponse.body.token;

    // STEP 2: Use token to access protected endpoint
    const profileResponse = await request(app)
      .get('/api/users/me')
      .set('Authorization', `Bearer ${jwtToken}`);

    // VERIFY: Can access protected resource
    expect(profileResponse.status).toBe(200);
    expect(profileResponse.body.user.ldap_id).toBe('jsmith');
    expect(profileResponse.body.user.email).toBe('jsmith@university.edu');

    // STEP 3: Invalid token should be rejected
    const invalidResponse = await request(app)
      .get('/api/users/me')
      .set('Authorization', 'Bearer invalid-token');

    expect(invalidResponse.status).toBe(401);
    expect(invalidResponse.body.error).toContain('Invalid token');
  });
});
```

#### Test 2: Create Booking with Conflict Detection

```javascript
// tests/integration/booking.integration.test.js
import request from 'supertest';
import app from '../src/app';
import db from '../src/db';

describe('Booking Integration - Conflict Detection', () => {

  let authToken;
  let equipmentId = 'equip-spec-001';

  beforeAll(async () => {
    await db.migrate();
    await db.seed();
    
    // Login as test user
    const response = await request(app)
      .post('/api/auth/login')
      .send({
        username: 'jsmith',
        password: 'university-password'
      });
    authToken = response.body.token;
  });

  test('should create first booking successfully', async () => {
    const response = await request(app)
      .post('/api/bookings')
      .set('Authorization', `Bearer ${authToken}`)
      .send({
        equipment_id: equipmentId,
        start_time: '2024-12-10T10:00:00Z',
        duration_hours: 2,
        purpose: 'Spectral analysis'
      });

    expect(response.status).toBe(201);
    expect(response.body.data.booking_code).toMatch(/^BOOK-/);
    expect(response.body.data.status).toBe('Confirmed');
  });

  test('should reject overlapping booking', async () => {
    const response = await request(app)
      .post('/api/bookings')
      .set('Authorization', `Bearer ${authToken}`)
      .send({
        equipment_id: equipmentId,
        start_time: '2024-12-10T10:30:00Z',  // Overlaps with previous
        duration_hours: 2,
        purpose: 'Another test'
      });

    expect(response.status).toBe(409);
    expect(response.body.error).toContain('already booked');
    expect(response.body.alternatives).toBeDefined();
    expect(Array.isArray(response.body.alternatives)).toBe(true);
    expect(response.body.alternatives.length).toBeGreaterThan(0);
  });

  test('should allow booking after conflict period', async () => {
    const response = await request(app)
      .post('/api/bookings')
      .set('Authorization', `Bearer ${authToken}`)
      .send({
        equipment_id: equipmentId,
        start_time: '2024-12-10T12:00:00Z',  // After 10:00-12:00 slot
        duration_hours: 1,
        purpose: 'Next booking'
      });

    expect(response.status).toBe(201);
    expect(response.body.data.status).toBe('Confirmed');
  });
});
```

#### Test 3: Email Notification on Booking

```javascript
// tests/integration/notification.integration.test.js
import request from 'supertest';
import app from '../src/app';
import db from '../src/db';
import * as emailQueue from '../src/queue/emailQueue';

jest.mock('../src/queue/emailQueue');

describe('Notification Integration - Email on Booking', () => {

  let authToken;

  beforeAll(async () => {
    await db.migrate();
    const loginResp = await request(app)
      .post('/api/auth/login')
      .send({ username: 'jsmith', password: 'university-password' });
    authToken = loginResp.body.token;
  });

  test('should queue confirmation email when booking created', async () => {
    emailQueue.queueEmail.mockResolvedValue({ jobId: 'job-123' });

    const response = await request(app)
      .post('/api/bookings')
      .set('Authorization', `Bearer ${authToken}`)
      .send({
        equipment_id: 'equip-001',
        start_time: '2024-12-10T14:00:00Z',
        duration_hours: 2,
        purpose: 'Lab work'
      });

    expect(response.status).toBe(201);
    
    // VERIFY: Email queued
    expect(emailQueue.queueEmail).toHaveBeenCalledWith({
      to: 'jsmith@university.edu',
      template: 'booking-confirmation',
      data: expect.objectContaining({
        booking_code: expect.any(String),
        equipment_name: expect.any(String)
      })
    });
  });
});
```

---

## 5. System Testing (E2E)

### End-to-End Test Scenarios

E2E tests simulate real user workflows using the complete system.

**Tools:** Cypress or Playwright  
**Test Count:** 10 critical workflows  
**Coverage:** All main user paths

### E2E Test Cases

#### Test Case 1: User Books Equipment

```gherkin
Feature: Equipment Booking
  Scenario: User successfully books equipment
    Given user is logged in as "jsmith"
    And user is on the equipment calendar page
    
    When user selects "Spectrophotometer A" from dropdown
    And user selects date "December 10, 2024"
    And user sees available time slots
    And user clicks on time slot "10:00 AM - 12:00 PM"
    And user enters purpose "Spectral analysis of water samples"
    And user clicks "Confirm Booking" button
    
    Then booking confirmation page displays
    And booking code "BOOK-20241210-001" is shown
    And user receives confirmation email
    And calendar shows booking as "Booked" (red)
    And user can see booking in "My Bookings" section
```

**Cypress Implementation:**
```javascript
// tests/e2e/booking.cy.js
describe('E2E: User Books Equipment', () => {
  
  beforeEach(() => {
    cy.loginAsUser('jsmith', 'password123');
    cy.visit('/calendar');
  });

  it('should complete booking workflow successfully', () => {
    // Select equipment
    cy.get('[data-testid="equipment-select"]').click();
    cy.get('[data-testid="equipment-option-spectro-a"]').click();

    // Select date
    cy.get('[data-testid="date-picker"]').click();
    cy.get('[aria-label="December 10, 2024"]').click();

    // Select time slot
    cy.get('[data-testid="timeslot-1000-1200"]')
      .should('have.class', 'available')
      .click();

    // Enter purpose
    cy.get('[data-testid="booking-purpose"]')
      .type('Spectral analysis of water samples');

    // Confirm booking
    cy.get('[data-testid="confirm-button"]').click();

    // Verify confirmation
    cy.get('[data-testid="booking-code"]')
      .should('contain', 'BOOK-');
    
    cy.get('[data-testid="confirmation-message"]')
      .should('contain', 'Booking confirmed');

    // Verify email sent
    cy.task('checkEmail', 'jsmith@university.edu')
      .should('contain', 'Booking confirmation');

    // Verify calendar shows booking
    cy.get('[data-testid="timeslot-1000-1200"]')
      .should('have.class', 'booked');
  });
});
```

#### Test Case 2: User Cancels Booking

```gherkin
Feature: Cancel Booking
  Scenario: User cancels booking within 24 hours
    Given user has existing booking "BOOK-20241210-001"
    And current time is less than 24 hours before booking
    
    When user navigates to "My Bookings"
    And user clicks "Cancel" on the booking
    And user enters reason "Schedule conflict"
    And user confirms cancellation
    
    Then booking status changes to "Cancelled"
    And cancellation email is sent
    And time slot becomes available again
    And other users can now book the slot
```

**Cypress Implementation:**
```javascript
// tests/e2e/cancellation.cy.js
describe('E2E: User Cancels Booking', () => {
  
  it('should cancel booking and free up time slot', () => {
    cy.loginAsUser('jsmith', 'password123');
    cy.visit('/my-bookings');

    // Find booking to cancel
    cy.get('[data-testid="booking-BOOK-20241210-001"]')
      .should('be.visible');

    // Click cancel
    cy.get('[data-testid="cancel-btn-BOOK-20241210-001"]')
      .click();

    // Modal appears
    cy.get('[data-testid="cancellation-modal"]')
      .should('be.visible');

    // Enter reason
    cy.get('[data-testid="cancel-reason"]')
      .type('Schedule conflict');

    // Confirm cancellation
    cy.get('[data-testid="confirm-cancel"]')
      .click();

    // Verify cancellation
    cy.get('[data-testid="booking-BOOK-20241210-001"] .status')
      .should('contain', 'Cancelled');

    // Verify email sent
    cy.task('checkLatestEmail', 'jsmith@university.edu')
      .should('include', 'cancelled');

    // Verify slot is available again (login as different user)
    cy.clearCookies();
    cy.loginAsUser('student2', 'password123');
    cy.visit('/calendar');
    cy.get('[data-testid="timeslot-1000-1200"]')
      .should('have.class', 'available');
  });
});
```

#### Test Case 3: Admin Views Reports

```gherkin
Feature: Admin Reporting
  Scenario: Admin views equipment utilization report
    Given user is logged in as admin
    
    When user navigates to "Admin" section
    And user clicks "Reports" tab
    And user selects report type "Equipment Utilization"
    And user selects date range "December 1-31, 2024"
    And user clicks "Generate Report"
    
    Then report displays with:
      - Equipment name, booking count, total hours, utilization %
      - Equipment "Spectrophotometer A": 45 bookings, 95 hours, 95%
      - Equipment "Centrifuge B": 20 bookings, 40 hours, 40%
    And admin can export as CSV
    And charts show trends
```

---

## 6. Performance Testing

### Performance Test Scenarios

**Tool:** JMeter, Artillery, or Gatling  
**Target Load:** 500 concurrent users  
**Acceptable Threshold:** p95 response time <200ms

### Load Test Plan

| Test | Users | Duration | Target Response | Status |
|------|-------|----------|-----------------|--------|
| **Baseline** | 1 | 5 min | <100ms | Establish baseline |
| **Ramp Up** | 1→50 | 10 min | <150ms | Gradual load increase |
| **Sustained** | 500 | 30 min | <200ms | Peak load handling |
| **Spike** | 500→1000 | 2 min | <300ms | Recover within 2 min |
| **Stress** | Increase until failure | 10 min | Find breaking point | Document limits |

### Load Test Metrics

**📎 VISUAL PLACEHOLDER:**
- **Tool to use:** JMeter, load testing tools
- **Location:** `docs/assets/load-test-results.png`
- **Show:** Response time curves, throughput, error rates at different load levels

**Sample Results Table:**

```
Load Test Results Summary:
═════════════════════════════════════════════════════════════
Test Scenario: Sustained Load (500 concurrent users, 30 min)

Response Times (ms):
├─ Min:      45
├─ Avg:      125
├─ p50:      118
├─ p95:      185
├─ p99:      245
└─ Max:      1203

Throughput: 8,542 req/sec
Error Rate: 0.02% (acceptable)
Server Metrics:
├─ CPU:      62% average
├─ Memory:   78% used
├─ Disk I/O: Normal
└─ Database: 1200 queries/sec

Status: ✓ PASSED - Meets requirements
═════════════════════════════════════════════════════════════
```

### Performance Optimization

**If tests fail, apply optimizations:**

| Issue | Optimization |
|-------|--------------|
| Slow API response | Add database indexes, implement caching |
| High CPU usage | Profile code, optimize queries |
| Memory leak | Check for circular references, memory leaks |
| Database bottleneck | Query optimization, read replicas |
| Slow frontend | Code splitting, lazy loading, compression |

---

## 7. Security Testing

### Security Test Checklist

| Test | Type | Status | Notes |
|------|------|--------|-------|
| **SQL Injection** | Manual + Automated | ✓ PASS | All queries parameterized |
| **XSS (Cross-Site Scripting)** | Automated | ✓ PASS | Input sanitized, React escapes output |
| **CSRF (Cross-Site Request Forgery)** | Manual | ✓ PASS | CSRF tokens implemented |
| **Authentication Bypass** | Manual | ✓ PASS | JWT validation on all endpoints |
| **Authorization Bypass** | Manual | ✓ PASS | Role checks in middleware |
| **Weak Passwords** | Manual | ✓ PASS | LDAP enforces university policy |
| **Sensitive Data Exposure** | Manual | ✓ PASS | TLS 1.3 enforced, no plaintext |
| **Insecure Dependencies** | Automated | ✓ PASS | npm audit clean |
| **Rate Limiting** | Manual | ✓ PASS | 100 req/min per IP |
| **Credential Storage** | Manual | ✓ PASS | No passwords stored (LDAP only) |

### Security Scanning Tools

**Automated Scanning:**
```bash
# Dependency vulnerabilities
npm audit
npm audit --production

# OWASP security scanning
zap --quick-scan https://api.booking.university.edu

# Container scanning
trivy image myapp:latest

# Code scanning
sonar-scanner
```

### OWASP Top 10 Verification

| OWASP Risk | Test | Result |
|------------|------|--------|
| **A01:2021 - Broken Access Control** | Try accessing admin endpoints as user | ✓ Blocked |
| **A02:2021 - Cryptographic Failures** | Check HTTPS enforced | ✓ TLS 1.3 |
| **A03:2021 - Injection** | Try SQL/NoSQL injection | ✓ Parameterized |
| **A04:2021 - Insecure Design** | Review threat model | ✓ Addressed |
| **A05:2021 - Security Misconfiguration** | Check security headers | ✓ Configured |
| **A06:2021 - Vulnerable Components** | npm audit scan | ✓ Clean |
| **A07:2021 - Identification & Auth Failures** | Session/token validation | ✓ Secure |
| **A08:2021 - Software/Data Integrity** | Package integrity check | ✓ Verified |
| **A09:2021 - Logging/Monitoring Failures** | Check audit logs | ✓ Complete |
| **A10:2021 - SSRF** | Test URL parameters | ✓ Safe |

---

## 8. Usability & Acceptance Testing

### User Acceptance Testing (UAT)

**Participants:** 10 actual users (students, faculty, lab admins)  
**Duration:** 1 week  
**Feedback:** Post-UAT survey and focus group

### UAT Test Scenarios

**Scenario 1: Student Books Equipment**
```
User: Graduate student (Tech-savvy)
Task: Book spectrophotometer for tomorrow at 2 PM

Acceptance Criteria:
✓ User can login with university ID
✓ Equipment calendar is intuitive
✓ Booking takes <5 minutes
✓ Confirmation received via email
✓ Can find booking in history

Feedback Collected:
- Ease of use (1-5 scale)
- Time to complete task
- Any confusion or blockers
- Feature requests
```

**Scenario 2: Lab Admin Cancels User Booking**
```
User: Lab administrator
Task: Cancel a student's booking and reschedule

Acceptance Criteria:
✓ Can view all bookings (not just own)
✓ Can cancel with reason
✓ Student receives cancellation email
✓ Can easily reschedule student

Feedback Collected:
- Admin feature usability
- Reporting accuracy
- Concerns or improvements
```

### UAT Feedback Form

```
Equipment Booking System - User Feedback Survey

1. Overall, how satisfied are you with the booking system?
   ☐ Very Satisfied  ☐ Satisfied  ☐ Neutral  ☐ Dissatisfied  ☐ Very Dissatisfied

2. How easy was it to book equipment?
   ☐ Very Easy  ☐ Easy  ☐ Neutral  ☐ Difficult  ☐ Very Difficult

3. How long did the booking process take?
   ☐ <2 min  ☐ 2-5 min  ☐ 5-10 min  ☐ >10 min

4. Was the confirmation email helpful?
   ☐ Yes  ☐ No  ☐ Partially

5. What features would you add?
   ________________________________________________________________________

6. What could be improved?
   ________________________________________________________________________

7. Would you use this system again?
   ☐ Definitely Yes  ☐ Probably Yes  ☐ Unsure  ☐ Probably No  ☐ Definitely No

8. Would you recommend to colleagues?
   ☐ Definitely Yes  ☐ Probably Yes  ☐ Unsure  ☐ Probably No  ☐ Definitely No
```

---

## 9. Regression Testing

### Regression Test Suite

**Purpose:** Ensure new features don't break existing functionality

**Test Count:** 50 automated tests covering:
- All API endpoints
- Critical user workflows
- Database operations
- Third-party integrations

**Execution:** On every code merge to main branch

**Regression Tests to Maintain:**

```
Core Workflows:
├─ Login/Logout
├─ Create Booking
├─ Cancel Booking
├─ View Equipment
├─ Admin Reports
└─ Email Notifications

API Endpoints:
├─ POST /api/auth/login
├─ GET /api/equipment
├─ POST /api/bookings
├─ DELETE /api/bookings/{id}
├─ GET /api/admin/bookings
└─ 15+ more endpoints

Database Operations:
├─ Insert booking
├─ Conflict detection
├─ Update user profile
├─ Generate audit log
└─ Archive old bookings
```

---

## 10. Defect Management

### Bug Severity Levels

| Severity | Description | Example | Response Time |
|----------|---|---|---|
| **Critical** | System down, no workaround | Login completely broken | Immediate (within 1 hour) |
| **High** | Major feature broken | Can't create bookings | Within 4 hours |
| **Medium** | Feature partially broken | Email notifications missing | Within 24 hours |
| **Low** | Minor issue, has workaround | Typo in confirmation page | Within 1 week |

### Bug Tracking Workflow

```
Bug Found
    ↓
Report in GitHub Issues / Jira
    ↓
Assign severity level
    ↓
Developer investigates & reproduces
    ↓
Fix code & write test
    ↓
Submit PR for review
    ↓
Run regression tests
    ↓
Merge to main
    ↓
Deploy to production
    ↓
Verify fix
    ↓
Close issue
```

### Bug Report Template

```markdown
# Bug Report: [Short Description]

## Severity
[ ] Critical  [ ] High  [ ] Medium  [ ] Low

## Environment
- OS: Windows 10 / macOS / Linux
- Browser: Chrome 120
- URL: https://booking.university.edu/...

## Steps to Reproduce
1. Log in as user@university.edu
2. Click "Calendar" tab
3. Select "Spectrophotometer A"
4. Click on time slot "10:00 AM"

## Expected Behavior
Booking confirmation page should appear

## Actual Behavior
Page shows error: "Cannot read properties of undefined"

## Screenshots/Logs
[Attach screenshot or error log]

## Impact
Unable to create bookings on specific equipment
```

---

## 11. Test Execution Schedule

### Testing Timeline

| Phase | Week | Activity | Status |
|-------|------|----------|--------|
| **Unit Testing** | 3-6 | Continuous (TDD) | Ongoing |
| **Integration Testing** | 6-10 | Build & test | Week 6+ |
| **System Testing (E2E)** | 10-13 | Full workflows | Week 10+ |
| **Performance Testing** | 11-12 | Load & stress tests | Week 11 |
| **Security Testing** | 12-13 | Vulnerability scan | Week 12 |
| **UAT** | 13-14 | User acceptance | Week 13 |
| **Regression Testing** | 14-16 | Before go-live | Week 14+ |

### Daily Test Reporting

**Test Results Dashboard:**
```
═══════════════════════════════════════════════════════════
Equipment Booking System - Daily Test Report
Date: December 7, 2024

Unit Tests:
├─ Total:      175
├─ Passed:     173 (98.9%)
├─ Failed:       2 (1.1%)
└─ Duration:    42 sec

Integration Tests:
├─ Total:       50
├─ Passed:      49 (98%)
├─ Failed:       1 (2%)
└─ Duration:    3 min 21 sec

Code Coverage: 85.2%

Build Status: ✓ GREEN - Ready to deploy

Failed Tests:
1. LoginForm mobile rendering test
   Fixed by: PR #342 merged
   
2. Email template edge case
   Assigned to: QA Dev 2
   Target fix: Dec 8
═══════════════════════════════════════════════════════════
```

---

## 12. Test Reporting & Metrics

### Key Test Metrics

| Metric | Target | Current | Status |
|--------|--------|---------|--------|
| **Code Coverage** | ≥80% | 85.2% | ✓ Good |
| **Critical Bugs** | 0 | 0 | ✓ Good |
| **High Severity Bugs** | <5 | 2 | ✓ Good |
| **Test Pass Rate** | >95% | 98.5% | ✓ Excellent |
| **Defect Detection Rate** | 80% before go-live | 85% | ✓ Good |

### Test Coverage Report

**📎 VISUAL PLACEHOLDER:**
- **Tool to use:** Istanbul/Coverage reports
- **Location:** `docs/assets/test-coverage-breakdown.png`
- **Show:** Coverage percentage by file/module

```
Test Coverage by Module:
┌────────────────────┬──────────┬────────┐
│ Module             │ Coverage │ Status │
├────────────────────┼──────────┼────────┤
│ Auth Service       │   95%    │  ✓✓    │
│ Booking Service    │   90%    │  ✓     │
│ Equipment Service  │   85%    │  ✓     │
│ User Service       │   85%    │  ✓     │
│ Notification       │   75%    │  ⚠     │
│ Frontend Comp      │   72%    │  ⚠     │
├────────────────────┼──────────┼────────┤
│ TOTAL              │  85.2%   │  ✓     │
└────────────────────┴──────────┴────────┘
```

---

## Appendix: Testing Tools & Resources

### Tools & Frameworks

| Tool | Purpose | Version |
|------|---------|---------|
| **Jest** | Unit & Integration testing | 29.x |
| **React Testing Library** | React component tests | 14.x |
| **Supertest** | HTTP assertion library | 6.x |
| **Cypress** | E2E testing | 13.x |
| **JMeter** | Load testing | 5.x |
| **OWASP ZAP** | Security scanning | Latest |
| **npm audit** | Dependency vulnerability scan | Built-in |
| **Codecov** | Coverage reporting | Latest |

### Test Data & Seeding

**Seed Data Location:** `tests/fixtures/seed-data.sql`

```sql
-- Test Users
INSERT INTO users (ldap_id, email, first_name, last_name, role)
VALUES 
  ('jsmith', 'jsmith@university.edu', 'John', 'Smith', 'User'),
  ('mjones', 'mjones@university.edu', 'Mary', 'Jones', 'Admin'),
  ('klee', 'klee@university.edu', 'Kevin', 'Lee', 'User');

-- Test Equipment
INSERT INTO equipment (name, equipment_type, lab_location, max_booking_hours)
VALUES 
  ('Spectrophotometer A', 'Spectrophotometer', 'Building 3, Room 301', 4),
  ('Centrifuge B', 'Centrifuge', 'Building 3, Room 302', 2),
  ('Incubator C', 'Incubator', 'Building 4, Room 401', 8);

-- Test Bookings
INSERT INTO bookings (user_id, equipment_id, start_time, duration_hours, status)
VALUES 
  ('user-123', 'equip-001', '2024-12-10T10:00:00Z', 2, 'Confirmed'),
  ('user-456', 'equip-001', '2024-12-10T14:00:00Z', 2, 'Confirmed');
```

### Related Documents

- **SDS (Design):** `docs/SDS.md`
- **Implementation Plan:** `docs/IMPLEMENTATION-PLAN.md`
- **Test Data:** `tests/fixtures/seed-data.sql`
- **Test Results:** `docs/assets/test-reports/`

---

## Sign-Off

| Role | Name | Signature | Date |
|------|------|-----------|------|
| QA Lead | [Name] | _________________ | ________ |
| Tech Lead | [Name] | _________________ | ________ |
| Project Manager | [Name] | _________________ | ________ |

---

**Version History:**

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | Dec 7, 2024 | [Your Name] | Initial test plan |

