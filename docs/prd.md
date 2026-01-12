# BMAD Parking Product Requirements Document (PRD)

**Version:** v1.0  
**Date:** January 12, 2026  
**Author:** Felix  
**Status:** In Development

---

## 1. Goals and Background Context

### Goals
- Enable drivers to discover real-time parking availability and transparent pricing from a mobile app
- Guarantee parking spot reservations before drivers arrive at facilities
- Eliminate wasted search time by providing hyper-local, map-based parking discovery
- Establish sustainable B2C (driver) and B2B (facility) revenue model via transparent $1.50 booking fee
- Build initial facilities network (5-10 parking facilities in MVP) to validate market demand

### Background Context
In high-density residential areas, drivers spend hours searching for parking across fragmented sources—generic maps, facility websites, or manual driving. Google Maps doesn't show real-time availability or pricing. Existing booking platforms (ParkWhiz, SpotHero) lack hyperlocal focus and real-time capabilities. Parking facilities themselves lack modern inventory and pricing management tools. BMAD Parking bridges this gap by delivering a purpose-built mobile app paired with a facility desktop app—solving driver frustration while creating a new revenue channel for parking operators.

### Change Log
| Date | Version | Description | Author |
|------|---------|-------------|--------|
| Jan 12, 2026 | v1.0 | Initial PRD creation from Project Brief | Felix |

---

## 2. Requirements

### Functional Requirements

#### User & Vehicle Registration & Locking

**FR1:** Customers must register with: email (mandatory), phone number (optional), and at least one vehicle profile  
**FR2:** Vehicle registration includes: make, model, color, license plate number  
**FR3:** Facility owners must register with: email (mandatory), personal phone (mandatory), parking facility phone (mandatory)  
**FR4:** Users can have multiple vehicle profiles; one vehicle can have multiple registered users (family/shared vehicle)  
**FR5:** When a user initiates a booking, that user is locked from making additional bookings (one active booking per user at a time)  
**FR6:** When a vehicle is included in a reservation, that vehicle is locked from being booked by other users  
**FR7:** Other family members with registered accounts can book remaining vehicles while one vehicle is reserved  
**FR8:** Locking is released automatically when reservation expires, is cancelled, or booking is completed  

#### Driver Mobile App - Booking & Reservation

**FR9:** Display real-time map showing nearby parking facilities with available spot counts (default 5km search radius, user-adjustable)  
**FR10:** Show facility pricing (hourly rate, daily rate) on map and detail view  
**FR11:** Allow drivers to reserve a parking spot with a single tap  
**FR12:** All parking reservations have a fixed 30-minute timer (global standard, not facility-configurable)  
**FR13:** Display real-time countdown timer showing minutes remaining on active reservation  
**FR14:** Drivers can cancel reservations only if 15 minutes or more remain on timer  
**FR15:** Cancellation attempts with <15 minutes remaining are rejected with message "Booking locked"  
**FR16:** No-show is triggered when: 30-min timer expires AND facility owner does not confirm driver arrival  
**FR17:** System prevents user from having more than one active booking simultaneously  
**FR18:** Prevent duplicate/concurrent bookings by same user via rate limiting and validation  
**FR19:** Display reservation confirmation with spot details, facility address, and price breakdown ($[Facility Price] + $1.50 App Fee = $[Total])  
**FR20:** Enable turn-by-turn navigation to booked facility using native maps integration  
**FR21:** Send push notifications for spot availability alerts and reservation reminders (5 mins before expiry)  

#### Driver Mobile App - Payment & Settlement

**FR22:** Facility operator collects payment from drivers at parking lot exit (not app-processed)  
**FR23:** Drivers see transparent fee breakdown at booking confirmation  

#### Facility Desktop App - Booking & Operations

**FR24:** Display real-time inventory of available parking spots  
**FR25:** Show active reservations dashboard with driver ID, vehicle plate, and countdown timer  
**FR26:** Enable staff to confirm driver arrivals (triggers charge logging in system)  
**FR27:** Enable staff to confirm driver departures (releases spot and triggers payment collection)  
**FR28:** Support manual override/cancellation of reservations if needed (with reason logging)  

#### Facility Desktop App - Pricing & Revenue

