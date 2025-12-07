# Software Design Specification (SDS)
## [Project Name: Equipment Booking System]

**Document Version:** 1.0  
**Last Updated:** [Date]  
**Author:** [Your Name]  
**Status:** ☐ Draft | ☑ In Review | ☐ Approved  

---

## 1. Design Overview

### Architecture Philosophy
Our system follows a **3-tier architecture** (Frontend → API → Database) with clear separation of concerns.

**Design Rationale:**
- Scalability: Each tier can scale independently
- Maintainability: Clear boundaries between UI and business logic
- Testability: Each tier can be tested in isolation

### Key Design Decisions

| Decision | Chosen | Alternatives | Rationale |
|----------|--------|--------------|-----------|
| **API Style** | RESTful JSON | GraphQL, gRPC | Simpler integration, broader team experience |
| **Database** | PostgreSQL | MongoDB | Relational data fits schema well, better for transactions |
| **Frontend** | React | Vue, Angular | Team expertise, job market, component reusability |
| **Authentication** | OAuth2 (LDAP) | JWT only, SAML | University standard, SSO integration |
| **Caching** | Redis | Memcached, In-memory | Performance, session management |

---

## 2. System Architecture

### High-Level Architecture Diagram

**📎 VISUAL PLACEHOLDER:**
- **Tool to use:** draw.io, Lucidchart, or ASCII art
- **Location:** Save as `docs/assets/architecture-diagram.png`
- **What to show:**
  - Client layer (Web, Mobile browser)
  - API Gateway
  - Backend services (Booking, Equipment, User)
  - Database
  - External systems (LDAP, Email)
  - Data flow arrows

**Example Structure (ASCII):**
```
┌─────────────────────────────────────────────────────────────┐
│                    CLIENT LAYER                              │
│  ┌──────────────┐              ┌────────────────┐            │
│  │ Web App      │              │ Mobile Browser │            │
│  │ (React)      │              │ (Responsive)   │            │
│  └──────────────┘              └────────────────┘            │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│              API LAYER (Express.js)                           │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐          │
│  │ Auth Service │ │ Booking API  │ │ Admin API    │          │
│  └──────────────┘ └──────────────┘ └──────────────┘          │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│            DATA LAYER (PostgreSQL)                            │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ Tables: Users | Equipment | Bookings | Logs          │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌──────────────────────────────────────────────────────────────┐
│      EXTERNAL SYSTEMS                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐        │
│  │ LDAP Server  │  │ Email Service│  │ Slack API    │        │
│  │ (SSO)        │  │ (SendGrid)   │  │ (Optional)   │        │
│  └──────────────┘  └──────────────┘  └──────────────┘        │
└──────────────────────────────────────────────────────────────┘
```

**Key Data Flows:**
1. **User Login:** Web App → API → LDAP → Database session
2. **Create Booking:** Web App → API → Database → Email Service
3. **View Calendar:** Web App → API → Database (cached in Redis)

---

## 3. Component Breakdown

### System Components

| Component | Responsibility | Technology | Owner |
|-----------|---|---|---|
| **Frontend** | Render UI, handle user interactions | React 18, Axios | Frontend team |
| **Auth Service** | Validate credentials, manage sessions | Node.js, Passport.js | Backend team |
| **Booking Service** | Create/update/delete bookings, conflict detection | Node.js, PostgreSQL | Backend team |
| **Equipment Service** | Manage equipment catalog, availability | Node.js, PostgreSQL | Backend team |
| **Notification Service** | Send emails, SMS alerts | Node.js, SendGrid | Backend team |
| **Admin Service** | Reports, usage analytics | Node.js, PostgreSQL | Backend team |
| **Database** | Persistent storage | PostgreSQL 14 | DevOps |
| **Cache** | Session & query caching | Redis 7 | DevOps |
| **API Gateway** | Route requests, rate limiting | Nginx/Express | DevOps |

### Component Interaction Diagram

**📎 VISUAL PLACEHOLDER:**
- **Tool to use:** draw.io sequence diagram
- **Location:** `docs/assets/component-interactions.png`
- **Example:**
  ```
  Frontend ──→ API Gateway
                  ↓
              (Route check)
                  ↓
              Auth Service ──→ LDAP
              Booking Service → PostgreSQL → Redis (cache)
              Email Service → SendGrid
  ```

---

