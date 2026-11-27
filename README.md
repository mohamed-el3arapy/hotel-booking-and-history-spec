# Skyscanner-Inspired Travel & Hotel Booking Platform ✈️🏨

A full-featured travel aggregator and booking platform inspired by **Skyscanner**, enabling users to search, filter, compare, and book both **Hotels** and **Flights** seamlessly, manage payments, and track their complete trip history.

---

## 📋 Project Overview & Core Features

The platform serves two primary user roles (**Guest** and **Registered User**) across the following core modules:

* **Discovery & Search (Guest & Registered User):**
  * `Search Hotels` & `Filter Hotels` (by location, dates, price, rating, and amenities)
  * `Search Flights` & `Filter Flights` (by origin, destination, dates, airlines, and stops)
* **Booking Management (Registered User):**
  * `Book Hotel` *(Covered in this module)*
  * `Book Flight`
  * `Retrieve Booking History` *(Covered in this module)*
  * `Retrieve Booking Details`
  * `Cancel Booking`
* **Payments & Notifications:**
  * `Initiate Payment` & `Verify Payment Status`
  * `Send Confirmation Email` (triggered automatically upon confirmed bookings)

---

## 🎯 My Assigned Module: Hotel Booking & Booking History

This repository contains the complete system analysis, architectural diagrams, pseudocode, and database schema for the **Hotel Booking (`Book Hotel`)** and **Booking History (`Retrieve Booking History`)** features.

### What This Module Does:
1. **`Book Hotel`:** Allows a registered user to book a specific room type at a selected hotel for a given date range (`Check-in` to `Check-out`), number of rooms, and guests. Following Skyscanner's facilitated booking workflow:
   * Validates dates, guest capacity, and real-time daily room availability.
   * Creates a booking with an initial `PENDING_PAYMENT` status and locks room inventory to prevent double booking.
   * Coordinates with the Payment and Notification services to update the status to `CONFIRMED` and trigger a confirmation email once payment succeeds.
2. **`Retrieve Booking History`:** Provides registered users with a unified, paginated view of their past and upcoming bookings (supporting filtering by booking type such as `HOTEL` or `FLIGHT`, and status such as `CONFIRMED`, `PENDING_PAYMENT`, or `CANCELLED`).

---

## 1. Flowcharts

### A. `Book Hotel` Flowchart

```mermaid
flowchart TD
    A([Start: Registered User Initiates Book Hotel]) --> B[Receive Booking Request: hotelId, roomTypeId, checkIn, checkOut, guests, roomsCount]
    B --> C{Validate Dates & Input?}
    C -- Invalid / Past Dates --> D[Return 400 Bad Request]
    D --> Z([End])
    C -- Valid --> E[Start Database Transaction]
    E --> F[Check Room Type Existence & Available Inventory for Date Range]
    F --> G{Rooms Available >= roomsCount?}
    G -- No --> H[Rollback Transaction & Return 409 Conflict: Not Enough Rooms]
    H --> Z
    G -- Yes --> I[Calculate Total Price: nights * pricePerNight * roomsCount + taxes]
    I --> J[Create Booking Record Status = PENDING_PAYMENT]
    J --> K[Create Hotel_Booking_Details Record & Reserve Room Inventory]
    K --> L[Commit Database Transaction]
    L --> M[Trigger Async Event: Initiate Payment / Send Confirmation Email upon Payment]
    M --> N[Return 201 Created: Booking Reference & Payment Details]
    N --> Z
```

### B. `Retrieve Booking History` Flowchart

```mermaid
flowchart TD
    A([Start: Registered User Requests Booking History]) --> B[Extract userId from Auth Token / Security Context]
    B --> C[Receive Query Params: bookingType, status, page, size]
    C --> D{User Exists & Authenticated?}
    D -- No --> E[Return 401 Unauthorized]
    E --> Z([End])
    D -- Yes --> F[Query Bookings Table Filtered by userId & Optional Filters]
    F --> G[Join Summary Details from Hotel_Bookings / Flight_Bookings]
    G --> H[Sort by Created Date DESC & Apply Pagination]
    H --> I{Any Bookings Found?}
    I -- No --> J[Return 200 OK with Empty List]
    J --> Z
    I -- Yes --> K[Map Entities to BookingHistorySummaryDTO]
    K --> L[Return 200 OK with Paginated Bookings]
    L --> Z
```

---

## 2. Sequence Diagrams

### A. `Book Hotel` Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor User as Registered User
    participant UI as App / Client
    participant API as Booking Service
    participant DB as Database
    participant Pay as Payment Service
    participant Mail as Email Service

    User->>UI: Select room, dates & click Book Hotel
    UI->>API: POST /bookings/hotels (Booking Data)
    API->>DB: Check room availability & calculate price

    alt Rooms Not Available
        DB-->>API: No available rooms
        API-->>UI: 409 Conflict (Rooms unavailable)
        UI-->>User: Show "Rooms not available" message
    else Rooms Available
        API->>DB: Save Booking (PENDING_PAYMENT) & lock rooms
        DB-->>API: Booking created (bookingId)
        API-->>UI: 201 Created (Booking pending payment)

        UI->>Pay: Pay booking amount
        Pay-->>API: Payment confirmed
        API->>DB: Update booking status to CONFIRMED
        API->>Mail: Send confirmation email
        Mail-->>User: Confirmation email delivered
        UI-->>User: Show booking confirmed
    end
