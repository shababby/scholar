# Scholar Platform - Product Requirements Document (PRD)
## Feature Specifications & User Flows

---

## 1. PRODUCT VISION

**Mission Statement:**
Empower Nigerian students to navigate their study-abroad journey with clarity, confidence, and success through a structured, all-in-one platform.

**Success Criteria:**
- Users complete applications 50% faster than traditional methods
- 90% of users report reduced stress and confusion
- 80% free-to-paid conversion within 7 days
- 4.5+ star rating from users

---

## 2. USER PERSONAS

### Primary Persona: Ambitious Student
**Name:** Chioma, 21
**Background:**
- Final year university student (300 level)
- CGPA: 3.8/5.0
- Wants to pursue Master's abroad
- Budget: ₦10-15M total
- Tech-savvy, active on social media
- Overwhelmed by information online

**Goals:**
- Find affordable programs matching her field
- Understand exact steps to apply
- Track all applications in one place
- Connect with students who've succeeded

**Pain Points:**
- Too much scattered information
- Doesn't know where to start
- Afraid of missing deadlines
- Can't afford expensive consultants (₦500K)

### Secondary Persona: Concerned Parent
**Name:** Mr. Okafor, 48
**Background:**
- Business owner
- Sponsoring daughter's education
- Limited knowledge of study abroad process
- Willing to pay for quality service
- Values transparency and progress visibility

**Goals:**
- Ensure daughter applies correctly
- Track progress remotely
- Get value for money
- Avoid scams and unreliable agents

**Pain Points:**
- Can't monitor traditional consultants
- Hidden fees frustrate him
- Needs assurance things are progressing

### Tertiary Persona: Career Switcher
**Name:** Emeka, 29
**Background:**
- Working professional (4 years experience)
- Wants MBA or specialized Master's
- Limited time due to job
- Higher budget but needs efficiency

**Goals:**
- Find programs matching career goals
- Apply without quitting job
- Leverage work experience for scholarships
- Fast, streamlined process

---

## 3. CORE FEATURES

### 3.1 User Authentication & Onboarding

#### Registration & Login
**Requirements:**
- Email + password registration
- Google OAuth (optional)
- Email verification required (OTP)
- Password requirements: 8+ chars, 1 uppercase, 1 number
- "Remember me" option

**User Flow:**
```
Landing Page
↓
Click "Get Started Free"
↓
Enter Email + Password
↓
Receive OTP via email (6 digits, 10 min expiry)
↓
Enter OTP
↓
Account created → Redirect to Onboarding
```

#### Onboarding Flow (Multi-Step)
**Goal:** Collect essential info to personalize experience

**Steps:**
1. **Welcome Screen**
   - "Let's personalize your journey!"
   - Brief value proposition

2. **Profile Basics**
   - Full name
   - Phone number
   - Date of birth
   - Current location (State, Nigeria)

3. **Education Background**
   - Current education level (Secondary, Undergraduate, Graduate, Professional)
   - Field of study
   - Institution name
   - CGPA/GPA (if applicable)

4. **Study Abroad Goals**
   - Degree seeking (Bachelor's, Master's, PhD)
   - Field of interest (dropdown + search)
   - Preferred countries (multi-select: USA, UK, Canada, Germany, etc.)
   - Budget range slider (₦5M - ₦50M+)
   - Target intake (Fall 2025, Spring 2026, etc.)

5. **Test Scores (Optional)**
   - IELTS, TOEFL, GRE, GMAT, SAT
   - "I'll add these later" option

6. **All Set!**
   - "Your personalized dashboard is ready"
   - CTA: "Explore Schools" or "Start My First Application"

**Design Notes:**
- Progress indicator (1 of 6, 2 of 6, etc.)
- "Skip for now" on optional steps
- Ability to edit later in Settings
- Mobile-optimized (large touch targets)

---

### 3.2 School & Program Search

#### Search Interface
**Requirements:**
- Fast, responsive search
- Real-time results as user types
- Filters on sidebar (collapsible on mobile)
- Results paginated (20 per page)
- Save favorite schools

