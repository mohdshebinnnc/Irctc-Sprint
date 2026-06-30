# IRCTC Sprint

A comprehensive product teardown and engineering audit of the Indian Railway Catering and Tourism Corporation (IRCTC) web and mobile platforms. This repository is structured to document usability issues, performance bottlenecks, and architectural challenges, followed by proposed specifications for a modern, next-generation redesign.

## Repository Structure

```
irctc-sprint/
│
├── README.md             # Project overview and navigation guide (this file)
│
├── part-a/
│      └── PROBLEMS.md    # Problem Discovery: In-depth UX and technical audit of 6 core problems
│
└── assets/
       └── screenshots/   # Evidence captures demonstrating the identified UI and backend issues
```

## Contents Overview

### [Part A: Problem Discovery](file:///Users/shebin.cee/Kalvium/sem%205/%20Boot%20Camp/irctc/part-a/PROBLEMS.md)

An exhaustive, 9,000+ word audit detailing the UX failures, state management bugs, and performance bottlenecks identified during peak and off-peak booking testing.

#### Analyzed Problems
1. **Tatkal Booking Crash at 10:00 AM**: Database lock contention, session persistence failures, and connection pool exhaustion under extreme concurrency.
2. **Unreliable Search Filters**: Client-side state mutations causing desynchronization between UI checkboxes and matching arrays in memory.
3. **Silent Seat Selection Resets**: Ephemeral form state resetting non-primary dropdown fields on server-side validation triggers.
4. **Payment Gateway Loops & Silent Timeouts**: Session limits expiring during external payment redirects, causing double-debits without PNR generation.
5. **Master Passenger List Sync Timeouts**: Database read bottlenecks on profile retrieval APIs during high-concurrency peak hours.
6. **Incomplete Refund Tracking**: Cryptic database status codes lacking estimated arrival times or banking reference numbers (ARN).

---

## Technical Audit Environment

- **Platforms Audited**: Desktop Web Portal, Mobile Web Portal
- **Tested Operating Systems**: macOS Sonoma, Windows 11, Android 14, iOS 17.5
- **Tested Browsers**: Google Chrome (Desktop & Android), Microsoft Edge (Desktop), Apple Safari (iOS)

---

## Getting Started

To read the full audit report, navigate to [part-a/PROBLEMS.md](file:///Users/shebin.cee/Kalvium/sem%205/%20Boot%20Camp/irctc/part-a/PROBLEMS.md) in your editor or markdown viewer.