**FR29:** Allow facility operators to set hourly/daily pricing rates for their facility  
**FR30:** Display revenue dashboard tracking total bookings, confirmed arrivals, and collected fees  

#### Payment & Monthly Settlement

**FR31:** Facility operator collects payment from drivers at parking lot exit  
**FR32:** System generates monthly charge email 15 days in advance to facility owner  
**FR33:** Charge email includes transaction table with: booking ID, driver identifier, timestamp, amount, arrival confirmation status  
**FR34:** Charges are only applied to ledger after facility owner confirms arrival (prevents systemic errors from unconfirmed no-shows)  
**FR35:** Facility owner can dispute/adjust charges within reconciliation email review period (before day 30)  
**FR36:** Monthly settlement finalizes on day 30-31; disputes after day 60 require support escalation  

#### Communication

**FR37:** In-app text-based communication form available on mobile app for driver issues  
**FR38:** In-app text-based communication form available on desktop app for facility operator issues  
**FR39:** Communication submission triggers automated email notification to support team  
**FR40:** Support responds within same business day or next business day (during working hours)  
**FR41:** If proof/documentation needed, dedicated support employee sends personal email directly to user/owner  
**FR42:** Communication categorization: payment issue, booking issue, technical issue, other  

#### Data & Security

**FR43:** All user registration data encrypted at rest and in transit  
**FR44:** Booking data required for reconciliation retained until monthly settlement + 30 days (audit trail)  
**FR45:** Data required only for booking duration (location traces, temporary session data) deleted 7 days after booking completion  
**FR46:** Data required for monthly charging (transaction records) deleted after settlement + 30-day dispute window  
**FR47:** User can request deletion of their account and associated data (GDPR compliance)  
**FR48:** System implements EU data protection regulations (GDPR review required during development)  
**FR49:** Support users with GDPR data access requests within 30 days  
**FR50:** Maintain clear audit logs of data access and deletion for compliance verification  

#### MVP Scope

**FR51:** Core MVP features: map view, booking, cancellation, payment tracking, facility dashboard, communication form  
**FR52:** Phase 2+ features (out of MVP scope): loyalty programs, dynamic pricing, subscriptions, advanced analytics, repeat no-show policies  

---

### Non-Functional Requirements

**Performance**
- **NFR1:** Mobile app map loads in <2 seconds on 4G connections
- **NFR2:** Spot availability syncs within 5 seconds across all clients
- **NFR3:** Booking confirmation processed within 3 seconds
- **NFR4:** Monthly settlement email generated and sent within 1 hour of scheduled time

**Scalability & Reliability**
- **NFR5:** System supports 1000+ concurrent users in MVP phase
- **NFR6:** 99.5% uptime SLA (max 3.6 hours downtime/month)
- **NFR7:** Monthly settlement process must achieve <1% discrepancy tolerance between app records and owner submissions

**Platform & Compatibility**
- **NFR8:** iOS 14+ support on mobile app
- **NFR9:** Android 11+ support on mobile app
- **NFR10:** Desktop app works on Windows 10+ and macOS 10.15+

**Security & Compliance**
- **NFR11:** All payment/user data encrypted at rest (AES-256) and in transit (TLS 1.2+)
- **NFR12:** GDPR compliance: data retention per FR44-46, user deletion rights (FR47), consent tracking
- **NFR13:** User data retention: booking history auto-deleted after 90 days (user preference configurable)
- **NFR14:** Location data deleted immediately after booking completion (no geolocation persistence)
- **NFR15:** PCI-DSS compliance for any future in-app payment processing (currently out-of-scope for MVP)
- **NFR16:** Support response within working hours: same day or next business day
- **NFR17:** User search radius default 5km, user-adjustable without restrictions
- **NFR18:** WCAG 2.1 Level AA accessibility for mobile and desktop interfaces

**Data & Audit**
- **NFR19:** Maintain encrypted audit logs of all user actions, admin overrides, and data deletions for 12 months
- **NFR20:** Monthly settlement email must be generated with 100% accurate transaction matching

---

## 3. Technical Assumptions & Architecture

### Technology Stack