## 4. Database Design

### Entity Relationship Diagram (ERD)

**📎 VISUAL PLACEHOLDER:**
- **Tool to use:** dbdiagram.io, LucidChart, or draw.io
- **Location:** `docs/assets/database-erd.png`
- **What to include:** All tables, columns, primary keys, foreign keys, relationships

### Database Schema

#### Table 1: users

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  ldap_id VARCHAR(100) UNIQUE NOT NULL,        -- Username from LDAP
  email VARCHAR(255) UNIQUE NOT NULL,
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  role ENUM('User', 'Admin', 'SuperAdmin') DEFAULT 'User',
  department VARCHAR(100),
  phone VARCHAR(20),
  is_active BOOLEAN DEFAULT TRUE,
  last_login TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_ldap_id (ldap_id),
  INDEX idx_email (email)
);
```

#### Table 2: equipment

```sql
CREATE TABLE equipment (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,                  -- "Spectrophotometer A"
  equipment_type VARCHAR(100),                 -- "Spectrophotometer"
  lab_location VARCHAR(255),                   -- "Building 3, Room 301"
  description TEXT,
  max_booking_hours INT DEFAULT 4,             -- Max duration per booking
  is_available BOOLEAN DEFAULT TRUE,
  maintenance_notes TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_equipment_type (equipment_type),
  INDEX idx_lab_location (lab_location)
);
```

#### Table 3: bookings

```sql
CREATE TABLE bookings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  booking_code VARCHAR(20) UNIQUE,             -- "BOOK-20241207-001"
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  equipment_id UUID NOT NULL REFERENCES equipment(id) ON DELETE RESTRICT,
  start_time TIMESTAMP NOT NULL,
  duration_hours INT NOT NULL CHECK (duration_hours > 0 AND duration_hours <= 4),
  booking_type ENUM('Teaching', 'Research', 'Testing') DEFAULT 'Research',
  purpose VARCHAR(500),                        -- Why user needs equipment
  status ENUM('Confirmed', 'Pending', 'Cancelled', 'Completed') DEFAULT 'Pending',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  cancelled_by UUID REFERENCES users(id) ON DELETE SET NULL,
  cancellation_reason TEXT,
  
  CONSTRAINT no_overlapping_bookings 
    UNIQUE (equipment_id, start_time, duration_hours),
  INDEX idx_user_id (user_id),
  INDEX idx_equipment_id (equipment_id),
  INDEX idx_start_time (start_time),
  INDEX idx_status (status)
);
```

#### Table 4: booking_logs (Audit Trail)

```sql
CREATE TABLE booking_logs (
  id SERIAL PRIMARY KEY,
  booking_id UUID NOT NULL REFERENCES bookings(id) ON DELETE CASCADE,
  action VARCHAR(50),                          -- 'Created', 'Cancelled', 'Modified'
  performed_by UUID NOT NULL REFERENCES users(id),
  action_timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  details JSONB,                               -- Additional context
  
  INDEX idx_booking_id (booking_id),
  INDEX idx_action_timestamp (action_timestamp)
);
```

### Database Constraints & Validation

| Constraint | Purpose | Example |
|-----------|---------|---------|
| **Unique booking** | Prevent overlapping bookings | No two bookings for same equipment at same time |
| **Check duration** | Enforce max booking length | Max 4 hours per booking |
| **Foreign keys** | Maintain referential integrity | Booking must reference valid user & equipment |
| **Cascade delete** | Clean up related records | Delete user → delete their bookings |

### Indexing Strategy

**Indexes created for:**
- `users.ldap_id` - Fast login lookups
- `bookings.equipment_id, start_time` - Fast availability queries
- `bookings.user_id` - Fast user's booking history
- `bookings.status` - Admin filtering

**Avoid N+1 query problem** by joining in API (see Booking Service queries below)

---

## 5. API Design

### REST API Endpoints

**📎 VISUAL PLACEHOLDER:**
- **Tool to use:** Swagger/OpenAPI spec
- **Location:** `docs/assets/api-spec.yaml` (generate from Swagger Editor)
- **View online:** Use Swagger UI at `/api/docs`

### Authentication Flow

```
1. User logs in with LDAP credentials
   POST /api/auth/login
   {
     "username": "jsmith",
     "password": "****"
   }

2. API validates against LDAP server
   