**Filters Available:**
- **Country:** Multi-select checkboxes
- **Degree Level:** Bachelor's, Master's, PhD
- **Field of Study:** Dropdown with categories
- **Tuition Range:** Slider (USD)
- **Scholarships Available:** Toggle
- **Rankings:** QS Top 500, Times Top 500
- **Application Deadline:** Upcoming within 3/6/12 months
- **Acceptance Rate:** Low (<20%), Medium (20-50%), High (>50%)

**Search Algorithm:**
- Full-text search on school name, program name, field
- Weighted by relevance
- Personalized results based on user profile
- "Recommended for you" badge on matches

**School Card (Search Results):**
```
┌────────────────────────────────────────┐
│ [Logo]  University Name                │
│         City, Country                   │
│                                         │
│ 🎓 Program: MSc Computer Science       │
│ 💰 Tuition: $20,000/year               │
│ 📅 Deadline: Dec 15, 2025              │
│ ⭐ QS Ranking: #245                    │
│ 🎯 Match: 85% (badge)                  │
│                                         │
│ [♡ Save]  [View Details]               │
└────────────────────────────────────────┘
```

**Actions:**
- Click card → School detail page
- Heart icon → Save to favorites
- "Compare" checkbox (compare up to 3 schools)

---

### 3.3 School Detail Page

**Layout:**

**Hero Section:**
- School banner image
- Logo overlay
- School name, city, country
- Key stats: Ranking, Acceptance Rate, Tuition Range
- CTA: "Start Application"

**Tabs:**
1. **Overview**
   - About the school
   - Campus life
   - Notable alumni
   - Virtual tour (embed YouTube if available)

2. **Programs** (Filterable list)
   - All programs offered
   - Each program expandable:
     - Duration
     - Tuition
     - Requirements (GPA, tests)
     - Deadlines
     - "Add to Dashboard" button

3. **Admission Requirements**
   - General requirements
   - Document checklist
   - Test score requirements
   - Language proficiency

4. **Scholarships**
   - Available scholarships
   - Eligibility criteria
   - Application process
   - Deadlines

5. **Student Reviews** (Future feature)
   - Reviews from Nigerian students
   - Ratings on academics, life, support

**Key Actions:**
- "Add Program to Dashboard" → Creates application
- "Save School" → Adds to favorites
- "Visit Website" → External link

---

### 3.4 Application Dashboard (Core Feature)

**Purpose:** Central hub for managing all applications

**Dashboard Layout:**

**Top Section: Summary Cards**
```
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  Total Apps  │  │ In Progress  │  │   Submitted  │
│      5       │  │      3       │  │      2       │
└──────────────┘  └──────────────┘  └──────────────┘

┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│   Accepted   │  │   Rejected   │  │Next Deadline │
│      0       │  │      0       │  │  12 Dec 2025 │
└──────────────┘  └──────────────┘  └──────────────┘
```

**Application Timeline View (Default):**
- Kanban-style board with columns:
  - Not Started
  - In Progress
  - Documents Pending
  - Submitted
  - Accepted/Rejected

**Application Card:**
```
┌────────────────────────────────────────┐
│ University of Toronto                   │
│ MSc Data Science                        │
│                                         │
│ 📊 Progress: 65%                        │
│ [█████████░░░░]                         │
│                                         │
│ 📅 Deadline: Jan 15, 2026              │
│ ⏰ 67 days remaining                    │
│                                         │
│ Next: Upload Transcripts                │
│                                         │
│ [View Details]                          │
└────────────────────────────────────────┘
```

**List View (Alternative):**
- Table format with sortable columns
- Quick status updates

**Key Actions:**
- Click card → Application detail page
- "Add New Application" button (prominent)
- Filter by status, country, deadline

---

### 3.5 Application Detail & Journey Map (Premium Feature)

**Purpose:** Step-by-step guidance through application process

**Layout:**

**Header:**
- School logo + name
- Program name
- Overall progress bar
- Application status badge
- Deadline countdown

**Journey Steps (Vertical Timeline):**

Each step shows:
- Step number & title
- Description
- Status (Pending, In Progress, Completed)
- Due date (suggested or hard deadline)
- Action items
- Resources (guides, templates)

