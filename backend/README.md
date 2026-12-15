# Hotel Management System: Backend

A Spring Boot REST API for running a hotel day to day, with an online portal where guests can browse rooms, book a stay and pay a deposit by mobile money. An Android app will sit on top of it.

---

## What It Does

**For hotel staff**

- Manage rooms: type, price, capacity, status (available, occupied, cleaning, maintenance) and photos.
- Keep guest records, searchable by name, phone, email or ID number.
- Take reservations without ever double-booking a room, and see which rooms are free for any dates.
- Check guests in and out. The invoice is created automatically at check-out.
- Review the mobile money (MoMo) deposits guests send, confirm or reject them, and record refunds.
- Admins also manage staff accounts, the hotel's payment settings and the audit log.

**For guests (online portal)**

- Browse rooms with photos and search by dates, room type, price and number of guests, no account needed.
- Sign up, verify their email and complete a short profile.
- Book a room. The dates are held while the deposit is paid by MoMo.
- Submit the MoMo transaction ID, follow the payment, and cancel with a refund when cancelling early enough.

**Behind the scenes**

- Secure sign-in: short-lived JWT access tokens with rotating refresh tokens, Google sign-in, passkeys, email verification, password reset, login lockout and rate limiting.
- An audit log of who did what and when.
- Interactive API docs with Swagger.

---

## Roles

| Role | Who | What they can do |
|---|---|---|
| **Admin** | Hotel manager | Everything below, plus staff accounts, room create/edit/delete, room photos, guest delete, hotel settings and the full audit log |
| **Receptionist** | Front desk | Search rooms and guests, create and edit guests, make and cancel reservations, check in and out, review payments, record payments on invoices, change room status |
| **Guest** | Online customer | Their own profile, bookings, payments and cancellations. Anyone can browse rooms without an account |

Staff accounts are created by an admin. The new staff member gets an email invite to set their own password. Guests sign up themselves through the portal.

---

## How a Stay Works

### Booked by staff (phone or walk-in)

1. The receptionist finds or creates the guest and checks which rooms are free for the dates.
2. They create the reservation, which is `CONFIRMED` straight away. The room's price is locked in at that moment.
3. On arrival they check the guest in. The room becomes `OCCUPIED`.
4. At check-out the room becomes `CLEANING` and an invoice is created for the booked nights. Staff record the payment, then set the room back to `AVAILABLE` once it is cleaned.

### Booked online

1. The guest searches rooms, signs up, verifies their email and fills in their profile.
2. They book a room. The booking starts as `PENDING_PAYMENT`: the dates are held, and the response says how much to send, to which MoMo number, and which booking code to use as the reference.
3. The guest sends the money and submits the MoMo transaction ID.
4. Staff check the MoMo app and confirm the payment. The booking becomes `CONFIRMED`. If something is wrong they reject it with a reason, and the guest gets a fresh hold to try again.
5. Check-in and check-out work as above. The deposit is subtracted from the invoice, so the guest only pays the balance.

Example: 3 nights at 300 a night is 900. With a 50% deposit the guest sends 450 to confirm the booking and pays the remaining 450 at check-out.

If a hold runs out before the guest pays, the booking is cancelled automatically and the dates become free again.

---

## Booking Rules

| Rule | Details |
|---|---|
| No double booking | A room cannot be booked for dates that overlap another active booking. One guest can check in on the day another checks out |
| Price | The nightly rate is fixed when the booking is made, so later price changes never affect existing bookings |
| Billing | Booked nights times the nightly rate, even if the guest arrives late or leaves early |
| Check-in | Only confirmed bookings, within the stay dates, into a room that is available |
| Deposit | 50% of the stay total by default |
| Payment hold | Online bookings hold the dates for 60 minutes by default |
| Free cancellation | Up to 48 hours before check-in by default. Cancelling later keeps the deposit. If the hotel cancels, the deposit is always refunded |
| Online limits | Up to 30 nights per booking and 3 unpaid bookings per guest |
| Room photos | Up to 8 per room, JPEG, PNG or WebP, up to 5 MB each. The first one is the cover |

