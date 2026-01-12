# BMAD PARKING - Project Brief

**Project Name:** BMAD Parking  
**Date:** January 12, 2026  
**Status:** Discovery & Planning  
**Owner:** Felix

---

## 1. Executive Summary

BMAD Parking is a mobile application designed to solve the parking frustration in high-density residential areas. Users can discover available parking spots at nearby facilities in real-time, compare pricing, and reserve spots before arriving—eliminating wasted time searching and the risk of arriving to full lots.

**Key Insight:** The problem isn't finding *where* to park; it's finding *available* spots at *transparent* prices, *in advance*.

---

## 2. Problem Statement

### The Challenge
In densely populated residential areas with high vehicle concentration:
- Drivers waste time searching for parking spots on streets or through generic maps
- Google Maps doesn't show real-time parking availability or facility pricing
- Arriving at a parking facility only to find it full or overpriced frustrates the user experience
- No mechanism exists for drivers to guarantee a spot before arrival

### The Opportunity
A hyper-local, real-time parking availability app bridges this gap by:
- Providing transparent pricing across nearby facilities
- Guaranteeing spot availability through advance booking
- Eliminating search friction through an intuitive map interface
- Creating a sustainable revenue model through booking commissions

---

## 3. Product Vision

### Core Value Proposition
**"Find, Compare, and Book Parking in Your Area—Instantly"**

Get a guaranteed parking spot at a facility that fits your budget and location, without the uncertainty.

### User Journey (MVP)
1. Open app while on the move
2. View map showing nearby parking facilities with real-time availability & pricing
3. Make quick assessment (location + price fit)
4. Book a spot with one tap
5. Head to facility with confidence—spot reserved

---

## 4. Target Users & Personas

### Primary User: The Busy Driver
- **Who:** Drivers in high-density residential areas searching for parking
- **Pain Points:** 
  - Time wasted searching for parking
  - Uncertainty of availability
  - Surprise high prices
  - Stress of finding a spot under time pressure
- **Needs:** Quick spot finder, price transparency, guaranteed booking

### Secondary User: Parking Facility Owner
- **Who:** Managers of parking lots, garages, and facilities
- **Pain Points:**
  - Manual availability tracking
  - Lack of demand visibility
  - Revenue optimization challenges
- **Needs:** Real-time inventory system, pricing control, booking management, revenue insights

---

## 5. Core Features (MVP)

### For Drivers (Mobile App)
- [ ] **Map View** - Display nearby parking facilities with real-time availability
- [ ] **Availability Display** - Show number of available spots per facility
- [ ] **Pricing Display** - Clear pricing per facility (hourly/daily rates)
- [ ] **Quick Booking** - Reserve a spot with one tap
- [ ] **Reservation Timer** - 30-minute hold (configurable)
- [ ] **Payment on Exit** - Charge customer when leaving facility
- [ ] **Arrival Confirmation** - Facility/customer/mutual confirmation system
- [ ] **Navigation** - Turn-by-turn directions to booked facility

### For Facility Operators (Desktop App)
- [ ] **Real-Time Inventory Management** - Update available spots instantly
- [ ] **Pricing Control** - Set and adjust rates
- [ ] **Booking Dashboard** - View all active reservations
- [ ] **Arrival Confirmation System** - Mark customer arrivals/departures
- [ ] **Revenue Dashboard** - Track bookings and earnings
- [ ] **Auto-Release on Timeout** - Automatically release unreserved spots

---

## 6. Business Model

### Revenue Stream: Transparent Add-On Fee Per Booking
- **Model:** Fixed app convenience fee added on top of facility pricing
- **Fee Amount:** $1.50 per booking (Phase 1 MVP)
- **Strategy:** Model 3 - Transparent Add-On (see Decision Rationale below)

### Pricing Structure
- Facilities set their own rates (unchanged)
- App adds visible $1.50 convenience fee on user receipt
- Users see: Facility Price + $1.50 App Fee = Total Cost
- Payment collected when customer exits facility (after service delivered)

### Why Model 3 (Transparent Add-On)?

**Three Pricing Models Evaluated:**

1. **Model 1: Percentage Commission** (e.g., 15% of booking)
   - Pro: Scales with facility pricing
   - Con: Facilities see revenue loss, high adoption friction

2. **Model 2: Fixed Fee Per Booking** (e.g., $1.50 flat)
   - Pro: Simple, predictable
   - Con: Facilities still perceive cost, moderate friction

3. **Model 3: Transparent Add-On** ✅ **SELECTED**
   - Pro: Zero facility friction, new revenue channel perception, user transparency, competitive differentiation
   - Con: Requires clear user communication
   - **Facility Pitch:** "Your pricing stays the same. We add $1.50 so customers book through our app. You get new revenue, zero effort."

