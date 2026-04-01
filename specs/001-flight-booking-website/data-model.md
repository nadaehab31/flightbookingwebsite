# Data Model: Flight Booking Website

**Feature**: 001-flight-booking-website  
**Date**: 2026-04-01

## Entities

### Flight

Represents an available air travel option.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | serial | PK, auto-increment | Internal identifier |
| airline | text | NOT NULL | Airline name (e.g., "Emirates", "Delta") |
| flightNumber | text | NOT NULL | Airline flight number (e.g., "EK301") |
| departureCity | text | NOT NULL | Departure city name |
| departureAirport | text | NOT NULL | IATA airport code (e.g., "DXB") |
| destinationCity | text | NOT NULL | Destination city name |
| destinationAirport | text | NOT NULL | IATA airport code (e.g., "LHR") |
| departureTime | timestamp | NOT NULL | Scheduled departure date/time (UTC) |
| arrivalTime | timestamp | NOT NULL | Scheduled arrival date/time (UTC) |
| durationMinutes | integer | NOT NULL | Flight duration in minutes |
| stops | integer | NOT NULL, DEFAULT 0 | Number of stops (0 = direct) |
| pricePerPassenger | decimal(10,2) | NOT NULL | Price per passenger in USD |
| availableSeats | integer | NOT NULL | Number of remaining available seats |
| createdAt | timestamp | NOT NULL, DEFAULT now() | Record creation timestamp |

**Indexes**: `(departureCity, destinationCity, departureTime)` for search queries.

---

### Booking

Represents a confirmed reservation linking a user to a flight.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | serial | PK, auto-increment | Internal identifier |
| bookingReference | text | NOT NULL, UNIQUE | 6-char alphanumeric reference (e.g., "A3BX7K") |
| userId | text | NOT NULL | Clerk user ID (foreign key to Clerk's user system) |
| flightId | integer | NOT NULL, FK → Flight.id | Associated flight |
| totalPrice | decimal(10,2) | NOT NULL | Total price (pricePerPassenger × passenger count) |
| status | text | NOT NULL, DEFAULT 'confirmed' | One of: confirmed, completed, cancelled |
| idempotencyToken | text | UNIQUE | Token for duplicate submission prevention |
| bookingDate | timestamp | NOT NULL, DEFAULT now() | When the booking was created |
| cancelledAt | timestamp | NULL | When the booking was cancelled (if applicable) |
| createdAt | timestamp | NOT NULL, DEFAULT now() | Record creation timestamp |
| updatedAt | timestamp | NOT NULL, DEFAULT now() | Record last update timestamp |

**Indexes**: `(userId)` for booking history queries, `(bookingReference)` for lookup by reference.

---

### Passenger

Represents an individual traveler on a booking.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | serial | PK, auto-increment | Internal identifier |
| bookingId | integer | NOT NULL, FK → Booking.id, ON DELETE CASCADE | Associated booking |
| firstName | text | NOT NULL | Passenger first name |
| lastName | text | NOT NULL | Passenger last name |
| dateOfBirth | date | NOT NULL | Passenger date of birth |
| documentType | text | NOT NULL | "passport" or "id_card" |
| documentNumber | text | NOT NULL | Passport or ID number |
| createdAt | timestamp | NOT NULL, DEFAULT now() | Record creation timestamp |

---

### UserProfile

Represents additional profile data for authenticated users (supplements Clerk's user data).

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | serial | PK, auto-increment | Internal identifier |
| clerkUserId | text | NOT NULL, UNIQUE | Clerk user ID (links to Clerk's user system) |
| phone | text | NULL | Phone number |
| preferredCurrency | text | DEFAULT 'USD' | Preferred display currency |
| createdAt | timestamp | NOT NULL, DEFAULT now() | Record creation timestamp |
| updatedAt | timestamp | NOT NULL, DEFAULT now() | Record last update timestamp |

**Note**: Name and email are managed by Clerk and accessed via the Clerk API. UserProfile stores supplementary fields only.

---

## Relationships

```
UserProfile (clerkUserId) ──1:N──> Booking (userId)
Flight (id) ──1:N──> Booking (flightId)
Booking (id) ──1:N──> Passenger (bookingId) [CASCADE DELETE]
```

- A user can have zero or more bookings.
- A flight can have zero or more bookings.
- A booking has one or more passengers.
- Deleting a booking cascades to its passengers.

## State Transitions

### Booking Status

```
confirmed ──[departure date passes]──> completed
confirmed ──[user cancels]──> cancelled
```

- **confirmed**: Booking is active for an upcoming flight.
- **completed**: Flight departure date has passed. Transition can be handled by a scheduled check or computed at query time.
- **cancelled**: User explicitly cancelled the booking. Sets `cancelledAt` timestamp.
- Cancelled and completed bookings cannot transition to any other state.

## Validation Rules

| Entity | Field | Rule |
|--------|-------|------|
| Passenger | firstName, lastName | Non-empty, max 100 characters, alphabetic + spaces/hyphens |
| Passenger | dateOfBirth | Must be a valid past date |
| Passenger | documentNumber | Non-empty, alphanumeric, 5-20 characters |
| Booking | totalPrice | Must equal flight.pricePerPassenger × number of passengers |
| Booking | flightId | Referenced flight must exist and have enough availableSeats |
| UserProfile | phone | Optional; if provided, valid E.164 format |
| UserProfile | preferredCurrency | Must be a supported currency code (USD, EUR, GBP, AED) |