3. Server returns JWT token
   {
     "token": "eyJhbGc...",
     "expires_in": 3600,
     "user": {
       "id": "uuid-123",
       "name": "John Smith",
       "role": "User"
     }
   }

4. Client stores token in session/localStorage
   Header: Authorization: Bearer eyJhbGc...

5. All subsequent requests include token in header
   GET /api/equipment → API validates token → Returns data
```

### API Endpoint Examples

#### Endpoint 1: GET /api/v1/equipment

**Description:** Get all available equipment with filters

**Request:**
```http
GET /api/v1/equipment?type=Spectrophotometer&lab=Building3
Authorization: Bearer [token]
```

**Response (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "equip-001",
      "name": "Spectrophotometer A",
      "type": "Spectrophotometer",
      "lab_location": "Building 3, Room 301",
      "availability_status": "Available",
      "next_booking": "2024-12-10T14:00:00Z"
    }
  ],
  "meta": {
    "total": 1,
    "page": 1,
    "per_page": 20
  }
}
```

**Error (400):**
```json
{
  "success": false,
  "error": "Invalid equipment type",
  "code": "INVALID_PARAM"
}
```

---

#### Endpoint 2: POST /api/v1/bookings

**Description:** Create a new equipment booking

**Request:**
```http
POST /api/v1/bookings
Authorization: Bearer [token]
Content-Type: application/json

{
  "equipment_id": "equip-001",
  "start_time": "2024-12-10T10:00:00Z",
  "duration_hours": 2,
  "booking_type": "Research",
  "purpose": "Spectral analysis of water samples"
}
```

**Validation:**
- ✓ User must be authenticated
- ✓ Equipment must exist
- ✓ Time slot must not overlap with existing bookings
- ✓ Duration must be ≤ 4 hours
- ✓ Cannot book >7 days in future

**Response (201):**
```json
{
  "success": true,
  "data": {
    "id": "book-5678",
    "booking_code": "BOOK-20241207-001",
    "equipment_id": "equip-001",
    "user_id": "user-123",
    "start_time": "2024-12-10T10:00:00Z",
    "duration_hours": 2,
    "status": "Confirmed",
    "created_at": "2024-12-07T15:30:00Z"
  }
}
```

**Error (409 - Conflict):**
```json
{
  "success": false,
  "error": "Equipment already booked for this time",
  "code": "BOOKING_CONFLICT",
  "alternatives": [
    {
      "start_time": "2024-12-10T12:00:00Z",
      "duration_hours": 2
    }
  ]
}
```

---

#### Endpoint 3: DELETE /api/v1/bookings/{id}

**Description:** Cancel a booking

**Request:**
```http
DELETE /api/v1/bookings/book-5678
Authorization: Bearer [token]
Content-Type: application/json

{
  "reason": "Schedule conflict"
}
```

**Rules:**
- Users can cancel own bookings ≤24 hours before
- Admins can cancel any booking (with reason logged)
- Cancellation >24h before is immediate
- Cancellation <24h before needs admin approval

**Response (200):**
```json
{
  "success": true,
  "message": "Booking cancelled successfully"
}
```

---

### OpenAPI/Swagger Specification

**Full spec location:** `docs/assets/api-spec.yaml`

**View the API docs:**
```bash
# In development, visit:
http://localhost:3000/api/docs

# Swagger UI will show all endpoints, parameters, examples
```

**To create/update spec:**
1. Copy template from Swagger Editor: https://editor.swagger.io/
2. Define all endpoints with:
   - Request/response schemas
   - Error codes
   - Authentication requirements
   - Example data
3. Save as `docs/assets/api-spec.yaml`
4. Generate from code using swagger-autogen or similar

---

## 6. User Interface Design

### User Interface Wireframes

**📎 VISUAL PLACEHOLDER:**
- **Tool to use:** Figma, Adobe XD, draw.io, or Balsamiq
- **Location:** `docs/assets/wireframes/` (one PNG per page)
- **Create wireframes for:**
  - Login page
  - Equipment calendar view
  - Booking confirmation
  - Admin dashboard
  - Mobile responsive layouts

