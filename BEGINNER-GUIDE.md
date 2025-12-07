---

# **SDLC Template: Beginner's Step-by-Step Guide**

**You're here because you have a software idea and want to build it the RIGHT way.**

This guide walks you through every step from idea to deployed software, using the Universal SDLC Template.

---

## **What is SDLC?**

SDLC = Software Development Life Cycle. It's a proven process that ensures:
- ✅ You build what users actually need (not guessing)
- ✅ Your code is organized and maintainable
- ✅ Bugs are caught early
- ✅ You can deploy without breaking things
- ✅ Your software keeps improving

---

## **The 6 Phases (in order)**

```
Phase 1: Requirements
    ↓
Phase 2: Design
    ↓
Phase 3: Implementation (Coding)
    ↓
Phase 4: Testing
    ↓
Phase 5: Deployment
    ↓
Phase 6: Maintenance
    ↓
Phase 1 again (for improvements)
```

Each phase has **clear deliverables** (things you produce) and **clear checkpoints** (things you verify).

---

## **Phase 1: Requirements (1-2 weeks)**

### Goal
Answer: "What problem are we solving?" and "How will we know it works?"

### Your First Task: Fill Out `requirements.md`

Create a file called `docs/requirements.md` in your project folder:

```markdown
# Project Requirements

## Problem Statement
[Describe the problem in 1-3 sentences]

## Functional Requirements (Must-Have Features)
- Feature 1
- Feature 2
- Feature 3

## Non-Functional Requirements (How it should perform)
- Response time: < 2 seconds
- Uptime: 99.9%
- Security: OAuth login

## Stakeholders & Users
- [Who will use this?]
- [Who benefits?]

## Constraints
- Platform: Windows & Linux
- Budget: $5,000
- Timeline: 3 months

## Success Criteria
- 90% user satisfaction
- < 5% error rate
- Zero security breaches
```

### How to Do This
1. Think about your idea
2. Ask "why" at least 3 times
3. Talk to potential users
4. Write everything down
5. Get someone to review it (your friend, mentor, etc)

### Example (Equipment Booking System)

**Problem:** "Lab equipment is hard to book. People double-book or it sits idle."

**Features:**
- Users can search and book equipment
- System prevents double-booking
- Admins can override bookings
- Email notifications

**Success:** 90% reduction in scheduling conflicts

### Checklist Before Moving to Phase 2
- [ ] Problem statement is clear
- [ ] At least 5 functional requirements listed
- [ ] At least 3 non-functional requirements listed
- [ ] Stakeholders identified
- [ ] Success criteria defined
- [ ] Someone reviewed it and approved

---

## **Phase 2: Design (1-3 weeks)**

### Goal
Answer: "How will we build it?"

### Your Task: Create `design.md` with Diagrams

Create `docs/design.md`:

```markdown
# System Design

## Architecture (Draw this!)
```
[Simple drawing showing:
  User App ← → REST API ← → Database
         ↓
    Notification Service
]
```

## Components
1. Frontend App (Web/Mobile)
2. Backend API (Python/Node)
3. Database (PostgreSQL/MongoDB)
4. Notification Service (Email)

## Database Tables
- Users (id, email, password)
- Equipment (id, name, available)
- Bookings (id, user_id, equipment_id, time_start, time_end)

## API Endpoints
- POST /bookings → Create booking
- GET /bookings → List bookings
- DELETE /bookings/{id} → Cancel booking

## Technology Stack
- Backend: Python + Django
- Frontend: React
- Database: PostgreSQL
- Hosting: AWS
```

### How to Make Diagrams
1. Use **draw.io** (free, online: draw.io)
2. Use **Figma** (free plan available)
3. Or draw on paper and take a photo!

### Example Diagram
```
┌─────────────────────────────────────┐
│   User's Web Browser                │
│   (Booking Calendar)                │
└──────────────┬──────────────────────┘
               │ HTTP Requests
               ▼
┌─────────────────────────────────────┐
│   Backend API Server (Python)       │
│   - Check conflicts                 │
│   - Create bookings                 │
│   - Validate users                  │
└──────────────┬──────────────────────┘
               │ SQL Queries
               ▼
┌─────────────────────────────────────┐
│   Database (PostgreSQL)             │
│   - Users table                     │
│   - Equipment table                 │
│   - Bookings table                  │
└─────────────────────────────────────┘
```