**Example Journey Steps:**

1. ✅ **Research & Decision**
   - Review program details
   - Check eligibility
   - Confirm budget
   - _Status: Completed_

2. 🔄 **Test Preparation**
   - Register for IELTS/TOEFL
   - Prepare for test
   - Take test
   - Upload scores
   - _Status: In Progress_
   - _Next action: Upload test scores_

3. ⏸️ **Gather Documents**
   - [ ] Academic transcripts
   - [ ] Degree certificate
   - [ ] CV/Resume
   - [ ] Passport copy
   - [ ] Bank statement
   - _Status: Pending_

4. ⏸️ **Write Application Essays**
   - [ ] Statement of Purpose
   - [ ] Personal Statement
   - [ ] Research Proposal (if PhD)
   - _Templates available (Premium)_

5. ⏸️ **Get Recommendation Letters**
   - Identify 2-3 referees
   - Request letters
   - Upload letters

6. ⏸️ **Complete Application Form**
   - Fill online application
   - Pay application fee
   - Review before submit

7. ⏸️ **Submit Application**
   - Final review
   - Submit
   - Save confirmation

8. ⏸️ **Track Application**
   - Check status regularly
   - Respond to requests

9. ⏸️ **Accept Offer**
   - Review offer letter
   - Accept offer
   - Pay deposit

10. ⏸️ **Visa Application**
    - Gather visa documents
    - Book visa appointment
    - Attend interview
    - Wait for visa

11. ⏸️ **Pre-Departure**
    - Book flights
    - Arrange accommodation
    - Get insurance
    - Pack bags

**Interactive Features:**
- Click step → Expand details
- Mark step as complete → Update progress
- Add notes to each step
- Set custom due dates
- Attach documents to steps

**Sidebar:**
- Quick links to related resources
- Partner referrals (visa consultants, IELTS centers)
- Help chat

---

### 3.6 Document Management

**Purpose:** Centralized storage for all documents

**Document Library:**
- Organized by type (Transcripts, CV, SOP, etc.)
- Upload via drag-drop or file picker
- Max file size: 10MB per file (Free), 50MB (Premium)
- Allowed formats: PDF, DOCX, JPEG, PNG
- Total storage: 100MB (Free), 1GB (Premium)

**Document Card:**
```
┌────────────────────────────────────────┐
│ 📄 Official Transcript                 │
│                                         │
│ Uploaded: Oct 12, 2025                 │
│ Size: 2.4 MB                           │
│ Format: PDF                            │
│                                         │
│ Used in: 3 applications                │
│                                         │
│ [Download] [Delete] [Rename]           │
└────────────────────────────────────────┘
```

**Features:**
- Link documents to specific applications
- Version history (Premium)
- Share documents securely (Premium Plus)
- Auto-remind if documents are expiring (e.g., test scores)

**Templates (Premium):**
- CV templates (3 designs)
- SOP templates by field
- LOR request email templates

---

### 3.7 Partner Network & Referrals

**Purpose:** Connect users to verified service providers

**Partner Categories:**
1. **IELTS/TOEFL Centers**
2. **Visa Consultants**
3. **Document Services** (Translation, Notary, WES)
4. **Travel Agencies**
5. **Accommodation Services**
6. **Financial Services** (Education loans, forex)

**Partner Directory:**
- Filter by category, location, rating
- Partner cards with:
  - Logo
  - Name & description
  - Services offered
  - Contact info
  - User rating (1-5 stars)
  - "Verified" badge
  - "Contact Partner" button

**Contact Partner Flow:**
```
Click "Contact Partner"
↓
Form appears:
- Your name (pre-filled)
- Your email (pre-filled)
- Your phone
- Message
- Service interested in
↓
Submit
↓
Partner receives inquiry
User receives confirmation
↓
Partner contacts user directly
```

**Tracking:**
- We track referrals for future commission model
- User can rate partner after service

---

### 3.8 Subscription & Payments

**Free Tier Limitations:**
- Search up to 5 schools
- View basic journey roadmap (overview only)
- 1 application dashboard (no step details)
- 7-day trial of full features
- No document templates
- Email support (48hr response)

