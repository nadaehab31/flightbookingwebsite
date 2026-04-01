# Page Routes Contract: Flight Booking Website

**Feature**: 001-flight-booking-website  
**Date**: 2026-04-01

## Overview

All user-facing pages in the Next.js App Router. Defines the URL structure, auth requirements, and page purpose.

---

## Public Routes (no auth required)

| Route | Page | Purpose |
|-------|------|---------|
| `/` | Homepage | Flight search form, hero section |
| `/flights?departure={city}&destination={city}&date={YYYY-MM-DD}&passengers={n}` | Search Results | Display matching flights with sort/filter |
| `/sign-in` | Sign In | Clerk-hosted sign-in component |
| `/sign-up` | Sign Up | Clerk-hosted sign-up component |

## Protected Routes (auth required)

| Route | Page | Purpose |
|-------|------|---------|
| `/booking/:flightId` | Booking Form | Enter passenger details for selected flight |
| `/booking/confirmation/:bookingId` | Booking Confirmation | Display booking reference and summary |
| `/dashboard` | User Dashboard | Overview with upcoming flights and quick actions |
| `/profile` | User Profile | View/edit personal information |
| `/bookings` | Booking History | List all user bookings with status |
| `/bookings/:bookingId` | Booking Detail | Full booking details with cancel option |

## Middleware Protection

```
Protected path patterns:
  - /booking/*
  - /dashboard
  - /profile
  - /bookings/*

Redirect on unauthenticated access: /sign-in
```

## Navigation Structure

```
Navbar (all pages):
  - Logo → /
  - Search Flights → /
  - [Authenticated]:
    - Dashboard → /dashboard
    - My Bookings → /bookings
    - Profile → /profile
    - Sign Out (Clerk)
  - [Unauthenticated]:
    - Sign In → /sign-in
    - Sign Up → /sign-up

Footer (all pages):
  - About, Contact, Terms (static/placeholder)
```