The deposit, hold time and free-cancellation window can be changed by an admin, and so can the MoMo number guests pay to. Online booking stays closed until the admin has saved a MoMo number.

Refunds are done by hand: staff send the money back by MoMo and record the reference in the system.

---

## Tech Stack

Java 25 Â· Spring Boot 4.1.1 Â· Spring Security (JWT + WebAuthn) Â· Spring Data JPA / Hibernate Â· PostgreSQL Â· Cloudinary (room photos) Â· MapStruct Â· Lombok Â· springdoc-openapi (Swagger) Â· Bucket4j (rate limiting) Â· Caffeine (caching) Â· Thymeleaf + Spring Mail Â· Flyway (included, disabled by default)

---

## Project Structure

```
com.dev.hotelmanagement
â”œâ”€â”€ features
â”‚   â”œâ”€â”€ audit         # audit log
â”‚   â”œâ”€â”€ auth          # login, tokens, passkeys, email flows, security config
â”‚   â”œâ”€â”€ billing       # invoices
â”‚   â”œâ”€â”€ guest         # guest records
â”‚   â”œâ”€â”€ media         # room photos (Cloudinary)
â”‚   â”œâ”€â”€ payment       # MoMo deposits, refunds
â”‚   â”œâ”€â”€ portal        # guest sign-up, public room search, online booking
â”‚   â”œâ”€â”€ reservation   # reservations, check-in and check-out
â”‚   â”œâ”€â”€ room          # rooms
â”‚   â”œâ”€â”€ settings      # MoMo number, deposit and cancellation rules
â”‚   â”œâ”€â”€ shared        # config, constants, DTOs, exceptions, utils
â”‚   â”œâ”€â”€ staff         # staff accounts
â”‚   â””â”€â”€ user          # current user and account deletion
â”œâ”€â”€ handler           # global error handling
â””â”€â”€ HotelManagementApplication.java
```

Each feature keeps its own controller, service, repository, model, DTOs and mappers together.

---

## Getting Started

**Requirements:** JDK 25, Maven, a PostgreSQL database, an SMTP account (for emails), a Google OAuth client ID (for Google sign-in) and a Cloudinary account (for room photos).

1. Create an empty PostgreSQL database.
2. Copy the example config and fill it in:
   ```
   cp .env.example .env            # PowerShell: Copy-Item .env.example .env
   ```
3. First run only: set `DDL_AUTO=update` in `.env` so Hibernate creates the tables (use `create` for a throwaway local database, it wipes data). Afterwards use `validate`.
4. Cloudinary: create a **signed** upload preset (Settings, Upload, Upload presets) that only allows `jpg`, `png` and `webp`, and put its name in `CLOUDINARY_UPLOAD_PRESET`.
5. Start the app:
   - From an IDE or a run configuration that loads `.env`, run `HotelManagementApplication`.
   - From a terminal, `mvn spring-boot:run` does **not** read `.env`. Load it into the session first (PowerShell):
     ```powershell
     Get-Content .env | Where-Object { $_ -match '^\s*[A-Za-z_][A-Za-z0-9_]*\s*=' } | ForEach-Object {
       $name, $value = $_ -split '=', 2
       [Environment]::SetEnvironmentVariable($name.Trim(), $value.Trim().Trim('"').Trim("'"), 'Process')
     }
     mvn spring-boot:run
     ```
6. The first admin account is created on startup from `ADMIN_EMAIL` and `ADMIN_PASSWORD` (the password must be at least 8 characters). Leave `ADMIN_EMAIL` blank to skip. Log in with that account.
7. Set `SWAGGER_ENABLED=true` in development to open the docs at `/swagger-ui/index.html`. Log in through `POST /api/v1/auth/login`, then use **Authorize** with the access token.
8. Before guests can book online, log in as admin and save the hotel's MoMo details with `PUT /api/v1/settings`.

