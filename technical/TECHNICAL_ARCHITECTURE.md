# Scholar Platform - Technical Architecture
## System Design & Infrastructure

---

## 1. SYSTEM OVERVIEW

### Architecture Type
**Modern Three-Tier SaaS Architecture**
- **Presentation Layer:** Progressive Web App (PWA)
- **Application Layer:** RESTful API + Background Services
- **Data Layer:** PostgreSQL + Redis + Object Storage

### Design Principles
1. **Mobile-First:** 70%+ of Nigerian users access via mobile
2. **Offline-Capable:** PWA with service workers for poor connectivity
3. **Scalable:** Handle growth from 100 to 10,000+ users
4. **Cost-Effective:** Optimize for low operational costs in early stages
5. **Fast:** Sub-2-second page loads even on 3G
6. **Secure:** Protect user data and payment information

---

## 2. HIGH-LEVEL ARCHITECTURE

```
┌─────────────────────────────────────────────────────────────┐
│                         USERS                                │
│         (Web Browser, Mobile Browser, PWA)                   │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│                    CDN (Cloudflare)                          │
│              (Static Assets, Caching, DDoS)                  │
└──────────────────────┬──────────────────────────────────────┘
                       │
        ┌──────────────┴──────────────┐
        │                             │
        ▼                             ▼
┌───────────────┐            ┌────────────────┐
│   Frontend    │            │   API Server   │
│   (React)     │◄──────────►│   (Node.js)    │
│   Vercel/     │   REST     │   Railway/     │
│   Netlify     │            │   Render       │
└───────────────┘            └────────┬───────┘
                                      │
                    ┌─────────────────┼─────────────────┐
                    │                 │                 │
                    ▼                 ▼                 ▼
            ┌──────────────┐  ┌─────────────┐  ┌──────────────┐
            │  PostgreSQL  │  │    Redis    │  │   S3/R2      │
            │  (Database)  │  │   (Cache)   │  │  (Storage)   │
            │  Supabase/   │  │  Upstash    │  │ Cloudflare   │
            │  Railway     │  │             │  │      R2      │
            └──────────────┘  └─────────────┘  └──────────────┘
                    │
                    ▼
            ┌──────────────┐
            │  Background  │
            │   Workers    │
            │ (Cron Jobs)  │
            └──────────────┘
```

---

## 3. TECHNOLOGY STACK

### Frontend
**Framework:** React 18+ with TypeScript
- **Why:** Large ecosystem, developer availability, performance
- **Alternatives considered:** Vue (smaller community), Svelte (less mature)

**UI Framework:** Tailwind CSS + shadcn/ui
- **Why:** Fast development, customizable, modern
- **Mobile:** Responsive design + PWA capabilities

**State Management:** Zustand or Redux Toolkit
- **Why:** Simple, performant, less boilerplate than Redux alone

**Forms:** React Hook Form + Zod
- **Why:** Performance, TypeScript support, validation

**Routing:** React Router v6
**Data Fetching:** TanStack Query (React Query)
**Charts/Viz:** Recharts or Chart.js

### Backend
**Runtime:** Node.js 20 LTS with TypeScript
- **Why:** JavaScript everywhere, large ecosystem, async I/O

**Framework:** Express.js or Fastify
- **Why:** Battle-tested, middleware ecosystem
- **Fastify** if we need extra performance

**API Style:** RESTful JSON APIs
- **GraphQL:** Consider for v2 if needed

**Authentication:**
- JWT tokens (access + refresh)
- Passport.js or Clerk for auth middleware
- 2FA via email OTP (SMS later)

**Payment Processing:**
- Paystack (primary - Nigerian market leader)
- Flutterwave (backup)

**Email Service:**
- Resend or SendGrid
- Transactional emails (OTP, notifications, receipts)

**Background Jobs:**
- BullMQ (Redis-based queue)
- Cron jobs for reminders, notifications

### Database
**Primary Database:** PostgreSQL 15+
- **Why:** ACID compliance, JSON support, full-text search, reliable
- **Tables:** Users, Subscriptions, Schools, Applications, Documents, etc.

**Caching:** Redis 7+
- **Why:** Fast, pub/sub, session storage
- **Use cases:** API response cache, session storage, rate limiting

**File Storage:** Cloudflare R2 or AWS S3
- **Why:** Document uploads (CV, transcripts, SOP)
- **R2 advantage:** No egress fees

**Search Engine:** PostgreSQL Full-Text Search (initially)
- **Future:** Elasticsearch or Typesense if search becomes complex

### Infrastructure & DevOps

**Hosting Options:**

