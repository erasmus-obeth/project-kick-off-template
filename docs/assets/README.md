# Assets Folder Structure & Guidelines
## Equipment Booking System - Documentation Assets

This folder contains all visual assets, diagrams, and supplementary materials for the project documentation.

---

## Folder Organization

```
docs/assets/
├── README.md                          (This file)
├── architecture/                      (System architecture diagrams)
├── diagrams/                          (Database ERD, flow diagrams)
├── mockups/                           (UI wireframes and mockups)
├── screenshots/                       (Application screenshots)
├── api-specs/                         (API documentation and specs)
└── reports/                           (Generated reports)
```

---

## Subfolder Descriptions & Guidelines

### 📐 `architecture/` - System Architecture Diagrams

**Purpose:** High-level architecture diagrams showing system components and data flow

**Files to Create:**
```
architecture/
├── system-architecture.png            (3-tier architecture: UI, API, DB)
├── deployment-architecture.png        (Production environment)
├── component-interactions.png         (Service interactions)
└── data-flow-diagram.png             (User to backend flow)
```

**Tools to Use:**
- **draw.io** (Free, no account needed): https://draw.io
- **Lucidchart** (Paid, free tier available)
- **Miro** (Collaborative whiteboarding)
- **ASCII art** (For simple diagrams in documentation)

**Creating Architecture Diagram:**
1. Go to https://draw.io
2. Create new diagram
3. Use shapes: rectangles for services, cylinders for databases, arrows for flow
4. Label clearly: Frontend, API Gateway, Backend Services, Database, Cache
5. Show external integrations: LDAP, Email Service, etc.
6. Export as PNG (300 DPI for quality)
7. Save as `docs/assets/architecture/system-architecture.png`

**Example Flow:**
```
Client (React)
    ↓
API Gateway (Nginx)
    ↓ (Routes requests)
├── Auth Service
├── Booking Service
├── Equipment Service
└── User Service
    ↓
Database (PostgreSQL)
Cache (Redis)
External APIs (LDAP, SendGrid)
```

---

### 📊 `diagrams/` - Technical Diagrams

**Purpose:** Detailed technical diagrams for design documentation

**Files to Create:**
```
diagrams/
├── database-erd.png                   (Entity Relationship Diagram)
├── module-dependencies.png            (Service dependencies)
├── component-hierarchy.png            (React component tree)
├── deployment-flow.png                (Blue-green deployment)
└── monitoring-architecture.png        (Monitoring stack)
```

**Database ERD (Most Important):**

Tool: **dbdiagram.io** (Excellent for database diagrams)

1. Go to https://dbdiagram.io
2. Define tables with columns
3. Set primary/foreign keys
4. Show cardinality (1:1, 1:N)
5. Export as PNG
6. Save as `docs/assets/diagrams/database-erd.png`

**Example ERD Content:**
```
users (1) ──→ (N) bookings (N) ←── (1) equipment

users {
  id UUID [pk]
  ldap_id VARCHAR
  email VARCHAR
  role VARCHAR
}

equipment {
  id UUID [pk]
  name VARCHAR
  location VARCHAR
}

bookings {
  id UUID [pk]
  user_id UUID [fk]
  equipment_id UUID [fk]
  start_time TIMESTAMP
  duration_hours INT
}
```

---

### 🎨 `mockups/` - UI Wireframes & Mockups

**Purpose:** User interface mockups and wireframes

**Files to Create:**
```
mockups/
├── login-page.png
├── calendar-view.png
├── booking-form.png
├── admin-dashboard.png
├── mobile-responsive.png
└── component-library.png
```

**Tools to Use:**
- **Figma** (Free tier, professional design tool): https://figma.com
- **Adobe XD** (Free limited version)
- **Balsamiq** (Wireframing tool, $89/year)
- **draw.io** (Free, can create mockups)

**Creating UI Mockup (Figma):**
1. Sign up at https://figma.com
2. Create new file
3. Use Figma UI kit or create custom components
4. Design each page:
   - Login page: Input fields, button, logo
   - Calendar: Equipment selector, date, time slots
   - Booking form: Equipment details, time, confirmation
   - Admin dashboard: Tables, charts, filters
5. Export pages as PNG
6. Save to `docs/assets/mockups/`

**Wireframe Quality Levels:**
- **Lo-Fi (Fast):** Simple boxes and text, used early in design
- **Mid-Fi (Medium):** Basic styling, realistic layout
- **Hi-Fi (Final):** Visual design, colors, typography, interactions

---

### 📸 `screenshots/` - Application Screenshots

**Purpose:** Real application screenshots for documentation

**Files to Create:**
```
screenshots/
├── login-successful.png
├── equipment-calendar.png
├── booking-confirmation.png
├── admin-reports.png
├── mobile-view-portrait.png
└── mobile-view-landscape.png
```

**Guidelines:**
- Take screenshots at 1920x1080 (desktop) or actual mobile resolution
- Mask sensitive data (emails, usernames) with rectangles
- Use tools to annotate (arrows, circles, highlights)
- Include both success and error states
- Document application version in file names