#### Backend
- **Framework:** ASP.NET Core Web API (.NET 8+)
- **Language:** C#
- **ORM:** Entity Framework Core
- **Real-Time Communication:** SignalR (WebSockets with fallback to Server-Sent Events and Long Polling)
- **Testing Framework:** xUnit with Moq and FluentAssertions
- **API Style:** RESTful with JSON payloads

#### Database
- **Primary:** PostgreSQL 14+
- **Purpose:** 
  - Relational model for booking, facility, user, and settlement data
  - ACID transactions for payment settlement accuracy (critical for <1% discrepancy requirement)
  - JSONB support for flexible metadata storage
  - PostGIS extension for geolocation queries (nearby facilities within 5km)

#### Mobile Application
- **Framework:** React Native (with Expo or bare workflow)
- **Language:** JavaScript/TypeScript
- **State Management:** Redux or Context API
- **Maps Integration:** React Native Maps (Google Maps SDK)
- **Push Notifications:** Firebase Cloud Messaging (FCM) for Android, APNs for iOS
- **Payment UI:** Stripe SDK (for future in-app payments; MVP uses facility collection)

#### Desktop Application (Facility Operators)
- **Framework:** React with TypeScript
- **Hosting:** Web-based (no installation required)
- **Charts/Dashboards:** Recharts or Victory (revenue, bookings visualization)
- **Real-Time Updates:** SignalR client library (same real-time sync as mobile)

#### Hosting & Infrastructure
- **MVP Hosting:** Heroku (PostgreSQL add-on, auto-scaling, simple deployment)
- **Migration Path:** AWS EC2 + RDS if costs exceed $500/month or capacity demands increase
- **Container:** Docker for standardized deployment and local development
- **CI/CD:** GitHub Actions (automated testing, deployment on main branch)
- **Email Service:** SendGrid or AWS SES (monthly settlement emails, support notifications)

#### Real-Time Sync Architecture
- **Protocol:** SignalR over WebSockets
- **Frequency:** Spot availability syncs every 5 seconds (NFR2)
- **Connection Pool:** Support 1000+ concurrent WebSocket connections
- **Fallback:** Automatic fallback to Server-Sent Events if WebSockets unavailable
- **Data Flow:**
  1. Facility operator confirms/cancels booking → Desktop app notifies backend via REST API
  2. Backend updates spot availability in PostgreSQL
  3. SignalR broadcast to all connected mobile clients in that facility's search radius
  4. Mobile app receives update, re-renders map in <5 seconds

#### Security & Authentication
- **Authentication:** JWT tokens (issued on login, valid for 24 hours)
- **Authorization:** Role-based access control (Customer, FacilityOperator, Admin)
- **Password Hashing:** PBKDF2 with SHA-256 (via ASP.NET Core Identity)
- **HTTPS:** All traffic encrypted (TLS 1.2+)
- **Data Encryption:** User passwords hashed; payment/phone data encrypted at rest (AES-256)
- **OAuth Integration:** Google Sign-In (optional login method for customers)

#### Logging & Monitoring
- **Logging:** Serilog with structured logging (JSON format)
- **Log Destinations:** 
  - File system for local development
  - CloudWatch or Splunk for production
- **Monitoring Metrics:**
  - API response times
  - Booking success rate
  - Settlement reconciliation accuracy
  - WebSocket connection count
  - Database query performance
- **Alerting:** PagerDuty or similar (alert on >1% settlement discrepancy, >99.5% uptime violations)

---

### Architecture Decisions & Rationale

**Detailed architectural guidance** is provided in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md). Key decisions include:

**Backend Architecture:**
- **Pattern:** Vertical Slice Architecture (feature-oriented, self-contained)
- **Domain Model:** Lightweight Domain-Driven Design (business logic in entities)
- **Data Access:** Entity Framework Core + Repository Pattern + Unit of Work
- **Use Cases:** MediatR CQRS (command/query separation for personal practice)
- **Validation:** FluentValidation + Domain Validation
- **Real-Time:** SignalR with Groups
- **API Response:** Standardized Envelope format
- **Logging:** Serilog with structured logs
- **Authorization:** Policy-based access control