**Free-to-Paid Triggers:**
- After 7 days of signup
- When trying to add 6th school
- When clicking on journey step details
- When trying to upload documents
- Banner at top: "Upgrade to Premium" (dismissible)

**Paywall Modal:**
```
┌────────────────────────────────────────┐
│  🔒 Premium Feature                     │
│                                         │
│  Unlock full journey guidance,          │
│  unlimited schools, and document        │
│  storage for just ₦7,500/month         │
│                                         │
│  [Choose Plan]  [Maybe Later]          │
└────────────────────────────────────────┘
```

**Pricing Page:**
- Side-by-side comparison table
- Toggle: Monthly / Annual (show savings)
- Highlight "Most Popular" (Annual)
- "Choose Plan" button for each tier

**Payment Flow:**
```
Click "Choose Plan"
↓
Confirm selection summary
↓
Redirect to Paystack checkout
↓
User completes payment
↓
Redirect back to app
↓
Verify payment (webhook)
↓
Upgrade account immediately
↓
Show success message + confetti
↓
Redirect to dashboard
```

**Payment Methods (via Paystack):**
- Card (Visa, Mastercard, Verve)
- Bank transfer
- USSD
- Mobile money

**Subscription Management:**
- View current plan
- Upgrade/downgrade
- View transaction history
- Cancel subscription (keeps access till end date)
- Renew subscription

---

### 3.9 Notifications & Reminders

**Notification Types:**

1. **Deadline Reminders:**
   - 30 days before
   - 7 days before
   - 1 day before

2. **Action Reminders:**
   - "You have pending tasks in your application"
   - "Don't forget to complete your profile"

3. **System Notifications:**
   - Payment successful
   - Subscription expiring soon
   - New feature announcements

4. **Scholarship Alerts (Premium):**
   - New scholarships matching profile
   - Scholarship deadlines

**Delivery Channels:**
- In-app notification bell
- Email (user can opt out)
- SMS (future, opt-in only)

**Notification Center:**
- All notifications in one place
- Mark as read/unread
- Delete notifications
- Filter by type

---

### 3.10 Help & Support

**Self-Service Resources:**
1. **Knowledge Base**
   - FAQs
   - How-to guides
   - Video tutorials
   - Search functionality

2. **Resource Library**
   - Country-specific guides
   - Visa guides
   - Scholarship tips
   - Application essay guides

**Support Channels:**
- **Email Support:**
  - Free: 48hr response time
  - Premium: 24hr response
  - Premium Plus: 12hr response

- **Live Chat (Future):**
  - Premium Plus only
  - Business hours (9am - 6pm WAT)

- **Community Forum (Future):**
  - Ask questions
  - Share experiences
  - Connect with other students

**Contact Form:**
- Available to all users
- Categories: Technical, Billing, General
- Attach screenshots

---

## 4. USER JOURNEYS

### Journey 1: New User → First Application

```
1. User discovers platform (Facebook ad)
   ↓
2. Lands on homepage
   - Sees clear value proposition
   - Watches 60-sec explainer video
   - Clicks "Get Started Free"
   ↓
3. Signs up (email + password)
   ↓
4. Verifies email (OTP)
   ↓
5. Completes onboarding (5 mins)
   - Enters profile info
   - Selects study goals
   ↓
6. Lands on dashboard
   - Sees "Recommended Schools" section
   - Clicks "Explore Schools"
   ↓
7. Browses schools with filters
   - Finds 3 interesting programs
   - Saves them
   ↓
8. Views school detail page
   - Reads about program
   - Clicks "Add to Dashboard"
   ↓
9. Application created on dashboard
   - Sees basic journey overview (free tier)
   - Tries to click on step details
   ↓
10. Paywall appears
    - "Upgrade to see full guidance"
    - Reviews pricing
    ↓
11. Converts to Premium Annual (₦75,000)
    - Completes Paystack payment
    ↓
12. Returns to dashboard
    - Full journey steps now visible
    - Downloads CV template
    - Starts working on Step 1
    ↓
13. Over next weeks:
    - Completes steps one by one
    - Uploads documents
    - Contacts IELTS center via platform
    - Submits application
    ↓
14. Success! 🎉
    - Updates status to "Submitted"
    - Shares on social media
    - Refers 2 friends (future referral program)
```