---

## Configuration

Everything is configured through environment variables (see `.env.example` for the full, commented list).

| Variable | Required | Purpose |
|---|---|---|
| `DATABASE_URL`, `DATABASE_USERNAME`, `DATABASE_PASSWORD` | yes | PostgreSQL connection |
| `DDL_AUTO` | no (`validate`) | Hibernate schema mode: `validate`, `update`, `create` |
| `JWT_SECRET` | yes | Base64 secret, at least 32 bytes |
| `JWT_ACCESS_TOKEN_EXPIRATION`, `JWT_REFRESH_TOKEN_EXPIRATION` | no (`PT15M`, `P7D`) | Token lifetimes (ISO-8601 or `15m` / `7d`) |
| `CORS_ORIGINS_ALLOWED` | yes | Comma-separated exact origins (no `*`), including your web client |
| `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD` | yes | SMTP settings |
| `MAIL_FRONTEND_URL` | yes | Base URL used in email links |
| `APP_MAIL_FROM` | no (`MAIL_USERNAME`) | Sender address if the SMTP username isn't one |
| `WEBAUTHN_ALLOWED_ORIGINS`, `WEBAUTHN_RP_ID` | yes | Passkey origins and relying-party domain |
| `GOOGLE_CLIENT_ID` | yes | Google OAuth client ID(s), comma-separated |
| `ADMIN_EMAIL` | no (blank skips seeding) | Email of the first admin. An existing account with this email is promoted to ADMIN |
| `ADMIN_PASSWORD` | no (blank) | Password for a newly created admin. At least 8 characters |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | yes | Cloudinary account for room photos |
| `CLOUDINARY_UPLOAD_PRESET` | yes | Name of the signed upload preset |
| `CLOUDINARY_ROOT_FOLDER` | no (`hotel`) | Top-level folder for the photos |
| `SWAGGER_ENABLED` | no (`false`) | Publish the API docs |
| `EXPOSED_ENDPOINTS` | no (`health,info`) | Actuator endpoints to expose |
| `BASE_URL` | no (`/actuator`) | Actuator base path |
| `APP_NAME` | no (`auth-starter`) | Application name (also used as the passkey RP name) |

---

## API Overview

All endpoints are under `/api/v1`. **Public** endpoints need no token. Everything else needs `Authorization: Bearer <access token>`.

### Public

| Endpoint | What it does |
|---|---|
| `GET /public/rooms` | Search rooms by dates (`checkInDate` and `checkOutDate`, `yyyy-MM-dd`), `type`, `minPrice`, `maxPrice` and `guests` |
| `GET /public/rooms/{id}` | One room with all its photos, and whether it is free for the given dates |
| `POST /portal/auth/register` | Create a guest account |
| `POST /auth/login`, `/auth/google`, `/auth/refresh`, `/auth/logout` | Sign in and sessions |
| `GET /auth/verify-email`, `GET /auth/confirm-email` | Email verification links |
| `POST /auth/forgot-password`, `/auth/reset-password` | Password reset |
| `POST /auth/passkeys/challenge`, `/auth/passkeys/login` | Sign in with a passkey |

### Guest (role `GUEST`)

| Endpoint | What it does |
|---|---|
| `GET` / `PUT /portal/profile` | See or complete the guest profile (name, phone, ID type and number) |
| `POST /portal/reservations` | Book a room online. The response includes the payment instructions |
| `GET /portal/reservations` | My bookings, optionally by `status` |
| `GET /portal/reservations/{id}` | One of my bookings |
| `POST` / `GET /portal/reservations/{id}/payments` | Submit a MoMo payment, or see my payments for a booking |
| `PATCH /portal/reservations/{id}/cancel` | Cancel a booking. Says how much is refunded |