**Example Wireframe (ASCII):**
```
┌─────────────────────────────────────┐
│  Equipment Booking System    [Menu] │
├─────────────────────────────────────┤
│                                     │
│  Select Equipment:                  │
│  ┌─────────────────────────────────┐│
│  │ [Spectrophotometer ▼]           ││
│  └─────────────────────────────────┘│
│                                     │
│  Select Date:                       │
│  ┌─────────────────────────────────┐│
│  │ [Dec 10, 2024 ▼]                ││
│  └─────────────────────────────────┘│
│                                     │
│  Available Times:                   │
│  ┌─────────────────────────────────┐│
│  │ 08:00-10:00  [Available] [Book] ││
│  │ 10:00-12:00  [BOOKED]           ││
│  │ 12:00-14:00  [Available] [Book] ││
│  │ 14:00-16:00  [Available] [Book] ││
│  └─────────────────────────────────┘│
│                                     │
│            [Cancel]  [Next Step]    │
└─────────────────────────────────────┘
```

### Page Layouts & User Flows

#### User Flow 1: Book Equipment

```
Login Page
   ↓ (successful auth)
Equipment Calendar View
   ↓ (select equipment)
Date Picker
   ↓ (select date)
Time Slot Selection
   ↓ (click timeslot)
Booking Confirmation Page
   ↓ (confirm details)
Success Page
   ↓ (email sent)
Equipment Calendar (booking now shows)
```

#### User Flow 2: Admin View Reports

```
Login (as Admin)
   ↓
Admin Dashboard
   ├→ View All Bookings
   ├→ Equipment Utilization Report
   ├→ Monthly Usage Statistics
   └→ Maintenance Schedule
```

### Component Hierarchy

**📎 VISUAL PLACEHOLDER:**
- **Tool to use:** draw.io or Figma component diagram
- **Location:** `docs/assets/component-hierarchy.png`

```
App
├── Header (Logo, User Menu, Logout)
├── Navigation (Tabs: Calendar, Dashboard, Profile)
├── Main Content
│   ├── Equipment Calendar
│   │   ├── Equipment Selector
│   │   ├── Date Picker
│   │   ├── Time Slot Grid
│   │   └── Booking Form
│   ├── Admin Dashboard
│   │   ├── Booking List
│   │   ├── Usage Reports
│   │   └── Analytics Charts
│   └── User Profile
├── Sidebar (Filters, Help)
└── Footer (Contact, Docs)
```

---

## 7. Technology Stack

| Layer | Component | Technology | Version | Justification |
|-------|-----------|-----------|---------|---------------|
| **Frontend** | Framework | React | 18.2 | Component reusability, large ecosystem, team expertise |
| | UI Library | Material-UI | 5.x | Professional components, accessibility built-in |
| | HTTP Client | Axios | 1.x | Simple, promise-based, interceptors |
| | State Mgmt | Redux | 4.x | Predictable state, debugging tools |
| | Routing | React Router | 6.x | Nested routes, dynamic routing |
| **Backend** | Runtime | Node.js | 18 LTS | Async I/O, company standard |
| | Framework | Express.js | 4.x | Lightweight, middleware support |
| | Auth | Passport.js | 0.6 | LDAP strategy, extensible |
| | Validation | Joi | 17.x | Schema validation, clear errors |
| | ORM | Sequelize | 6.x | SQL models, migrations, associations |
| **Database** | SQL DB | PostgreSQL | 14 | ACID, relational data, proven reliability |
| | Cache | Redis | 7 | Session storage, query caching, fast |
| **DevOps** | Web Server | Nginx | 1.24 | Reverse proxy, static files, load balancing |
| | Containerization | Docker | 20.x | Consistent environments, orchestration-ready |
| | Orchestration | Kubernetes | 1.27 | Scaling, high availability, university standard |

### Technology Decision Matrix

| Criteria | Node.js | Python | Rationale |
|----------|---------|--------|-----------|
| Team Expertise | ✅ Strong | ○ Medium | Node.js is team's primary skill |
| Performance | ✅ Excellent | ○ Good | Async I/O critical for many concurrent users |
| Ecosystem | ✅ Excellent | ✅ Excellent | Both have great packages |
| Deployment | ✅ Approved | ○ Requires approval | University prefers Node.js |
| **Winner** | **Node.js** | — | — |

---

## 8. Security Design

### Authentication

**Method:** OAuth2 with LDAP Integration

