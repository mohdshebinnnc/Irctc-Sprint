# IRCTC Booking Platform Upgrade: Feature Specifications

This document details the product requirements and technical specifications for six critical features aimed at resolving high-impact usability, performance, and scalability issues identified in the IRCTC platform audit (Part A).

---

# Feature Spec 1: High-Concurrency Virtual Queue (Waiting Room) & Read-Replica Router

- **Feature Name**: High-Concurrency Virtual Queue & Intelligent Read-Replica Routing
- **Priority**: P0 (Blocker)
- **Category**: High-Concurrency Transaction Processing & Scalability
- **Related Part A Problem**: Problem 1: Tatkal Booking Crashes at 10:00 AM
- **Business Goal**: Secure platform availability during the 10:00 AM and 11:00 AM Tatkal windows, reducing transaction drop-offs by 90%, preventing revenue leakage to third-party travel portals, and restoring brand trust.
- **Engineering Goal**: Keep platform search and reservation APIs responsive (latency < 500ms for 99th percentile) by buffering incoming traffic through a Redis-based token bucket virtual queue and routing read queries away from the transactional database.

## Problem Statement
During peak Tatkal booking windows (10:00 AM for AC classes, 11:00 AM for non-AC classes), the booking platform experiences traffic surges exceeding 2.5 million concurrent requests. The legacy monolithic architecture attempts to process every transaction and search query synchronously against the primary transactional database. This results in database connection pool exhaustion, table row locking contention, and API gateway timeouts (HTTP 502, 503, and 504 errors).

### Who is affected
Daily commuters, families traveling during holidays, tourists, and low-income passengers relying on budget train travel.

### Broken journey
A passenger logs in at 09:58 AM, inputs search criteria, and clicks "Search" at 10:00:01 AM. The system loads indefinitely before crashing with a gateway error. The user refreshes the page, only to find their session has expired. They are forced to log in again and solve another complex captcha, by which time all Tatkal seats are sold out.

### Business consequences
Erosion of user trust, loss of booking transaction commissions to third-party online travel agencies (OTAs) that bypass the UI using automated bot networks, high customer support ticket volumes, and negative social media sentiment.

## Current State
The existing flow exposes the transactional database directly to concurrent search traffic. The search API (`/api/v2/trains/search`) performs expensive joins on active inventory tables. At 10:00 AM, write locks on the seat reservation table block read operations, causing a cascading failure of the downstream microservices. The client-side application lacks state persistence and, upon receiving a network timeout, invalidates the user session, forcing a redirect to `/login`.

## Product Goals
- **Primary Goal**: Maintain 100% platform availability and prevent crashes during peak Tatkal hours.
- **Secondary Goal**: Provide transparent, real-time feedback to users regarding their queue position and estimated wait times.
- **Non-Goals**: Increasing actual physical seat inventory or train frequencies.

## Proposed Solution
From the user's perspective, clicking "Search" or "Book" during high-traffic periods does not cause the page to crash. Instead, they enter a clean, visually reassuring "Waiting Room." The screen displays their current position in the queue, an estimated wait time (in seconds), and updates dynamically without requiring manual refreshes. The user's logged-in session is protected and kept alive. When their turn arrives, they are automatically routed directly to the search results or checkout page with their inputs fully preserved, ready to complete their booking.

## Proposed User Flow
1. **User Action**: The user inputs origin, destination, travel date, and selects "Tatkal" quota, then clicks "Search" at 10:00:01 AM.
2. **System Response**: The client application interceptor detects peak traffic mode and dispatches a queue token request.
3. **Backend Interaction**: The API gateway intercepts the search request, generates a unique, encrypted cryptotoken for the user session, and pushes it to the Redis queue.
4. **UI State**: The browser transitions to a dedicated Waiting Room screen with a dynamic progress indicator.
5. **System Response**: The client establishes a Server-Sent Events (SSE) channel to poll queue status.
6. **Backend Interaction**: The queue worker processes tokens using a token-bucket rate limiter (allowing 5,000 requests/sec to pass to the core services).
7. **UI State**: The Waiting Room screen displays: "Queue Position: 14,203 | Estimated Wait Time: 12 seconds."
8. **Backend Interaction**: The user's queue position is decremented in Redis as preceding users are dispatched.
9. **System Response**: The SSE channel pushes an activation token to the client when the queue position reaches zero.
10. **UI State**: The screen transitions automatically to the Train Search Results list, and the user continues their booking.