### Staff (roles `ADMIN` and `RECEPTIONIST` unless noted)

| Area | Endpoints |
|---|---|
| Rooms | `GET /rooms`, `GET /rooms/{id}`, `PATCH /rooms/{id}/status`; admin only: `POST /rooms`, `PUT /rooms/{id}`, `DELETE /rooms/{id}` |
| Room photos | `GET /rooms/{id}/images`; admin only: `POST /rooms/{id}/images/upload-params`, `POST /rooms/{id}/images`, `PATCH /rooms/{id}/images/{imageId}/cover`, `DELETE /rooms/{id}/images/{imageId}` |
| Guests | `POST /guests`, `GET /guests`, `GET /guests/{id}`, `PUT /guests/{id}`; admin only: `DELETE /guests/{id}` |
| Reservations | `POST /reservations`, `GET /reservations`, `GET /reservations/available-rooms`, `GET /reservations/{id}`, `PATCH /reservations/{id}/cancel`, `PATCH /reservations/{id}/check-in`, `PATCH /reservations/{id}/check-out` |
| Invoices | `GET /invoices`, `GET /invoices/{id}`, `PATCH /invoices/{id}/pay` |
| Payments | `GET /payments`, `GET /payments/{id}`, `PATCH /payments/{id}/confirm`, `PATCH /payments/{id}/reject`, `PATCH /payments/{id}/refunded` |
| Staff accounts (admin) | `POST /staff`, `GET /staff`, `PATCH /staff/{id}/role`, `POST /staff/{id}/resend-invite`, `DELETE /staff/{id}` |
| Settings (admin) | `GET /settings`, `PUT /settings` |
| Audit | `GET /audits/me` (any signed-in user), `GET /audits` (admin) |

### Account

| Endpoint | What it does |
|---|---|
| `GET /users/me` | The signed-in user's profile |
| `POST /auth/resend-verification-email`, `/auth/change-email` | Email changes |
| `POST /auth/passkeys/initialize`, `/auth/passkeys/register`; `GET /auth/passkeys`; `DELETE /auth/passkeys/{id}` | Manage passkeys |
| `POST /users/me/setup-password-request`, `/users/me/setup-password` | Set a first password (accounts without one) |
| `POST /users/me/deletion-request`, `DELETE /users/me` | Delete the account |

**Responses:** success is `{ "msg": "...", "data": ... }`. Errors are `{ "msg": "Error occurred: <STATUS>", "data": ... }`, and validation errors put `{ field: message }` in `data`. Lists are paged and the page numbers start at 1.

---

## Before Going Live

- Use HTTPS only and a strong random `JWT_SECRET`.
- Set `DDL_AUTO=validate`. Flyway is included but disabled, so generate the database schema once for the first deployment and enable Flyway for later changes.
- List your exact web origins in `CORS_ORIGINS_ALLOWED`, set `SWAGGER_ENABLED=false` and `EXPOSED_ENDPOINTS=health,info`.
- Keep the Cloudinary secret and the SMTP password out of the repository.
- Behind a reverse proxy, keep `server.forward-headers-strategy=native` so rate limits and audit logs see the real client IP.
- Passkeys need `WEBAUTHN_RP_ID` and `WEBAUTHN_ALLOWED_ORIGINS` to match the real domain.
- Save the hotel's MoMo details in the settings before opening online booking.

---

## Current Limitations

- Payments are manual: guests send MoMo money themselves and staff confirm it. There is no card or payment gateway.
- There are no booking confirmation or reminder emails or SMS yet, apart from the sign-up and password emails.
- Housekeeping tasks, extra charges (room service, minibar, laundry), reports and seasonal pricing or promo codes are not built yet.
- Caches, rate limits and one-time codes live in the server's memory. They reset on restart and are not shared between instances, so run a single instance or move them to Redis.
- A deleted account keeps its email reserved, so the same email cannot sign up again.
