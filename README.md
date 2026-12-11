# RideMate — JavaFX Ride-Sharing System

RideMate is a desktop ride-sharing application built as a Java OOP lab project. Passengers request rides or book a driver directly, drivers accept and complete them, passengers rate drivers, both sides can chat, and an administrator manages accounts, locations and fares.

It uses JavaFX for the user interface and a local SQLite database for persistent storage.

> **This is a demonstration project.** There is no email/SMS provider, so account verification uses a clearly labelled **demo OTP** (see below).

## 🚀 Download RideMate

**Get the latest Windows installer and start using RideMate!**

[![Download RideMate](https://img.shields.io/badge/Download-RideMate%20for%20Windows-blue?style=for-the-badge&logo=windows)](https://github.com/RideMateTeam/Ride-Mate/releases/latest)

[View All Releases](https://github.com/RideMateTeam/Ride-Mate/releases)

## Main Features

### Accounts & Security

- Registration and sign-in with PBKDF2-hashed passwords (no plain-text passwords anywhere, including the administrator).
- Six-digit demo OTP verification: 5-minute expiry, 5 attempts, 30-second resend cooldown, a new code invalidates the old one, and one-time use.
- Deactivated accounts cannot sign in or perform any ride/chat/rating operation; every service re-checks the database.
- Role checks on every screen change; passengers and drivers cannot access the admin dashboard.

### Passenger

- Request a ride from available drivers or **book a specific online driver**.
- View live ride lists and ride status.
- Cancel eligible rides.
- Chat with the assigned driver.
- Rate completed rides (1–5 stars with optional review).
- Edit personal profile.
- View real statistics: total, completed and active rides, and total spending.

### Driver

- Go online/offline.
- Accept or reject ride requests (direct bookings are labelled).
- View active ride information and complete rides.
- View ride history.
- View real earnings and real average rating ("Not rated yet" until someone rates).
- Edit personal profile and vehicle details.
- Read passenger reviews.

### Chat

- Two-panel messenger interface.
- Conversation list with avatars, last-message preview, timestamps, unread badges and search.
- Message bubbles with timestamps and read receipts.
- Persistent message history.
- Enter to send / Shift+Enter for a new line.
- Light and dark themes (saved per user).
- Completed or cancelled rides remain readable but become read-only.

### Administrator

- Live overview counts.
- Passenger and driver management tables.
- Search and active/inactive filters.
- View user details.
- Edit names, phone numbers and vehicle information.
- Activate/deactivate accounts with confirmation.
- Manage locations and fare rules.
- Audit log of administrative actions.

### UI & Branding

- Consistent design system using `theme.css`.
- Custom RideMate logo and visual branding.
- Logo displayed above the RideMate name in the login and registration sidebars.
- Branded logo in Passenger, Driver and Admin dashboard navigation areas.
- Custom application icon for the JavaFX window.
- Screen fade/slide transitions.
- Button hover/press feedback.
- Card hover lift.
- Rows animate only when their content changes.
- Toast notifications.
- Confirmation and rating dialogs.
- Loading indicators on sign-in and registration.
- Empty states throughout the application.

Every number on every screen is read from the database. When there is no data, the application displays an empty state or a real zero — never a made-up value.

## Technology Stack

| Technology | Purpose |
|---|---|
| Java 25 | Core programming language |
| JavaFX 25 | Desktop GUI framework |
| FXML | UI structure |
| CSS | UI styling and themes |
| Maven | Build and dependency management |
| SQLite | Local database |
| JDBC | Java database connectivity |
| SQLite JDBC 3.50.3.0 | SQLite database driver |

## Project Structure

```text
src/main/java/ridemate/
  App.java                 Entry point, screen host, role-checked navigation,
                           toast layer and application icon configuration
  controllers/             JavaFX controllers only (no SQL): Login, Register,
                           Verify, PassengerDashboard, DriverDashboard,
                           Profile, Admin, Chat
  services/                Business rules and authorization: AuthService,
                           VerificationService (OTP), RideService,
                           RatingService, ChatService, UserService,
                           AdminService, LocationService, FareService,
                           AccessGuard, PasswordHasher, SessionManager
  models/                  User/Passenger/Driver/Admin, Ride, RideStatus,
                           Rating, ChatMessage, etc.
  database/                DatabaseConnection, DatabaseInitializer
                           (schema + migration), Transactions
  utils/                   AnimationUtils, Toast, Dialogs, AsyncUi,
                           Validation, OtpInput, Avatar, list cells

src/main/resources/ridemate/
  images/
    ridemate-logo.png      Main RideMate logo
    ridemate.ico           Windows icon asset
  views/
    *.fxml                 login, register, verify, passenger-dashboard,
                           driver-dashboard, profile, admin-dashboard, chat
  styles/
    theme.css              Shared design system
    chat.css               Light and dark chat themes
    login.css              Login styling
    register.css           Registration styling

tests/                     Service integration tests and end-to-end UI tests
docs/                      AUDIT.md, TESTING.md, screenshots/
```

## Branding & Application Icon

RideMate uses a custom blue-and-navy logo designed around the concept of transportation, navigation and road connectivity.

The logo is stored at:

```text
src/main/resources/ridemate/images/ridemate-logo.png
```

It is used in:

- Login screen branding sidebar.
- Registration screen branding sidebar.
- Passenger dashboard navigation.
- Driver dashboard navigation.
- Administrator dashboard navigation.
- JavaFX application window icon.

A Windows `.ico` asset is also included for application packaging.

The same branding is maintained across the application's screens to provide a consistent visual identity.

## Database

SQLite database file: **`ridemate.db`**

The database is created in the folder from which the application is started. Override its location with:

```bash
-Dridemate.db=/path/file.db
```

On every start, `DatabaseInitializer` runs an **additive, idempotent migration**:

- Tables are created using `IF NOT EXISTS`.
- New columns are added only when missing.
- Existing data is not deleted or rewritten.
- Existing users, rides and messages are preserved.

You do **not** need to delete your existing database.

| Table | Purpose |
|---|---|
| `users` | Accounts, including `is_active`, `is_verified` and `chat_theme` |
| `locations` | Pickup and destination locations |
| `fare_rules` | Fare configuration |
| `rides` | Ride requests and ride status |
| `conversations` | Chat conversations |
| `messages` | Chat messages, including `read_at` |
| `verification_codes` | OTP email, salted code hash, expiry and attempts |
| `ratings` | One rating per ride (`UNIQUE(ride_id)`, `CHECK(stars BETWEEN 1 AND 5)`) |
| `ride_declines` | A declined broadcast request is hidden only for that driver |
| `admin_audit_log` | Administrative activity records |

Foreign keys are enforced. Multi-step operations (accept, cancel, complete, rate, OTP verification and admin actions) run in one locked transaction (`BEGIN IMMEDIATE`) and roll back on errors.

### Existing Accounts

Accounts created before this version are not automatically marked verified.

The first time an existing user signs in, they are taken to the OTP verification screen once. After successful verification, they can sign in normally.

## Run the Project

### Requirements

- JDK 25
- Maven 3.9+
- SQLite (no separate installation required)

### Run using Terminal

```bash
mvn clean javafx:run
```

Alternatively, run `ridemate.App` from an IDE using the `ridemate` module.

## Administrator Account

The administrator is stored as a normal row in the `users` table with a hashed password.

A default demonstration administrator is created on first start if no admin exists.

**Default demo credentials:**

```text
Email:    admin@ridemate.com
Password: Admin@123
```

Change these before the first start using:

```text
RIDEMATE_ADMIN_EMAIL
RIDEMATE_ADMIN_PASSWORD
```

If the database already contains an administrator, these environment variables are ignored.

## Demo OTP Verification

1. Register or sign in with an unverified account.
2. The verification screen displays an orange **DEMO MODE** box containing the six-digit code.
3. Nothing is sent through email or SMS.
4. Enter the code and press **Verify**.
5. Incorrect codes consume one of the five attempts.
6. The code expires after five minutes.
7. Resend becomes available after 30 seconds and invalidates the previous code.

The OTP is stored only as a salted hash and is never written to logs.

Set the environment variable:

```text
RIDEMATE_DEMO_OTP=false
```

to hide the demo box. However, no code can be obtained until a real email/SMS delivery provider is integrated into `VerificationService`.

## Tests

Plain-Java test runners (no JUnit required) are available in `tests/`.

Reported automated test results:

| Test Suite | Checks |
|---|---:|
| Service-layer tests | 224 |
| End-to-end UI tests | 112 |
| **Total** | **336** |

The tests cover:

- Authentication and OTP.
- Database migration.
- Concurrent ride acceptance.
- Transaction rollback.
- Authorization.
- Passenger and Driver operations.
- Fare calculation.
- Chat and read receipts.
- Ratings and reviews.
- Admin operations.
- UI navigation and interactions.

See [`docs/TESTING.md`](docs/TESTING.md) for execution instructions and details about what was and was not verified.

## Known Limitations

- Email addresses cannot be changed because the sign-in identity is bound to OTP verification.
- No profile picture upload; avatars use user initials.
- No real OTP delivery (demo only).
- No password change/reset functionality.
- No sign-in rate limiting.
- Chat refreshes through polling every two seconds; there is no WebSocket push.
- No accurate online/offline presence indicator because heartbeat tracking is not implemented.
- Broadcast requests are shown to every online driver regardless of vehicle type.
- Only direct bookings require the selected driver's vehicle type to match the requested type.
- Drivers must be online to see ride requests.
- Direct booking requests have no timeout. They remain pending until the driver responds, the passenger cancels, or the driver goes offline (which declines them).
- Admin role filtering uses separate **Passengers** and **Drivers** tabs rather than one combined table.
- The `messages` table retains its original columns (`conversation_id`, `message_text`); ride and receiver information are derived through `conversations`.
- OTP storage uses `code_hash` rather than a plain-text `code` column.
- The ৳ symbol requires a font with the Bengali taka glyph. Standard fonts on Windows/macOS generally support it; some Linux environments may fall back to another font.

---

## Project Information

**Project:** RideMate  
**Project Type:** Java OOP Lab Project  
**Application:** Desktop Ride-Sharing Management System  
**Core Language:** Java 25  
**GUI Framework:** JavaFX 25  
**Database:** SQLite  
**Architecture:** Layered Architecture with MVC-style separation

**RideMate — Your Journey, Our Priority.**
