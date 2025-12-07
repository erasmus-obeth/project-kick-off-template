# Software Requirements Specification (SRS)
## [Project Name: Equipment Booking System]

**Document Version:** 1.0  
**Last Updated:** [Date]  
**Author:** [Your Name]  
**Status:** ☐ Draft | ☑ In Review | ☐ Approved  

---

## 1. Executive Summary

### Project Vision
**Brief (2-3 sentences) overview of what this project accomplishes.**

*Example:*
> The Equipment Booking System is a web application that allows faculty and researchers to reserve lab equipment for their projects. It reduces double-bookings, tracks equipment availability in real-time, and generates usage reports for maintenance scheduling.

### Value Proposition
- **For Users:** Easy, fast equipment reservation without phone calls
- **For Administrators:** Automated tracking, usage analytics, predictive maintenance
- **For Organization:** Reduced equipment downtime, better resource utilization

### Target Audience
- Faculty members (100+ users)
- Research assistants (200+ users)
- Lab managers (10+ administrators)

---

## 2. Problem Statement

### Current Situation
*Describe the current state before the solution.*

**Example:**
- Equipment reservations are managed via email and Excel spreadsheets
- No real-time availability information
- Frequent double-bookings occur (2-3 per week)
- No usage data for maintenance decisions

### Pain Points
| Stakeholder | Problem | Impact |
|-------------|---------|--------|
| Faculty | Manual booking takes 20+ minutes | Lost productivity |
| Lab Managers | No visibility into equipment usage | Can't plan maintenance |
| Researchers | Don't know if equipment is free | Wasted time checking |

### Why This Matters
- Current system causes $50K/year in lost productivity
- Equipment fails without predictive maintenance
- Lab efficiency rated as critical issue in recent survey

---

## 3. Objectives & Goals

### Primary Objective
*What is the main goal?*

**Example:** Create a centralized, automated equipment booking system that reduces reservation time to <2 minutes and eliminates double-bookings.

### Secondary Goals
1. Provide real-time equipment availability across all labs
2. Generate monthly usage reports for maintenance planning
3. Track equipment utilization metrics for resource allocation
4. Support mobile booking for on-the-go reservations

### Success Metrics (Measurable)
| Metric | Target | How Measured |
|--------|--------|--------------|
| Booking time | <2 minutes | User testing, analytics |
| Double-booking incidents | 0 per month | System logs |
| User adoption | >80% of eligible users | Login frequency |
| Equipment uptime | >99% | Maintenance records |
| User satisfaction | ≥4.5/5 stars | Post-booking survey |

---

## 4. Scope Definition

### In Scope (What We're Building)
- [ ] Real-time equipment availability dashboard
- [ ] One-click booking with calendar view
- [ ] Automated conflict detection
- [ ] Email notifications for confirmations
- [ ] Monthly usage reports for admins
- [ ] Mobile-responsive design
- [ ] User authentication (university SSO)

### Out of Scope (What We're NOT Building)
- [ ] Equipment maintenance scheduling (Phase 2)
- [ ] Integration with procurement system (Future)
- [ ] Equipment damage tracking (Future)
- [ ] Cost allocation/billing (Future)

### Project Boundaries
- **Initial launch:** 5 lab spaces, 30+ equipment items
- **User base:** 300+ faculty and researchers
- **Timeline:** 12 weeks from start to production
- **Technology:** Must use university's preferred tech stack (Node.js, PostgreSQL)
- **Compliance:** Must comply with university data governance policy

---

## 5. Functional Requirements

### Must-Have Features (MVP - Minimum Viable Product)

#### REQ-001: User Registration & Authentication
**Description:**  
Users can create accounts and log in using university Single Sign-On (SSO).

**Acceptance Criteria:**
- [ ] Users can log in with university credentials (LDAP/OAuth)
- [ ] Session timeout after 30 minutes of inactivity
- [ ] "Remember me" option for returning users
- [ ] Logout clears session data

**Priority:** HIGH  
**Effort Estimate:** 16 hours

---

#### REQ-002: View Equipment Availability
**Description:**  
Users can see a calendar showing which equipment is available/booked.