Option 1 (Budget-Friendly):
- Frontend: Vercel (free tier → $20/mo)
- Backend: Railway ($5-20/mo) or Render
- Database: Supabase (free tier → $25/mo)
- Redis: Upstash (free tier → $10/mo)
- Storage: Cloudflare R2 ($0.015/GB)
- **Total: ~$60-80/month initially**

Option 2 (More Control):
- Everything on AWS: EC2 + RDS + S3 + ElastiCache
- **Total: ~$150-300/month**

**Recommended:** Start with Option 1, migrate to Option 2 at scale

**CI/CD:**
- GitHub Actions (free for public repos, $0.008/min for private)
- Automated tests + deployment on push to main

**Monitoring:**
- Sentry (error tracking)
- Vercel Analytics or Plausible (privacy-friendly analytics)
- UptimeRobot (uptime monitoring - free)

**Domain & DNS:**
- Namecheap or Cloudflare Registrar
- Cloudflare DNS (free, fast)

---

## 4. DATA MODEL

### Core Entities

#### Users
```typescript
User {
  id: UUID
  email: string (unique)
  password_hash: string
  full_name: string
  phone: string?
  created_at: timestamp
  updated_at: timestamp
  email_verified: boolean
  role: enum (student, parent, admin)
  subscription_status: enum (free, active, expired, cancelled)
  subscription_tier: enum (free, monthly, annual, family)
  subscription_end_date: timestamp?
  onboarding_completed: boolean
}
```

#### User Profiles
```typescript
StudentProfile {
  id: UUID
  user_id: UUID (FK)
  date_of_birth: date
  country: string (default: Nigeria)
  state: string
  current_education_level: enum
  field_of_interest: string[]
  target_countries: string[]
  budget_range: string
  preferred_intake: string (e.g., Fall 2026)
  cgpa: decimal?
  test_scores: JSON {ielts, toefl, gmat, gre, sat}
  work_experience_years: int?
  created_at: timestamp
  updated_at: timestamp
}
```

#### Schools
```typescript
School {
  id: UUID
  name: string
  country: string
  city: string
  website: string
  logo_url: string
  ranking_qs: int?
  ranking_times: int?
  acceptance_rate: decimal?
  tuition_range_usd: JSON {min, max}
  scholarships_available: boolean
  programs: Program[] (relation)
  created_at: timestamp
  updated_at: timestamp
}
```

#### Programs
```typescript
Program {
  id: UUID
  school_id: UUID (FK)
  name: string
  degree_level: enum (bachelors, masters, phd)
  field: string
  duration_years: decimal
  tuition_usd: decimal?
  application_fee_usd: decimal?
  deadlines: JSON[] [{intake, deadline}]
  requirements: JSON {
    min_gpa,
    tests_required: [],
    documents: []
  }
  scholarship_opportunities: JSON[]
  created_at: timestamp
}
```

#### Applications
```typescript
Application {
  id: UUID
  user_id: UUID (FK)
  program_id: UUID (FK)
  status: enum (
    not_started,
    in_progress,
    submitted,
    accepted,
    rejected,
    deferred
  )
  target_intake: string
  deadline: date
  progress_percentage: int
  milestones: Milestone[] (relation)
  notes: text
  created_at: timestamp
  updated_at: timestamp
}
```

#### Milestones (Journey Steps)
```typescript
Milestone {
  id: UUID
  application_id: UUID (FK)
  title: string
  description: text
  order: int
  status: enum (pending, in_progress, completed, skipped)
  due_date: date?
  completed_at: timestamp?
  documents_required: string[]
  created_at: timestamp
}
```

#### Documents
```typescript
Document {
  id: UUID
  user_id: UUID (FK)
  application_id: UUID? (FK)
  type: enum (
    transcript,
    cv,
    sop,
    lor,
    passport,
    test_score,
    certificate,
    other
  )
  title: string
  file_url: string
  file_size_bytes: int
  mime_type: string
  uploaded_at: timestamp
  expires_at: timestamp? (for signed URLs)
}
```

#### Partners (Service Providers)
```typescript
Partner {
  id: UUID
  name: string
  category: enum (
    ielts_center,
    visa_consultant,
    travel_agency,
    accommodation,
    document_service
  )
  description: text
  contact_email: string
  contact_phone: string
  website: string?
  logo_url: string?
  rating: decimal (1-5)
  verified: boolean
  created_at: timestamp
}
```

#### Subscriptions
```typescript
Subscription {
  id: UUID
  user_id: UUID (FK)
  tier: enum (monthly, annual, family)
  status: enum (active, expired, cancelled, pending)
  amount_paid: decimal
  currency: string (NGN)
  payment_reference: string
  start_date: timestamp
  end_date: timestamp
  auto_renew: boolean
  created_at: timestamp
}
```