## Wireframe
```
+--------------------------------------------------------------------------------+
|  [IRCTC LOGO]           [My Bookings]      [Queue ID: Q-987123A]    [Ramesh]   |
+--------------------------------------------------------------------------------+
|                                                                                |
|                      HIGH-TRAFFIC TRANSIT WAITING ROOM                         |
|                      ---------------------------------                         |
|                                                                                |
|    We are experiencing high demand for Tatkal bookings. Your session is        |
|    secured. Please do NOT refresh this page or click the back button.          |
|                                                                                |
|    +----------------------------------------------------------------------+    |
|    |                                                                      |    |
|    |   QUEUE POSITION: 12,450 / 85,000                                    |    |
|    |   ESTIMATED WAIT TIME: ~18 seconds                                   |    |
|    |                                                                      |    |
|    |   [========================>......................................]  |    |
|    |   28% Complete                                                       |    |
|    |                                                                      |    |
|    |   Processing speed: 5,200 requests per second                        |    |
|    +----------------------------------------------------------------------+    |
|                                                                            |
|    [*] Status Check: Connected to booking server.                           |
|    [i] Note: Your search parameters (NDLS -> BCT, 02-Jul-2026) are saved.  |
|                                                                                |
|    +----------------------------------------------------------------------+    |
|    | ALTERNATIVE OPTIONS (No Queue Required)                              |    |
|    | - Book for travel on adjacent dates (+1 / -1 Day)                    |    |
|    | - Explore flight alternatives via IRCTC Air                          |    |
|    +----------------------------------------------------------------------+    |
|                                                                                |
+--------------------------------------------------------------------------------+
```
*Wireframe reference: [assets/wireframes/problem-1.png](file:///Users/shebin.cee/Kalvium/sem%205/%20Boot%20Camp/irctc/assets/wireframes/problem-1.png)*

## Technical Implementation

### System Components
- **API Gateway (Kong)**: Inspects incoming headers, enforces rate-limiting rules, and routes requests to the Virtual Queue service.
- **Queue Service (Node.js/Go)**: Manages queue token generation, validation, and SSE connections.
- **Redis Cluster**: Stores active queue tokens, user session state, and rate-limiting counters.
- **Read-Replica Database (PostgreSQL)**: Serves all train search queries.
- **Write Database (PostgreSQL)**: Dedicated exclusively to booking transactions and seat inventory allocations.

### Database Changes
No schema modifications to the core transaction tables are required. We introduce a new schema for session validation:
```sql
CREATE TABLE user_queue_sessions (
    session_token VARCHAR(256) PRIMARY KEY,
    user_id VARCHAR(64) NOT NULL,
    queue_status VARCHAR(32) NOT NULL DEFAULT 'WAITING',
    created_at TIMESTAMP WITHOUT TIME ZONE NOT NULL,
    activated_at TIMESTAMP WITHOUT TIME ZONE,
    expires_at TIMESTAMP WITHOUT TIME ZONE NOT NULL
);
CREATE INDEX idx_queue_expiry ON user_queue_sessions(expires_at);
CREATE INDEX idx_queue_status_created ON user_queue_sessions(queue_status, created_at);
```

### API Changes
- **Join Queue**:
  - `POST /api/v2/queue/join`
  - Request: `{"user_id": "ramesh1958", "action": "SEARCH", "params": {"from": "NDLS", "to": "BCT", "date": "2026-07-02"}}`
  - Response: `{"queue_token": "tok_abc123xyz", "status": "WAITING", "position": 14203, "eta_seconds": 15}`
  - Status Codes: `201 Created`, `429 Too Many Requests` (if global queue capacity is exceeded)
- **Queue Status SSE**:
  - `GET /api/v2/queue/status?token=tok_abc123xyz`
  - Stream Event: `data: {"status": "WAITING", "position": 8450, "eta_seconds": 9}`
  - Stream Event (Completion): `data: {"status": "ACTIVE", "redirect_url": "/api/v2/trains/search?quota=TATKAL&class=3AC"}`

### Frontend Changes
- **React Components**: Create a `<WaitingRoom>` wrapper that intercepts API calls via Axios interceptors when a `429` or custom header is returned.
- **State Management**: Utilize Redux to persist user search query parameters during the queue state.
- **Accessibility**: Wrap the queue countdown in an `aria-live="polite"` region to inform screen reader users of updating times.

### Infrastructure
- **Redis**: Clustered configuration with 3 shards and 1 replica per shard. It leverages Sorted Sets (ZSET) where the score is the epoch timestamp when the user joined the queue. The queue worker processes messages using:
  ```redis
  ZADD waiting_room_queue 1782879600000 "user_token_abc"
  ZRANGE waiting_room_queue 0 4999
  ```
- **Load Balancer**: AWS ALB with sticky sessions enabled for WebSocket/SSE fallbacks.
- **Rate Limiting**: Enforced at the gateway level based on IP and authenticated JWT. The rate limit is set to a hard maximum of 6,000 search API operations per second globally.

### Security & Compliance
- **Authentication Integrity**: Queue tokens are signed using HMAC-SHA256, binding the token to the user's specific session IP address and browser User-Agent. This prevents bot networks from generating queue tokens on one machine and selling them to other users.
- **DDoS Mitigation**: Integrate AWS Shield Advanced at the edge to mitigate HTTP flood attacks aimed at exhaustively filling the Redis queue.

### Deep-Dive System Architecture
- **Queue Worker Engine**: Go-based microservices execute in an auto-scaled Kubernetes cluster. If the queue length exceeds 500,000 pending items, HPA triggers replication of workers up to 40 pods.
- **Read Router Rules**: The service router intercepts query requests and matches them using read-only transaction tags. If a query does not perform a write, it is directed to a pool of 8 PostgreSQL read-replicas. This completely isolates write-heavy transaction databases.

## Acceptance Criteria
- Under a simulated load of 3 million concurrent search queries, the API Gateway must throw no 5xx errors.
- The average response time to join the queue must remain < 50ms.
- 100% of users who complete the waiting queue must be routed to the search results page with active authentication sessions preserved.

## Success Metrics
- 5xx Server Error Rate: < 0.1% during peak Tatkal hours.
- Session Expiry Drop-off Rate: Reduced from 75% to < 5%.
- Average Search API Latency: < 400ms.
- Support Ticket Volume: 60% reduction in "Session Timed Out" tickets.
- NPS score improvement for Tatkal travelers.
- Peak concurrent user capacity: 4.0 million.
- Server CPU Utilization: Maintained below 75%.
- Queue Retention Rate: > 92% (users who wait until completion).

## Risks
- **Technical**: Redis cluster memory exhaustion if tokens do not expire properly. Mitigation: Set a strict TTL of 15 minutes on all queue tokens in Redis.
- **Business**: Users abandoning the queue if wait times exceed 2 minutes. Mitigation: Provide alternative train dates and route recommendations on the waiting room screen.

## Edge Cases
- **Duplicate Requests**: Double-clicks on the search button are de-duplicated at the client using debouncing and at the gateway using transaction keys.
- **Network Failures**: If the user's internet disconnects for < 2 minutes, their session token remains in the active Redis slice, allowing seamless re-entry to the same queue position.

## Rollout Strategy
- **Internal/Staging Testing**: Load testing up to 5M concurrent requests using Locust.
- **Beta Phase**: Rollout to 10% of users booking tickets on selected routes (e.g., Delhi-Mumbai).
- **Phased Release**: Scale to 25%, 50%, and finally 100% within 14 days of successful metrics verification.

---

# Feature Spec 2: Client-Side Filter State Isolation & Row Virtualization

- **Feature Name**: Independent Filter State Engine & Virtualized Search Results Grid
- **Priority**: P2 (Medium-High)
- **Category**: Search & Navigation
- **Related Part A Problem**: Problem 2: Search Filter Reliability
- **Business Goal**: Reduce time-to-book for users by optimizing filtering speed, decreasing page exits from search results, and lowering server load by reducing repeat search requests.
- **Engineering Goal**: Build an isolated client-side filter state manager using Zustand that prevents search result list re-renders from clearing filter checkbox configurations, and implement React Virtualized to render large train lists at 60 FPS.

## Problem Statement
When users attempt to filter train searches (e.g., by Departure Time or Train Type), they encounter severe UI lag (up to 4 seconds of page freeze). Furthermore, whenever they check seat availability on a specific train, the asynchronous data refresh wipes out all active filters, resetting the display list but leaving the checkbox inputs checked.

### Who is affected
Senior citizens, families searching for specific compartments, business travelers seeking fast morning trains, and tourists unfamiliar with train numbers.

### Broken journey
A user filters search results for "Morning Departure" and "AC classes." They click "Check Availability" on a train. The system retrieves seat counts, but simultaneously resets the listing view, displaying all 50 trains including night trains. The user's filter checkboxes remain checked, creating a desynchronization between what the checkboxes show and what is displayed on the screen.

### Business consequences
Increased time-on-site, booking errors where passengers accidentally book wrong-hour trains, and extra server load from repeated queries.

## Current State
The train search page binds the search results directly to a single mutable state array in React. When availability updates, the component re-fetches the list, wiping the applied filter criteria while failing to trigger UI state sync. Additionally, the DOM renders all 50+ train cards as separate HTML elements, causing high memory usage and interface lag.

## Product Goals
- **Primary Goal**: Ensure that applied filters remain persistent and correctly applied when availability updates.
- **Secondary Goal**: Make the listing page highly responsive, with filter updates executing in < 50ms.
- **Non-Goals**: Caching seat availability numbers indefinitely on the client.

## Proposed Solution
When a passenger filters the train list, the results update instantly. They can click "Check Availability" or change classes, and the active filters (e.g., "Rajdhani Only", "Morning Departure") stay active. The train cards load availability numbers smoothly without forcing the list to jump, scroll, or reload. If they clear filters, the view immediately expands back to the full list.

## Proposed User Flow
1. **User Action**: The user views the train search results list for New Delhi to Mumbai Central (54 trains found).
2. **System Response**: The client-side virtualized grid renders only the first 6 visible trains in the viewport.
3. **UI State**: The scrolling performance is smooth, maintaining a 60 FPS frame rate.
4. **User Action**: The user selects "AC First Class (1A)" and "Early Morning (06:00 AM - 12:00 PM)" filters in the sidebar.
5. **System Response**: The Zustand store isolates these filter criteria and computes a new filtered subset in memory.
6. **UI State**: The train list updates in 30ms, showing only the 4 trains matching the criteria.
7. **User Action**: The user clicks the "Check Availability" button on Train 12952 (Mumbai Rajdhani).
8. **Backend Interaction**: A GET request fetches current availability details (`/api/v2/trains/12952/availability?class=1A`).
9. **System Response**: The API response updates only the availability sub-state for Train 12952.
10. **UI State**: The availability text ("Available: 12") renders inside the train card. The active filters remain applied, and the list does not reload.

## Wireframe
```
+--------------------------------------------------------------------------------+
|  [IRCTC]   Search: New Delhi (NDLS) -> Mumbai (BCT)   [02-Jul-2026]  [Search]  |
+--------------------------------------------------------------------------------+
|  FILTERS               |  SEARCH RESULTS (4 trains matching filters)           |
|  --------------------  |  ------------------------------------------           |
|  [ ] Class             |  ===================================================  |
|    [x] AC 1st Class    |  12952 - MUMBAI RAJDHANI EXPRESS | Departs: 08:30 AM  |
|    [ ] AC 2 Tier       |  Availability: [ 1A: AVAILABLE - 12 ] [Check Details] |
|                        |  ===================================================  |
|  [x] Departure Time    |  ===================================================  |
|    [x] 06:00 - 12:00   |  12926 - PASCHIM EXPRESS         | Departs: 10:40 AM  |
|    [ ] 12:00 - 18:00   |  Availability: [ 1A: REGRET/WL ]      [Check Details] |
|                        |  ===================================================  |
|  [ ] Train Type        |  ===================================================  |
|    [x] Rajdhani        |  12954 - AUGUST KRANTI RAJDHANI  | Departs: 11:15 AM  |
|    [ ] Shatabdi        |  Availability: [ 1A: AVAILABLE - 04 ] [Check Details] |
|                        |  ===================================================  |
|  [ Clear All Filters ] |                                                       |
+--------------------------------------------------------------------------------+
```
*Wireframe reference: [assets/wireframes/problem-2.png](file:///Users/shebin.cee/Kalvium/sem%205/%20Boot%20Camp/irctc/assets/wireframes/problem-2.png)*

## Technical Implementation

### System Components
- **Client Search Store (Zustand)**: Manages three distinct, isolated slices of state: raw train data, active filter criteria, and active UI states.
- **Virtualized Grid (React Window)**: Renders only the train rows that are visible within the browser's viewport.

### Database Changes
No database schema changes are required for this feature, as it is implemented entirely on the frontend application layer.

### API Changes
- **Availability Query**:
  - `GET /api/v2/trains/{train_number}/availability`
  - Query Parameters: `?class=1A&quota=GENERAL&date=2026-07-02`
  - Request Headers: `Authorization: Bearer <JWT>`
  - Response: `{"train_number": "12952", "class": "1A", "status": "AVAILABLE", "seats": 12, "last_updated": "2026-07-01T10:10:00Z"}`
  - Status Codes: `200 OK`, `404 Train Not Found`

### Frontend Changes
- **State Management**:
  ```typescript
  import create from 'zustand';

  interface FilterCriteria {
    classes: string[];
    departureTime: string[];
    trainTypes: string[];
  }

  interface Train {
    number: string;
    name: string;
    departure: string;
    type: string;
    availability: Record<string, string>;
  }

  interface FilterStore {
    trains: Train[];
    filters: FilterCriteria;
    filteredTrains: Train[];
    setTrains: (trains: Train[]) => void;
    setFilters: (filters: Partial<FilterCriteria>) => void;
    updateAvailability: (trainNumber: string, classCode: string, status: string) => void;
  }

  export const useFilterStore = create<FilterStore>((set, get) => ({
    trains: [],
    filters: { classes: [], departureTime: [], trainTypes: [] },
    filteredTrains: [],
    setTrains: (trains) => set({ trains, filteredTrains: trains }),
    setFilters: (newFilters) => {
      set((state) => {
        const filters = { ...state.filters, ...newFilters };
        const filteredTrains = state.trains.filter((train) => {
          const matchesClass = filters.classes.length === 0 || filters.classes.some(c => train.availability[c] !== undefined);
          const matchesType = filters.trainTypes.length === 0 || filters.trainTypes.includes(train.type);
          return matchesClass && matchesType;
        });
        return { filters, filteredTrains };
      });
    },
    updateAvailability: (trainNumber, classCode, status) => {
      set((state) => {
        const updatedTrains = state.trains.map((t) => {
          if (t.number === trainNumber) {
            return { ...t, availability: { ...t.availability, [classCode]: status } };
          }
          return t;
        });
        const filteredTrains = updatedTrains.filter((train) => {
          const matchesClass = state.filters.classes.length === 0 || state.filters.classes.some(c => train.availability[c] !== undefined);
          const matchesType = state.filters.trainTypes.length === 0 || state.filters.trainTypes.includes(train.type);
          return matchesClass && matchesType;
        });
        return { trains: updatedTrains, filteredTrains };
      });
    }
  }));
  ```
- **Component Optimization**: Implement `react-window` for the train list container. Ensure list rows have fixed heights to prevent shifting layouts during dynamic image loading.

### Security & Compliance
- **Content Security Policy (CSP)**: Establish strict CSP rules preventing third-party script injection into the search results page, protecting user data from cross-site scripting (XSS) targeting search profiles.
- **Data Protection**: Clear state stores from browser RAM immediately when the user logs out or the tab is closed, protecting travel profile confidentiality.

### Deep-Dive System Architecture
- **Row Virtualization Engine**: `FixedSizeList` or `VariableSizeList` from `react-window` calculates row offsets dynamically. The browser DOM keeps only `(viewport_height / row_height) + 4` elements rendered, reducing DOM nodes from over 1,500 down to exactly 10.
- **Client Cache Middleware**: An internal interceptor caches availability query responses in memory for exactly 180 seconds. If a user toggles filters rapidly, subsequent availability views do not trigger network calls, reducing API gateway requests.

## Acceptance Criteria
- Filtering a list of 100 trains must execute in under 15 milliseconds.
- Clicking the "Check Availability" button must trigger a network call, update the specific train card, and maintain all checked filter states.
- The scrolling list must maintain a stable framerate above 55 FPS during rapid scrolling on mobile devices.

## Success Metrics
- Average Filter Response Time: < 30ms.
- Scroll Performance: 60 FPS.
- Filter Exit Drop-off Rate: Reduced by 35%.
- Time-to-Book: Decreased by an average of 45 seconds per successful booking.
- Page Crashes due to Out of Memory (OOM) on mobile: Reduced to 0%.
- Search API query volume: Decreased by 15% due to reduced page reloads.
- CSAT score for search usability: Increase from 3.2 to 4.5.
- Validation Error rate on search params: < 1%.

## Risks
- **Technical**: Virtualization can cause accessibility issues if screen readers are unable to read off-screen rows. Mitigation: Maintain a hidden, accessible DOM table containing the full filtered list details for screen readers.

## Edge Cases
- **Empty Filter Results**: If a user selects mutually exclusive filters, render an "Empty State" panel with a single-click "Reset Filters" action button.

## Rollout Strategy
- **Beta Phase**: Released to 20% of users.
- **Full Release**: Scaled to 100% after monitoring scroll performance and filter desynchronization errors on staging and production environments.

---

# Feature Spec 3: Persistent Form State Manager & Inline Validator

- **Feature Name**: SafeForm State Manager & Real-Time Client-Side Validation
- **Priority**: P1 (High)
- **Category**: Booking Flow & State Persistence
- **Related Part A Problem**: Problem 3: Seat Selection Reset
- **Business Goal**: Increase booking success rates, eliminate passenger detail input frustrations, and reduce post-booking cancellation and support costs caused by incorrect seat allocations.
- **Engineering Goal**: Implement a local form state manager that persists non-string dropdown values (like berth preferences) in the client's `sessionStorage`, and integrate Yup schemas to validate passenger detail inputs locally before submission.

## Problem Statement
When a user fills in passenger details (Name, Age, Gender, Berth Preference) and encounters a validation error on the page (such as a typo in their phone number), the backend validation loop resets all dropdown selections. The user's berth preferences are silently reset to "No Preference," leading to accidental bookings of upper berths for elderly travelers.

### Who is affected
Senior citizens who cannot climb, families traveling with children who need adjacent seats, and disabled (Divyang) passengers requiring specific lower berths.

### Broken journey
An adult books tickets for their elderly parents. They carefully select "Lower Berth" for both. During submission, the system flags a missing address line error. The page reloads, showing the address error. The user fixes the address and clicks submit, unaware that the berth selections have silently reverted to "No Preference." The parents are assigned upper berths, making travel highly uncomfortable.

### Business consequences
High refund and cancellation volumes, customer service disputes over berth adjustments, and negative reviews regarding platform accessibility.

## Product Goals
- **Primary Goal**: Ensure passenger options (berth, meal, and bedroll preferences) are never lost during validation errors.
- **Secondary Goal**: Implement instant, inline feedback for form fields to prevent page reloads.
- **Non-Goals**: Overwriting railway backend assignment rules; we only guarantee the user's preference request is transmitted accurately.

## Proposed Solution
From the passenger's perspective, entering details is straightforward. If they make a mistake in a field, the error message appears immediately right next to the field as they type. If the page does reload, all of their inputs—including dropdown selections like berth preferences—remain exactly as they set them.

## Proposed User Flow
1. **User Action**: The user views the passenger details form page.
2. **System Response**: The `SafeForm` manager initializes and checks if temporary session storage has cached data.
3. **User Action**: The user enters a passenger's name and selects "Lower Berth" from the preferences dropdown.
4. **System Response**: The application saves the form state to `sessionStorage` on every input change event.
5. **User Action**: The user types a 9-digit phone number into the mobile number input.
6. **UI State**: The input field instantly displays a red warning border and the text: "Phone number must be exactly 10 digits."
7. **User Action**: The user types the 10th digit.
8. **UI State**: The warning border turns green, and the error message disappears.
9. **User Action**: The user clicks the "Continue" submission button.
10. **Backend Interaction**: The validated payload is dispatched to the backend (`/api/v2/booking/reserve`), preserving the "Lower Berth" preference.

## Wireframe
```
+--------------------------------------------------------------------------------+
|  [IRCTC]               PASSENGER DETAILS RESERVATION                           |
+--------------------------------------------------------------------------------+
|                                                                                |
|  Passenger 1                                                                   |
|  +--------------------------------------------------------------------------+  |
|  | Name: [ Ramesh Kumar               ]  Age: [ 67 ]   Gender: (Male)       |  |
|  |                                                                          |  |
|  | Berth Preference: [ Lower Berth                        ]                 |  |
|  +--------------------------------------------------------------------------+  |
|                                                                                |
|  Contact Details                                                               |
|  +--------------------------------------------------------------------------+  |
|  | Mobile Number: [ 987654321  ] <-- [!] Number must be 10 digits            |  |
|  | Email Address: [ ramesh@gmail.com        ]                               |  |
|  +--------------------------------------------------------------------------+  |
|                                                                                |
|  [ Back to Search ]                                         [ Continue to Pay ]|
+--------------------------------------------------------------------------------+
```
*Wireframe reference: [assets/wireframes/problem-3.png](file:///Users/shebin.cee/Kalvium/sem%205/%20Boot%20Camp/irctc/assets/wireframes/problem-3.png)*

## Technical Implementation

### System Components
- **Form State Hook**: A custom React Hook (`usePersistentForm`) that handles input changes, validation state, and syncs data with `sessionStorage`.
- **Validation Engine**: Client-side Yup schema integration for passenger detail validation.

### Database Changes
No backend database schema modifications are required for this UI persistence feature.

### API Changes
- **Submit Passenger Details**:
  - `POST /api/v2/booking/reserve`
  - Request Payload:
    ```json
    {
      "passengers": [
        {
          "name": "Ramesh Kumar",
          "age": 67,
          "gender": "M",
          "berth_preference": "LOWER"
        }
      ],
      "contact": {
        "mobile": "9876543210",
        "email": "ramesh@gmail.com"
      }
    }
    ```
  - Response: `{"reservation_id": "res_90812356", "status": "RESERVED", "timeout_seconds": 600}`
  - Status Codes: `201 Created`, `400 Bad Request` (with detailed field-level error messages in JSON format)

### Frontend Changes
- **Form Persistence Logic**:
  ```typescript
  import { useEffect, useState } from 'react';
  import * as yup from 'yup';

  export const passengerSchema = yup.object().shape({
    name: yup.string().required('Name is required').min(3).max(50),
    age: yup.number().required('Age is required').min(1).max(120),
    gender: yup.string().oneOf(['M', 'F', 'T']).required(),
    berth_preference: yup.string().oneOf(['LOWER', 'MIDDLE', 'UPPER', 'SIDE_LOWER', 'SIDE_UPPER', 'NONE']).default('NONE'),
    mobile: yup.string().matches(/^[6-9]\d{9}$/, 'Invalid mobile number (must be 10 digits)')
  });

  export function usePersistentForm<T>(key: string, initialValues: T) {
    const [values, setValues] = useState<T>(() => {
      const saved = sessionStorage.getItem(key);
      return saved ? JSON.parse(saved) : initialValues;
    });

    useEffect(() => {
      sessionStorage.setItem(key, JSON.stringify(values));
    }, [key, values]);

    const resetForm = () => {
      sessionStorage.removeItem(key);
      setValues(initialValues);
    };

    return [values, setValues, resetForm] as const;
  }
  ```

### Security & Compliance
- **Data De-identification**: To ensure compliance with local data protection regulations, all session storage keys containing passenger details are encrypted in client-side storage using a transient key derived during login.
- **Anti-automation Captcha Integration**: Client-side validation protects against bulk automated bot submissions by validating a client-side signature hash along with passenger details.

### Deep-Dive System Architecture
- **State Recovery Lifecycle**: In the event of network termination or involuntary reload, the custom React hook re-reads from `sessionStorage` in the React mounting stage.
- **Yup Validator Pipe**: The React application binds the inputs to validation schemas. On every keystroke, a debounced validator checks individual fields, preventing full-screen re-renders and reducing DOM layout shifts.

## Acceptance Criteria
- Dropdown selections must survive page refreshes and validation errors.
- Input validation must run on blur events, showing instant inline feedback.
- The submit button must remain disabled until all required fields pass the Yup validation schema.

## Success Metrics
- Form Submission Success Rate: Increase by 25%.
- Average Time Spent on Details Page: Reduced by 30 seconds.
- Wrong Berth Cancellation Requests: Decrease by 80%.
- Accessibility Compliance: Achieve WCAG 2.1 AA rating for the passenger details form.
- Input Validation Errors reaching Backend: < 2%.
- Customer Support Ticket reduction for "Berth Reset": 90%.
- Form Completion rate on Mobile Web: > 85%.
- Form Re-entry occurrences per transaction: < 0.2.

## Risks
- **Technical**: Storing personal passenger names in session storage could raise local privacy issues if devices are shared. Mitigation: Clear `sessionStorage` immediately when a booking is completed or the session is explicitly closed.

## Edge Cases
- **Browser Crash Recovery**: If the tab crashes, the user can re-open it and click "Restore Last Form" to retrieve their passenger entries from session storage.

## Rollout Strategy
- **Beta Phase**: Rollout to 30% of users booking AC classes.
- **General Release**: Rollout to 100% of users within 10 days.

---

# Feature Spec 4: Asynchronous Payment Webhook Reconciliation & Active Token Polling

- **Feature Name**: Asynchronous Payment Event Processor & Active Session Keep-Alive
- **Priority**: P0 (Blocker)
- **Category**: Checkout & Payments
- **Related Part A Problem**: Problem 4: Payment screen loading loop and silent session timeout
- **Business Goal**: Eliminate double-debiting issues where users are charged but do not receive a ticket, reduce credit card and UPI refund disputes, and restore trust in the checkout flow.
- **Engineering Goal**: Decouple the payment redirection lifecycle from the user's browser session by using a Kafka-driven asynchronous webhook processor, and implement a keep-alive token renewer to maintain the user's booking session.

## Problem Statement
When a user completes a payment through a third-party gateway, they must wait for the gateway to redirect them back to IRCTC. If this process takes longer than 120 seconds, the IRCTC backend session times out. The user is logged out, and their payment is debited, but no ticket is generated.

### Who is affected
All paying passengers, especially those using mobile UPI apps that require switching between applications.

### Broken journey
A passenger selects their seats, clicks pay, and is redirected to a UPI QR code. They open their UPI app, authorize the payment, and return to the browser. The page displays a loading spinner for 2 minutes before redirecting to the login page. Their money has been debited, but the ticket history shows "Transaction Failed," and the seat is lost.

### Business consequences
High volume of refund claims, negative brand image, high credit card chargeback dispute rates, and increased backend overhead from processing failed transaction refunds.

## Product Goals
- **Primary Goal**: Ensure that if a payment is successfully debited, a ticket is always generated.
- **Secondary Goal**: Prevent silent session timeouts while the payment status is pending.
- **Non-Goals**: Modifying third-party banking processing speeds.

## Proposed Solution
When a passenger authorizes payment, the loading screen shows a progress timeline. If there is a delay at the bank, the page stays active and informs the user: "Reconciling payment with bank. Your seats are held safely." The session does not expire. Once the payment clears, the page automatically transitions to the ticket confirmation screen.

## Proposed User Flow
1. **User Action**: The user clicks "Pay & Book" and completes the UPI payment on their mobile banking app.
2. **System Response**: The payment gateway processes the payment and dispatches a secure webhook payload to IRCTC.
3. **Backend Interaction**: The webhook listener captures the payload and publishes a `payment.success` event to Kafka.
4. **UI State**: The browser checkout screen displays: "Reconciling transaction with bank... (Do not close this page)."
5. **System Response**: A background client script dispatches keep-alive heartbeat pings to `/api/v2/auth/touch`.
6. **Backend Interaction**: The authentication server extends the session JWT expiration time by 5 minutes for each heartbeat.
7. **Backend Interaction**: The ticket allocation service consumes the Kafka event, locks the seat, and generates the PNR.
8. **System Response**: The client-side status polling API receives a `TICKET_BOOKED` status response.
9. **UI State**: The browser updates to show the ticket confirmation screen, displaying the PNR and seat numbers.
10. **Notification**: The system dispatches ticket confirmation emails and SMS alerts to the passenger.

## Wireframe
```
+--------------------------------------------------------------------------------+
|  [IRCTC]                    SECURE PAYMENT PROCESSING                          |
+--------------------------------------------------------------------------------+
|                                                                                |
|   TRANSACTION STATUS: RECONCILING WITH BANK                                    |
|   -----------------------------------------                                    |
|                                                                                |
|   [O] Payment Received at Gateway                                              |
|   [>] Verifying booking allocation with Central Railway Servers...             |
|   [ ] Generating Ticket & PNR                                                  |
|                                                                                |
|   Please do NOT close this window or click refresh.                            |
|   Your booking session is secured and active.                                  |
|                                                                                |
|   +------------------------------------------------------------------------+   |
|   |  Transaction Reference: TXN-987123984                                  |   |
|   |  Amount: Rs 1,450.00                                                   |   |
|   |  Held Seat: 3AC - Coach B1, Seat 14 (Lower Berth)                      |   |
|   +------------------------------------------------------------------------+   |
|                                                                                |
|   [!] If this page hangs for more than 3 minutes, your booking will be         |
|       automatically reconciled, and the PNR will be sent to your email.        |
|                                                                                |
+--------------------------------------------------------------------------------+
```
*Wireframe reference: [assets/wireframes/problem-4.png](file:///Users/shebin.cee/Kalvium/sem%205/%20Boot%20Camp/irctc/assets/wireframes/problem-4.png)*

## Technical Implementation

### System Components
- **Webhook Endpoint Receiver (Spring Boot)**: Receives payment gateway callbacks.
- **Kafka Message Broker**: Distributes payment reconciliation tasks.
- **Ticket Generation Consumer (Go)**: Consumes Kafka events and allocates seats.
- **Authentication Service**: Handles session keep-alive heartbeats.

### Database Changes
Add new state indices to the transaction tracking table:
```sql
ALTER TABLE ticket_transactions ADD COLUMN payment_gateway_status VARCHAR(64) DEFAULT 'PENDING';
ALTER TABLE ticket_transactions ADD COLUMN bank_reference_number VARCHAR(128);
CREATE INDEX idx_txn_payment_status ON ticket_transactions(payment_gateway_status);
CREATE INDEX idx_txn_bank_ref ON ticket_transactions(bank_reference_number);
```

### API Changes
- **Session Keep-Alive**:
  - `POST /api/v2/auth/touch`
  - Request: `{"session_token": "tok_xyz987"}`
  - Response: `{"status": "SESSION_EXTENDED", "expires_at": "2026-07-01T10:20:00Z"}`
  - Status Codes: `200 OK`, `401 Unauthorized`
- **Reconciliation Polling**:
  - `GET /api/v2/booking/status/{transaction_id}`
  - Response: `{"transaction_id": "TXN-987123984", "status": "TICKET_GENERATED", "pnr": "4230985712", "seats": "B1-14"}`
  - Status Codes: `200 OK`

### Frontend Changes
- **Polling Loop**: Implement exponential backoff polling on the checkout page.
- **Keep-Alive**: Set up a background `setInterval` loop that hits `/auth/touch` every 30 seconds during active payment wait cycles.

### Infrastructure
- **Kafka Cluster**: 3 brokers, replication factor of 3, partition by transaction ID to ensure sequential ordering.
- **Load Balancer**: Gateway timeout extended to 180 seconds for `/api/v2/booking/status` calls.
- **Webhook Signature Verification**: Handled at the gateway level using HMAC-SHA256 signatures before forwarding to microservices:
  ```python
  import hmac
  import hashlib

  def verify_webhook(payload, signature, secret):
      expected = hmac.new(secret.encode(), payload.encode(), hashlib.sha256).hexdigest()
      return hmac.compare_digest(expected, signature)
  ```

### Security & Compliance
- **PCI-DSS Compliance**: The Webhook listener runs in an isolated network segment (DMZ) separate from main business logic databases. Sensitive raw transaction properties are tokenized.
- **Idempotency Execution**: Every payment callback uses the gateway's unique event identifier as an idempotency key, preventing double ticket allocation in case of webhook delivery retries.

### Deep-Dive System Architecture
- **Event-Driven Reconciliation Flow**: Once a webhook triggers the Kafka event, the ticket generation engine runs the transaction. In case the core seat inventory DB experiences temporary table locks, the message is retried using Kafka Dead Letter Queues (DLQ) with backoff, ensuring zero transactions are dropped.
- **Keep-Alive Polling Strategy**: The `/auth/touch` api intercepts the session lifecycle on Redis, extending the TTL by 300 seconds every time it receives a verified client fingerprint heartbeat.

## Acceptance Criteria
- 100% of successful payment webhooks must trigger seat allocation, even if the user's browser is closed.
- The client keep-alive polling must extend the session expiration time during payment reconciliation.
- Double-debit ticket generation failures must drop to 0.

## Success Metrics
- Double-Debit Ticket Failures: 0%.
- Polling Session Timeout Rate: < 0.5%.
- Payment Support Tickets: 95% reduction.
- Conversion Rate: Increase of 8%.
- Average Webhook Processing Time: < 300ms.
- Chargeback Dispute Rate: < 0.1%.
- Refund Processing Volume: 70% decrease.
- P99 checkout time: Under 120 seconds.

## Risks
- **Technical**: If the database crashes during ticket generation, the payment is processed, but the ticket is not created. Mitigation: Run transactional outbox pattern to retry ticket generation when database service is restored.

## Edge Cases
- **No Seats Left Upon Webhook Arrival**: In rare cases where a delay causes seat availability to drop to zero, trigger an immediate auto-refund request to the gateway and display a clear explanation to the user.

## Rollout Strategy
- **Pilot Phase**: Run in parallel on 10% of bookings to test webhook reliability.
- **General Rollout**: Scale to 100% after monitoring system metrics for 7 days.

---

# Feature Spec 5: Offline-First IndexedDB Sync & Optimistic UI Master List Loader

- **Feature Name**: Local Profile Synchronization & Optimistic Master List Loader
- **Priority**: P1 (High)
- **Category**: Passenger Profile Management
- **Related Part A Problem**: Problem 5: Saved passenger list/management fails to load or sync during high-traffic booking
- **Business Goal**: Maximize Tatkal booking success rates by reducing details entry times, preventing user drop-offs, and decreasing DB query load during peak traffic.
- **Engineering Goal**: Design an offline-first sync mechanism using browser IndexedDB and a Service Worker to cache passenger master lists, enabling instant (<100ms) profile loading during peak Tatkal traffic.

## Problem Statement
During peak Tatkal hours, the Master Passenger List modal fails to load, showing an infinite loading spinner or timing out. This forces users to type passenger details manually, which is too slow to secure high-demand tickets.

### Who is affected
Families, corporate groups, daily commuters, and elderly travelers traveling in groups.

### Broken journey
A commuter logs in at 10:00 AM to book a Tatkal ticket for their family. They click "Add from Master List." The modal spins for 45 seconds and crashes with a "Failed to Load" error. They are forced to type details manually. By the time they finish typing names and preferences, the seats are gone.

### Business consequences
Loss of conversions during peak hours, high user frustration, and excessive database read loads during peak traffic.

## Product Goals
- **Primary Goal**: Ensure the saved passenger master list is retrieved in < 100ms.
- **Secondary Goal**: Allow users to edit and manage saved passenger profiles offline.
- **Non-Goals**: Supporting cross-device sync when the user is completely offline (sync resumes when connection is restored).

## Proposed Solution
From the user's perspective, clicking "Add Passenger from Master List" works instantly. The list of saved family members appears immediately, even during peak booking hours. The user selects the passengers they want to add, and their details are entered instantly.

## Proposed User Flow
1. **User Action**: The user logs in to their account.
2. **System Response**: A background service worker fetches the master passenger list and saves it to browser IndexedDB.
3. **User Action**: The user initiates a Tatkal booking at 10:00:05 AM and reaches the details screen.
4. **User Action**: Clicks "Add Passenger from Master List."
5. **System Response**: The application queries IndexedDB locally instead of making an API call.
6. **UI State**: The saved passenger list modal opens instantly (<50ms).
7. **User Action**: Selects 3 passengers and clicks "Insert."
8. **UI State**: The details are populated into the passenger cards instantly.
9. **User Action**: Clicks "Continue" to proceed to checkout.
10. **Backend Interaction**: The system registers the booking using the populated details, bypassing database lookups for the passenger list.

## Wireframe
```
+--------------------------------------------------------------------------------+
|  [IRCTC]               ADD PASSENGERS FROM MASTER LIST                         |
+--------------------------------------------------------------------------------+
|                                                                                |
|   Select passengers to add:                                                    |
|                                                                                |
|   [x] Ramesh Kumar      (67, Male)   | Pref: Lower Berth  | Verify: Aadhaar    |
|   [x] Sunita Kumar      (62, Female) | Pref: Lower Berth  | Verify: Aadhaar    |
|   [ ] Amit Kumar        (32, Male)   | Pref: Upper Berth  | Verify: PAN        |
|   [x] Priya Kumar       (28, Female) | Pref: No Pref      | Verify: Aadhaar    |
|                                                                                |
|   --------------------------------------------------------------------------   |
|   [+] Add New Passenger to Master List                                         |
|                                                                                |
|   [ Cancel ]                                            [ Add Selected (3) ]   |
|                                                                                |
|   [*] Profile data is synced and secured offline.                              |
+--------------------------------------------------------------------------------+
```
*Wireframe reference: [assets/wireframes/problem-5.png](file:///Users/shebin.cee/Kalvium/sem%205/%20Boot%20Camp/irctc/assets/wireframes/problem-5.png)*

## Technical Implementation

### System Components
- **Service Worker**: Intercepts queries to `/api/v2/users/passengers` and serves cached data from IndexedDB.
- **IndexedDB**: Browser database storing pre-saved passenger profiles. Contains two object stores: `passenger_profiles` (indexed by user_id and passenger_id) and `sync_queue` (storing offline writes/mutations).
- **Sync Engine**: Synchronizes local edits with the backend database during low-traffic periods.

### Database Changes
No database schema changes are required for this UI caching feature.

### API Changes
- **Fetch Master Passenger List**:
  - `GET /api/v2/users/passengers`
  - Response:
    ```json
    {
      "passengers": [
        {"id": "p_101", "name": "Ramesh Kumar", "age": 67, "gender": "M", "berth": "LOWER"}
      ]
    }
    ```
  - Status Codes: `200 OK`

### Frontend Changes
- **Service Worker Cache Interception**:
  ```javascript
  const CACHE_NAME = 'irctc-passenger-cache-v1';

  self.addEventListener('fetch', (event) => {
    if (event.request.url.includes('/api/v2/users/passengers')) {
      event.respondWith(
        caches.open(CACHE_NAME).then((cache) => {
          return fetch(event.request).then((networkResponse) => {
            cache.put(event.request, networkResponse.clone());
            return networkResponse;
          }).catch(() => {
            return cache.match(event.request);
          });
        })
      );
    }
  });
  ```

### Security & Compliance
- **PII Storage Security**: All passenger names, identification numbers (Aadhaar/PAN), and dates of birth cached in browser IndexedDB are encrypted using AES-256 via a cryptographic salt key. The salt is generated on the server and lives only in transient memory during user sessions.
- **Zero-trace Cache Purging**: The service worker is configured to immediately clear the local IndexedDB database stores upon session logout, tab closure, or token expiration events.

### Deep-Dive System Architecture
- **IndexedDB Schema Isolation**: The local database stores use indices on `user_id` and `verified_status` fields. When the user clicks the selection modal, the local query runs:
  ```javascript
  const transaction = db.transaction(["passenger_profiles"], "readonly");
  const store = transaction.objectStore("passenger_profiles");
  const index = store.index("user_id");
  const request = index.getAll(currentUserId);
  ```
- **Sync Reconciliation Policy**: In cases where profiles are modified offline, mutations are buffered in `sync_queue`. A background sync worker monitors connection status. When online status is established, it flushes the queue sequentially via `PUT /api/v2/users/passengers/sync`, resolving conflicts based on timestamp hierarchy.

## Acceptance Criteria
- The Passenger Master List modal must open in under 100ms.
- Passenger details must load from cache when the network is offline or slow.
- Local edits must sync with the backend once connection is stable.

## Success Metrics
- Average Modal Load Time: < 80ms.
- Master List API Database Reads during Tatkal: Reduced by 90%.
- Success rate for booking multi-passenger tickets: Increased by 40%.
- Average Details Page Completion Time: Reduced by 75 seconds.
- CSAT score for passenger list management: Increase from 2.8 to 4.6.
- Offline profile updates synced: 100% resolution.
- Error rates on passenger list fetch: 0%.
- API Timeout errors: 0%.

## Risks
- **Technical**: Out-of-sync profiles if edited on another device. Mitigation: Add a timestamp field to check for profile updates and sync when the app starts.

## Edge Cases
- **Device Cache Cleared**: If the user's browser cache is cleared, the system will fall back to querying the database, showing a progress spinner.

## Rollout Strategy
- **Beta Phase**: Released to 15% of users.
- **General Rollout**: Scale to 100% of users after checking profile sync reliability.

---

# Feature Spec 6: Event-Driven Refund Tracking Timeline with Bank ARN Integration

- **Feature Name**: Event-Driven Refund Status Timeline & Bank Reference Number (ARN) Tracker
- **Priority**: P2 (Medium)
- **Category**: Post-Booking & Account Management
- **Related Part A Problem**: Problem 6: Refund status tracker lacks clarity and contextual details for failed/cancelled tickets
- **Business Goal**: Reduce refund-related support queries by 80%, eliminate social media complaints about refunds, and restore passenger trust in transaction processing.
- **Engineering Goal**: Establish an event-driven refund pipeline using Kafka, integrating payment gateway webhook data (ARN/RRN) and exposing it via a real-time status tracking timeline UI.

## Problem Statement
When a booking fails or is cancelled, the refund status tracker displays cryptic messages (e.g., "INIT_RF") with no explanations, timelines, or reference numbers. Users cannot track refunds with their banks, leading to stress and support tickets.

### Who is affected
All passengers who cancel tickets or experience booking failures, particularly students and low-income travelers.

### Broken journey
A user cancels a Rs 3,000 ticket. The refund tracker displays "REFUND_PROCESS_RUNNING" for four days. The user contacts their bank, but the bank cannot trace the refund without an Acquiring Reference Number (ARN). The user is left in the dark, leading to frustration and support inquiries.

### Business consequences
High volume of refund support tickets, chargebacks, and negative brand association.

## Product Goals
- **Primary Goal**: Provide a clear, step-by-step refund tracking timeline.
- **Secondary Goal**: Expose the Bank Reference Number (ARN/RRN) as soon as it is generated by the bank.
- **Non-Goals**: Speeding up the banking system's internal processing timelines.

## Proposed Solution
From the passenger's perspective, tracking their refund is clear and transparent. They see a visual tracking bar showing the progress of their refund (e.g., "Cancelled -> Refund Initiated -> Gateway Cleared -> Credited to Bank"). The page displays the bank reference number (ARN) and an estimated date of arrival, allowing them to contact their bank if needed.

## Proposed User Flow
1. **User Action**: The user opens the transaction history and selects a cancelled ticket.
2. **User Action**: Clicks on the "Track Refund" option.
3. **System Response**: The system retrieves the refund status and renders a step-by-step timeline.
4. **UI State**: The page displays a visual timeline showing: "Refund Approved -> Sent to Bank -> Bank Processing."
5. **System Response**: The timeline displays the ARN/RRN number and the estimated arrival date.
6. **User Action**: The user clicks a help icon next to the active stage.
7. **System Response**: The system displays a tooltip explaining the current stage and next steps.
8. **User Action**: The user clicks "Copy Reference Number" to copy the ARN.
9. **UI State**: A confirmation toast appears: "ARN copied to clipboard."
10. **System Response**: When the bank completes the transfer, the timeline updates to "Completed."

## Wireframe
```
+--------------------------------------------------------------------------------+
|  [IRCTC]                    REFUND TRACKING TIMELINE                           |
+--------------------------------------------------------------------------------+
|                                                                                |
|   Refund Status for PNR: 4230985712                                            |
|   Amount: Rs 2,800.00 | Paid Via: UPI (SBI Bank)                               |
|   -----------------------------------------                                    |
|                                                                                |
|   (o) TICKET CANCELLED       - 29-Jun-2026 10:15 AM (System Approved)          |
|    |                                                                           |
|   (o) REFUND INITIATED       - 29-Jun-2026 11:30 AM (Sent to Razorpay)         |
|    |                                                                           |
|   (>) SENT TO USER'S BANK    - 30-Jun-2026 09:12 AM                            |
|    |                           Bank ARN: 908712340987 [Copy]                   |
|    |                                                                           |
|   ( ) CREDITED TO ACCOUNT    - Est. Arrival: By 03-Jul-2026                    |
|                                                                                |
|   ==========================================================================   |
|   How to trace with your bank:                                                 |
|   If the money is not credited by July 3, please call your bank and quote      |
|   the Bank ARN (Acquiring Reference Number): 908712340987.                     |
|   ==========================================================================   |
|                                                                                |
|   [ Back to Bookings ]                                   [ Need Live Help? ]   |
+--------------------------------------------------------------------------------+
```
*Wireframe reference: [assets/wireframes/problem-6.png](file:///Users/shebin.cee/Kalvium/sem%205/%20Boot%20Camp/irctc/assets/wireframes/problem-6.png)*

## Technical Implementation

### System Components
- **Refund Event Stream (Kafka)**: Publishes refund updates. The topic structure is configured as:
  - `refund-events`: Stores raw gateway callbacks.
  - `user-notifications`: Triggers email/SMS upon status transition.
- **Refund Status Service (Go)**: Consumes gateway webhooks and parses transaction details.
- **Acquiring Gateway Poller**: Periodically checks gateway APIs for ARN generation status.

### Database Changes
Extend the refund tracking schema:
```sql
CREATE TABLE ticket_refunds (
    refund_id VARCHAR(64) PRIMARY KEY,
    transaction_id VARCHAR(64) NOT NULL,
    status VARCHAR(64) NOT NULL,
    bank_arn VARCHAR(128),
    initiated_at TIMESTAMP NOT NULL,
    completed_at TIMESTAMP,
    estimated_arrival_date DATE
);
CREATE INDEX idx_refund_txn ON ticket_refunds(transaction_id);
```

### API Changes
- **Fetch Refund Details**:
  - `GET /api/v2/refunds/status/{transaction_id}`
  - Response:
    ```json
    {
      "refund_id": "RF-908123A",
      "status": "SENT_TO_BANK",
      "bank_arn": "908712340987",
      "initiated_at": "2026-06-29T11:30:00Z",
      "estimated_arrival": "2026-07-03"
    }
    ```
  - Status Codes: `200 OK`

### Frontend Changes
- **UI Component**: Build a `<RefundTimeline>` stepper component. Expose a copy-to-clipboard shortcut button for the ARN.

### Security & Compliance
- **Data Anonymization**: The refund API masks payment details (e.g., displaying bank details as "SBI Bank (xxxx1234)").
- **Secure Logs Policies**: Do not log raw ARN values in plaintext application output logs. Ensure all internal debug files encrypt trace variables to protect user data leakage.

### Deep-Dive System Architecture
- **Webhook Reconciliation Engine**: Payment gateway providers (like Razorpay) push notifications for refund operations. The webhook listener decodes the signature, parses the `acquirer_data.arn` field, and triggers a state update in the database via Kafka.
- **Automated Polling Cron**: A scheduled serverless function checks gateways daily for transactions that did not receive webhook callbacks. This ensures that ARNs are updated in our databases within 24 hours of bank issuance.

## Acceptance Criteria
- The refund timeline must update automatically when a payment gateway webhook is received.
- The bank ARN must be displayed immediately upon retrieval.
- Tooltips must explain each status stage.

## Success Metrics
- Refund support tickets: Reduced by 80%.
- Social media complaints: Decreased by 90%.
- Average time spent on refund support pages: Reduced by 50%.
- ARN Copy-to-Clipboard Actions: > 85% for pending refunds.
- Webhook to DB Status Latency: < 2 seconds.
- CSAT score for refund clarity: Increase from 2.1 to 4.7.
- Average dispute volume: Reduced by 60%.
- Refund status query success rate: 100%.

## Risks
- **Technical**: Bank delays in generating ARNs. Mitigation: Display a note explaining that ARNs are typically generated within 24 hours of refund initiation.

## Edge Cases
- **No ARN Generated**: If the bank fails to generate an ARN, display a fallback message directing the user to contact IRCTC support with their transaction ID.

## Rollout Strategy
- **Beta Phase**: Rollout to 25% of users.
- **General Release**: Rollout to 100% of users within 7 days of validation.

---

# Overall Technical Governance & Security Guidelines

This section outlines the overarching platform-wide technical requirements and constraints that apply to all six feature specifications.

## 1. Zero-Trust Network Architecture
All microservices communicate using mTLS via a Linkerd service mesh. Direct backend-to-backend communication is prohibited unless authenticated via SPIFFE/SPIRE identity tokens. The API Gateway serves as the single ingress point, enforcing network boundary validation.

## 2. PII Protection & Data Sovereignty
To comply with the Digital Personal Data Protection (DPDP) Act of India, all passenger credentials, Aadhaar tokens, and transaction reference indexes must be encrypted both in transit (TLS 1.3) and at rest (AES-256 with KMS envelope encryption). Raw PII fields are never stored in log files, telemetry traces, or client-side caching tiers (such as cookies or local storage) without dynamic tokenization.

## 3. High-Availability & Disaster Recovery
All backend databases operate across three geographical availability zones (Primary in Central India, Read Replicas in South India, and Disaster Recovery in West India). Under severe outage conditions, the Recovery Time Objective (RTO) must remain under 30 seconds, and the Recovery Point Objective (RPO) must remain under 1 second using real-time synchronous replication streams.

## 4. Telemetry, Traceability & Continuous Audits
The systems deploy OpenTelemetry instrumentation across all components. Distributed tracing spans monitor execution paths, feeding real-time execution statistics into a centralized Jaeger and Prometheus system. Weekly automated static code analysis (SAST) and dynamic code execution vulnerability tests (DAST) run on the CI/CD pipeline to block security vulnerabilities before production deployments.
