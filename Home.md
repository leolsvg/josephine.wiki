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

---

## 2. Booking Creation Flow (User Perspective)

```mermaid
flowchart TD
    A[User selects date] --> B[System fetches weekly schedule + exceptions]
    B --> C[Generate available slots]
    C --> D[Filter out past slots (based on current time)]
    D --> E[User selects slot]
    E --> F{Slot available?}
    F -- No --> G[Show error: slot taken/unavailable]
    F -- Yes --> H[Lock slot temporarily]
    H --> I[User confirms booking]
    I --> J[Create booking record with pending status]
    J --> K{Requires payment?}
    K -- No --> L[Set booking = confirmed]
    K -- Yes --> M[Redirect to payment gateway]
    M --> N{Payment success?}
    N -- Yes --> O[Set booking = confirmed]
    N -- No --> P[Cancel booking + release slot]
```

---

## 3. Checks During Booking Creation

When a user tries to create a booking:

### **Input validation**

* ✅ Date is valid and not in the past
* ✅ Time slot matches business hours (weekly schedule)
* ✅ Slot duration follows allowed intervals (e.g. 15, 30, 60 min)

### **Availability validation**

* ✅ Slot not already booked by another user
* ✅ Slot not blocked by an exception (holiday, maintenance, closed)
* ✅ Current time < slot start time

### **User validation**

* ✅ User exists and is authenticated
* ✅ User is allowed to book (role, account status, quota, etc.)

### **Business rules**

* ✅ Prevent double bookings by the same user on overlapping times
* ✅ Apply maximum booking per day/week/month if configured
* ✅ Apply cancellation/modification rules if user already has bookings

### **Payment validation (if enabled)**

* ✅ Payment required? → Redirect user to checkout
* ✅ Store payment transaction ID linked to booking
* ✅ Confirm booking only after payment success

---

## 4. Admin Flow (Optional)

```mermaid
flowchart TD
    A[Admin views bookings] --> B[Filter by date/user/status]
    B --> C{Conflict detected?}
    C -- Yes --> D[Resolve manually (cancel/modify)]
    C -- No --> E[Approve/confirm booking]
    E --> F[Notify user]
```

---

👉 Do you also want me to include **a sequence diagram** (step-by-step between User, System, DB, Payment) so you have both the user flow and technical flow?