**Why ASP.NET Core?**
- Strong type safety reduces bugs in complex booking/settlement logic
- Entity Framework Core provides robust transaction management (critical for financial accuracy)
- SignalR offers native real-time capabilities (replaces separate WebSocket library)
- Mature ecosystem with excellent tooling (.NET CLI, Visual Studio)

**Why PostgreSQL?**
- ACID compliance ensures settlement data integrity (non-negotiable for payment reconciliation)
- JSONB flexibility for facility-specific configurations (pricing rules, contact info)
- PostGIS extension enables efficient geospatial queries (nearby facilities)
- Open-source, no licensing costs at scale

**Why React Native + Web React (not MAUI)?**
- Faster MVP development (React community larger than MAUI in 2026)
- Code reuse between mobile and desktop (shared API calls, models)
- MAUI still evolving; React is battle-tested for production apps
- Allows separate frontend team from .NET backend team

**Why Monorepo?**
- Shared domain models and validation logic across mobile, desktop, backend
- Unified CI/CD pipeline (test all changes together)
- Easy to coordinate cross-team changes (booking model changes affect all apps)
- Can be split into polyrepo later if teams grow

**Why SignalR?**
- Native to ASP.NET Core (no separate library)
- Automatic fallback to Server-Sent Events / Long Polling if WebSockets unavailable
- Built-in security (JWT validation per connection)
- Scales to 1000+ concurrent users with proper configuration

**Why Heroku → AWS Path?**
- Heroku: Faster MVP deployment, no infrastructure management, auto-scaling
- AWS: Better long-term cost, full control, better for high-frequency transactions
- Breakeven: ~500 concurrent users or $500+ monthly cost → migrate to AWS

**Reference:** See [ARCHITECTURE.md](docs/ARCHITECTURE.md) for folder structure, DDD examples, repository patterns, MediatR command handlers, and implementation checklist.

---

### Out-of-Scope (Phase 2+)

- **Microservices:** Keep monolithic structure for MVP; split into booking/facility/settlement services post-launch
- **Advanced Caching:** Redis for session/cache layer (add if performance issues detected)
- **GraphQL:** REST API sufficient for MVP; GraphQL adds complexity without clear benefit yet
- **Kubernetes:** Not needed for MVP scale; consider post-Series A if infrastructure becomes bottleneck
- **Mobile App Distribution:** Will use TestFlight (iOS) and Google Play Internal Testing for MVP; production app store releases in Phase 2

---

## 4. User Interface Design Goals

### Driver Mobile App - UX Vision

**Primary User Goal:** Find and book a parking spot in <2 minutes with maximum confidence

**Overall Experience:**
The driver opens BMAD Parking and immediately sees a real-time map of nearby parking facilities with available spot counts and pricing. One tap reveals facility details. Another tap confirms the booking—no account creation friction on first use (guest checkout). A clear countdown timer shows when the reservation expires, with easy navigation to the facility and a straightforward cancellation option if plans change. Once parked, the driver confirms arrival, then pays the facility at exit. History is kept for future reference and dispute resolution.

**Key Interaction Paradigms:**
- **Tap-to-Book Simplicity:** Minimize taps to booking (map → facility → confirm = 3 taps max)
- **Always-Visible Timer:** Countdown never hidden; prominent position on active reservation screen
- **Optimistic Feedback:** Confirm booking instantly; sync happens in background
- **Offline Graceful Degradation:** Show cached facility list if network drops; retry booking when online

**Core Screens and Views:**
1. **Map Screen** - Nearby facilities on map, spot count overlay, pricing label
2. **Facility Detail Screen** - Full address, phone number, available spots, hourly/daily rates, review/rating, photos
3. **Booking Confirmation Screen** - Selected facility, spot details, price breakdown ($[Facility] + $1.50), 30-min timer starts, Cancel/Confirm buttons
4. **Active Reservation Screen** - Facility name, address, countdown timer (prominent), "Navigate" button, "Cancel" button, arrival confirmation prompt
5. **Booking History Screen** - Past bookings, dates, facilities, status (completed, cancelled, no-show), dispute link
6. **Settings Screen** - Profile (name, email, phone), vehicle list (edit/add), search radius, notifications, support form
7. **In-App Support Form** - Text input, category selector (booking issue, payment, technical), submit