```
1. User enters credentials on login page
2. React frontend sends to Express backend: POST /api/auth/login
3. Express validates credentials against LDAP server
4. LDAP confirms user exists and password is correct
5. Express generates JWT token with user info
6. Token contains:
   - user_id
   - email
   - role
   - issued_at
   - expires_at (24 hours)
7. Client stores token in secure httpOnly cookie
8. All API requests include token in Authorization header
```

**Token Example:**
```
Header: {
  "alg": "HS256",
  "typ": "JWT"
}

Payload: {
  "sub": "user-123",
  "email": "jsmith@university.edu",
  "role": "User",
  "iat": 1702025400,
  "exp": 1702111800
}

Signature: [HMAC-SHA256]
```

### Authorization (Role-Based Access Control)

| Role | Can Book | Can Cancel | Can View Reports | Can Admin |
|------|----------|-----------|-----------------|-----------|
| User | ✓ Own | ✓ Own (24h) | ✗ | ✗ |
| Admin | ✓ Any | ✓ Any | ✓ | ✓ |
| SuperAdmin | ✓ Any | ✓ Any | ✓ | ✓ + Users |

**Implementation:**
```javascript
// Middleware example
function requireAdmin(req, res, next) {
  if (req.user.role !== 'Admin') {
    return res.status(403).json({ error: 'Forbidden' });
  }
  next();
}

router.get('/api/admin/reports', requireAdmin, getReports);
```

### Data Encryption

| Data Type | In Transit | At Rest | Method |
|-----------|-----------|---------|--------|
| Passwords | TLS 1.3 | Never stored | Hashed with bcrypt |
| User Emails | TLS 1.3 | AES-256 | Encrypted in database |
| API Tokens | TLS 1.3 | httpOnly cookie | JWT (signed, not encrypted) |
| Booking Data | TLS 1.3 | AES-256 | Field-level encryption |

### API Security

| Measure | Implementation | Purpose |
|---------|---|---|
| **Rate Limiting** | 100 req/min per IP | Prevent brute force attacks |
| **CORS** | Only university domain | Prevent cross-origin attacks |
| **HTTPS** | TLS 1.3 | Encrypt all traffic |
| **Input Validation** | Joi schemas | Prevent injection attacks |
| **SQL Injection** | Parameterized queries | Prevent SQL injection |
| **CSRF** | Token validation | Prevent cross-site requests |
| **Secrets Management** | Environment variables (12-factor) | Hide API keys, DB passwords |

**Example rate-limiting middleware:**
```javascript
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
  windowMs: 60 * 1000, // 1 minute
  max: 100 // 100 requests per minute
});

app.use('/api/', limiter);
```

---

## 9. Scalability & Performance

### Load Testing Results

**📎 VISUAL PLACEHOLDER:**
- **Tool to use:** JMeter, Gatling, or Load Impact
- **Location:** `docs/assets/load-test-results.png`
- **Show:** Response time curves, throughput, error rates under load

**Target Performance Metrics:**

| Metric | Target | How Measured |
|--------|--------|--------------|
| Page Load | <2 seconds | Lighthouse audit |
| API Response | <200ms (p95) | APM monitoring |
| Database Query | <100ms | Slow query log |
| Concurrent Users | 500+ | Load test |
| Uptime | 99.9% | Uptime monitoring |

### Caching Strategy

```
Request Flow with Caching:

1. User requests equipment list
2. API checks Redis cache
3. If in cache → Return immediately (< 10ms)
4. If not in cache → Query PostgreSQL (< 100ms)
5. Cache result in Redis for 5 minutes
6. Return to user

Cache Invalidation:
- When equipment is added/modified → Invalidate cache
- When booking is created → Invalidate equipment availability
- TTL (Time To Live) = 5 minutes for safety
```

**Cached Queries:**
- Equipment list (invalidated when equipment changes)
- Equipment availability (invalidated when booking created)
- User profile (invalidated when user updates)
- Admin reports (invalidated hourly)

### Database Optimization

**Query Optimization:**
```sql
-- BEFORE (N+1 query problem)
SELECT * FROM bookings WHERE equipment_id = 1;
-- Then for each booking, query user separately

-- AFTER (Single query with JOIN)
SELECT b.*, u.name, u.email 
FROM bookings b
JOIN users u ON b.user_id = u.id
WHERE b.equipment_id = 1;
```

**Index Strategy:**
```sql
-- Composite indexes for common queries
CREATE INDEX idx_equipment_time ON bookings(equipment_id, start_time);
CREATE INDEX idx_user_status ON bookings(user_id, status);

-- Analysis
EXPLAIN ANALYZE SELECT * FROM bookings WHERE equipment_id = 1;
```