### Customer Segments
- **B2C (Drivers):** Free app, pay $1.50 convenience fee per booking
- **B2B (Facilities):** No fees, no integration costs, new revenue stream from app-driven customers

### Revenue Scaling
- **Phase 1 (MVP):** $1.50 fixed fee
- **Phase 2 (Post-validation):** Test price elasticity ($2.00 peak hours, $1.00 off-peak)
- **Phase 3 (Scale):** Loyalty discounts, premium subscription tiers (waive fees for subscribers)

---

## 7. Operational Workflow

### Booking Process
1. Driver discovers facility → selects → books spot
2. System reserves spot for 30 minutes (configurable)
3. Driver arrives within window
4. Arrival confirmed (facility/customer/mutual — define later)
5. Driver exits facility → payment processed
6. Spot automatically released if no-show after timer expires

### Spot Management
- App guarantees spot availability in system
- Facility owner responsible for actual physical spot management
- Real-time sync via desktop app prevents overselling

### Integration: Desktop App for Facilities
- Installed on facility computers
- Communicates real-time with mobile app
- Allows staff to:
  - Update available spot count
  - Adjust pricing
  - Confirm arrivals/departures
  - Manage reservations manually if needed

---

## 8. Market & Competitive Landscape

### Existing Competitors
- **Google Maps/Apple Maps:** Basic parking info, no booking/pricing transparency
- **ParkWhiz, SpotHero:** Parking booking platforms (but broader geographic scope)
- **Facility-Specific Apps:** Some garages have proprietary apps (fragmented)

### BMAD Parking Differentiation
- **Hyper-Local Focus:** Optimized for dense residential areas
- **Real-Time Availability + Pricing:** Transparent, side-by-side comparison
- **Reservation + Payment Flexibility:** Hold spot, pay on exit (reduces friction)
- **Facility Integration:** Desktop app for seamless real-time sync
- **Simple UX:** Purpose-built for one job (find & book parking fast)

---

## 9. Launch & Scope

### Geographic Scope
- **Phase 1 (MVP):** Local area only (your city/neighborhood) - test market
- **Phase 2:** Expand to neighboring areas
- **Phase 3:** Multi-city rollout

### Timeline (Estimated)
- **Month 1:** Onboard 5-10 parking facilities, test infrastructure
- **Month 2:** Soft launch with early users, gather feedback
- **Month 3:** Refine, iterate, prepare for expansion
- **Month 4+:** Evaluate expansion strategy

---

## 10. Key Technical Requirements

### Mobile App
- Real-time map interface (Google Maps/Mapbox integration)
- Push notifications (spot availability alerts)
- Payment processing (Stripe/PayPal integration)
- Reservation management
- User authentication

### Facility Desktop App
- Real-time inventory management interface
- Pricing editor
- Booking confirmation system
- Revenue dashboard
- API communication with mobile backend

### Backend Infrastructure
- Real-time database (spot availability)
- Booking system with timer/auto-release
- Payment processing integration
- Facility data management
- Analytics & reporting

---

## 11. Success Metrics (To Define)

- **Adoption:** # of drivers signed up
- **Usage:** Monthly bookings per driver
- **Facility Satisfaction:** % of facilities retained
- **Revenue:** Commission revenue per booking
- **Customer Satisfaction:** NPS & review ratings
- **Operational:** On-time payment processing, zero payment disputes

---

## 12. Risks & Mitigations

| Risk | Mitigation |
|------|-----------|
| Facility integration friction | Provide simple desktop app, ongoing support |
| Payment processing failures | Reliable payment processor, backup payment method |
| No-show disputes | Clear confirmation workflow, time-based auto-release |
| Customer acquisition | Free app, word-of-mouth in dense areas, targeted marketing |
| Facility adoption | Revenue-share model, free/low-cost initial integration |

---

## 13. Next Steps

1. **Facility Recruitment:** Approach 5-10 local parking facilities to participate in MVP
2. **Requirements Refinement:** Define arrival confirmation process, fee structure
3. **Technical Architecture:** Design mobile app, desktop app, backend infrastructure
4. **Development Roadmap:** Create sprint plan and feature priority order
5. **User Testing:** Begin conversations with target drivers for feedback

---

## 14. Appendix: Decision Points (TBD)

- [x] **Commission model: % or fixed amount?** → DECIDED: Model 3 (Transparent Add-On, $1.50 per booking)
- [ ] Arrival confirmation: Facility only? Mutual? Customer? (Define later)
- [ ] Pricing: Daily rate, hourly rate, or mixed?
- [ ] Cancellation policy: How late can customers cancel?
- [ ] Support channels: Chat, email, phone?
- [ ] Fee adjustment strategy: When/how to test $2.00 or dynamic pricing?

---

**Status:** Ready for development planning  
**Next Review:** After facility recruitment phase