**Accessibility**
- WCAG 2.1 Level AA compliance (color contrast, keyboard navigation, screen reader support)
- Large tap targets (minimum 48x48dp for buttons)
- Clear visual hierarchy (status indicators, color coding)

**Target Platforms**
- iOS 14+ (iPhone, no iPad required for MVP)
- Android 11+ (phones, tablet support in Phase 2)

**Branding**
- Create new visual identity during design phase (logo, color palette, typography)
- Modern, clean aesthetic (trust, simplicity, reliability)
- Color coding for status: Green (available), Yellow (reserved), Red (full/error)

---

### Facility Desktop App - UX Vision

**Primary User Goal:** Manage parking inventory and confirm driver arrivals/departures in real-time (2-3 minutes per transaction)

**Overall Experience:**
The facility operator logs into a web-based dashboard showing all active reservations with countdown timers. When a driver arrives, staff searches for the reservation (by license plate or booking ID) and clicks "Confirm Arrival"—this triggers a charge entry in the system. When the driver leaves, staff confirms departure, releasing the spot. A revenue summary shows today's bookings and collected fees. Simple settings allow pricing adjustments and staff account management.

**Key Interaction Paradigms:**
- **Real-Time Visibility:** Active reservation list updates instantly (via SignalR) as drivers confirm arrivals/departures
- **Fast Search:** Search by license plate, booking ID, or driver name (autocomplete)
- **Color-Coded Status:** Green (confirmed arrival), Yellow (reserved/awaiting arrival), Red (overdue/no-show alert)
- **Confirmation Feedback:** Visual confirmation on each action (green checkmark, status change)

**Core Screens and Views:**
1. **Dashboard Screen** - Summary: active reservations count, arrivals today, departures today, revenue today
2. **Active Reservations Screen** - Table/list: Booking ID, Driver ID, Vehicle Plate, Reserved Time, Countdown Timer, Status (Reserved/Arrived), Action Buttons
3. **Reservation Detail Modal** - Full booking info, driver contact, vehicle details, arrival/departure buttons, manual override option
4. **Revenue Dashboard** - Today's bookings, confirmed arrivals, total collected fees, pending monthly settlement
5. **Settings Screen** - Facility info (name, address, phone), staff accounts (add/edit), pricing (hourly/daily rates)
6. **In-App Support Form** - Text input, category selector (payment issue, booking issue, technical), submit

**Accessibility**
- WCAG 2.1 Level AA compliance (for non-technical facility staff)
- Keyboard navigation (no mouse required)
- High contrast (for booths with bright sunlight)

**Target Platforms**
- Web-responsive design (works on desktop, tablet, mobile browsers)
- Chrome, Firefox, Safari supported
- No native app installation required (web-based)

**Branding**
- Match driver mobile app visual identity (consistent brand)
- Professional, utilitarian design (business tool focus)
- Clear status indicators and alerts (operator needs quick decision-making)

---

## 5. Epic List

Based on your MVP requirements, here are the logically sequenced epics that will deliver BMAD Parking's core functionality:

### Epic 1: Foundation & Core Infrastructure
**Goal:** Establish project setup, user authentication, facility management, and basic app shells so both driver and facility operator have functional platforms to build upon. Deliver initial health check and basic driver home screen.

**Scope:**
- Project structure and CI/CD pipeline
- User registration (customers, facility owners)
- JWT-based authentication and authorization
- Email verification
- PostgreSQL database schema (users, vehicles, facilities, bookings, transactions)
- SignalR real-time communication setup
- Basic map view (displays facilities, real data from database)
- Basic facility dashboard (shows facility info)
- Support communication infrastructure (form submissions → email)

---

### Epic 2: Booking & Reservation Core
**Goal:** Enable drivers to discover, book, and manage parking spot reservations with a 30-minute timer and cancellation logic. Enable facility operators to manage reservation status and confirm arrivals.

**Scope:**
- Complete booking workflow (reserve, confirm, cancel)
- Booking timer logic (30-minute countdown, auto-release)
- Cancellation window (only allow within 15+ minutes remaining)
- Spot availability real-time sync (WebSocket updates every 5 seconds)
- Active reservation screen (timer, navigate, cancel)
- Booking confirmation screen (price display, terms)
- Facility operator: Arrival confirmation workflow
- Facility operator: Departure confirmation workflow
- Manual override/cancellation (with audit logging)