#### Payment Transactions
```typescript
Transaction {
  id: UUID
  user_id: UUID (FK)
  subscription_id: UUID? (FK)
  amount: decimal
  currency: string
  payment_method: enum (paystack, flutterwave, transfer)
  payment_reference: string (unique)
  status: enum (pending, successful, failed, refunded)
  metadata: JSON
  created_at: timestamp
}
```

---

## 5. API DESIGN

### Authentication Endpoints
```
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/logout
POST   /api/auth/refresh-token
POST   /api/auth/verify-email
POST   /api/auth/forgot-password
POST   /api/auth/reset-password
```

### User Endpoints
```
GET    /api/users/me
PUT    /api/users/me
GET    /api/users/me/profile
PUT    /api/users/me/profile
DELETE /api/users/me
```

### School & Program Endpoints
```
GET    /api/schools?country=&field=&page=&limit=
GET    /api/schools/:id
GET    /api/schools/:id/programs
GET    /api/programs/:id
POST   /api/schools/search (advanced filters)
GET    /api/schools/:id/similar (recommendations)
```

### Application Endpoints
```
GET    /api/applications
POST   /api/applications
GET    /api/applications/:id
PUT    /api/applications/:id
DELETE /api/applications/:id
GET    /api/applications/:id/milestones
PUT    /api/applications/:id/milestones/:milestoneId
POST   /api/applications/:id/notes
```

### Document Endpoints
```
GET    /api/documents
POST   /api/documents/upload (multipart)
GET    /api/documents/:id
DELETE /api/documents/:id
GET    /api/documents/:id/download (signed URL)
```

### Partner Endpoints
```
GET    /api/partners?category=&verified=
GET    /api/partners/:id
POST   /api/partners/:id/contact (send inquiry)
```

### Subscription Endpoints
```
GET    /api/subscriptions/plans
POST   /api/subscriptions/create
GET    /api/subscriptions/current
POST   /api/subscriptions/cancel
POST   /api/subscriptions/renew
GET    /api/subscriptions/transactions
```

### Payment Endpoints
```
POST   /api/payments/initialize
POST   /api/payments/verify
POST   /api/webhooks/paystack (webhook)
POST   /api/webhooks/flutterwave (webhook)
```

### Dashboard Endpoints
```
GET    /api/dashboard/summary
GET    /api/dashboard/timeline
GET    /api/dashboard/upcoming-deadlines
GET    /api/dashboard/recommendations
```

---

## 6. SECURITY ARCHITECTURE

### Authentication & Authorization
1. **JWT-based authentication**
   - Access token (15 min expiry)
   - Refresh token (7 days expiry)
   - HttpOnly cookies for tokens

2. **Password Security**
   - Bcrypt hashing (12 rounds)
   - Password strength requirements
   - Rate limiting on login attempts

3. **Email Verification**
   - Required before full access
   - OTP-based (6 digits, 10 min expiry)

4. **Role-Based Access Control (RBAC)**
   - Student: Own data only
   - Admin: Full access
   - Partner: Partner profile only

### Data Protection
1. **Encryption at Rest**
   - Database encryption (managed by provider)
   - File encryption in S3/R2

2. **Encryption in Transit**
   - HTTPS/TLS 1.3 everywhere
   - Certificate from Let's Encrypt

3. **PII Protection**
   - Minimal data collection
   - GDPR/NDPR compliance
   - Data retention policies

### API Security
1. **Rate Limiting**
   - Per IP: 100 req/min (general)
   - Per user: 1000 req/hour
   - Auth endpoints: 5 req/min

2. **Input Validation**
   - Zod schemas on all inputs
   - Sanitization of user inputs
   - File upload restrictions (size, type)

3. **CORS**
   - Whitelist frontend domains only

4. **Headers**
   - Helmet.js for security headers
   - CSP, XSS protection

### Payment Security
1. **PCI Compliance**
   - Never store card details
   - Use Paystack/Flutterwave SDKs
   - Webhook signature verification

2. **Transaction Logging**
   - Immutable audit trail
   - Fraud detection alerts

---

## 7. PERFORMANCE OPTIMIZATION

### Frontend
1. **Code Splitting**
   - Route-based chunks
   - Lazy loading for heavy components

2. **Image Optimization**
   - WebP format
   - Responsive images
   - Lazy loading

3. **Caching**
   - Service Worker caching
   - LocalStorage for user preferences
   - React Query for server state

4. **Bundle Size**
   - Target: <300KB initial JS
   - Tree shaking
   - Remove unused dependencies

### Backend
1. **Database Optimization**
   - Proper indexing (email, user_id, etc.)
   - Query optimization (explain analyze)
   - Connection pooling

2. **Caching Strategy**
   - Redis for:
     - API responses (5-15 min TTL)
     - School/program data (24 hr TTL)
     - User sessions
   - Cache invalidation on updates

