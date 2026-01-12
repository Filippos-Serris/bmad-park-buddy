# BMAD Parking - Epics & Stories Breakdown

**Version:** v1.0  
**Date:** January 12, 2026  
**Based On:** PRD v1.0  
**Status:** Ready for Sprint Planning

---

## Epic Overview

| Epic ID | Epic Name | Stories | Priority | Status |
|---------|-----------|---------|----------|--------|
| E1 | Foundation (Auth & Registration) | 8 | P0 | Not Started |
| E2 | Driver Mobile App - Discovery & Booking | 12 | P0 | Not Started |
| E3 | Facility Desktop App - Operations | 10 | P0 | Not Started |
| E4 | Payment & Settlement | 8 | P0 | Not Started |
| E5 | Real-Time Sync Architecture | 6 | P0 | Not Started |
| E6 | Support & Communication | 5 | P1 | Not Started |

---

## Epic 1: Foundation (Auth & Registration)

**Epic Description:** User and facility operator registration, authentication, and account management  
**Priority:** P0 (blocks all other epics)  
**Stories:** 8  
**Estimated Points:** 34

### Story E1-S1: Customer Registration Flow
**Story Points:** 5  
**Priority:** P0  
**Status:** Not Started

**User Story:**
As a driver, I want to register with my email and optionally provide my phone number so that I can create a BMAD Parking account and book parking spots.

**Acceptance Criteria:**
- [ ] User can enter email (required), phone (optional), and confirm password
- [ ] Email validation prevents invalid formats
- [ ] Password meets security requirements (min 8 chars, uppercase, number, special char)
- [ ] Duplicate email returns "Email already registered" error
- [ ] Registration completes in <2 seconds on 4G
- [ ] Confirmation email sent with verification link
- [ ] User can log in immediately after registration
- [ ] Error messages are clear and actionable

**Dependencies:** None  
**Technical Notes:** JWT token generation, SendGrid integration for emails

---

### Story E1-S2: Vehicle Profile Creation
**Story Points:** 5  
**Priority:** P0  
**Status:** Not Started

**User Story:**
As a driver, I want to create a vehicle profile with my car's make, model, color, and license plate so that the parking facility can identify my vehicle.

**Acceptance Criteria:**
- [ ] User can add multiple vehicle profiles (1 required at registration, more optional)
- [ ] Vehicle fields: make, model, color, license plate (all required)
- [ ] License plate format validated (optional: regex by country)
- [ ] User can edit/delete existing vehicle profiles
- [ ] One vehicle can have multiple registered users (family/shared)
- [ ] Vehicle selection shown during booking flow
- [ ] Vehicle data stored securely in database

**Dependencies:** E1-S1 (customer registration)  
**Technical Notes:** Vehicle locking logic, shared vehicle model design

---

### Story E1-S3: Facility Owner Registration
**Story Points:** 5  
**Priority:** P0  
**Status:** Not Started

**User Story:**
As a parking facility owner, I want to register with my email, personal phone, and facility phone so that I can manage my parking facility inventory and bookings.

**Acceptance Criteria:**
- [ ] Facility owner enters: email (required), personal phone (required), facility phone (required)
- [ ] Email validation prevents invalid formats
- [ ] Password meets security requirements
- [ ] Registration includes facility name and address (required)
- [ ] Facility location validated (geographic coordinates)
- [ ] Confirmation email sent with verification link
- [ ] Owner can log in after registration
- [ ] Multiple facility support (one owner can manage multiple facilities)

**Dependencies:** None  
**Technical Notes:** Role-based access control (FacilityOperator role)

---

### Story E1-S4: User Authentication (Login/Logout)
**Story Points:** 3  
**Priority:** P0  
**Status:** Not Started

**User Story:**
As a user (driver or facility owner), I want to log in with my email and password so that I can access my account and manage my bookings or facility.

**Acceptance Criteria:**
- [ ] Login accepts email and password
- [ ] Invalid credentials return "Email or password incorrect" (generic for security)
- [ ] Successful login returns JWT token valid for 24 hours
- [ ] JWT token stored securely in app/browser storage
- [ ] Token automatically refreshed before expiration
- [ ] Logout clears token and returns user to login screen
- [ ] User cannot access protected screens without valid token

**Dependencies:** E1-S1, E1-S3  
**Technical Notes:** JWT implementation, token refresh strategy

---

### Story E1-S5: OAuth Google Sign-In (Optional)
**Story Points:** 3  
**Priority:** P2  
**Status:** Not Started

**User Story:**
As a driver, I want to sign in with my Google account so that I don't need to create a separate password.

**Acceptance Criteria:**
- [ ] Google Sign-In button available on login screen
- [ ] User clicks button → redirected to Google OAuth flow
- [ ] User grants permissions → account created with email from Google
- [ ] Existing account linking if email already registered
- [ ] JWT token issued after Google authentication succeeds
- [ ] Works on iOS and Android

**Dependencies:** E1-S1, E1-S4  
**Technical Notes:** Google OAuth integration, account linking logic

---

### Story E1-S6: Password Reset
**Story Points:** 3  
**Priority:** P1  
**Status:** Not Started

**User Story:**
As a user, I want to reset my password via email link so that I can regain access to my account if I forget my password.

**Acceptance Criteria:**
- [ ] "Forgot Password" link on login screen
- [ ] User enters email → verification email sent
- [ ] Email contains time-limited reset link (24-hour expiration)
- [ ] User clicks link → password reset form
- [ ] New password meets security requirements
- [ ] Reset completes → user redirected to login
- [ ] Link expires after use (one-time use)
- [ ] Expired links show clear error message

**Dependencies:** E1-S1  
**Technical Notes:** Password reset token generation, email templating

---

### Story E1-S7: User Account Settings
**Story Points:** 5  
**Priority:** P1  
**Status:** Not Started

**User Story:**
As a driver, I want to view and update my account information so that I can keep my profile current.