---

### Epic 3: Settlement & Monthly Reconciliation
**Goal:** Implement the confirmation-based charging workflow where facility operators confirm arrivals/departures, and the system generates monthly reconciliation emails for settlement accuracy.

**Scope:**
- Monthly settlement email generation (15 days in advance)
- Transaction ledger tracking (pending → confirmed → settled)
- Charge logging based on arrival confirmation (not booking)
- Facility owner dispute/adjustment workflow
- Settlement finalization (day 30-31)
- Data retention and cleanup (7-60 days based on purpose)
- Reconciliation accuracy validation (<1% discrepancy)
- Support dispute escalation

---

### Epic 4: Revenue Insights & Facility Management
**Goal:** Provide facility operators with visibility into bookings, revenue, and pricing control. Allow pricing adjustments and basic analytics.

**Scope:**
- Facility dashboard (active reservations, today's revenue, pending settlement)
- Revenue tracking (bookings, confirmed arrivals, collected fees)
- Pricing management (set/adjust hourly/daily rates)
- Facility settings (edit facility info, staff accounts)
- Monthly revenue report (ready for settlement email)
- Basic analytics (bookings per day, fill rate trends)

---

### Epic 5: Geolocation & Smart Search
**Goal:** Provide drivers with accurate, fast facility discovery using maps and geolocation. Implement search radius and facility filtering.

**Scope:**
- Driver geolocation tracking (with user consent)
- Facility search by radius (default 5km, user-adjustable)
- Facility filtering (by availability, price, rating)
- Map clustering (group nearby facilities at zoom levels)
- Turn-by-turn navigation integration (native Maps SDK)
- Search caching for offline use

---

### Epic 6: Payment & In-App Support
**Goal:** Provide transparent price display and in-app communication channels for drivers and facility operators to report issues and resolve disputes.

**Scope:**
- Price breakdown display ($[Facility] + $1.50 = $[Total])
- Payment confirmation at exit (receipt generation, optional email)
- In-app support form (mobile and desktop)
- Support ticket system (categorization, escalation)
- Auto-reply email confirmation
- Personal email support for complex disputes
- Support dashboard (internal only)

---

### Rationale for Epic Sequencing

**Epic 1 (Foundation)** must come first—it establishes the entire infrastructure, authentication, and basic UI shells. Without it, nothing else can be built. Also delivers early value: drivers can see the map even if they can't book yet.

**Epic 2 (Booking)** is the core product value. Drivers can discover and reserve spots. Facility operators can see reservations. This is your MVP's heartbeat. Once locked in, enables next phases.

**Epic 3 (Settlement)** is critical for B2B viability. Facility operators must trust the system's charging accuracy. No revenue = no business model. Build early to establish confidence.

**Epic 4 (Revenue Insights)** motivates facility operators to stay engaged. Operators see their revenue immediately, building trust in the platform. Increases onboarding willingness.

**Epic 5 (Geolocation)** enhances discoverability and UX. While important, it's not blocking—basic map works without geolocation. Phase this after core booking works.

**Epic 6 (Support)** is ongoing and parallel. Communication forms can be added incrementally, but prioritize core booking issues first (payment disputes, no-shows).

---

**Total Estimated Scope:** 6 epics, MVP target: Epics 1-3 (foundation, booking, settlement) for initial pilot launch. Epics 4-6 in Phase 2 based on pilot feedback.

---

**Select 1-9 or just type your question/feedback:**

1. **Proceed to Epic Details (Stories)** - Lock in epics; move to detailed story breakdown
2. **Adjust epic sequencing** - Reorder or merge/split epics
3. **Clarify epic scope** - Which features belong in which epic?
4. **Challenge the sequencing** - Why not do X before Y?
5. **Expand a specific epic** - More detail on scope and deliverables
6. **Review dependencies** - Which epics block others?
7. **Estimate effort** - How many sprints per epic?
8. **Get team feedback** - Dev/PM perspective on epic order
9. **Ask me something** - Continue clarifying epic structure
