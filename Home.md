# Technologies

| Technology | Purpose / Usage |
|------------|----------------|
| **Next.js** | Frontend framework for both the website and booking system; supports server-side rendering, static pages, and API routes |
| **React** | UI library used in the frontend for dynamic components and booking form |
| **PostgreSQL** | Relational database for storing bookings, users, and website content |
| **Drizzle ORM** | Type-safe ORM for interacting with PostgreSQL in the backend |
| **Redis** | Caching and rate limiting for the booking system |
| **Resend** | Transactional email service for booking confirmations and notifications |
| **TailwindCSS** | Styling framework for consistent UI design |
| **shadcn/ui** | Prebuilt, customizable React components and UI primitives on top of TailwindCSS |
| **Zod** | Schema validation for form inputs and server-side data validation |
| **Temporal (JS)** | Handling date and time operations safely with timezones (Europe/Paris) |

# Infrastructure

| Component | Purpose | Notes |
|-----------|---------|-------|
| **Vercel Hosting** | Frontend and serverless functions | Handles both website pages and booking API routes; global CDN for fast delivery |
| **Supabase (PostgreSQL + Auth)** | Booking & user data | Stores bookings, users, website settings (menus, events, etc.), and audit logs; handles user authentication |
| **Redis (Upstash)** | Rate limiting / caching | Stores booking attempt counters (max 5/hour) or frequently accessed website data |
| **Resend** | Transactional emails | Sends booking confirmations and admin notifications |

# Database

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

```mermaid
flowchart TD

  %% -----------------------------
  %% Block declarations
  %% -----------------------------
  subgraph UI[Client-Side]
    A[User fills booking form]
    B[Form validation]
    C[Calendar and slot picker with only valid dates and times]
    BErr[Show field errors]
    D[Submit booking]
    UIOk[Show success with pending to success state]
    UIErr[Show error message]
  end

  subgraph Server[Server-Side]
    E[Re-validate inputs]
    EErr[Return validation error]
    F[Rate limit check, max 5 per hour]
    G[Check duplicates on email or phone, date, and time]
    H[Check effective schedule from weekly plus exceptions]
    I[Check guests limit]
    M[Check service capacity limit]
    N[Check slot 1 hour capacity limit]
    J[Atomic booking insert inside transaction]
    K[Send confirmation emails to user and admin]
    L[Return success]
    Err[Reject request]
  end

  %% -----------------------------
  %% Relations
  %% -----------------------------
  A --> B
  B -->|Valid| C
  B -->|Invalid| BErr
  C --> D

  D --> E
  E -->|Fail| EErr
  E --> F
  F -->|Exceeded| Err
  F --> G
  G -->|Exists| Err
  G --> H
  H -->|Closed| Err
  H --> I
  I --> M
  M --> N
  I -->|Exceeded| Err
  M -->|Exceeded| Err
  N -->|Exceeded| Err
  I --> J
  J --> K
  K --> L

  L --> UIOk
  EErr --> UIErr
  Err --> UIErr
  J -->|Fail| UIErr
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
Phone | string | ✅ | E.164 format
Email | string | ✅ | max 100, regex
Number of Guests | number | ✅ | min 1, max = min(settings.maxGuestsPerBooking, 10)
Date | string | ✅ | ISO date string<br/>Europe/Paris<br/>UI prevents invalid dates:<br/>- past dates<br/>- > 1 month in the future<br/>- dates not in effective schedule
Time | string (Europe/Paris) | ✅ | ISO time string<br/>Europe/Paris<br/>UI prevents invalid times:<br/>- past times<br/>- slots not in effective schedule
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

## 5. Admin

- Admins should be warned of capacity overload when they try to add a booking (phone call)