**Acceptance Criteria:**
- [ ] User can view/edit: email, phone number, name
- [ ] Email change requires verification via confirmation link
- [ ] Phone number change optional
- [ ] Display list of registered vehicles
- [ ] Vehicle edit/delete functionality (cannot delete if active reservation)
- [ ] Settings page shows notification preferences
- [ ] Data changes persisted in <2 seconds

**Dependencies:** E1-S1, E1-S2  
**Technical Notes:** Form validation, concurrent edit prevention

---

### Story E1-S8: Role-Based Access Control
**Story Points:** 5  
**Priority:** P0  
**Status:** Not Started

**User Story:**
As a system, I want to enforce role-based access control so that drivers only see driver features and facility owners only see facility features.

**Acceptance Criteria:**
- [ ] System defines roles: Customer, FacilityOperator, Admin
- [ ] Each API endpoint validates user role via JWT token
- [ ] Unauthorized role access returns 403 Forbidden
- [ ] Mobile app only shows driver-relevant screens
- [ ] Desktop app only shows facility operator screens
- [ ] Admin panel (future) accessible only to Admin role
- [ ] Role assignment during registration (based on signup path)

**Dependencies:** E1-S1, E1-S3, E1-S4  
**Technical Notes:** ASP.NET Core authorization middleware

---

## Epic 2: Driver Mobile App - Discovery & Booking

**Epic Description:** Mobile app UI/UX, map-based facility discovery, booking, and reservation management  
**Priority:** P0  
**Stories:** 12  
**Estimated Points:** 58

### Story E2-S1: Map View with Nearby Facilities
**Story Points:** 8  
**Priority:** P0  
**Status:** Not Started

**User Story:**
As a driver, I want to see a map of nearby parking facilities within a 5km radius so that I can discover available parking options.

**Acceptance Criteria:**
- [ ] Map loads in <2 seconds on 4G connection
- [ ] Map displays facilities as pins with available spot count overlay
- [ ] Default search radius is 5km, user can adjust (no upper limit)
- [ ] Each pin shows: facility name, available spots, price (hourly rate)
- [ ] User's current location shown on map
- [ ] Tapping a facility pin shows facility detail view
- [ ] Map updates as user moves (location tracking)
- [ ] Graceful handling if location permission denied
- [ ] Offline: show cached facility list

**Dependencies:** E1-S1  
**Technical Notes:** React Native Maps, PostGIS geospatial queries, location services

---

### Story E2-S2: Facility Detail View
**Story Points:** 5  
**Priority:** P0  
**Status:** Not Started

**User Story:**
As a driver, I want to view detailed information about a parking facility so that I can decide whether to book a spot there.

**Acceptance Criteria:**
- [ ] Detail screen shows: facility name, address, phone, available spots, hourly rate, daily rate
- [ ] Display facility photos (if available in Phase 2)
- [ ] Display average rating/review count (Phase 2)
- [ ] "Book Now" button prominent and obvious
- [ ] Back button returns to map
- [ ] Share facility link option (Phase 2)
- [ ] Contact facility phone number clickable

**Dependencies:** E2-S1  
**Technical Notes:** Facility data model, image caching

---

### Story E2-S3: One-Tap Spot Reservation
**Story Points:** 8  
**Priority:** P0  
**Status:** Not Started

**User Story:**
As a driver, I want to reserve a parking spot with a single tap so that I can quickly secure a spot without friction.

**Acceptance Criteria:**
- [ ] User taps "Book Now" → confirmation screen shows in <3 seconds
- [ ] Confirmation screen displays: facility, address, spot details, price breakdown ($[Facility] + $1.50 = $[Total])
- [ ] 30-minute reservation timer displayed (countdown begins)
- [ ] User has "Confirm" and "Cancel" buttons
- [ ] User can cancel only if timer > 15 minutes remaining
- [ ] Cancellation with <15 minutes returns "Booking locked" error
- [ ] Booking confirmation sent via push notification
- [ ] Optimistic UI update (show reservation immediately, confirm in background)
- [ ] Rate limiting prevents duplicate bookings (same user, same facility, <1 min apart)

**Dependencies:** E1-S1, E2-S1, E5 (real-time sync)  
**Technical Notes:** Booking locking logic, rate limiting, transaction management

---

### Story E2-S4: Vehicle Locking During Reservation
**Story Points:** 5  
**Priority:** P0  
**Status:** Not Started

**User Story:**
As a system, I want to lock a vehicle during an active reservation so that other family members cannot double-book the same vehicle.

**Acceptance Criteria:**
- [ ] When a vehicle is booked, it's marked as "locked"
- [ ] Locked vehicle cannot be booked by other registered users
- [ ] User locking during booking prevents duplicate bookings by that user
- [ ] Lock released automatically when: reservation expires, cancelled, or completed
- [ ] Family members can book other registered vehicles while one is locked
- [ ] Lock status visible in "My Reservations" screen
- [ ] API validates lock status before confirming booking

**Dependencies:** E1-S2, E2-S3  
**Technical Notes:** Vehicle locking state machine, database constraints

---

### Story E2-S5: Active Reservation Screen with Countdown Timer
**Story Points:** 5  
**Priority:** P0  
**Status:** Not Started

**User Story:**
As a driver, I want to see my active reservation with a countdown timer so that I know how much time I have before my booking expires.

**Acceptance Criteria:**
- [ ] Active reservation screen shows: facility name, address, spot #, countdown timer (prominent)
- [ ] Timer updates every second in real-time
- [ ] Timer displays MM:SS format (e.g., "12:34")
- [ ] When timer < 5 minutes, timer turns red (visual warning)
- [ ] Push notification sent 5 minutes before expiry
- [ ] "Navigate" button opens native maps app with facility address
- [ ] "Cancel Booking" button visible (disabled if <15 mins remaining)
- [ ] Screen stays visible even if app backgrounded (persistent notification on Android)