### Checklist Before Moving to Phase 3
- [ ] Architecture diagram created
- [ ] All components listed
- [ ] Database schema drafted
- [ ] API endpoints defined
- [ ] Technology stack decided
- [ ] Design reviewed by someone

---

## **Phase 3: Implementation (4-12 weeks)**

### Goal
Answer: "Let's write the code!"

### Step 1: Set Up Your Project Folder

Use the folder structure from `PROJECT-STRUCTURE.md`:

```bash
mkdir my-project
cd my-project
mkdir -p src tests docs deployments
git init
```

### Step 2: Create Basic Files

In `README.md`:
```markdown
# Equipment Booking System

A system for booking lab equipment without conflicts.

## Setup
1. Clone this repo
2. Install dependencies: `pip install -r requirements.txt`
3. Run tests: `pytest tests/`
4. Start server: `python src/main.py`

## API Endpoints
- POST /bookings
- GET /bookings
```

In `requirements.txt`:
```
django==4.0
psycopg2-binary==2.9.3
pytest==7.0.0
```

### Step 3: Write Code in `src/`

Start with the simplest piece. Example in `src/booking.py`:

```python
class Booking:
    def __init__(self, user_id, equipment_id, start_time, end_time):
        self.user_id = user_id
        self.equipment_id = equipment_id
        self.start_time = start_time
        self.end_time = end_time
    
    def has_conflict(self, other_booking):
        """Check if this booking conflicts with another"""
        return (self.start_time < other_booking.end_time and 
                self.end_time > other_booking.start_time)
```

### Step 4: Write Tests in `tests/`

In `tests/test_booking.py`:

```python
from src.booking import Booking

def test_no_conflict():
    """Two non-overlapping bookings should have no conflict"""
    booking1 = Booking(1, 1, "09:00", "10:00")
    booking2 = Booking(2, 1, "10:30", "11:30")
    assert not booking1.has_conflict(booking2)

def test_conflict():
    """Overlapping bookings should conflict"""
    booking1 = Booking(1, 1, "09:00", "10:00")
    booking2 = Booking(2, 1, "09:30", "10:30")
    assert booking1.has_conflict(booking2)
```

Run tests:
```bash
pytest tests/
```

### Step 5: Commit Your Code

```bash
git add .
git commit -m "Implement booking conflict detection"
```

### Checklist Before Moving to Phase 4
- [ ] Code written and tested locally
- [ ] Tests passing
- [ ] Code follows style guide
- [ ] README updated
- [ ] Committed to Git
- [ ] 80%+ test coverage

---

## **Phase 4: Testing (2-4 weeks)**

### Goal
Answer: "Does it actually work?"

### Your Task: Run All Tests

```bash
# Unit tests (test individual functions)
pytest tests/unit/ -v

# Coverage report
pytest --cov=src tests/

# Integration tests (test features together)
pytest tests/integration/ -v
```

### What to Test
1. **Happy path:** Normal user actions work
2. **Edge cases:** Weird inputs don't break it
3. **Error cases:** Wrong inputs show helpful errors
4. **Performance:** Booking creation < 2 seconds

### Testing Checklist
- [ ] Unit tests written (≥80% coverage)
- [ ] Integration tests written
- [ ] All tests passing
- [ ] No console errors
- [ ] Performance acceptable
- [ ] Showed to a user (does it do what they want?)

### If You Find Bugs

Create a file `BUGS.md`:

```markdown
## Bug #1: Double-booking on 9am slot
- Found during: integration testing
- Steps: Try to book equipment from 9:00-10:00 twice
- Status: Fixed in commit abc123
- Retested: ✅ Passing

## Bug #2: Email notification never arrives
- Found during: system testing
- Steps: Create booking, wait 5 minutes
- Status: Need to investigate
```

---

## **Phase 5: Deployment (1-2 weeks)**

### Goal
Answer: "Let's put it online so users can actually use it!"

### Step 1: Choose Where to Deploy

**For Beginners, choose ONE:**
- **Heroku** (easiest, free tier)
- **Replit** (super easy, free)
- **AWS Free Tier** (more control)
- **DigitalOcean** ($5/month)

### Step 2: Deploy to Heroku (Example)

1. Install Heroku CLI
2. Create `Procfile` in root folder:
```
web: python src/main.py
```