**Tools:**
- **Windows/Mac:** Built-in screenshot tools (Shift+Cmd+3 on Mac)
- **Annotation:** Skitch, Annotation Ninja, or draw.io
- **Video to Screenshots:** Use Peek (Mac) or ScreenToGif (Windows)

---

### 📝 `api-specs/` - API Documentation

**Purpose:** Detailed API specifications and examples

**Files to Create:**
```
api-specs/
├── api-spec.yaml                      (OpenAPI/Swagger specification)
├── api-spec.json                      (JSON version)
├── endpoint-examples.md                (cURL examples)
├── error-codes.md                      (Error reference)
└── rate-limits.md                      (Rate limiting guide)
```

**Creating OpenAPI Spec:**

1. Go to https://editor.swagger.io
2. Define specification:
```yaml
openapi: 3.0.0
info:
  title: Equipment Booking API
  version: 1.0.0
servers:
  - url: https://api.booking.university.edu
paths:
  /api/equipment:
    get:
      summary: Get all equipment
      parameters:
        - name: type
          in: query
          schema:
            type: string
      responses:
        '200':
          description: Equipment list
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Equipment'
components:
  schemas:
    Equipment:
      type: object
      properties:
        id:
          type: string
        name:
          type: string
```

3. View in Swagger UI: http://editor.swagger.io
4. Export as YAML and JSON
5. Save to `docs/assets/api-specs/`

---

### 📊 `reports/` - Generated Reports

**Purpose:** Performance, coverage, and analysis reports

**Files to Create:**
```
reports/
├── test-coverage-report.html          (Jest coverage report)
├── load-test-results.json             (JMeter results)
├── security-scan-results.html         (OWASP ZAP report)
├── performance-baseline.csv           (Performance metrics)
└── deployment-log.txt                 (Deployment history)
```

**Test Coverage Report:**
Generated automatically by Jest:
```bash
npm test -- --coverage --coverage-reporters=html
# Creates: coverage/lcov-report/index.html
# Copy to: docs/assets/reports/test-coverage.html
```

**Load Test Results:**
Using JMeter or Artillery:
```bash
jmeter -n -t test.jmx -l results.csv -j jmeter.log
# Generates CSV, then create HTML report
```

---

## File Naming Conventions

**Format:** `descriptor-type-version.extension`

**Examples:**
- `system-architecture-v1.png` (versioned)
- `database-erd.png` (database diagram)
- `login-page-mockup.png` (mockup)
- `api-spec-v1.2.yaml` (API spec)

**Guidelines:**
- Use lowercase with hyphens (not underscores)
- Include version if updated frequently
- Be descriptive: `booking-workflow.png` (not `diagram1.png`)
- Include format suffix: `PNG`, `SVG`, `PDF`

---

## Creating & Updating Assets

### Step-by-Step: Create System Architecture Diagram

```
1. Decide Tool
   └─ Use: draw.io (free, simple)

2. Open Editor
   └─ Go to https://draw.io
   └─ Click "Create New Diagram"

3. Set Canvas Size
   └─ File → Export Settings
   └─ Size: 1920x1080 (good for documentation)

4. Create Structure
   └─ Add shapes:
      ├─ Rectangle (Services)
      ├─ Cylinder (Database)
      ├─ Cloud (External services)
      └─ Arrows (Data flow)

5. Add Labels
   └─ Label each component clearly
   └─ Use standard naming
   └─ Show ports/protocols where relevant

6. Style Consistently
   └─ Use consistent colors:
      ├─ Blue for services
      ├─ Green for data stores
      ├─ Purple for external services
   └─ Font: Arial 12pt minimum

7. Export
   └─ File → Export As → PNG
   └─ Resolution: 300 DPI (print quality)
   └─ Transparent background: OFF

8. Save
   └─ Location: docs/assets/architecture/
   └─ Filename: system-architecture.png
```

### Step-by-Step: Create Database ERD

```
1. Go to dbdiagram.io
2. Create new diagram
3. Define tables in DSL:

   Table users {
     id UUID [pk]
     ldap_id VARCHAR(100) [unique]
     email VARCHAR(255) [unique]
     role VARCHAR(50)
   }

   Table equipment {
     id UUID [pk]
     name VARCHAR(255)
     equipment_type VARCHAR(100)
   }

   Table bookings {
     id UUID [pk]
     user_id UUID [fk]
     equipment_id UUID [fk]
     start_time TIMESTAMP
   }

   Ref: bookings.user_id > users.id
   Ref: bookings.equipment_id > equipment.id

4. Export as PNG
5. Save to docs/assets/diagrams/database-erd.png
```

---

## Integration with Documentation

### Referencing Assets in Markdown

**Standard Format:**
```markdown
### System Architecture

![System Architecture](../assets/architecture/system-architecture.png)

*Figure 1: Three-tier architecture with API, services, and database*
```

**With Links:**
```markdown
[View full diagram](../assets/architecture/system-architecture.png)
```

**HTML Alternative:**
```html
<figure>
  <img src="../assets/architecture/system-architecture.png" 
       alt="System Architecture" 
       width="800">
  <figcaption>Figure 1: System Architecture Diagram</figcaption>
</figure>
```