3. **Pagination**
   - Cursor-based for feeds
   - Offset-based for search results
   - Default: 20 items/page

4. **Background Jobs**
   - Email sending (async)
   - Notification delivery
   - Data aggregation

### Infrastructure
1. **CDN**
   - Cloudflare for static assets
   - Edge caching
   - DDoS protection

2. **Database Scaling**
   - Read replicas (when needed)
   - Vertical scaling first
   - Horizontal if required

---

## 8. MONITORING & OBSERVABILITY

### Application Monitoring
1. **Error Tracking:** Sentry
   - Frontend errors
   - Backend exceptions
   - Performance issues

2. **Logging:**
   - Structured JSON logs
   - Winston or Pino
   - Log levels: debug, info, warn, error

3. **Metrics:**
   - API response times
   - Database query times
   - Cache hit rates
   - Active users (real-time)

### Business Metrics
1. **Analytics:**
   - Plausible or Vercel Analytics
   - Privacy-friendly
   - No cookies required

2. **Custom Events:**
   - Signup conversions
   - Free → Paid conversions
   - Feature usage
   - Search patterns

### Alerting
1. **Critical Alerts:**
   - Server down
   - Database connection errors
   - Payment failures

2. **Warning Alerts:**
   - High error rates
   - Slow response times
   - Low disk space

3. **Channels:**
   - Email (immediate)
   - Slack (for team)

---

## 9. DEVELOPMENT WORKFLOW

### Version Control
- **Git Flow:**
  - `main` - production
  - `staging` - pre-production testing
  - `feature/*` - feature branches
  - `hotfix/*` - urgent fixes

### Environments
1. **Local:** Developer machines
2. **Staging:** Preview deployments (Vercel preview)
3. **Production:** Live app

### Testing Strategy
1. **Unit Tests:**
   - Jest + React Testing Library
   - Target: 70% coverage

2. **Integration Tests:**
   - API endpoint testing
   - Supertest

3. **E2E Tests:**
   - Playwright or Cypress
   - Critical user journeys

4. **Manual QA:**
   - Pre-release checklist
   - Cross-browser testing

### Deployment
1. **CI/CD Pipeline:**
   ```
   Push to GitHub
   ↓
   Run Tests
   ↓
   Build (if tests pass)
   ↓
   Deploy to Staging (auto)
   ↓
   Manual Approval
   ↓
   Deploy to Production
   ```

2. **Rollback Strategy:**
   - Git revert + redeploy
   - Keep 3 previous versions

---

## 10. SCALABILITY PLAN

### Phase 1: MVP (0-500 users)
- Single server
- Shared database
- Basic caching
- **Cost:** ~$80/month

### Phase 2: Growth (500-2,000 users)
- Separate API servers
- Redis cache
- CDN for assets
- **Cost:** ~$200/month

### Phase 3: Scale (2,000-10,000 users)
- Load balancer
- Database read replicas
- Background job workers
- **Cost:** ~$500/month

### Phase 4: Enterprise (10,000+ users)
- Multi-region deployment
- Advanced caching
- Microservices (if needed)
- **Cost:** ~$1,500+/month

---

## 11. TECHNICAL DEBT MANAGEMENT

### Best Practices
1. **Code Reviews:** All PRs require review
2. **Documentation:** JSDoc for functions, README for modules
3. **Refactoring Sprints:** 1 day per month
4. **Dependency Updates:** Monthly security patches

### Quality Gates
1. **No Deploy If:**
   - Tests failing
   - TypeScript errors
   - Critical security vulnerabilities (Snyk)

---

## 12. DISASTER RECOVERY

### Backup Strategy
1. **Database:**
   - Daily automated backups
   - 30-day retention
   - Point-in-time recovery

2. **Files:**
   - S3/R2 versioning enabled
   - Cross-region replication (later)

3. **Code:**
   - Git history (immutable)
   - GitHub as source of truth

### Recovery Plan
1. **RTO (Recovery Time Objective):** 4 hours
2. **RPO (Recovery Point Objective):** 24 hours
3. **Runbooks:** Documented procedures for common issues

---

## 13. FUTURE CONSIDERATIONS

### Year 2+ Enhancements
1. **Mobile Apps:** React Native (iOS + Android)
2. **AI Matching:** ML model for school recommendations
3. **Real-time Chat:** Support chat (Socket.io or Pusher)
4. **Internationalization:** Multi-language support
5. **Advanced Analytics:** Predictive insights for users
6. **API for Partners:** Expose API to partner services
7. **Blockchain Certificates:** Verified achievement NFTs (optional)

---

**Prepared:** November 2025
**Version:** 1.0
**Status:** Ready for Implementation