### Horizontal Scaling

```
Load Balancer (Nginx)
    ↓
┌─────────────────────────────┐
│  API Instance 1 (Port 3000) │
│  API Instance 2 (Port 3001) │
│  API Instance 3 (Port 3002) │
└─────────────────────────────┘
    ↓
┌─────────────────────────────┐
│  Shared Database (PostgreSQL)│
│  Shared Cache (Redis)       │
└─────────────────────────────┘
```

**Configuration:**
- Each API instance is stateless
- Sessions stored in Redis (not in-memory)
- Database connection pooling
- Can add/remove instances as needed

---

## 10. Error Handling & Logging

### Error Categories

| Error Type | HTTP Code | Example | User Message |
|-----------|-----------|---------|--------------|
| Validation | 400 | Invalid duration | "Duration must be 1-4 hours" |
| Unauthorized | 401 | Missing token | "Please log in again" |
| Forbidden | 403 | User not admin | "You don't have permission" |
| Not Found | 404 | Equipment doesn't exist | "Equipment not found" |
| Conflict | 409 | Overlapping booking | "Time slot unavailable. Try [alternatives]" |
| Server Error | 500 | Database crash | "System error. Please try again" |

### Logging Strategy

**Log Levels:**
- **ERROR:** System failures, exceptions (alert on-call)
- **WARN:** Unusual behavior, deprecations (review daily)
- **INFO:** User actions (for audit trail)
- **DEBUG:** Development details (only in dev env)

**What to Log:**
```javascript
// Login attempt
logger.info('User login', {
  user_id: user.id,
  timestamp: new Date(),
  ip_address: req.ip
});

// Booking created
logger.info('Booking created', {
  booking_id: booking.id,
  equipment_id: equipment.id,
  user_id: user.id,
  start_time: booking.start_time
});

// Error
logger.error('Database connection failed', {
  error: error.message,
  stack: error.stack,
  timestamp: new Date()
});
```

**Log Storage:**
- Location: `/var/log/myapp.log`
- Rotation: Daily, keep 30 days
- Centralized logging: ELK Stack or CloudWatch

### Monitoring & Alerting

**📎 VISUAL PLACEHOLDER:**
- **Tool to use:** Grafana dashboard
- **Location:** `docs/assets/monitoring-dashboard.png`
- **Metrics to track:**
  - API response times
  - Error rates
  - Database performance
  - Server CPU/memory
  - User count

**Alert Triggers:**
- Error rate > 1% → Page on-call engineer
- Response time > 1 second → Send warning to Slack
- Database down → Critical alert
- Disk space > 80% → Warning

---

## 11. Third-Party Integrations

| Service | Purpose | Integration | API Credentials |
|---------|---------|-----------|-----------------|
| **LDAP** | User authentication | Passive (backend validates) | In system env vars |
| **SendGrid** | Email notifications | REST API, NodeMailer client | API key in env vars |
| **Slack** (Optional) | Admin alerts | Webhook integration | Webhook URL in env vars |
| **Stripe** (Future) | Payment processing | Stripe.js library | API keys in secure vault |

### SendGrid Integration Example

```javascript
const sgMail = require('@sendgrid/mail');
sgMail.setApiKey(process.env.SENDGRID_API_KEY);

async function sendBookingConfirmation(booking, user) {
  const msg = {
    to: user.email,
    from: 'noreply@university.edu',
    subject: `Booking Confirmation: ${booking.equipment.name}`,
    html: `
      <h2>Your booking is confirmed!</h2>
      <p>Equipment: ${booking.equipment.name}</p>
      <p>Date: ${booking.start_time}</p>
      <p>Duration: ${booking.duration_hours} hours</p>
      <p>Booking Code: ${booking.booking_code}</p>
    `
  };
  
  try {
    await sgMail.send(msg);
    logger.info('Confirmation email sent', { booking_id: booking.id });
  } catch (error) {
    logger.error('Email send failed', { error, booking_id: booking.id });
    // Retry mechanism here
  }
}
```

---

## 12. Design Decisions & Rationale

### Decision 1: REST vs GraphQL

**Decision:** Use REST API  
**Alternatives Considered:** GraphQL, gRPC  