### Journey 2: Free User → Churned → Reactivated

```
1. User signs up, explores for 2 days
   ↓
2. Doesn't convert to paid (overwhelmed)
   ↓
3. Stops using platform
   ↓
4. Day 5: Receives email
   - "Need help getting started?"
   - Link to guide: "How to Apply in 5 Simple Steps"
   ↓
5. Clicks email, reads guide
   ↓
6. Returns to platform
   - Sees clear first step: "Add your first school"
   ↓
7. Adds school, sees preview of journey
   ↓
8. Realizes value, subscribes
```

### Journey 3: Parent Monitoring Child

```
1. Parent creates account (Parent role)
   ↓
2. Adds daughter as sub-account (Family Plan)
   ↓
3. Daughter creates applications
   ↓
4. Parent views dashboard
   - Sees daughter's progress
   - Reviews upcoming deadlines
   - Adds notes/reminders
   ↓
5. Receives weekly email summary
   - "Chioma completed 3 steps this week"
   - "Upcoming: IELTS exam on Nov 20"
   ↓
6. Parent satisfied, renews annually
```

---

## 5. FEATURE PRIORITIZATION (MVP vs Future)

### MVP (Phase 1 - Months 1-3)
**Must-Have for Launch:**
- ✅ User authentication (email/password)
- ✅ Onboarding flow
- ✅ School search with basic filters
- ✅ School detail pages
- ✅ Application dashboard (list/card view)
- ✅ Application journey steps (manual progress)
- ✅ Document upload (basic)
- ✅ Subscription plans & payment (Paystack)
- ✅ Email notifications (deadlines)
- ✅ Basic partner directory
- ✅ Responsive design (mobile-first)

### Phase 2 (Months 4-6)
- ⏱️ Advanced search filters
- ⏱️ School comparison tool
- ⏱️ Document templates
- ⏱️ Auto-save drafts
- ⏱️ Progress analytics
- ⏱️ Enhanced partner profiles with reviews
- ⏱️ Scholarship alerts
- ⏱️ Referral program

### Phase 3 (Months 7-12)
- 🔮 AI-powered school recommendations
- 🔮 Community forum
- 🔮 Live chat support
- 🔮 Student success stories/testimonials
- 🔮 Native mobile apps (iOS/Android)
- 🔮 Integration with university application portals (API)
- 🔮 Calendar integration (Google Calendar)
- 🔮 Team collaboration (for agents/parents)

### Phase 4 (Year 2+)
- 🌟 Video call consultations (marketplace)
- 🌟 Document verification service
- 🌟 Loan application assistance
- 🌟 Post-arrival support (accommodation, etc.)
- 🌟 Alumni network
- 🌟 Job placement assistance

---

## 6. NON-FUNCTIONAL REQUIREMENTS

### Performance
- Page load time: <2s on 3G
- API response time: <500ms (p95)
- Search results: <1s
- Time to interactive: <3s

### Scalability
- Support 10,000 concurrent users
- Handle 100 req/sec initially
- Database: 100K users, 500K applications

### Availability
- 99.5% uptime (MVP acceptable)
- 99.9% uptime (Year 1+)

### Security
- HTTPS everywhere
- OWASP Top 10 compliance
- Data encryption at rest
- GDPR/NDPR compliant

### Usability
- Mobile-first design
- Accessibility: WCAG 2.1 AA
- Support browsers: Chrome, Safari, Firefox, Edge (latest 2 versions)
- Touch-friendly (44px min touch targets)

### Localization
- English (primary language)
- Nigerian context (naira currency, local examples)
- Future: French (for Francophone Africa)

---

## 7. SUCCESS METRICS (KPIs)

### Acquisition
- Monthly signups
- Traffic sources breakdown
- Free signup conversion rate (target: 20%)

### Activation
- % who complete onboarding (target: 80%)
- % who add first school (target: 60%)
- Time to first school search (target: <5 mins)