**Dependencies:** E2-S3  
**Technical Notes:** Real-time timer update, push notifications, navigation intents

---

### Story E2-S6: Booking Cancellation
**Story Points:** 3  
**Priority:** P0  
**Status:** Not Started

**User Story:**
As a driver, I want to cancel my reservation if my plans change so that the spot becomes available for other drivers.

**Acceptance Criteria:**
- [ ] "Cancel Booking" button visible on active reservation screen
- [ ] Cancellation only allowed if timer > 15 minutes remaining
- [ ] Cancellation with <15 mins shows "Booking locked" message
- [ ] Confirmation dialog: "Cancel this booking?" with confirm/back options
- [ ] Successful cancellation → returns to map view
- [ ] Cancellation confirmed via push notification
- [ ] Vehicle and user locks released immediately
- [ ] Cancellation timestamp recorded in booking history (for analytics)

**Dependencies:** E2-S5  
**Technical Notes:** Cancellation state transition, lock release

---

### Story E2-S7: Booking History
**Story Points:** 5  
**Priority:** P1  
**Status:** Not Started

**User Story:**
As a driver, I want to view my past bookings so that I can track my parking history and reference previous facilities.

**Acceptance Criteria:**
- [ ] History screen lists all past bookings in reverse chronological order
- [ ] Each booking shows: facility name, date, duration, price, status (completed, cancelled, no-show)
- [ ] Tap booking → detail view with full info (address, vehicle, confirmation)
- [ ] Search/filter by facility name or date range (Phase 2)
- [ ] Dispute button visible if booking has payment issue
- [ ] Data persists across app sessions
- [ ] History auto-deleted after 90 days (user preference configurable per NFR13)

**Dependencies:** E2-S3  
**Technical Notes:** Booking query optimization, data retention policy

---

### Story E2-S8: Turn-by-Turn Navigation Integration
**Story Points:** 3  
**Priority:** P1  
**Status:** Not Started

**User Story:**
As a driver, I want to launch turn-by-turn navigation to my booked facility so that I can easily find the parking lot.

**Acceptance Criteria:**
- [ ] "Navigate" button on active reservation screen
- [ ] Button opens native maps app (Apple Maps on iOS, Google Maps on Android)
- [ ] Navigation starts from driver's current location to facility address
- [ ] Works offline (cached facility coordinates)
- [ ] Button gracefully disabled if maps app not installed

