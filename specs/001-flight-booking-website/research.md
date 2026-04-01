# Research: Flight Booking Website

**Feature**: 001-flight-booking-website  
**Date**: 2026-04-01

## Research Tasks

### 1. Clerk + Next.js App Router Integration

**Decision**: Use `@clerk/nextjs` SDK with App Router middleware pattern.

**Rationale**: Clerk provides a first-class Next.js SDK (`@clerk/nextjs`) that supports the App Router natively. It includes `<ClerkProvider>`, `<SignIn>`, `<SignUp>` components, `auth()` helper for server components/actions, and `clerkMiddleware()` for route protection. This avoids building custom auth flows entirely and integrates with Clerk's hosted user management, social login, and session handling.

**Key integration points**:
- `middleware.ts` at project root using `clerkMiddleware()` to protect routes
- `<ClerkProvider>` wrapping the root layout
- `auth()` in server actions to get the authenticated user's Clerk ID
- `currentUser()` in server components for user display info
- Clerk webhook or `auth().userId` to link Clerk users to the application database

**Alternatives considered**:
- NextAuth.js: More flexible but requires significantly more configuration. Would need to set up providers, database adapters, and session management manually. Clerk provides a complete hosted solution.
- Custom JWT auth: Too much effort for MVP; security risks from rolling custom auth.

---

### 2. Neon Serverless Postgres + Drizzle ORM

**Decision**: Use `@neondatabase/serverless` driver with Drizzle ORM for type-safe database access.

**Rationale**: Neon provides serverless Postgres that works well with Vercel's serverless functions. The `@neondatabase/serverless` driver uses HTTP/WebSocket connections suitable for serverless environments (no persistent connection pool needed). Drizzle ORM provides type-safe schema definitions and queries with minimal overhead and excellent TypeScript support. Drizzle's schema-as-code approach makes migrations straightforward.

**Key integration points**:
- `drizzle-orm` + `drizzle-kit` for schema management and migrations
- `@neondatabase/serverless` as the Postgres driver
- Connection string stored in `DATABASE_URL` environment variable
- `drizzle-kit push` for development, `drizzle-kit migrate` for production
- Schema defined in `src/db/schema.ts` using Drizzle's TypeScript API

**Alternatives considered**:
- Prisma: More popular but heavier runtime, larger cold starts on serverless. Drizzle is lighter and has better serverless performance.
- Raw SQL with `pg` driver: No type safety, more error-prone, slower development. Not suitable for a project with multiple entities.
- `@vercel/postgres`: Tied to Vercel's Postgres offering. User specified Neon specifically.

---

### 3. Next.js Server Actions for Data Mutations

**Decision**: Use Next.js Server Actions for all data mutations (booking creation, cancellation, profile updates).

**Rationale**: Server Actions are the recommended pattern in Next.js App Router for form submissions and data mutations. They run on the server, have direct database access, integrate with React's form handling and `useActionState`/`useFormStatus`, and eliminate the need for a separate API layer. Combined with Zod validation, they provide type-safe, secure data handling.

**Key patterns**:
- Server actions in `src/lib/actions/` directory with `"use server"` directive
- Zod schemas in `src/lib/validators.ts` for input validation
- `revalidatePath()` for cache invalidation after mutations
- `auth()` from Clerk in each action for authentication checks

**Alternatives considered**:
- API Routes (Route Handlers): Still valid but adds unnecessary HTTP layer for same-origin mutations. Server Actions are simpler for form-based interactions.
- tRPC: Adds complexity and another layer of abstraction. Overkill for a straightforward CRUD application.

---

### 4. UI Framework: Tailwind CSS + shadcn/ui

**Decision**: Use Tailwind CSS for utility-first styling with shadcn/ui for pre-built accessible components.

**Rationale**: Tailwind CSS is the default styling solution for Next.js projects and provides rapid UI development. shadcn/ui provides high-quality, accessible, customizable components (buttons, cards, dialogs, forms, tables, toasts) that are copied into the project (not installed as a dependency). This gives full control over components while maintaining consistency.

**Key components needed**:
- Button, Card, Input, Select, Label, Dialog, Table, Badge, Toast/Sonner, Skeleton (loading), Sheet (mobile nav)
- Form components integrated with React Hook Form + Zod

**Alternatives considered**:
- MUI/Ant Design: Heavier bundle size, opinionated styling that fights Tailwind. Not ideal for serverless/edge.
- Headless UI + custom styles: More work for similar results. shadcn/ui provides better defaults.
- CSS Modules: Less productive than Tailwind for rapid prototyping.

---

### 5. Flight Data Strategy

**Decision**: Pre-populated seed data in the Neon database for v1. No external API integration.

**Rationale**: Per the spec assumptions, real-time airline integration is out of scope for v1. Flight data will be seeded into the database with realistic entries covering multiple routes, airlines, dates, and price ranges. A seed script (`src/db/seed.ts`) will populate the flights table. This allows the full booking flow to function without external dependencies.

**Key details**:
- Seed script generates flights for major city pairs with varying dates, times, and prices
- Flights table includes airline, departure/destination airports and cities, times, duration, stops, price, and available seats
- Search queries filter by city, date, and passengers (checking available seats)

**Alternatives considered**:
- External flight API (Amadeus, Skyscanner): Adds complexity, API key management, rate limits, and cost. Not needed for MVP.
- Hardcoded JSON: Too rigid, doesn't exercise database queries. Seed data in Postgres is more realistic.

---

### 6. Duplicate Booking Prevention

**Decision**: Use client-side form disable on submit + server-side idempotency check via a unique booking token.

**Rationale**: The spec requires preventing duplicate bookings (FR-017). Client-side: disable the submit button after first click and show a loading state. Server-side: generate a unique idempotency token on the booking form page, include it in the submission, and check for existing bookings with that token before creating a new one. This covers both UI-level and network-level duplicate prevention.

**Alternatives considered**:
- Database unique constraint only: Doesn't provide good UX feedback for duplicates.
- Client-side only: Insufficient; network retries could still cause duplicates.

---

### 7. Booking Reference Generation

**Decision**: Generate a 6-character alphanumeric uppercase booking reference (e.g., `A3BX7K`), checked for uniqueness at the database level.

**Rationale**: Airline-style booking references are short, memorable, and user-friendly. A 6-character alphanumeric code provides 2.1 billion combinations — more than sufficient for the application's scale. Uniqueness is enforced via a database unique constraint.

**Alternatives considered**:
- UUID: Too long and not user-friendly for verbal communication or manual entry.
- Auto-increment ID: Sequential IDs expose business data (total booking count) and are guessable.
