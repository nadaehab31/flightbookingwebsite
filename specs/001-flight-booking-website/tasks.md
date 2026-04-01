# Tasks: Flight Booking Website

**Input**: Design documents from `/specs/001-flight-booking-website/`
**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/

**Note**: Project already initialized in `ai-app/` with Next.js 16, Clerk, Prisma 7.6, Tailwind CSS 4. Tasks use Prisma (user request) instead of Drizzle ORM from original plan.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Complete project initialization, install remaining dependencies, configure tooling

- [X] T001 Install UI dependencies (shadcn/ui, lucide-react, sonner, zod, clsx, tailwind-merge, class-variance-authority) in ai-app/package.json
- [X] T002 Initialize shadcn/ui and add base components (button, card, input, label, select, dialog, table, badge, skeleton, sheet, separator) in ai-app/
- [X] T003 [P] Configure environment variables in ai-app/.env.local (Clerk keys, DATABASE_URL for Neon)
- [X] T004 [P] Create shared utility functions (cn helper, booking reference generator) in ai-app/app/lib/utils.ts
- [X] T005 [P] Create Zod validation schemas for all entities (flight search, passenger, booking, profile) in ai-app/app/lib/validators.ts

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Database schema, Prisma client, auth middleware, layout — MUST complete before user stories

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [X] T006 Define Prisma schema with all entities (Flight, Booking, Passenger, UserProfile) including relations, indexes, and enums in ai-app/prisma/schema.prisma
- [X] T007 Configure Prisma client instantiation with Neon serverless connection in ai-app/app/lib/prisma.ts
- [X] T008 Run Prisma migration to push schema to Neon database (npx prisma db push)
- [X] T009 Create flight seed script with realistic data (20+ flights across major city pairs, airlines, dates, prices) in ai-app/prisma/seed.ts
- [X] T010 Add seed script to package.json and execute seeding (npx prisma db seed) in ai-app/package.json
- [X] T011 [P] Configure Clerk middleware with protected route patterns (/booking/*, /dashboard, /profile, /bookings/*) in ai-app/middleware.ts
- [X] T012 [P] Create root layout with ClerkProvider, Tailwind, Sonner toast provider, and metadata in ai-app/app/layout.tsx
- [X] T013 [P] Create responsive navbar component with auth-aware navigation (sign-in/sign-up vs dashboard/profile/sign-out) in ai-app/app/components/navbar.tsx
- [X] T014 [P] Create footer component with placeholder links in ai-app/app/components/footer.tsx

**Checkpoint**: Database seeded, auth middleware active, layout with navbar/footer renders — ready for user stories

---

## Phase 3: User Story 1 — Search and Book a Flight (Priority: P1) 🎯 MVP

**Goal**: Users can search flights, view results, select a flight, enter passenger details, and receive a booking confirmation

**Independent Test**: Search for "Dubai → London", select a flight, fill passenger form, confirm booking — receive a booking reference

### Implementation for User Story 1

- [X] T015 [US1] Create searchFlights server action (query Prisma by city, date, passengers, sort/filter) in ai-app/app/lib/actions/flights.ts
- [X] T016 [US1] Create createBooking server action (validate, check seats, generate reference, create booking + passengers in transaction, decrement seats) in ai-app/app/lib/actions/bookings.ts
- [X] T017 [P] [US1] Create FlightSearchForm component (departure, destination, date, passengers inputs with Zod validation) in ai-app/app/components/flight-search-form.tsx
- [X] T018 [P] [US1] Create FlightCard component (airline, times, duration, stops, price, select button) in ai-app/app/components/flight-card.tsx
- [X] T019 [US1] Build homepage with hero section and FlightSearchForm in ai-app/app/page.tsx
- [X] T020 [US1] Build flight search results page with FlightCard list, sort/filter controls, empty state, and loading skeleton in ai-app/app/flights/page.tsx
- [X] T021 [P] [US1] Create BookingForm component (dynamic passenger fields, document type/number, form validation, idempotency token, submit with loading state) in ai-app/app/components/booking-form.tsx
- [X] T022 [US1] Build booking page with flight summary and BookingForm for selected flight in ai-app/app/booking/[flightId]/page.tsx
- [X] T023 [US1] Build booking confirmation page showing reference number, flight details, and passenger summary in ai-app/app/booking/confirmation/[bookingId]/page.tsx

**Checkpoint**: Full search → book flow works. User can search flights, select one, enter passenger details, and receive a confirmed booking reference.

---

## Phase 4: User Story 2 — User Registration and Authentication (Priority: P2)

**Goal**: Users can sign up, sign in, sign out, and are redirected to protected routes appropriately

**Independent Test**: Register new account, land on dashboard, sign out, try accessing /dashboard — get redirected to sign-in

### Implementation for User Story 2

- [X] T024 [P] [US2] Create Clerk sign-in page with catch-all route in ai-app/app/sign-in/[[...sign-in]]/page.tsx
- [X] T025 [P] [US2] Create Clerk sign-up page with catch-all route in ai-app/app/sign-up/[[...sign-up]]/page.tsx
- [X] T026 [US2] Build user dashboard page with welcome message, upcoming flights summary, and quick action links in ai-app/app/dashboard/page.tsx
- [X] T027 [US2] Create ensureUserProfile server action to auto-create UserProfile on first authenticated access in ai-app/app/lib/actions/profile.ts

**Checkpoint**: Auth flow complete. Sign up → dashboard → sign out → protected route redirect all work.

---

## Phase 5: User Story 3 — User Profile and Booking History (Priority: P3)

**Goal**: Authenticated users can view/edit profile info and browse their booking history

**Independent Test**: Sign in, navigate to profile, update phone number, navigate to booking history — see list of bookings with status badges

### Implementation for User Story 3

- [X] T028 [US3] Create getUserProfile and updateProfile server actions in ai-app/app/lib/actions/profile.ts
- [X] T029 [US3] Create getUserBookings server action (list bookings with flight info, sorted by date desc) in ai-app/app/lib/actions/bookings.ts
- [X] T030 [P] [US3] Create ProfileForm component (name from Clerk, phone, preferred currency, save with validation) in ai-app/app/components/profile-form.tsx
- [X] T031 [P] [US3] Create BookingCard component (reference, route, date, status badge, link to details) in ai-app/app/components/booking-card.tsx
- [X] T032 [US3] Build profile page with ProfileForm in ai-app/app/profile/page.tsx
- [X] T033 [US3] Build booking history page with BookingCard list and empty state in ai-app/app/bookings/page.tsx

**Checkpoint**: Profile editable, booking history displays all user bookings with correct status indicators.

---

## Phase 6: User Story 4 — Manage Bookings (Priority: P4)

**Goal**: Users can view full booking details and cancel upcoming bookings

**Independent Test**: Navigate to a confirmed booking, view full details with passengers, click cancel, confirm — status updates to "Cancelled"

### Implementation for User Story 4

- [X] T034 [US4] Create getBookingDetail and cancelBooking server actions (with ownership check, status validation, seat restoration) in ai-app/app/lib/actions/bookings.ts
- [X] T035 [P] [US4] Create CancelBookingDialog component (confirmation dialog with cancel action and loading state) in ai-app/app/components/cancel-booking-dialog.tsx
- [X] T036 [US4] Build booking detail page with flight info, passenger list, status, and conditional cancel button in ai-app/app/bookings/[bookingId]/page.tsx

**Checkpoint**: Full booking lifecycle. View detail → cancel upcoming booking → status updates → reflected in history.

---

## Phase 7: User Story 5 — Responsive and User-Friendly Interface (Priority: P5)

**Goal**: All pages render correctly on mobile/tablet/desktop with loading states, error messages, and visual feedback

**Independent Test**: Access every page on 320px, 768px, and 1440px widths — layouts adapt, all interactive elements are accessible, loading states appear during async operations

### Implementation for User Story 5

- [X] T037 [US5] Add responsive breakpoints and mobile navigation (Sheet-based hamburger menu) to navbar in ai-app/app/components/navbar.tsx
- [X] T038 [US5] Add loading.tsx files with Skeleton components for all route groups (flights, booking, bookings, dashboard, profile) in ai-app/app/*/loading.tsx
- [X] T039 [US5] Add error.tsx files with user-friendly error messages and retry buttons for all route groups in ai-app/app/*/error.tsx
- [X] T040 [US5] Review and refine responsive layouts across all pages (grid adjustments, spacing, typography scaling) in ai-app/app/

**Checkpoint**: All pages responsive 320px–2560px, loading indicators on async operations, clear error/success feedback everywhere.

---

## Phase 8: Polish & Cross-Cutting Concerns

**Purpose**: Final quality improvements and deployment readiness

- [X] T041 Add not-found.tsx global 404 page in ai-app/app/not-found.tsx
- [X] T042 Verify duplicate booking prevention (disabled submit + idempotency token) works end-to-end
- [X] T043 Review all server actions for proper auth checks, input validation, and error handling
- [X] T044 Configure Vercel deployment settings and verify production build (next build) succeeds

---

## Dependencies

```
Phase 1 (Setup) → Phase 2 (Foundational) → Phases 3-7 (User Stories)

Phase 2 must fully complete before any user story begins.

Phase 3 (US1: Search & Book) — no user story dependencies, MVP standalone
Phase 4 (US2: Auth) — no dependency on US1 (Clerk is independent)
Phase 5 (US3: Profile & History) — depends on US1 (needs bookings), US2 (needs auth)
Phase 6 (US4: Manage Bookings) — depends on US3 (needs booking history page)
Phase 7 (US5: Responsive UI) — depends on all UI being built (US1-US4)

Phase 8 (Polish) — after all user stories complete
```

## Parallel Execution Opportunities

**Within Phase 1**: T003, T004, T005 can all run in parallel
**Within Phase 2**: T011, T012, T013, T014 can run in parallel (after T006-T010)
**Phase 3 + Phase 4**: US1 and US2 can be implemented in parallel (independent)
**Within Phase 3**: T017, T018, T021 (components) can run in parallel
**Within Phase 5**: T030, T031 (components) can run in parallel

## Implementation Strategy

1. **MVP (Phase 1-3)**: Setup + Foundation + Flight Search & Booking = working product
2. **Auth layer (Phase 4)**: Adds user accounts and protected routes
3. **User features (Phase 5-6)**: Profile management and booking lifecycle
4. **Polish (Phase 7-8)**: Responsive refinement and deployment

**Suggested MVP scope**: Phases 1-3 (T001-T023) — delivers a fully functional flight search and booking system.