3. Deploy:
```bash
heroku login
heroku create my-booking-app
git push heroku main
```

4. Your app is live at: `https://my-booking-app.herokuapp.com`

### Step 3: Verify It Works

Visit your app's URL and test:
- [ ] Can you log in?
- [ ] Can you create a booking?
- [ ] Does it store the data?
- [ ] Are there any errors?

### Create Release Notes

Create `RELEASE_NOTES.md`:

```markdown
## v1.0.0 - December 2024

### 🎉 Initial Release

**Features:**
- Users can book equipment
- System prevents double-booking
- Email notifications

**Known Issues:**
- Notifications take up to 5 minutes
- Mobile UI could be better

**Next Version (v1.1.0):**
- Recurring bookings
- Better mobile experience
```

### Deployment Checklist
- [ ] Code deployed to production
- [ ] Site is accessible online
- [ ] All features working
- [ ] No console errors
- [ ] Release notes written
- [ ] Users notified

---

## **Phase 6: Maintenance (Ongoing)**

### Goal
Answer: "Keep it working and improving"

### Week 1-2: Monitor

```bash
# Check logs for errors
heroku logs --tail

# Monitor if it's running
curl https://my-booking-app.herokuapp.com/health

# Get user feedback
"Did the system work as expected?"
"What would make it better?"
```

### Week 3+: Improvements

Listen to users:
- "I want recurring bookings"
- "The email came too late"
- "Mobile view is broken"

Plan v1.1.0:
- [ ] Add recurring bookings (highest priority)
- [ ] Faster email notifications
- [ ] Fix mobile UI

Create issues for each improvement, then repeat Phases 1-5 for the new features.

### Maintenance Checklist
- [ ] Monitor logs daily
- [ ] Respond to user feedback
- [ ] Fix critical bugs quickly
- [ ] Plan improvements for next version
- [ ] Keep README updated

---

## **Your Complete Timeline**

```
Week 1-2:  Phase 1 (Requirements)
Week 3-4:  Phase 2 (Design)
Week 5-10: Phase 3-4 (Code + Test)
Week 11:   Phase 5 (Deploy)
Week 12+:  Phase 6 (Maintain)
```

**Total: ~12 weeks from idea to live software**

---

## **Common Beginner Mistakes to Avoid**

❌ **Mistake 1:** Start coding without requirements
→ **Fix:** Do Phase 1 first. It takes 1 week and saves 10 weeks later.

❌ **Mistake 2:** Skip testing
→ **Fix:** Write tests as you code. It's faster than debugging later.

❌ **Mistake 3:** Deploy without a plan
→ **Fix:** Test everything first. Have a rollback plan.

❌ **Mistake 4:** Ignore user feedback
→ **Fix:** Show your software to users early and often.

❌ **Mistake 5:** Forget to document
→ **Fix:** Document as you go. Future-you will thank present-you.

---

## **Resources You Have**

1. **SDLC-MASTER.md** - Full SDLC guide with all phases
2. **PROJECT-STRUCTURE.md** - Folder organization for any project
3. **PROJECT-BOARD.csv** - Template for GitHub issues & project board
4. **.github/ISSUE_TEMPLATE/** - Templates for each phase
5. **docs/** - Documentation placeholder

---

## **Ready? Let's Go!**

### Right Now:

1. [ ] Read the problem statement
2. [ ] Open `docs/requirements.md`
3. [ ] Write your problem statement
4. [ ] List your features
5. [ ] Define success criteria
6. [ ] Get feedback from a friend

### Next Week:

7. [ ] Create `docs/design.md`
8. [ ] Draw your architecture
9. [ ] List your tech stack
10. [ ] Design your database

### Week 3:

11. [ ] Set up your project folder
12. [ ] Create first code file
13. [ ] Write first test
14. [ ] Make it green (passing)

**That's it! You're on your way.**

---

## **Questions?**

Refer to:
- **"How do I organize my code?"** → See PROJECT-STRUCTURE.md
- **"What should I build next?"** → See PROJECT-BOARD.csv
- **"What's the full SDLC process?"** → See SDLC-MASTER.md
- **"How do I create GitHub issues?"** → See .github/ISSUE_TEMPLATE/

---

**Good luck! You've got this.** 🚀

---

**Last Updated:** December 2025