**Rationale:**
- REST simpler to understand and implement
- Better for caching with standard HTTP headers
- Team already experienced with REST
- GraphQL not worth complexity for this project scope

**Trade-offs:**
- GraphQL would be more flexible for future clients
- REST requires multiple endpoints for complex queries
- But: Can migrate to GraphQL later if needed

---

### Decision 2: PostgreSQL vs MongoDB

**Decision:** Use PostgreSQL (relational)  
**Alternatives Considered:** MongoDB (NoSQL), MySQL  

**Rationale:**
- Bookings have structured, relational data (users → bookings → equipment)
- ACID transactions important for booking conflict prevention
- PostgreSQL has better JSON support than MySQL
- University standardizes on PostgreSQL

**Trade-offs:**
- MongoDB more flexible for schema changes
- But: Schema is stable, won't change often
- PostgreSQL scales fine for our user count

---

### Decision 3: Session Storage

**Decision:** Use Redis for sessions  
**Alternatives Considered:** In-memory, Database  

**Rationale:**
- In-memory doesn't work with multiple servers
- Database queries would be slow for every request
- Redis: Fast, shared across instances, purpose-built

---

## 13. Assumptions & Constraints

### Technical Assumptions
- ✓ LDAP server is reliable and always available
- ✓ Email service (SendGrid) has 99.9% uptime
- ✓ Network bandwidth sufficient for 500 concurrent users
- ✓ PostgreSQL can handle 1000 queries/second

### Design Constraints
- Cannot use serverless (university requires traditional servers)
- Must use university's Kubernetes cluster (specific version)
- All code reviewed before merge (no direct main pushes)
- Security audit required before go-live

---

## 14. Glossary & References

| Term | Definition |
|------|-----------|
| **ERD** | Entity Relationship Diagram - shows database tables and relationships |
| **API** | Application Programming Interface - interface for frontend to access backend |
| **JWT** | JSON Web Token - token format for stateless authentication |
| **LDAP** | Lightweight Directory Access Protocol - university's user directory |
| **PostgreSQL** | Relational database (SQL) |
| **Redis** | In-memory cache and session store |
| **Express** | Node.js web framework |
| **React** | JavaScript UI library |
| **Nginx** | Web server / reverse proxy |
| **ORM** | Object-Relational Mapping (Sequelize maps DB rows to JS objects) |

---

## Appendix: Related Documents & Assets

### Documents
- **SRS (Requirements):** `docs/SRS.md`
- **Implementation Plan:** `docs/IMPLEMENTATION-PLAN.md`
- **API Specification:** `docs/assets/api-spec.yaml` (OpenAPI/Swagger)

### Visual Assets
- **Architecture Diagram:** `docs/assets/architecture-diagram.png`
- **Database ERD:** `docs/assets/database-erd.png`
- **Wireframes:** `docs/assets/wireframes/` (login, calendar, booking, admin)
- **Component Hierarchy:** `docs/assets/component-hierarchy.png`
- **Deployment Diagram:** `docs/assets/deployment-diagram.png`

### Tools to Create Assets

**📎 Creating Visual Assets:**

1. **Architecture/Flow Diagrams**
   - Tool: draw.io (free), Lucidchart, or Miro
   - Export as PNG (300 DPI for printing)
   - Store in `docs/assets/`

2. **Database ERD**
   - Tool: dbdiagram.io (free, simple)
   - Or: Lucidchart or Draw.io
   - Include all tables, columns, relationships
   - Show cardinality (1:1, 1:N, M:N)

3. **UI Wireframes**
   - Tool: Figma (free tier), Adobe XD, Balsamiq
   - Create one wireframe per main screen
   - Show component layout and flow
   - Include annotations for interactions

4. **API Documentation**
   - Tool: Swagger Editor (swagger.io)
   - Export as `api-spec.yaml` (OpenAPI format)
   - Can be auto-generated from code comments using swagger-autogen

5. **Deployment Diagram**
   - Tool: draw.io or Lucidchart
   - Show servers, databases, load balancer
   - Show data flow between components

---

## Sign-Off

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Tech Lead | [Name] | _________________ | ________ |
| Architect | [Name] | _________________ | ________ |
| DevOps Lead | [Name] | _________________ | ________ |

---

**Version History:**

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | Dec 7, 2024 | [Your Name] | Initial design specification |

