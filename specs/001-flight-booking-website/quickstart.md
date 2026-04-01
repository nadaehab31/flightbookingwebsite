# Quickstart: Flight Booking Website

**Feature**: 001-flight-booking-website  
**Date**: 2026-04-01

## Prerequisites

- Node.js 20+
- pnpm (recommended) or npm
- A Clerk account with an application configured (https://clerk.com)
- A Neon database provisioned (https://neon.tech)

## Setup

### 1. Create Next.js project

```bash
pnpm create next-app@latest . --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"
```

### 2. Install dependencies

```bash
# Core
pnpm add @clerk/nextjs drizzle-orm @neondatabase/serverless

# UI
pnpm add tailwindcss-animate class-variance-authority clsx tailwind-merge lucide-react sonner

# Validation
pnpm add zod

# Dev
pnpm add -D drizzle-kit @types/node dotenv
pnpm add -D vitest @vitejs/plugin-react
pnpm add -D playwright @playwright/test
```

### 3. Initialize shadcn/ui

```bash
pnpm dlx shadcn@latest init
pnpm dlx shadcn@latest add button card input label select dialog table badge skeleton sheet separator
```

### 4. Environment variables

Create `.env.local`:

```env
# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/dashboard
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/dashboard

# Neon Database
DATABASE_URL=postgresql://user:password@ep-xxx.region.aws.neon.tech/dbname?sslmode=require
```

### 5. Database setup

```bash
# Push schema to Neon
pnpm drizzle-kit push

# Seed flight data
pnpm tsx src/db/seed.ts
```

### 6. Run development server

```bash
pnpm dev
```

Open http://localhost:3000

## Key Development Commands

| Command | Purpose |
|---------|---------|
| `pnpm dev` | Start development server |
| `pnpm build` | Production build |
| `pnpm drizzle-kit push` | Push schema changes to database |
| `pnpm drizzle-kit studio` | Open Drizzle Studio (DB browser) |
| `pnpm tsx src/db/seed.ts` | Seed flight data |
| `pnpm vitest` | Run unit tests |
| `pnpm playwright test` | Run E2E tests |

## Deployment (Vercel)

1. Push code to GitHub repository.
2. Connect repository to Vercel.
3. Add environment variables in Vercel dashboard (same as `.env.local`).
4. Deploy. Vercel auto-detects Next.js and builds accordingly.
5. Run `pnpm drizzle-kit push` against the production `DATABASE_URL` for initial schema setup.
