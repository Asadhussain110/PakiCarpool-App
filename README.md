# PakiCarpool

A planned carpooling platform connecting Karachi drivers with passengers travelling similar routes.

## Problem it solves

Karachi has chronic traffic congestion, unreliable public transport, and expensive private ride-hailing. Many commuters travel similar routes while cars have empty seats, but the city lacks a trusted, verified, affordable carpooling option.

## Features

### Rider (Passenger)

- Register with email and password or Google OAuth.
- Browse rides with route stops, fare, available seats, and driver rating.
- Choose pickup and drop-off stops and request a booking.
- Track the driver during an active ride and receive pickup-arrival updates.
- Chat with the driver while the booking is active.
- Cancel a booking with a reason, pay the driver in cash, and rate the driver after the ride.
- Hold one active booking at a time.

### Driver

- Register with liveness verification at signup and each login.
- Register a car and submit its photos and registration document for admin approval.
- Post rides with ordered stops, fare, and a seat limit based on the registered car.
- Post a new ride only when no ride is currently active.
- Accept or reject booking requests and manage passengers and stop progression.
- Share live location and open Google Maps navigation links.
- Confirm cash received and rate passengers after ride completion.
- Cancel rides within the grace period or provide a reason afterward.

### Admin

- Sign in with email, password, and TOTP two-factor authentication.
- Approve or reject car registrations and manually review liveness failures.
- View and manage users, rides, bookings, ratings, and flagged users.
- Block or unblock accounts, review reports, and export reports as CSV or PDF.
- Receive notifications about driver registrations, car submissions, and liveness failures.

## Tech stack

- **Mobile apps:** Flutter for Android and iOS; Riverpod for application state.
- **Backend:** ASP.NET Core Web API on .NET 8, with ASP.NET Core Identity and JWT bearer authentication.
- **Data:** PostgreSQL, Entity Framework Core, Npgsql, and Dapper.
- **Real time:** SignalR over WebSockets.
- **Security and integrations:** BCrypt, AspNetCoreRateLimit, OtpNet, MailKit with Brevo SMTP, and Google.Apis.Auth.
- **Maps and liveness:** `flutter_map` with OpenStreetMap tiles for passengers; Google Maps URL deep-links for drivers; face-api.js in a Flutter WebView for liveness checks.

## Architecture

The planned system has a Flutter Passenger/Driver app, a separate Flutter Admin Portal, an ASP.NET Core REST API and SignalR hub, and PostgreSQL. The backend is a layered monolith planned for Oracle Cloud Always Free infrastructure. Each backend layer is a separate project, with dependencies directed from higher layers toward lower layers.

| Layer | Project | Responsibility |
|---|---|---|
| API | `PakiCarpool.API` | Controllers, middleware registration, application startup, and route definitions |
| Interfaces | `PakiCarpool.Interfaces` | Service and repository declarations |
| Security | `PakiCarpool.Security` | JWT helpers, BCrypt, rate limiting, role policies, and encryption utilities |
| Services | `PakiCarpool.Services` | Business logic implementing service interfaces |
| Repository | `PakiCarpool.Repository` | EF Core context and migrations, repositories, and Dapper query classes |
| Domain | `PakiCarpool.Domain` | Entity models, DTOs, enums, and constants |
| Common | `PakiCarpool.Common` | Extensions, utilities, and shared helpers |

## Security

- Passenger and driver registration supports email/password or Google OAuth 2.0 PKCE. Email verification with a six-digit OTP is required before the first password login; Google OAuth registration verifies email automatically.
- Passwords require at least eight characters with uppercase and lowercase letters, a number, and a symbol. Passwords are hashed with BCrypt using work factor 12.
- Driver liveness checks use randomized blink, head-turn, or smile challenges with a 10-second limit. Five consecutive failures trigger an account flag, an admin notification, and a 24-hour retry restriction.
- Access tokens expire after 15 minutes. Refresh tokens expire after seven days, are stored in an HTTP-only cookie, and rotate on refresh. Logout invalidates tokens.
- Login security includes a 15-minute lockout after five failed attempts, hCaptcha after three consecutive failures, and exponential backoff.
- Admin sign-in requires TOTP on every login. Admin accounts are database-seeded; admin access tokens expire after 10 minutes, and the session ends when the app closes.
- TOTP secrets, license plates, and registration-document paths are encrypted at rest with AES-256. TLS 1.2 is the minimum; TLS 1.3 is preferred.
- Trust changes include -5 points for a frivolous cancellation, -10 for a no-show, -2 for a 1–2 star rating, +3 for a 4–5 star rating, and +1 for a completed ride. Warnings begin at three frivolous cancellations, two no-shows, or an average rating below 3.0. Suspension thresholds are five frivolous cancellations, four no-shows, or an average rating below 2.0.