```

### B. `Retrieve Booking History` Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor User as Registered User
    participant API as BookingController
    participant Svc as BookingHistoryService
    participant BookRepo as BookingRepository
    participant DB as Database

    User->>API: GET /api/v1/bookings/history?type=ALL&status=CONFIRMED&page=0&size=10
    API->>Svc: getUserBookingHistory(userId, filterParams, pageable)
    Svc->>BookRepo: findAllByUserIdAndFilters(userId, type, status, pageable)
    BookRepo->>DB: SELECT bookings + LEFT JOIN hotel_bookings + LEFT JOIN flight_bookings
    DB-->>BookRepo: ResultSet (Paginated Rows)
    BookRepo-->>Svc: Page<BookingProjection>
    Svc->>Svc: mapToHistoryDTOList(page)
    Svc-->>API: Page<BookingHistoryDTO>
    API-->>User: 200 OK (JSON Paginated Booking History)
```

---

## 3. Pseudocode

### A. `Book Hotel` Pseudocode

```text
FUNCTION bookHotel(userId, request):
    // 1. Input Validation
    IF request.checkInDate < CURRENT_DATE OR request.checkOutDate <= request.checkInDate:
        THROW ValidationException("Invalid check-in or check-out dates")
    IF request.roomsCount <= 0 OR request.guestsCount <= 0:
        THROW ValidationException("Rooms and guests count must be at least 1")

    // 2. Begin Atomic Transaction
    BEGIN TRANSACTION
    TRY:
        // Lock room inventory rows to prevent race conditions (Double Booking)
        roomType = RoomTypeRepository.findByIdAndHotelId(request.roomTypeId, request.hotelId)
        IF roomType IS NULL:
            THROW NotFoundException("Room type not found for the specified hotel")

        IF (roomType.maxOccupancy * request.roomsCount) < request.guestsCount:
            THROW ValidationException("Guests count exceeds room capacity")

        availableRooms = RoomInventoryRepository.getMinAvailableRoomsForRange(
            request.roomTypeId, request.checkInDate, request.checkOutDate
        )
        IF availableRooms < request.roomsCount:
            THROW ConflictException("Requested rooms are not available for selected dates")

        // 3. Price Calculation
        nightsCount = DAYS_BETWEEN(request.checkInDate, request.checkOutDate)
        basePrice = roomType.pricePerNight * nightsCount * request.roomsCount
        taxes = basePrice * 0.14 // Example 14% VAT/Service tax
        totalAmount = basePrice + taxes

        // 4. Persist Master Booking & Hotel Booking Details
        booking = NEW Booking()
        booking.referenceCode = GENERATE_UNIQUE_CODE("HTL-")
        booking.userId = userId
        booking.bookingType = "HOTEL"
        booking.status = "PENDING_PAYMENT"
        booking.totalAmount = totalAmount
        booking.currency = "USD"
        booking.createdAt = NOW()
        savedBooking = BookingRepository.save(booking)

        hotelBooking = NEW HotelBooking()
        hotelBooking.bookingId = savedBooking.id
        hotelBooking.hotelId = request.hotelId
        hotelBooking.roomTypeId = request.roomTypeId
        hotelBooking.checkInDate = request.checkInDate
        hotelBooking.checkOutDate = request.checkOutDate
        hotelBooking.roomsCount = request.roomsCount
        hotelBooking.guestsCount = request.guestsCount
        hotelBooking.specialRequests = request.specialRequests
        HotelBookingRepository.save(hotelBooking)

        // 5. Update Daily Inventory
        RoomInventoryRepository.decrementInventory(
            request.roomTypeId, request.checkInDate, request.checkOutDate, request.roomsCount
        )

        COMMIT TRANSACTION

        // 6. Trigger Downstream Workflow (Payment & Email Notification)
        EventPublisher.publish(NEW BookingInitiatedEvent(savedBooking.id, userId, totalAmount))

        RETURN MAP_TO_RESPONSE_DTO(savedBooking, hotelBooking)

    CATCH Exception e:
        ROLLBACK TRANSACTION
        RETHROW e
END FUNCTION
```

### B. `Retrieve Booking History` Pseudocode