**Dependencies:** E2-S5  
**Technical Notes:** Deep linking to maps apps (apple maps://, comgooglemaps://), location permissions

---

### Story E2-S9: Push Notifications for Availability & Reminders
**Story Points:** 5  
**Priority:** P1  
**Status:** Not Started

**User Story:**
As a driver, I want to receive push notifications for spot availability alerts and reservation reminders so that I don't miss my booking window.

**Acceptance Criteria:**
- [ ] Push notification sent when: spots become available at watched facility (Phase 2)
- [ ] Push notification sent 5 minutes before active reservation expires
- [ ] Push notification sent on successful booking confirmation
- [ ] Push notification sent on successful cancellation
- [ ] User can disable notifications in settings
- [ ] Notification text is clear: "Your booking expires in 5 minutes: [Facility Name]"
- [ ] Tapping notification opens app to active reservation screen
- [ ] Works on iOS (APNs) and Android (FCM)

**Dependencies:** E2-S3, E2-S5  
**Technical Notes:** Firebase Cloud Messaging (FCM), Apple Push Notification service (APNs), notification payload design

---

### Story E2-S10: In-App Support/Contact Form
**Story Points:** 3  
**Priority:** P1  
**Status:** Not Started

**User Story:**
As a driver, I want to submit a support request via in-app form so that I can report issues without leaving the app.

**Acceptance Criteria:**
- [ ] Support form accessible from settings or menu
- [ ] Form includes: category dropdown (booking issue, payment, technical, other), message text input
- [ ] Message character limit 1000 chars
- [ ] User's email/phone auto-populated from profile
- [ ] Submit button sends form to support email queue
- [ ] Confirmation message: "Support team will respond within 24 hours"
- [ ] Form submission tracked in backend for support analytics
- [ ] Form data stored for support team review

**Dependencies:** E1-S1  
**Technical Notes:** Email queue (SendGrid), form validation

---

### Story E2-S11: Mobile App Settings & Preferences
**Story Points:** 5  
**Priority:** P1  
**Status:** Not Started

**User Story:**
As a driver, I want to manage my app settings and preferences so that I can customize my BMAD Parking experience.

**Acceptance Criteria:**
- [ ] Settings screen shows: profile info (name, email, phone), vehicle list, notifications, data retention
- [ ] User can toggle push notifications on/off
- [ ] User can adjust location search radius (default 5km, user-adjustable per NFR17)
- [ ] User can configure data retention preference (90 days default per NFR13)
- [ ] Profile section links to account settings
- [ ] Vehicle list shows edit/delete options (cannot delete if active reservation)
- [ ] Logout button clears token and returns to login

**Dependencies:** E1-S1, E1-S2, E1-S7  
**Technical Notes:** Local app settings storage (AsyncStorage), notification preferences

---

### Story E2-S12: Mobile App Launch & Onboarding
**Story Points:** 8  
**Priority:** P0  
**Status:** Not Started

**User Story:**
As a new driver, I want to see an onboarding flow when I first launch the app so that I understand how BMAD Parking works.

**Acceptance Criteria:**
- [ ] First launch shows welcome screen: "Find & book parking in <2 minutes"
- [ ] Onboarding carousel (3-4 screens): map view, booking, timer, payment
- [ ] After onboarding → login/register option
- [ ] User can skip onboarding (tap "Skip")
- [ ] Returning users bypass onboarding
- [ ] Onboarding animations smooth and <200ms per screen
- [ ] Permission requests (location, notifications) shown at appropriate points
- [ ] App icon, splash screen, branding applied

**Dependencies:** None  
**Technical Notes:** React Native navigation, onboarding state tracking, asset preparation

---

## Epic 3: Facility Desktop App - Operations

**Epic Description:** Facility operator dashboard, inventory management, booking operations, and staff tools  
**Priority:** P0  
**Stories:** 10  
**Estimated Points:** 52

### Story E3-S1: Facility Owner Dashboard Layout
**Story Points:** 5  
**Priority:** P0  
**Status:** Not Started

**User Story:**
As a facility owner, I want to see a comprehensive dashboard when I log in so that I can quickly understand facility operations at a glance.

**Acceptance Criteria:**
- [ ] Dashboard displays: available spots (count), active reservations (count), today's revenue, alert indicators
- [ ] Layout responsive (desktop-first, mobile view in Phase 2)
- [ ] Navigation menu: Dashboard, Active Reservations, Pricing, Revenue, Settings, Support
- [ ] Quick stats cards: "Spots Available: 24/50", "Active Bookings: 10", "Today's Revenue: $150"
- [ ] Real-time updates (data refreshes every 5 seconds via SignalR)
- [ ] Logout button top-right

**Dependencies:** E1-S3  
**Technical Notes:** React dashboard layout, responsive CSS, SignalR real-time updates

---

### Story E3-S2: Real-Time Parking Inventory View
**Story Points:** 8  
**Priority:** P0  
**Status:** Not Started

**User Story:**
As a facility staff member, I want to view real-time parking inventory so that I know how many spots are available.

**Acceptance Criteria:**
- [ ] Inventory screen shows: total spots, available spots (count), reserved spots (count), occupied spots (count)
- [ ] Visual grid/table showing spot status: available (green), reserved (yellow), occupied (red), maintenance (gray)
- [ ] Each spot displays: spot #, status, current reservation (if any)
- [ ] Staff can manually mark spot as maintenance (removes from available pool)
- [ ] Staff can manually mark maintenance spot as available again
- [ ] Inventory counts update in real-time (<5 seconds) via SignalR
- [ ] Pagination if >100 spots (Phase 2)

**Dependencies:** E3-S1, E5 (real-time sync)  
**Technical Notes:** Spot status state machine, SignalR inventory updates, database queries

---

### Story E3-S3: Active Reservations Dashboard
**Story Points:** 8  
**Priority:** P0  
**Status:** Not Started

**User Story:**
As a facility staff member, I want to view all active reservations so that I can monitor which vehicles are expected and confirm arrivals.

**Acceptance Criteria:**
- [ ] Reservations table displays: booking ID, driver ID (obfuscated), vehicle plate, facility spot #, time remaining (countdown), status
- [ ] Status options: pending (not yet arrived), confirmed arrival, confirmed departure
- [ ] Sort by: time remaining (ascending), booking ID, vehicle plate
- [ ] Tap/click reservation → detail view with driver contact info (optional for Phase 2)
- [ ] Real-time updates as bookings expire or new bookings created (<5 seconds)
- [ ] Visual alert: reservations < 5 mins remaining highlighted in yellow
- [ ] Visual alert: expired reservations (no-show) highlighted in red

**Dependencies:** E3-S1, E2-S3, E5 (real-time sync)  
**Technical Notes:** Countdown timer calculation, SignalR updates, status change handling

---

### Story E3-S4: Confirm Driver Arrival
**Story Points:** 5  
**Priority:** P0  
**Status:** Not Started

**User Story:**
As a facility staff member, I want to confirm when a driver arrives at the facility so that the system can log the charge against the driver's account.

**Acceptance Criteria:**
- [ ] Arrival confirmation button on active reservation detail screen
- [ ] Button click opens confirmation dialog: "Confirm [Vehicle Plate] has arrived?"
- [ ] Staff confirms → booking status changes to "confirmed arrival"
- [ ] Confirmation timestamp recorded in system (for billing)
- [ ] Charge logged in monthly settlement only after arrival confirmed (per FR34)
- [ ] Notification sent to driver's mobile app (optional, Phase 2)
- [ ] Cannot confirm arrival if reservation has expired (>30 mins)
- [ ] Staff can only confirm own facility's reservations (role check)

**Dependencies:** E3-S3, E4-S1 (settlement)  
**Technical Notes:** Arrival confirmation transaction, charge logging

---

### Story E3-S5: Confirm Driver Departure
**Story Points:** 5  
**Priority:** P0  
**Status:** Not Started

**User Story:**
As a facility staff member, I want to confirm when a driver leaves the facility so that the spot becomes available for new bookings and the stay duration is recorded.

**Acceptance Criteria:**
- [ ] Departure confirmation button on active reservation detail screen (visible only after arrival confirmed)
- [ ] Button click opens dialog: "Confirm [Vehicle Plate] has departed?"
- [ ] Staff confirms → booking status changes to "confirmed departure"
- [ ] Spot marked as "available" immediately
- [ ] Departure timestamp recorded (for billing end time)
- [ ] Duration calculated: arrival to departure time
- [ ] Notification sent to driver (optional, Phase 2)
- [ ] Cannot confirm departure if arrival not yet confirmed
- [ ] Staff can only confirm own facility's reservations

**Dependencies:** E3-S4  
**Technical Notes:** Departure confirmation, spot availability release, duration calculation

---

### Story E3-S6: Manual Booking Override/Cancellation
**Story Points:** 5  
**Priority:** P1  
**Status:** Not Started

**User Story:**
As a facility staff member, I want to manually cancel a reservation if there's an issue so that the spot is released and a reason is logged for future reference.

**Acceptance Criteria:**
- [ ] Override/cancel button on active reservation detail screen
- [ ] Button click opens dialog: "Reason for cancellation: [dropdown]" (e.g., "Driver no-show", "System error", "Staff override")
- [ ] Staff selects reason and confirms → reservation cancelled
- [ ] Cancellation reason logged in audit trail
- [ ] Spot released immediately (marked available)
- [ ] Vehicle and user locks released
- [ ] No charge applied if cancellation before arrival confirmed
- [ ] Charge refunded if cancellation after arrival confirmed (manual refund needed)

**Dependencies:** E3-S3  
**Technical Notes:** Audit logging, refund workflow (Phase 2)

---

### Story E3-S7: Facility Pricing Configuration
**Story Points:** 5  
**Priority:** P0  
**Status:** Not Started

**User Story:**
As a facility owner, I want to set hourly and daily pricing rates for my parking facility so that I can define my revenue model.

**Acceptance Criteria:**
- [ ] Pricing page accessible from main navigation
- [ ] Form fields: hourly rate ($), daily rate ($)
- [ ] Rate validation: positive number, max 2 decimal places
- [ ] Save button persists rates to database
- [ ] Rates displayed to drivers on facility detail screen
- [ ] Price changes take effect for new bookings immediately
- [ ] Existing active bookings retain original rate (no mid-booking price changes)
- [ ] Price history tracked (audit trail for billing disputes)

**Dependencies:** E3-S1, E1-S3  
**Technical Notes:** Pricing model, audit trail, rate change handling

---

### Story E3-S8: Revenue Dashboard & Reporting
**Story Points:** 8  
**Priority:** P1  
**Status:** Not Started

**User Story:**
As a facility owner, I want to view revenue analytics so that I can understand my facility's financial performance.

**Acceptance Criteria:**
- [ ] Revenue page shows: total bookings (all-time), confirmed arrivals (all-time), collected fees (monthly)
- [ ] Charts: daily bookings trend (last 30 days), revenue trend (last 30 days)
- [ ] Summary card: "This Month: $X bookings, $Y confirmed, $Z fees"
- [ ] Exportable data (CSV, Phase 2)
- [ ] Filters: date range (last 7 days, 30 days, custom)
- [ ] Data populated from confirmed arrivals only (per billing logic)
- [ ] Real-time updates to dashboard (via SignalR)

**Dependencies:** E3-S1, E3-S4, E4-S1  
**Technical Notes:** Revenue aggregation queries, chart library (Recharts), data export

---

### Story E3-S9: Facility Settings Management
**Story Points:** 5  
**Priority:** P1  
**Status:** Not Started

**User Story:**
As a facility owner, I want to manage my facility information and account settings so that I can keep my facility details current.

**Acceptance Criteria:**
- [ ] Settings page shows: facility name, address, phone, email
- [ ] Owner can edit: facility name, phone, email
- [ ] Address cannot be changed (must contact support to prevent errors)
- [ ] Contact info used for monthly settlement invoices
- [ ] Notification preferences: monthly settlement email, booking alerts (optional)
- [ ] Toggle notifications on/off
- [ ] Change password option
- [ ] Logout button

**Dependencies:** E1-S3, E1-S7  
**Technical Notes:** Settings form validation, email change verification

---

### Story E3-S10: Facility Staff/Team Management (Phase 2)
**Story Points:** 5  
**Priority:** P2  
**Status:** Not Started

**User Story:**
As a facility owner, I want to add staff members to my facility account so that multiple team members can manage bookings and operations.

**Acceptance Criteria:**
- [ ] Facility owner can invite staff via email invite
- [ ] Invited staff can create account using invite link
- [ ] Staff account linked to facility (cannot manage other facilities)
- [ ] Owner can revoke staff access anytime
- [ ] Staff have read-only or edit permissions (configurable)
- [ ] Audit log tracks which staff confirmed arrivals/departures
- [ ] Out of MVP scope (Phase 2)

**Dependencies:** E1-S3  
**Technical Notes:** Invitation workflow, permission matrix (Phase 2)

---

## Epic 4: Payment & Settlement

**Epic Description:** Monthly billing, charge reconciliation, and facility owner settlement  
**Priority:** P0  
**Stories:** 8  
**Estimated Points:** 38

### Story E4-S1: Charge Logging & Reconciliation
**Story Points:** 8  
**Priority:** P0  
**Status:** Not Started

**User Story:**
As a system, I want to log charges to facility owner accounts based on confirmed driver arrivals so that accurate billing can occur.

**Acceptance Criteria:**
- [ ] When facility staff confirms driver arrival, system logs charge: $[facility rate] + $1.50 booking fee
- [ ] Charge only logged if arrival confirmed (not for no-shows or cancellations)
- [ ] Charge timestamp recorded (for audit)
- [ ] Booking rate locked at time of reservation (prevents mid-booking price changes)
- [ ] Charge records stored in database with: booking ID, facility ID, amount, timestamp, status
- [ ] Charges queryable by facility and date range (for settlement)
- [ ] Discrepancy tolerance <1% between app records and owner submissions (per NFR7)

**Dependencies:** E3-S4, E2-S3  
**Technical Notes:** Charge transaction model, audit trail, reconciliation queries

---

### Story E4-S2: Monthly Settlement Email Generation
**Story Points:** 8  
**Priority:** P0  
**Status:** Not Started

**User Story:**
As a system, I want to generate and send monthly settlement invoices to facility owners so that they know how much they owe BMAD Parking.

**Acceptance Criteria:**
- [ ] Settlement email scheduled for 15th of each month
- [ ] Email generated within 1 hour of scheduled time (per NFR4)
- [ ] Email includes transaction table: booking ID, driver identifier, timestamp, amount, arrival status
- [ ] Email shows: total bookings, confirmed arrivals, $1.50 fee per booking, total amount due
- [ ] Example: "10 confirmed arrivals × $1.50 = $15.00 total BMAD fees"
- [ ] Email includes due date (day 30 of month)
- [ ] Email includes dispute resolution instructions (within 30 days per FR35)
- [ ] Sent via SendGrid/AWS SES
- [ ] Email content in HTML template with facility name, facility contact
- [ ] 100% accurate transaction matching (per NFR20)

**Dependencies:** E4-S1, E3-S7  
**Technical Notes:** Email templating (SendGrid), scheduled job (background service), transaction aggregation

---

### Story E4-S3: Settlement Email Data Accuracy & Audit
**Story Points:** 5  
**Priority:** P0  
**Status:** Not Started

**User Story:**
As a system, I want to ensure 100% accuracy in settlement emails so that billing disputes are minimized.

**Acceptance Criteria:**
- [ ] Settlement email transaction list matches database records exactly (bit-for-bit reconciliation)
- [ ] Query from confirmed arrival charges only (excludes cancelled/no-show)
- [ ] Reconciliation process: query confirmed charges → sort by timestamp → aggregate by booking ID → generate report
- [ ] Pre-send validation: cross-check row count, total amount against database aggregates
- [ ] Post-send logging: record email sent timestamp, hash of transaction data, owner email
- [ ] Alerting: if settlement discrepancy >1%, hold email and alert admin
- [ ] Reconciliation report saved for audit trail (12-month retention per NFR19)

**Dependencies:** E4-S1, E4-S2  
**Technical Notes:** Reconciliation algorithm, data integrity checks, alert triggering

---

### Story E4-S4: Settlement Dispute Review Period
**Story Points:** 5  
**Priority:** P1  
**Status:** Not Started

**User Story:**
As a facility owner, I want to review and dispute charges within 30 days of receiving the settlement email so that I can correct any errors.

**Acceptance Criteria:**
- [ ] Settlement email includes: "Disputes must be submitted by [day 30 date]"
- [ ] Facility owner receives settlement email on day 15
- [ ] 30-day window open until end of day 30
- [ ] Disputes after day 30 require support escalation (per FR36)
- [ ] Dispute submission via support form (see E6-S5)
- [ ] System tracks dispute deadline for each settlement period
- [ ] Charges remain unpaid during dispute period (frozen status)
- [ ] Charges finalized on day 31 if no disputes submitted

**Dependencies:** E4-S2  
**Technical Notes:** Settlement period state machine, deadline tracking

---

### Story E4-S5: No-Show Handling
**Story Points:** 5  
**Priority:** P1  
**Status:** Not Started

**User Story:**
As a system, I want to automatically detect driver no-shows so that no charges are applied for unused reservations.

**Acceptance Criteria:**
- [ ] No-show triggered when: 30-min timer expires AND facility owner does NOT confirm arrival
- [ ] No-show status recorded in booking record
- [ ] No charge applied for no-show bookings (per FR16)
- [ ] No-show booking excluded from monthly settlement email
- [ ] No-show recorded in driver history (optional, for Phase 2 repeat no-show policies)
- [ ] System handles edge case: staff confirms arrival after timer expires (no charge, prevents abuse)

**Dependencies:** E2-S3, E3-S3, E4-S1  
**Technical Notes:** No-show state machine, timer expiry handling, arrival confirmation validation

---

### Story E4-S6: Payment at Facility Exit
**Story Points:** 3  
**Priority:** P0  
**Status:** Not Started

**User Story:**
As a driver, I want to pay the facility directly when I leave so that BMAD Parking is not responsible for payment processing.

**Acceptance Criteria:**
- [ ] Booking confirmation shows: "Payment due at facility exit"
- [ ] Driver notified via push notification 5 mins before timer expiry to prepare for exit
- [ ] Active reservation screen shows price breakdown for driver reference
- [ ] Payment collected by facility staff (cash, card, facility method)
- [ ] System assumes payment collected when staff confirms departure
- [ ] No refunds processed through app (staff handle via facility)
- [ ] Out-of-app payment collection (no Stripe/payment gateway in MVP)

**Dependencies:** E2-S3, E3-S5  
**Technical Notes:** Payment model documentation, driver education in onboarding

---

### Story E4-S7: Settlement Cancellation Refund (Phase 2)
**Story Points:** 5  
**Priority:** P2  
**Status:** Not Started

**User Story:**
As a facility staff member, I want to process refunds for cancelled reservations so that charges can be removed from the settlement.

**Acceptance Criteria:**
- [ ] Manual refund process: staff submits refund request with booking ID and reason
- [ ] Admin reviews refund request (prevents abuse)
- [ ] Approved refund deducted from next month's settlement (not current month)
- [ ] Refund reason logged for audit trail
- [ ] Driver notified of refund (Phase 2, optional)
- [ ] Out of MVP scope (Phase 2, manual process)

**Dependencies:** E4-S1, E4-S2  
**Technical Notes:** Refund workflow, approval matrix (Phase 2)

---

### Story E4-S8: Data Retention & Deletion for Billing
**Story Points:** 3  
**Priority:** P1  
**Status:** Not Started

**User Story:**
As a system, I want to delete billing data according to retention policy so that old records don't accumulate indefinitely.

**Acceptance Criteria:**
- [ ] Booking data retained until monthly settlement + 30 days (per FR44)
- [ ] Settlement email data retained for 12 months (audit trail per NFR19)
- [ ] Deletion job runs monthly (automated)
- [ ] Deletion logged in audit trail (who deleted, when, how many records)
- [ ] Cannot delete data during dispute period (locks in place)
- [ ] Handles edge case: dispute submitted after 30 days → data preserved until escalation resolves
- [ ] GDPR-compliant (deleted data cannot be recovered)

**Dependencies:** E4-S2, E4-S4  
**Technical Notes:** Data retention policy implementation, scheduled deletion job, GDPR compliance

---

## Epic 5: Real-Time Sync Architecture

**Epic Description:** WebSocket-based real-time updates for availability, reservations, and operations  
**Priority:** P0  
**Stories:** 6  
**Estimated Points:** 32

### Story E5-S1: SignalR Hub for Availability Updates
**Story Points:** 8  
**Priority:** P0  
**Status:** Not Started

**User Story:**
As a system, I want to broadcast spot availability changes to all connected clients in real-time so that drivers see up-to-date parking information.

**Acceptance Criteria:**
- [ ] Backend SignalR hub created: AvailabilityHub
- [ ] Hub broadcasts availability every 5 seconds (per NFR2)
- [ ] Broadcast includes: facility ID, available count, reserved count, occupied count
- [ ] Mobile app WebSocket connection to AvailabilityHub on map screen
- [ ] Desktop app WebSocket connection to AvailabilityHub on inventory screen
- [ ] Client receives update → re-renders map/inventory in <1 second
- [ ] Connection auto-reconnects on network drop
- [ ] Fallback to Server-Sent Events if WebSocket unavailable

**Dependencies:** None  
**Technical Notes:** SignalR hub setup, WebSocket configuration, broadcast frequency tuning

---

### Story E5-S2: SignalR Hub for Reservation Updates
**Story Points:** 8  
**Priority:** P0  
**Status:** Not Started

**User Story:**
As a system, I want to push reservation status changes to facility staff in real-time so that they see active bookings as they occur.

**Acceptance Criteria:**
- [ ] Backend SignalR hub created: ReservationHub
- [ ] Hub broadcasts on events: new reservation, cancellation, arrival confirmed, departure confirmed
- [ ] Broadcast includes: booking ID, vehicle plate, facility ID, status, timestamp
- [ ] Desktop app connected to ReservationHub on dashboard
- [ ] Update reaches desktop app in <3 seconds (per FR3)
- [ ] Desktop app updates active reservations table immediately
- [ ] Mobile app also connected to receive cancellation confirmations
- [ ] Connection persists across facility staff session

**Dependencies:** None  
**Technical Notes:** SignalR hub groups (by facility ID), event-driven broadcasts

---

### Story E5-S3: WebSocket Connection Management
**Story Points:** 8  
**Priority:** P0  
**Status:** Not Started

**User Story:**
As a system, I want to manage WebSocket connections reliably so that real-time updates are delivered without interruption.

**Acceptance Criteria:**
- [ ] Mobile app establishes WebSocket connection on app launch
- [ ] Connection closes on app terminate (cleanup)
- [ ] Connection auto-reconnects on network drop (exponential backoff)
- [ ] Desktop app establishes WebSocket connection on login
- [ ] Connection closes on logout (cleanup)
- [ ] Backend tracks active connections (for scaling)
- [ ] Support 1000+ concurrent WebSocket connections (per NFR5)
- [ ] Heartbeat mechanism keeps connection alive (prevent server timeout)
- [ ] JWT token validated on connection (per FR43)

**Dependencies:** E5-S1, E5-S2  
**Technical Notes:** SignalR connection lifecycle, heartbeat/keep-alive, token refresh on reconnect

---

### Story E5-S4: Real-Time Countdown Timer Sync
**Story Points:** 5  
**Priority:** P0  
**Status:** Not Started

**User Story:**
As a system, I want to synchronize countdown timers across mobile and desktop so that all stakeholders see the same remaining time.

**Acceptance Criteria:**
- [ ] Mobile app receives reservation timestamp from backend
- [ ] Mobile app calculates remaining time locally (timer - elapsed)
- [ ] Timer updates every 1 second locally (smooth UX)
- [ ] Every 10 seconds, sync with server to correct drift
- [ ] Desktop app receives same reservation data
- [ ] Desktop countdown timer synced to same server time
- [ ] Timers never diverge more than 1 second between mobile/desktop
- [ ] Handle edge case: timezone differences (all times in UTC)

**Dependencies:** E5-S1, E5-S2, E2-S5  
**Technical Notes:** Timestamp synchronization, client-side timer calculation, drift correction

---

### Story E5-S5: Offline Support & Optimistic Updates
**Story Points:** 5  
**Priority:** P1  
**Status:** Not Started

**User Story:**
As a mobile app, I want to support offline operation with optimistic updates so that users can take actions even without connectivity.

**Acceptance Criteria:**
- [ ] Map displays cached facility list if offline
- [ ] Booking actions queued in local storage if network unavailable
- [ ] Queued booking submitted automatically when online
- [ ] Optimistic UI update: show booking immediately, confirm when server responds
- [ ] If booking fails on server, rollback UI and show error
- [ ] Synced data cached for 24 hours (map, facility details)
- [ ] Cache cleared on logout
- [ ] Indicator shown when offline ("No Connection" banner)

**Dependencies:** E2-S1, E2-S3  
**Technical Notes:** Local storage, sync queue, error handling

---

### Story E5-S6: Monitoring & Alerting for Real-Time Issues
**Story Points:** 3  
**Priority:** P1  
**Status:** Not Started

**User Story:**
As a system administrator, I want to monitor real-time sync performance so that I can detect and fix issues quickly.

**Acceptance Criteria:**
- [ ] Monitor metrics: active WebSocket connections, broadcast latency, failed broadcasts, reconnection attempts
- [ ] Alert if broadcast latency >10 seconds (should be <5 per NFR2)
- [ ] Alert if >5% connection failures in 5-minute window
- [ ] Dashboard showing real-time metrics (connections, latency)
- [ ] Log all disconnections/reconnections for debugging
- [ ] Performance data tracked for 30 days (for optimization)

**Dependencies:** E5-S1, E5-S2, E5-S3  
**Technical Notes:** Prometheus metrics, alerting rules, monitoring dashboard (Grafana)

---

## Epic 6: Support & Communication

**Epic Description:** In-app support forms, support ticket handling, and user communication  
**Priority:** P1  
**Stories:** 5  
**Estimated Points:** 18

### Story E6-S1: Mobile App Support Form
**Story Points:** 3  
**Priority:** P1  
**Status:** Not Started

**User Story:**
As a driver, I want to submit a support request via in-app form so that I can report issues without leaving the app.

**Acceptance Criteria:**
- [ ] Support form accessible from settings menu
- [ ] Form fields: category (dropdown), message (text input, max 1000 chars)
- [ ] Categories: payment issue, booking issue, technical issue, other
- [ ] User email/phone auto-filled from profile
- [ ] Submit button sends form to support backend
- [ ] Confirmation message: "Support will respond within 24 hours"
- [ ] Form validation: category required, message min 10 chars
- [ ] Support submission tracked in backend (creates support ticket)

**Dependencies:** E1-S1, E2-S10  
**Technical Notes:** Form submission, email queue, ticket tracking database

---

### Story E6-S2: Desktop App Support Form
**Story Points:** 3  
**Priority:** P1  
**Status:** Not Started

**User Story:**
As a facility owner, I want to submit a support request via in-app form so that I can report facility issues without leaving the dashboard.

**Acceptance Criteria:**
- [ ] Support form accessible from settings
- [ ] Form fields: category (dropdown), message (text input, max 1000 chars)
- [ ] Categories: payment issue, booking issue, technical issue, other
- [ ] Facility owner email/phone auto-filled from profile
- [ ] Submit button sends form to support backend
- [ ] Confirmation message: "Support will respond within 24 hours"
- [ ] Form validation: category required, message min 10 chars
- [ ] Support submission tracked in backend (creates support ticket)

**Dependencies:** E1-S3, E3-S9  
**Technical Notes:** Form submission, email queue, ticket tracking database

---

### Story E6-S3: Support Email Notification & Routing
**Story Points:** 5  
**Priority:** P1  
**Status:** Not Started

**User Story:**
As a support team member, I want to receive email notifications of support submissions so that I can respond promptly.

**Acceptance Criteria:**
- [ ] Support form submission triggers automated email to support@bmad-parking.com
- [ ] Email includes: user type (driver/owner), name, email, phone, category, message, timestamp
- [ ] Email subject: "[Support Ticket] [Category] - [User Name]"
- [ ] Support team processes email and responds within 24 hours (per FR40)
- [ ] Support team tracks response time (for SLA monitoring)
- [ ] If documentation/proof needed, support sends personal email to user (per FR41)
- [ ] Support submission response time tracked (metric)

**Dependencies:** E6-S1, E6-S2  
**Technical Notes:** Email routing (SendGrid), support ticket system, SLA tracking

---

### Story E6-S4: Support Ticket System (Backlog)
**Story Points:** 5  
**Priority:** P2  
**Status:** Not Started

**User Story:**
As a support team, I want to track support requests in a ticket system so that we can manage workload and provide better customer service.

**Acceptance Criteria:**
- [ ] Internal support dashboard (not customer-facing, Phase 2)
- [ ] Dashboard displays: all support tickets, status (open, in-progress, resolved), category, user info
- [ ] Support team can assign tickets, add notes, change status
- [ ] User receives email when ticket status changes (optional, Phase 2)
- [ ] Ticket history retained for 6 months
- [ ] Analytics: average response time, resolution time by category
- [ ] Out of MVP scope (Phase 2)

**Dependencies:** E6-S3  
**Technical Notes:** Ticketing system database model, dashboard UI (React), notification emails

---

### Story E6-S5: Settlement Dispute Support Form
**Story Points:** 5  
**Priority:** P1  
**Status:** Not Started

**User Story:**
As a facility owner, I want to submit a billing dispute so that I can resolve settlement discrepancies.

**Acceptance Criteria:**
- [ ] Dispute form in desktop app (accessible from support menu)
- [ ] Form fields: settlement month, booking ID(s) in dispute, reason, details (text)
- [ ] Reason options: "Incorrect charge", "Duplicate charge", "Driver no-show", "Other"
- [ ] Details field for explanation (max 1000 chars)
- [ ] Submit button sends dispute to support@bmad-parking.com
- [ ] Dispute must be submitted within 30 days of settlement email (per FR35)
- [ ] Confirmation message: "Dispute submitted. Admin will review within 3 business days"
- [ ] Dispute tracked in backend with settlement period lock (prevents finalization)

**Dependencies:** E4-S4, E6-S2  
**Technical Notes:** Dispute form, settlement period locking, admin review workflow

---

## Summary: All Stories Checklist

| Epic | Total Stories | Estimated Points | Priority |
|------|---------------|------------------|----------|
| E1: Foundation | 8 | 34 | P0 |
| E2: Mobile App | 12 | 58 | P0 |
| E3: Facility Desktop | 10 | 52 | P0 |
| E4: Settlement | 8 | 38 | P0 |
| E5: Real-Time Sync | 6 | 32 | P0 |
| E6: Support | 5 | 18 | P1 |
| **TOTAL** | **49** | **232** | — |

---

## Sprint Recommendations

### MVP Phase - Recommended Sprint Breakdown

**Sprint 1-2 (Weeks 1-2):** Foundation  
- E1: All 8 stories (34 points)
- Goal: Auth, registration, roles ready
- Blocker: Nothing else starts until auth complete

**Sprint 2-3 (Weeks 2-4):** Core Booking Infrastructure  
- E5-S1, E5-S2, E5-S3 (24 points) - Real-time architecture
- E2-S1, E2-S2 (13 points) - Map & facility discovery
- Goal: Real-time sync + map rendering working

**Sprint 3-4 (Weeks 4-6):** Booking & Facility Ops  
- E2-S3 to E2-S7 (31 points) - Booking flow
- E3-S1 to E3-S6 (36 points) - Facility dashboard
- E5-S4 (5 points) - Timer sync
- Goal: End-to-end booking flow working

**Sprint 5 (Weeks 6-8):** Settlement & Launch  
- E4: All 8 stories (38 points)
- E2-S8 to E2-S12 (24 points) - Mobile polish
- E6-S1, E6-S2, E6-S3 (11 points) - Support forms
- Goal: Billing accurate, app launch-ready

---

**Total MVP Effort: ~5-6 weeks (2 engineers, parallel work)**