### Engagement
- Daily/Monthly Active Users
- Average session duration (target: 10+ mins)
- Pages per session (target: 5+)
- Feature adoption rates

### Retention
- Day 7 retention (target: 40%)
- Day 30 retention (target: 25%)
- Monthly churn rate (target: <5%)

### Revenue
- Free-to-paid conversion (target: 10%)
- Average time to conversion (target: 7 days)
- MRR growth rate (target: 20%/month)
- ARPU (target: ₦37,500)
- LTV:CAC ratio (target: 3:1+)

### Referral
- NPS score (target: 50+)
- Viral coefficient (target: 0.5+)
- Social shares

### Product
- Feature usage (which features are used most)
- A/B test results
- Support ticket volume (lower is better)

---

## 8. DESIGN PRINCIPLES

### Core Principles
1. **Clarity Over Cleverness**
   - Simple, obvious UI
   - Clear labels, no jargon
   - Guide users explicitly

2. **Mobile-First**
   - Design for mobile, enhance for desktop
   - Large touch targets
   - Minimize typing

3. **Progressive Disclosure**
   - Show basics first
   - Advanced features hidden until needed
   - Don't overwhelm

4. **Instant Feedback**
   - Loading states
   - Success/error messages
   - Visual progress indicators

5. **Trust & Credibility**
   - Professional design
   - Social proof (testimonials, numbers)
   - Verified badges

### Visual Identity (Suggestions)
- **Colors:**
  - Primary: Deep Blue (trust, education)
  - Accent: Bright Green (progress, success)
  - Warning: Orange (deadlines, alerts)
  - Error: Red
  - Neutral: Grays

- **Typography:**
  - Headings: Inter or DM Sans (modern, clean)
  - Body: System fonts for performance

- **Imagery:**
  - Real photos of Nigerian students
  - Illustrations for empty states
  - Icons: Lucide or Heroicons

---

## 9. ACCESSIBILITY

- Keyboard navigation throughout
- Screen reader compatible
- High contrast mode
- Focus indicators
- Alt text for all images
- Aria labels where needed
- Color not sole indicator of meaning

---

## 10. COMPLIANCE & LEGAL

### Data Privacy
- Privacy policy
- Terms of service
- Cookie consent
- NDPR (Nigeria Data Protection Regulation) compliant
- GDPR compliant (for international users)

### Content
- Disclaimer: "We provide guidance, not guarantees"
- Partner disclaimer: "Third-party services"
- School data accuracy: "Verify with universities"

### Payment
- PCI compliant (via Paystack)
- Clear refund policy
- Subscription terms

---

## 11. ASSUMPTIONS & RISKS

### Assumptions
1. Users have basic English proficiency
2. Users have internet access (at least 2G)
3. Users have email access
4. Users can make online payments
5. School data is publicly available

### Risks & Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| Low free-to-paid conversion | High | Strong onboarding, clear value demo |
| School data accuracy issues | Medium | Disclaimer, regular updates, user reports |
| Payment failures (Paystack down) | High | Backup processor (Flutterwave) |
| Competition from free alternatives | Medium | Focus on convenience & time-saving |
| Seasonal demand fluctuations | Medium | Diversify intake cycles, add other services |
| Regulatory changes | Low | Monitor NDPR, adapt quickly |

---

## 12. OPEN QUESTIONS (To Validate)

1. **Pricing:**
   - Is ₦75K/year affordable for target market?
   - Would monthly at ₦10K convert better?
   - Should we offer pay-per-application model?

2. **Features:**
   - Do users want community features (forum)?
   - Is AI matching worth the investment in v1?
   - Should we offer 1-on-1 coaching as part of subscription?

3. **Marketing:**
   - Which Facebook groups are most active?
   - Do students trust online platforms vs. agents?
   - What objections prevent signup?

4. **Partners:**
   - Are partners willing to pay commissions?
   - What commission percentage is fair?

**Validation Method:** User interviews with 20-30 prospects

---

**Prepared:** November 2025
**Version:** 1.0
**Status:** Ready for Validation & Development