**Acceptance Criteria:**
- [ ] Calendar shows next 30 days
- [ ] Green = Available, Red = Booked, Yellow = Pending approval
- [ ] Can filter by equipment type, lab location
- [ ] Can see who booked equipment (name only, not contact)
- [ ] Displays booking duration

**Priority:** HIGH  
**Effort Estimate:** 24 hours

**Example UI:**
```
Equipment: Spectrophotometer A
[Prev Month] [Current Month] [Next Month]
Week of Dec 7-11:
Mon: Available ✓
Tue: Booked by John (10am-12pm) 
Wed: Available ✓
Thu: Available ✓
Fri: Available ✓
```

---

#### REQ-003: Create Equipment Booking
**Description:**  
Users can reserve equipment for a specific date/time.

**Acceptance Criteria:**
- [ ] Can select equipment, date, start time, duration
- [ ] Cannot book already-booked time slots
- [ ] Can set booking type (Teaching, Research, Testing)
- [ ] Max 4-hour bookings per request
- [ ] Confirmation email sent immediately
- [ ] Users cannot book >7 days in advance

**Priority:** HIGH  
**Effort Estimate:** 32 hours

**Example Data Model:**
```
Booking {
  id: "BOOK-001"
  user_id: "user-123"
  equipment_id: "SPEC-A"
  start_time: "2024-12-10T10:00:00Z"
  duration_hours: 2
  booking_type: "Research"
  status: "Confirmed" // or "Pending", "Cancelled"
  created_at: "2024-12-07T15:30:00Z"
}
```

---

#### REQ-004: Cancel/Modify Bookings
**Description:**  
Users can cancel or reschedule their bookings.

**Acceptance Criteria:**
- [ ] Can cancel up to 24 hours before booking
- [ ] Cancellation within 24 hours requires admin approval
- [ ] Can reschedule to any available time
- [ ] Cancellation confirmation email sent
- [ ] Cancelled bookings freed up for others

**Priority:** MEDIUM  
**Effort Estimate:** 16 hours

---

#### REQ-005: Admin Dashboard
**Description:**  
Lab managers can view usage reports and manage equipment.

**Acceptance Criteria:**
- [ ] See all bookings for their lab(s)
- [ ] Can override bookings (mark as cancelled with reason)
- [ ] Can add notes to bookings (e.g., "Equipment issue")
- [ ] View usage statistics: most booked items, peak times
- [ ] Export monthly reports as PDF/CSV

**Priority:** HIGH  
**Effort Estimate:** 40 hours

---

#### REQ-006: Notifications
**Description:**  
Users receive email/SMS reminders about upcoming bookings.

**Acceptance Criteria:**
- [ ] Email sent 24 hours before booking
- [ ] Email sent 1 hour before booking
- [ ] Booking confirmation email with details
- [ ] Cancellation emails for overlapping bookings
- [ ] Users can disable notifications (optional)

**Priority:** MEDIUM  
**Effort Estimate:** 12 hours

---

### Nice-to-Have Features (Beyond MVP)

#### REQ-007: Waiting List
**Description:** Users can join waiting list for fully-booked time slots.

**Priority:** LOW  
**Effort Estimate:** 20 hours  
**Scheduled:** Phase 1.1 (Post-MVP)

---

#### REQ-008: Equipment Reservations by Project
**Description:** Faculty can reserve equipment for entire semester as a project allocation.

**Priority:** LOW  
**Effort Estimate:** 30 hours  
**Scheduled:** Phase 2

---

## 6. Non-Functional Requirements

### Performance
| Requirement | Target | How Verified |
|-------------|--------|--------------|
| Page load time | <2 seconds | PageSpeed, Lighthouse |
| API response time | <200ms for 95th percentile | New Relic monitoring |
| Concurrent users | Support 500 simultaneous | Load testing |
| Uptime | 99.9% during business hours | Uptime monitoring |