### Example: SDS Document Reference

In `docs/SDS.md`:
```markdown
## 2. System Architecture

### High-Level Architecture Diagram

![System Architecture](../assets/architecture/system-architecture.png)

This diagram shows the three-tier architecture...
```

---

## Tools Comparison Table

| Tool | Cost | Best For | Learning Curve |
|------|------|----------|-----------------|
| **draw.io** | Free | Architecture, flow diagrams | ⭐ Easy |
| **dbdiagram.io** | Free | Database ERD | ⭐ Easy |
| **Figma** | Free (limited) | UI mockups, component design | ⭐⭐ Medium |
| **Lucidchart** | $89+/year | Professional diagrams | ⭐⭐ Medium |
| **Swagger Editor** | Free | API specifications | ⭐⭐ Medium |
| **Balsamiq** | $89/year | Lo-fi wireframes | ⭐ Easy |
| **Miro** | Free (limited) | Collaborative whiteboarding | ⭐⭐ Medium |

---

## Quality Standards

### Image Quality Requirements

| Asset Type | Minimum Resolution | Format | Color Profile |
|-----------|---|---|---|
| Diagrams | 1920x1080 | PNG | RGB |
| Screenshots | 1920x1080 | PNG | RGB |
| Mockups | 1920x1080 | PNG/SVG | RGB |
| API Spec | N/A | YAML/JSON | N/A |

### Accessibility

**Screenshots:**
- [ ] Include alt text in markdown
- [ ] Mask sensitive data
- [ ] Use sufficient contrast
- [ ] Caption all images

**Diagrams:**
- [ ] Use color + text labels (not color alone)
- [ ] Make lines thick enough (2px minimum)
- [ ] Use readable fonts (Arial, Helvetica)
- [ ] Include legend if needed

---

## Maintenance Schedule

### Monthly Asset Review

- [ ] Check all links in documentation
- [ ] Update outdated diagrams
- [ ] Archive old versions
- [ ] Verify all images display correctly
- [ ] Update version numbers as needed

### When to Update Assets

- **After architecture changes:** Update architecture diagrams immediately
- **After database schema changes:** Update ERD within 1 day
- **After UI redesign:** Update mockups immediately
- **After API changes:** Update API spec within 4 hours
- **Monthly:** Screenshots of current application state

---

## Common Issues & Solutions

**Issue 1: Image not displaying in GitHub**
```
Solution: Use relative paths
❌ Wrong: /docs/assets/diagram.png
✓ Right: ../assets/diagram.png
```

**Issue 2: Diagram looks pixelated**
```
Solution: Export at higher DPI
- Set export DPI to 300
- Use SVG format if possible
- Ensure dimensions are sufficient
```

**Issue 3: File size too large**
```
Solution: Compress images
- Use TinyPNG or similar tool
- Save as PNG (not PDF)
- Crop to necessary area only
```

---

## Tools Setup Guide

### draw.io Setup (Recommended)

1. **No account needed** - Go to https://draw.io
2. **Create diagram** - Click "Create New Diagram"
3. **Add shapes** - Drag from left panel
4. **Export** - File → Export As → PNG
5. **Save locally** - Download to docs/assets/

### Figma Setup

1. **Sign up** - Create free account at https://figma.com
2. **Create file** - New design file
3. **Design UI** - Use built-in components
4. **Share** - Get shareable link for team
5. **Export** - Right-click → Export → PNG

### dbdiagram.io Setup

1. **No account needed** - Go to https://dbdiagram.io
2. **Create database** - Paste SQL or use GUI
3. **Design schema** - Add tables and relationships
4. **Export** - Menu → Export → PNG
5. **Save locally** - Download file

---

## Best Practices

✓ **Do:**
- Keep assets organized by type
- Version important diagrams
- Update diagrams when architecture changes
- Use consistent styling across diagrams
- Include descriptive file names
- Reference assets in documentation
- Export at high quality (300 DPI)

❌ **Don't:**
- Mix diagram types in same folder
- Use generic names (diagram1.png)
- Store huge/uncompressed images
- Forget alt text in markdown
- Create screenshots with sensitive data visible
- Store old versions in main assets folder

---

## Quick Reference

**Create a new asset:**
```
1. Choose tool (draw.io for diagrams, Figma for UI)
2. Design/create the asset
3. Export as PNG (300 DPI if image)
4. Save to appropriate subfolder
5. Update documentation with reference
6. Commit to Git with descriptive message
```

**Update existing asset:**
```
1. Open asset in original tool (if available)
2. Make changes
3. Increment version number (if applicable)
4. Export and save
5. Replace old file or save as new version
6. Update documentation links
7. Commit with "Updated: [asset name]"
```

---

## Support & Questions

For questions about:
- **Diagrams:** See section "Tools Comparison"
- **Creating mockups:** See "Step-by-Step" guides above
- **File organization:** See "Folder Organization"
- **Documentation:** See "Integration with Documentation"

Last Updated: December 7, 2024