```text
FUNCTION retrieveBookingHistory(userId, filterType, filterStatus, pageNumber, pageSize):
    // 1. Validate Pagination Defaults
    IF pageNumber < 0 THEN pageNumber = 0
    IF pageSize <= 0 OR pageSize > 50 THEN pageSize = 10

    // 2. Build Dynamic Query Criteria
    criteria = NEW QueryCriteria()
    criteria.add("userId", EQUALS, userId)

    IF filterType IS NOT NULL AND filterType != "ALL":
        criteria.add("bookingType", EQUALS, filterType) // "HOTEL" or "FLIGHT"

    IF filterStatus IS NOT NULL AND filterStatus != "ALL":
        criteria.add("status", EQUALS, filterStatus) // "CONFIRMED", "CANCELLED", etc.

    // 3. Fetch Paginated Data Ordered by Latest First
    paginatedBookings = BookingRepository.findAllWithDetails(
        criteria,
        SORT_BY("createdAt", DESC),
        PAGE(pageNumber, pageSize)
    )

    // 4. Transform to Lightweight Summary DTOs
    historyList = EMPTY_LIST
    FOR EACH booking IN paginatedBookings.items:
        summaryDTO = NEW BookingHistorySummaryDTO()
        summaryDTO.bookingId = booking.id
        summaryDTO.referenceCode = booking.referenceCode
        summaryDTO.bookingType = booking.bookingType
        summaryDTO.status = booking.status
        summaryDTO.totalAmount = booking.totalAmount
        summaryDTO.bookedAt = booking.createdAt

        IF booking.bookingType == "HOTEL":
            summaryDTO.title = booking.hotelDetails.hotelName
            summaryDTO.subtitle = booking.hotelDetails.roomTypeName
            summaryDTO.startDate = booking.hotelDetails.checkInDate
            summaryDTO.endDate = booking.hotelDetails.checkOutDate
        ELSE IF booking.bookingType == "FLIGHT":
            summaryDTO.title = booking.flightDetails.originAirport + " -> " + booking.flightDetails.destinationAirport
            summaryDTO.subtitle = booking.flightDetails.airlineName
            summaryDTO.startDate = booking.flightDetails.departureTime
            summaryDTO.endDate = booking.flightDetails.arrivalTime

        historyList.ADD(summaryDTO)

    RETURN NEW PaginatedResponse(
        data = historyList,
        currentPage = pageNumber,
        totalPages = paginatedBookings.totalPages,
        totalItems = paginatedBookings.totalElements
    )
END FUNCTION
```

---

## 4. Entity Relationships & Feature ERD

### Key Relationships:
* **`USERS` & `BOOKINGS` (`1 : N`):** A registered user can create multiple bookings and view their booking history; each booking belongs to one user.
* **`BOOKINGS` & `HOTEL_BOOKINGS` (`1 : 1`):** `BOOKINGS` serves as the unified booking header (status, total price, reference code, creation date) for fast history retrieval, while `HOTEL_BOOKINGS` stores stay-specific attributes.
* **`HOTELS` & `ROOM_TYPES` (`1 : N`):** Each hotel offers multiple room types.
* **`ROOM_TYPES` & `ROOM_INVENTORY` (`1 : N`):** Tracks daily room availability (`available_rooms`) across date ranges to prevent overbooking.
* **`BOOKINGS` & `EMAIL_NOTIFICATIONS` (`1 : N`):** Tracks confirmation emails triggered upon booking confirmation.

### Entity-Relationship Diagram (ERD)

```mermaid
erDiagram
    USERS {
        bigint user_id PK
        varchar full_name
        varchar email UK
        varchar password_hash
        varchar phone_number
        timestamp created_at
    }

    HOTELS {
        bigint hotel_id PK
        varchar name
        varchar city
        varchar country
        varchar address
        decimal star_rating
    }

    ROOM_TYPES {
        bigint room_type_id PK
        bigint hotel_id FK
        varchar name
        int max_occupancy
        decimal base_price_per_night
        boolean is_refundable
    }

    ROOM_INVENTORY {
        bigint inventory_id PK
        bigint room_type_id FK
        date stay_date
        int total_rooms
        int available_rooms
        decimal dynamic_price
    }

    BOOKINGS {
        bigint booking_id PK
        varchar reference_code UK
        bigint user_id FK
        varchar booking_type "HOTEL"
        varchar status "PENDING_PAYMENT, CONFIRMED, CANCELLED, COMPLETED"
        decimal total_amount
        varchar currency
        timestamp created_at
        timestamp updated_at
    }

    HOTEL_BOOKINGS {
        bigint booking_id PK, FK
        bigint hotel_id FK
        bigint room_type_id FK
        date check_in_date
        date check_out_date
        int rooms_count
        int guests_count
        text special_requests
    }

    EMAIL_NOTIFICATIONS {
        bigint notification_id PK
        bigint booking_id FK
        varchar recipient_email
        varchar email_type "BOOKING_CONFIRMATION"
        varchar delivery_status "PENDING, SENT, FAILED"
        timestamp sent_at
    }

    %% Relationships
    USERS ||--o{ BOOKINGS : "creates_and_views"
    HOTELS ||--o{ ROOM_TYPES : "has"
    HOTELS ||--o{ HOTEL_BOOKINGS : "hosts"
    ROOM_TYPES ||--o{ ROOM_INVENTORY : "has_daily_availability"
    ROOM_TYPES ||--o{ HOTEL_BOOKINGS : "booked_in"
    BOOKINGS ||--|| HOTEL_BOOKINGS : "contains_hotel_details"
    BOOKINGS ||--o{ EMAIL_NOTIFICATIONS : "triggers"
```