### Security
| Requirement | Specification | Implementation |
|-------------|---------------|-----------------|
| Authentication | University SSO (LDAP/OAuth2) | See DEPLOYMENT.md |
| Authorization | Role-based (User, Admin, Super-Admin) | Middleware in backend |
| Data Encryption | HTTPS for all traffic, AES-256 for sensitive data | TLS 1.3 |
| Password Policy | If local auth: 12+ chars, complexity rules | Django auth |
| Audit Logging | All bookings logged with user, timestamp | Database triggers |

### Scalability
- Must handle 2x current user load with minimal performance degradation
- Database indexed for fast queries (booking retrieval <100ms)
- Stateless API design for horizontal scaling

### Reliability
- Automatic backups every 6 hours
- Recovery Time Objective (RTO): 1 hour
- Recovery Point Objective (RPO): 15 minutes

### Usability
- WCAG 2.1 AA accessibility compliance
- Mobile-responsive (works on iOS Safari, Android Chrome)
- Page navigation intuitive (no more than 3 clicks to book)
- Internationalization ready (UTF-8 support)

### Maintainability
- Code coverage ≥80% for all backend services
- API documented with OpenAPI 3.0 spec (Swagger)
- Architecture documented with diagrams
- Team onboarding guide included

---

## 7. User Personas

### Persona 1: Professor Sarah (Faculty Researcher)

| Attribute | Details |
|-----------|---------|
| **Age/Role** | 45, Chemistry Professor |
| **Experience** | Moderate tech-savvy, uses email/canvas |
| **Goal** | Book lab equipment quickly for student projects |
| **Pain Points** | Remembers to book at last minute; needs flexible scheduling |
| **Device** | Laptop (80%), occasionally mobile (20%) |
| **Booking Pattern** | Weekly, 2-4 hour blocks, irregular days |

**Scenario:**
> "I need to book the spectrophotometer for my lab class Thursday. I want to check if it's free, confirm the booking, and get a reminder. I don't want to call the lab manager."

---

### Persona 2: Mike (Research Assistant)

| Attribute | Details |
|-----------|---------|
| **Age/Role** | 23, Graduate student assistant |
| **Experience** | Very tech-savvy, daily computer use |
| **Goal** | Find equipment quickly, make last-minute bookings |
| **Pain Points** | Frustrated by email delays; needs mobile access |
| **Device** | Mobile (60%), laptop (40%) |
| **Booking Pattern** | Multiple times daily, 1-2 hour blocks |

**Scenario:**
> "I'm in the lab and realized I need the centrifuge in 30 minutes. I want to check availability and book immediately from my phone."

---

### Persona 3: Janet (Lab Manager)

| Attribute | Details |
|-----------|---------|
| **Age/Role** | 52, Lab Operations Manager |
| **Experience** | Moderate tech-savvy, uses spreadsheets |
| **Goal** | Track all equipment usage, plan maintenance |
| **Pain Points** | Can't predict when equipment will fail; double-bookings cause conflicts |
| **Device** | Laptop (95%), tablet (5%) |
| **Booking Pattern** | Reviews bookings daily, schedules maintenance |

**Scenario:**
> "I need to see which equipment was most used this month to schedule maintenance and order consumables. I also need to resolve a double-booking conflict from yesterday."

---

## 8. Use Cases

### Use Case 1: UC-001 - User Books Equipment

**Primary Actor:** Faculty/Researcher  
**Preconditions:**
- User is logged in
- Equipment is available for requested time

**Main Flow:**
1. User navigates to Equipment Calendar
2. Selects equipment type (Spectrophotometer)
3. Picks date (Dec 10)
4. Views available time slots
5. Clicks desired slot (10am-12pm)
6. Confirms booking details (name, project, purpose)
7. Clicks "Confirm Booking"
8. System checks for conflicts → Confirms
9. System sends email confirmation
10. User sees success message

**Alternative Flow (Equipment Unavailable):**
1. Steps 1-4 same
2. User selects booked slot (marked red)
3. System shows: "This slot is booked. Next available: [date/time]"
4. User joins waiting list OR selects different time

**Postcondition:**
- Booking created in system
- Confirmation email sent
- Calendar updated

**Priority:** HIGH

---

### Use Case 2: UC-002 - Admin Cancels Booking