## API overview

Base URL: `https://api.pakicarpool.pk/api/v1`

| Method | Route | Purpose |
|---|---|---|
| POST | `/api/v1/auth/register` | Register a passenger or driver |
| POST | `/api/v1/auth/verify-email` | Verify email with a six-digit OTP |
| POST | `/api/v1/auth/login` | Log in with email and password |
| POST | `/api/v1/auth/refresh` | Refresh access token using the HTTP-only refresh cookie |
| POST | `/api/v1/auth/logout` | Revoke refresh token and clear cookie |
| POST | `/api/v1/auth/forgot-password` | Send a password reset email |
| POST | `/api/v1/auth/reset-password` | Reset password with the email token |
| GET | `/api/v1/auth/google` | Initiate Google OAuth |
| GET | `/api/v1/auth/google/callback` | Handle Google OAuth callback |
| POST | `/api/v1/auth/admin/login` | Admin email/password login, step 1 |
| POST | `/api/v1/auth/admin/totp-verify` | Admin TOTP verification, step 2 |
| GET | `/api/v1/driver/liveness/challenge` | Issue a server-signed liveness nonce |
| POST | `/api/v1/driver/liveness` | Submit liveness result and selfie |
| POST | `/api/v1/driver/car` | Register a car |
| PUT | `/api/v1/driver/car/{carId}` | Update car details and create a pending registration |
| GET | `/api/v1/driver/car/status` | Get current car approval status |
| POST | `/api/v1/driver/rides` | Post a ride |
| DELETE | `/api/v1/driver/rides/{rideId}` | Cancel a ride |
| GET | `/api/v1/driver/rides/{rideId}/bookings` | List bookings for a ride |
| PUT | `/api/v1/driver/bookings/{bookingId}/accept` | Accept a booking request |
| PUT | `/api/v1/driver/bookings/{bookingId}/reject` | Reject a booking request |
| PUT | `/api/v1/driver/stops/{stopId}/arrive` | Mark arrival at a stop |
| PUT | `/api/v1/driver/bookings/{bookingId}/end-ride` | End a ride for a passenger |
| PUT | `/api/v1/driver/bookings/{bookingId}/cash-received` | Confirm cash payment received |
| PUT | `/api/v1/driver/bookings/{bookingId}/no-show` | Mark a passenger as a no-show |
| POST | `/api/v1/driver/location` | Update driver GPS location |
| POST | `/api/v1/driver/ratings` | Submit a rating for a passenger |
| GET | `/api/v1/passenger/rides` | List available rides with stop status |
| GET | `/api/v1/passenger/rides/{rideId}` | Get ride details |
| POST | `/api/v1/passenger/bookings` | Create a booking request |
| DELETE | `/api/v1/passenger/bookings/{bookingId}` | Cancel a booking with a reason |
| GET | `/api/v1/passenger/bookings/active` | Get active booking details |
| PUT | `/api/v1/passenger/bookings/{bookingId}/no-show` | Mark a driver as a no-show |
| GET | `/api/v1/passenger/rides/{rideId}/location` | Get driver location for fallback polling |
| POST | `/api/v1/passenger/ratings` | Submit a rating for a driver |
| GET | `/api/v1/chat/{bookingId}/messages` | Retrieve the last seven days of chat history |
| GET | `/api/v1/admin/dashboard` | Get dashboard summary metrics |
| GET | `/api/v1/admin/users` | List all users (filterable) |
| GET | `/api/v1/admin/users/{userId}` | Get a user profile |
| PUT | `/api/v1/admin/users/{userId}/block` | Block a user account |
| PUT | `/api/v1/admin/users/{userId}/unblock` | Unblock a user account |
| GET | `/api/v1/admin/driver-approvals` | List pending car registrations |
| PUT | `/api/v1/admin/driver-approvals/{carId}/approve` | Approve a car registration |
| PUT | `/api/v1/admin/driver-approvals/{carId}/reject` | Reject a car registration with a reason |
| GET | `/api/v1/admin/rides` | List all rides (filterable by status) |
| DELETE | `/api/v1/admin/rides/{rideId}` | Cancel an active ride |
| GET | `/api/v1/admin/flags` | List user flags and reports |
| PUT | `/api/v1/admin/flags/{flagId}/dismiss` | Dismiss a flag |
| PUT | `/api/v1/admin/flags/{flagId}/action` | Take action on a flag |
| GET | `/api/v1/admin/reports` | Get platform reports by date range and type |
| GET | `/api/v1/admin/reports/export` | Export a report as CSV or PDF |

The SignalR hub URL is `wss://api.pakicarpool.pk/hubs/pakicarpool`.

## Getting started

Setup instructions coming soon.

## License

License: Not specified. Add license details here.
