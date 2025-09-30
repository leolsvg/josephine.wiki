# 📖 Booking System Documentation

## 1. Database Schema (ERD)

```mermaid
erDiagram
    BOOKINGS {
      int id PK
      datetime date
      datetime time
      string name
      string email
      string phone
      int guests
      string notes "nullable"
      string status "present | absent | pending | canceled"
    }

    WEEKLY {
      int id PK
      int day "0..6 sunday"
      time start
      time end
    }

    EXCEPTIONS {
      int id PK
      date from
      date to "nullable"
      json periods "default []"
      string note "nullable"
    }

    SETTINGS {
      int id PK "always 1"
      int max_capacity_per_slot
      int max_capacity_per_service
      int max_guests_per_booking
    }

    MENUS {
      int id PK
      int description
      int category
      int price
      string service "midi | soir"
    }
```

# Booking Creation Flow

## 1. Effective Schedule
- Computed from <strong>weekly schedule + exceptions.
- Used to determine available dates and times.

## 2. Client-Side Validation

Perform validation in the UI with per-field feedback.

Field | Type | Required | Constraints
-- | -- | -- | --
Name | string | ✅ | min 1, max 100
Phone | string | ✅ | min 1, E.164 format
Email | string | ✅ | min 1, max 100, regex
Number of Guests | number | ✅ | min 1, max = min(settings.maxGuestsPerBooking, 10)
Date | string (Europe/Paris) | ✅ | ISO date string- UI prevents invalid dates:• past dates• > 1 month in the future• dates not in effective schedule
Time | string (Europe/Paris) | ✅ | ISO time string- UI prevents invalid times:• past times• slots not in effective schedule
Notes | string | ❌ | max 500


UI behavior:
- Calendar picker disables unavailable dates.
- Slot picker only shows available times.

## 3. Server-Side Validation

Re-validate all client-side rules plus additional checks:

1. Rate Limiting
  - Max 5 bookings per hour per client.
1. Duplicate Booking Prevention
  - Reject if same email + date + time already exists.
1. Schedule Validation
  - Ensure selected date &amp; time are open in the <strong>effective schedule
1. Guest &amp; Capacity Validation
  - guests &lt;= min(settings.maxGuestsPerBooking, 10)
  - Total guests for a 1-hour slot ≤ settings.maxCapacityPerHour
  - Slots are bucketed based on the <strong>start of the effective period</strong> the booking falls into.
1. Atomic Insert
  - Capacity check and booking insert are performed in a single transaction to avoid race conditions.

## 4. Booking Creation

If all checks pass:

1. Insert booking into database (transactional).</p>
2. Send confirmation emails to:
  - User
  - Admin
3. Update UI states:
  - Pending → Success
  - Error → Show field-specific or global error messages

Ensure logs &amp; monitoring for:

- Rate limit violations
- Capacity conflicts
- Duplicate attempts