**Primary Actor:** Lab Manager  
**Preconditions:**
- Lab manager is logged in with Admin role
- Booking exists and is within 24 hours

**Main Flow:**
1. Lab manager navigates to Admin Dashboard
2. Searches for specific booking (equipment + date)
3. Clicks booking to view details
4. Clicks "Cancel Booking"
5. System prompts for reason
6. Manager enters: "Equipment malfunction - undergoing repair"
7. Manager clicks "Cancel"
8. System cancels booking and sends email to user
9. Booking removed from calendar

**Postcondition:**
- Booking marked as "Cancelled"
- Cancellation audit log entry created
- User notified by email

---

## 9. Constraints

### Technical Constraints
- Must use university's managed PostgreSQL database (no self-hosted databases)
- Must run on university's Kubernetes cluster (specific config)
- All code must be written in Node.js/Express (company standard)
- Must integrate with LDAP directory for authentication

### Organizational Constraints
- Development team: 2 backend engineers, 1 frontend engineer
- Budget: $50K (includes development, testing, deployment, monitoring for 6 months)
- Timeline: Launch by June 2024
- Maintenance responsibility transfers to IT Operations team (training required)

### Regulatory/Compliance Constraints
- FERPA compliance: Cannot expose student/faculty email addresses to public
- Data must comply with university data retention policy (2-year retention)
- Must pass university security audit before production launch
- Accessibility: WCAG 2.1 Level AA minimum

### Business Constraints
- Must not disrupt existing lab operations during migration
- Rollback plan required if go-live fails
- IT department requires at least 2 weeks notice before production deployment

---

## 10. Assumptions & Dependencies

### Assumptions
- ✓ University LDAP directory is current and well-maintained
- ✓ All users have email addresses in system
- ✓ Lab managers will be available for testing
- ✓ Equipment data can be manually entered (no inventory system integration Phase 1)

### Dependencies
- **External:** University LDAP/SSO service (other team manages)
- **External:** University email service (for notifications)
- **Internal:** IT Operations approval for deployment
- **Internal:** Lab managers' participation in requirements validation

### Risk Factors
- LDAP integration delays could push timeline by 2 weeks
- If budget cuts occur, features may be descoped
- Low user adoption could delay maintenance phase transition

---

## 11. Success Criteria & Acceptance

### Functional Acceptance
- ✓ All REQ-001 through REQ-006 implemented and tested
- ✓ Zero critical bugs in UAT
- ✓ All acceptance criteria met

### Performance Acceptance
- ✓ Page load <2 seconds (measured from 3G network)
- ✓ Booking confirmation received within 5 seconds
- ✓ Handle 500 concurrent users without degradation

### User Acceptance
- ✓ 80%+ of faculty successfully complete a booking in UAT
- ✓ User satisfaction rating ≥4/5 in post-launch survey
- ✓ Support ticket volume <5/week after 1 month

### Business Acceptance
- ✓ Reduces booking time from 20 minutes to <2 minutes
- ✓ Eliminates double-booking incidents (0 in first month)
- ✓ Cost savings: $50K/year in productivity gains

---

## 12. Stakeholder Sign-Off

### Approval Authority

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Product Owner | [Name] | _________________ | ________ |
| Tech Lead | [Name] | _________________ | ________ |
| Lab Director | [Name] | _________________ | ________ |
| IT Security | [Name] | _________________ | ________ |

### Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | Dec 7, 2024 | [Your Name] | Initial draft |
| 1.1 | Dec 10, 2024 | [Reviewer] | Feedback incorporated |

---

## Appendix: Related Documents

- **Design Specification:** See `docs/SDS.md`
- **User Personas:** See `docs/PERSONAS.md`
- **Feature List:** See `docs/FEATURES.csv`
- **Project Board:** See `docs/PROJECT-BOARD.csv`

---

## Notes for Next Phases

- Phase 2 Design should include wireframes for all user flows
- Phase 3 Development should follow REST API standards (see DEPLOYMENT.md)
- Phase 4 Testing should include load testing for 500 concurrent users
- Phase 5 Deployment requires IT security sign-off before go-live

