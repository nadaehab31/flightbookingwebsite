# Server Actions Contract: Flight Booking Website

**Feature**: 001-flight-booking-website  
**Date**: 2026-04-01

## Overview

All data mutations and queries are implemented as Next.js Server Actions. These are the internal contracts between the UI layer and the server-side logic.

---

## Flight Actions (`src/lib/actions/flights.ts`)

### `searchFlights(params)`

Search for available flights matching criteria.

**Input**:
```typescript
{
  departureCity: string       // Required, non-empty
  destinationCity: string     // Required, non-empty
  departureDate: string       // Required, ISO date format (YYYY-MM-DD)
  passengers: number          // Required, 1-9
  sortBy?: "price" | "duration" | "departure" | "stops"  // Default: "price"
  sortOrder?: "asc" | "desc"  // Default: "asc"
}
```

**Output** (success):
```typescript
{
  success: true
  flights: Array<{
    id: number
    airline: string
    flightNumber: string
    departureCity: string
    departureAirport: string
    destinationCity: string
    destinationAirport: string
    departureTime: string       // ISO datetime
    arrivalTime: string         // ISO datetime
    durationMinutes: number
    stops: number
    pricePerPassenger: number
    availableSeats: number
  }>
  totalResults: number
}
```

**Output** (error):
```typescript
{
  success: false
  error: string               // User-friendly error message
}
```

**Auth**: Not required (public).

---

## Booking Actions (`src/lib/actions/bookings.ts`)

### `createBooking(params)`

Create a new booking for a selected flight.

**Input**:
```typescript
{
  flightId: number                  // Required, must reference existing flight
  idempotencyToken: string          // Required, unique per booking attempt
  passengers: Array<{
    firstName: string               // Required, 1-100 chars
    lastName: string                // Required, 1-100 chars
    dateOfBirth: string             // Required, ISO date, must be in the past
    documentType: "passport" | "id_card"
    documentNumber: string          // Required, 5-20 alphanumeric chars
  }>                                // At least 1 passenger
}
```

**Output** (success):
```typescript
{
  success: true
  bookingReference: string          // 6-char alphanumeric (e.g., "A3BX7K")
  bookingId: number
}
```

**Output** (error):
```typescript
{
  success: false
  error: string
  code?: "FLIGHT_UNAVAILABLE" | "INSUFFICIENT_SEATS" | "DUPLICATE_BOOKING" | "VALIDATION_ERROR"
}
```

**Auth**: Required. Uses `auth()` to get userId.

---

### `getUserBookings()`

Retrieve all bookings for the authenticated user.

**Input**: None (userId from auth context).

**Output**:
```typescript
{
  success: true
  bookings: Array<{
    id: number
    bookingReference: string
    status: "confirmed" | "completed" | "cancelled"
    bookingDate: string             // ISO datetime
    totalPrice: number
    flight: {
      airline: string
      flightNumber: string
      departureCity: string
      destinationCity: string
      departureTime: string
      arrivalTime: string
    }
    passengerCount: number
  }>
}
```

**Auth**: Required.

---

### `getBookingDetail(bookingId)`

Retrieve full details of a specific booking.

**Input**:
```typescript
{
  bookingId: number                 // Required
}
```

**Output**:
```typescript
{
  success: true
  booking: {
    id: number
    bookingReference: string
    status: "confirmed" | "completed" | "cancelled"
    bookingDate: string
    cancelledAt: string | null
    totalPrice: number
    flight: {
      id: number
      airline: string
      flightNumber: string
      departureCity: string
      departureAirport: string
      destinationCity: string
      destinationAirport: string
      departureTime: string
      arrivalTime: string
      durationMinutes: number
      stops: number
      pricePerPassenger: number
    }
    passengers: Array<{
      id: number
      firstName: string
      lastName: string
      dateOfBirth: string
      documentType: string
      documentNumber: string
    }>
  }
}
```

**Auth**: Required. Must verify booking belongs to authenticated user.

---

### `cancelBooking(bookingId)`

Cancel an upcoming (confirmed) booking.

**Input**:
```typescript
{
  bookingId: number                 // Required
}
```

**Output** (success):
```typescript
{
  success: true
  message: string                   // "Booking cancelled successfully"
}
```

**Output** (error):
```typescript
{
  success: false
  error: string
  code?: "NOT_FOUND" | "ALREADY_CANCELLED" | "PAST_FLIGHT" | "UNAUTHORIZED"
}
```

**Auth**: Required. Must verify booking belongs to authenticated user and flight is in the future.

---

## Profile Actions (`src/lib/actions/profile.ts`)

### `getUserProfile()`

Retrieve the authenticated user's profile.

**Input**: None (userId from auth context).

**Output**:
```typescript
{
  success: true
  profile: {
    clerkUserId: string
    name: string                    // From Clerk
    email: string                   // From Clerk
    imageUrl: string | null         // From Clerk
    phone: string | null            // From UserProfile
    preferredCurrency: string       // From UserProfile
  }
}
```

**Auth**: Required.

---

### `updateProfile(params)`

Update the authenticated user's supplementary profile data.

**Input**:
```typescript
{
  phone?: string                    // Optional, E.164 format if provided
  preferredCurrency?: string        // Optional, one of: USD, EUR, GBP, AED
}
```

**Output** (success):
```typescript
{
  success: true
  message: string                   // "Profile updated successfully"
}
```

**Output** (error):
```typescript
{
  success: false
  error: string
}
```

**Auth**: Required.
