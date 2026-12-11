# RIDEMATE
## Complete Project Short Notes
**Java OOP Lab Project | Ride-Sharing Management System**

### 1. Project Introduction

RideMate is a JavaFX-based desktop ride-sharing application developed using Java and Object-Oriented Programming (OOP).

It connects three types of users:
- **Passenger:** Requests rides and books drivers.
- **Driver:** Accepts ride requests and completes rides.
- **Admin:** Manages users, locations, fares and system activities.

**Main objective:** To develop a structured ride-sharing management system with user authentication, ride booking, fare calculation, communication and administration.

---

### 2. Technologies & Tools Used

| Technology / Tool | Purpose | Why Used |
|---|---|---|
| Java 25 | Core programming | OOP and application logic |
| JavaFX 25 | GUI framework | Interactive desktop interface |
| FXML | UI structure | Separates UI from Java logic |
| CSS | UI styling | Colors, themes and design |
| SQLite | Database | Lightweight local data storage |
| JDBC | Database connectivity | Connects Java with SQLite |
| Maven | Build management | Dependencies and project building |
| VS Code | Code editor | Writing and managing code |
| Scene Builder | UI designer | Visually designing FXML layouts |
| Git | Version control | Tracks code changes |
| GitHub | Repository hosting | Team collaboration and source sharing |
| JDK 25 | Java development kit | Compiling and running Java |

**Why JavaFX?** Supports modern UI controls, FXML, CSS, animations and interactive components.

**Why SQLite?** It is lightweight, serverless and stores the database in a local file.

**Why Maven?** Automatically manages project dependencies and build operations.

**Why JDBC?** Allows Java to execute SQL queries and communicate with SQLite.

---

### 3. Application Architecture

RideMate follows a layered architecture with MVC-style separation.

**Main execution flow:**

User → JavaFX UI → Controller → Service → Database → Result → UI

| Layer | Responsibility |
|---|---|
| View | Displays application interface |
| Controller | Handles user interactions |
| Model | Represents application data |
| Service | Contains business logic |
| Database | Stores and retrieves information |
| Utils | Provides reusable helper functions |

**Important packages:**

- `controllers/` – LoginController, RegisterController, PassengerDashboardController, DriverDashboardController, AdminController, ChatController, etc.
- `models/` – User, Passenger, Driver, Admin, Ride, Rating, ChatMessage, etc.
- `services/` – AuthService, RideService, FareService, ChatService, AdminService, etc.
- `database/` – DatabaseConnection, DatabaseInitializer, Transactions.
- `utils/` – Validation, Dialogs, Toast, AnimationUtils, AsyncUi, etc.
- `resources/views/` – FXML files.
- `resources/styles/` – CSS files.

### 4. Main Application Workflow

1. Application starts through `App.java`.
2. SQLite database initializes through `DatabaseInitializer`.
3. Login screen appears.
4. New users register as Passenger or Driver.
5. User completes demo OTP verification.
6. User logs in using email and password.
7. System checks the user's role and account status.
8. Appropriate dashboard opens.
9. Users perform their role-specific activities.
10. Data is saved and retrieved from SQLite.

---

### 5. User Registration & Authentication

**Registration:**
- Passenger and Driver registration.
- Input validation.
- Duplicate email checking.
- Password hashing.
- Account verification.

**OTP Verification:**
- Six-digit demo OTP.
- 5-minute expiry.
- Maximum 5 incorrect attempts.
- 30-second resend cooldown.
- Previous code becomes invalid after a new code is generated.
- OTP is stored as a salted hash.

**Important:** No real email or SMS provider is connected. OTP is displayed through Demo Mode.

**Password Security:**

PBKDF2 is used to hash passwords instead of storing plain-text passwords.

**Role-Based Access Control (RBAC):**

- Passenger → Passenger Dashboard.
- Driver → Driver Dashboard.
- Admin → Admin Dashboard.

Unauthorized users cannot access restricted screens or operations.

---

### 6. Passenger Features

1. Register and login.
2. View passenger dashboard.
3. Select pickup and destination.
4. Select vehicle type.
5. Calculate estimated fare.
6. Request a ride from available online drivers.
7. Book a specific online driver directly.
8. View ride status and ride history.
9. Cancel eligible rides.
10. Chat with assigned driver.
11. Rate completed rides (1–5 stars).
12. Write optional reviews.
13. Edit personal profile.
14. View total rides, completed rides, active rides and total spending.

**Two Booking Methods:**

- **Broadcast Booking:** Request is shown to all online drivers, regardless of vehicle type.
- **Direct Booking:** Passenger selects a particular online driver. The selected driver's vehicle type must match the requested type.

---

### 7. Driver Features

1. Register and login.
2. Go Online / Offline.
3. Receive incoming ride requests while online.
4. Accept or reject requests.
5. Identify direct booking requests.
6. View active ride information.
7. Complete assigned rides.
8. View ride history.
9. View total earnings.
10. View average rating and passenger reviews.
11. Edit profile and vehicle information.

**Ride Status:**

`REQUESTED → ACCEPTED → COMPLETED`

Other possible ending statuses:
- REJECTED
- CANCELLED

A driver cannot accept multiple active rides simultaneously.

---

### 8. Fare Calculation System

Fare is calculated using admin-defined fare rules.

**Formula:**

Fare = (Base Fare + Distance × Per KM Rate) × Multiplier

Final Fare = Maximum of Calculated Fare and Minimum Fare.

**Example:**

- Base Fare = ৳50
- Distance = 5 km
- Per KM Rate = ৳15
- Multiplier = 1
- Minimum Fare = ৳60

Fare = (50 + 5 × 15) × 1

**Final Fare = ৳125**

Distance is calculated from the absolute difference between the selected locations' distance-from-base values. It is not GPS-based road distance.

**FareService.java** handles fare calculation and fare-rule management.

Admin can update:
- Base Fare
- Per KM Rate
- Minimum Fare
- Multiplier

---

### 9. Chat System

Passenger and assigned Driver can communicate through an integrated messenger.

**Features:**
- Two-panel chat interface.
- Conversation list.
- Message timestamps.
- Unread message badges.
- Read receipts.
- Message history.
- Conversation search.
- Light and Dark themes.
- Enter to send.
- Shift + Enter for a new line.

**How it works:**

1. Passenger books a ride.
2. Driver accepts the ride.
3. Conversation becomes available.
4. Both participants can send messages.
5. Messages are stored in SQLite.
6. Application checks for new messages every 2 seconds using polling.

**Polling:** Checking the database periodically for new messages.

It is not WebSocket-based real-time communication.

Completed or cancelled ride conversations remain readable but become read-only.

---

### 10. Rating & Review System

Passengers can rate drivers after completing rides.

- Minimum rating: 1 star.
- Maximum rating: 5 stars.
- Optional written review.
- One rating per ride.
- Driver's average rating is calculated from database records.

**Example:**

Average = (4 + 5) / 2 = 4.5 stars.

Only the passenger who owns a completed ride can rate its driver.

---

### 11. Admin Features

Admin controls the overall system.

**Dashboard Overview:**
- Total passengers.
- Total drivers.
- Ride statistics.

**User Management:**
- View passengers and drivers.
- Search and filter users.
- View user details.
- Edit user information.
- Activate or deactivate accounts.

**Location Management:**
- Add and manage pickup/destination locations.

**Fare Management:**
- Update vehicle-specific fare rules.

**Audit Log:**
- Tracks important administrative activities.
- Records actions such as user updates, activation/deactivation and fare changes.

---

### 12. Database Management

**Database:** SQLite  
**Database file:** `ridemate.db`

Important tables:

| Table | Purpose |
|---|---|
| users | All user accounts |
| rides | Ride information and status |
| locations | Pickup and destination locations |
| fare_rules | Vehicle-specific fare settings |
| conversations | Ride-based conversations |
| messages | Chat messages |
| ratings | Driver ratings and reviews |
| verification_codes | OTP verification records |
| ride_declines | Driver's rejected broadcast requests |
| admin_audit_log | Admin activity history |

**Important Database Classes:**

- `DatabaseConnection.java` – Establishes database connection.
- `DatabaseInitializer.java` – Creates and updates database schema.
- `Transactions.java` – Manages database transactions.

**JDBC:** Connects Java with SQLite.

**PreparedStatement:** Executes parameterized SQL queries and helps prevent SQL Injection.

**Transactions:** Ensures multiple database operations succeed together or roll back together.

---

### 13. Important OOP Concepts

| OOP Concept | Application |
|---|---|
| Encapsulation | Private fields and controlled access through methods |
| Inheritance | Passenger, Driver and Admin extend User |
| Polymorphism | Shared user abstraction and specialized user behavior |
| Abstraction | Separating business operations behind service interfaces/classes |
| Classes & Objects | User, Ride, Driver, Passenger, etc. |
| Enum | RideStatus and fixed status values |
| Exception Handling | Handling invalid operations and database errors |

**Inheritance Example:**

User is the parent class.

Passenger, Driver and Admin are specialized user types.

**Why OOP?**

OOP makes the application modular, reusable, maintainable and easier to extend.

---

### 14. Security Features

- PBKDF2 password hashing.
- PreparedStatement for SQL queries.
- Role-based access control.
- Account activation/deactivation checks.
- OTP expiration and attempt limits.
- OTP stored as salted hash.
- Database foreign key enforcement.
- Transaction rollback.
- Service-level authorization checks.

---

### 15. UI & Design Features

- Modern JavaFX desktop interface.
- Consistent CSS design system.
- Light and Dark chat themes.
- Screen fade/slide transitions.
- Button hover and press feedback.
- Card hover animations.
- Toast notifications.
- Confirmation dialogs.
- Rating dialogs.
- Loading indicators.
- Empty states and error messages.
- Animated lists.

---

### 16. Testing

The project's testing documentation reports:

| Test Suite | Passed | Failed |
|---|---:|---:|
| Service Layer | 224 | 0 |
| UI End-to-End | 112 | 0 |
| **Total** | **336** | **0** |

Tests cover:
- Authentication and OTP.
- Passenger and Driver operations.
- Ride booking and cancellation.
- Fare calculation.
- Chat and read receipts.
- Rating and reviews.
- Admin operations.
- Database transactions and migration.
- Role-based authorization.
- UI navigation and interactions.

**Testing limitation:** These reported tests were executed with JDK 21, OpenJFX 11 and SQLite JDBC 3.44.1, not the project's target JDK 25 / JavaFX 25 environment. The exact target toolchain still needs verification.

---

### 17. Project Limitations

- No real SMS/email OTP delivery.
- No WebSocket-based chat.
- No live GPS tracking.
- No online payment gateway.
- No password reset/change functionality.
- No profile picture upload.
- No email change functionality.
- No accurate online-presence heartbeat system.
- No real-time push notifications.

---

### 18. How to Run the Project

**Requirements:**
- JDK 25
- Maven 3.9+
- VS Code or another Java IDE

**Command:**

```bash
mvn clean javafx:run
```

The command builds the project, resolves dependencies and launches the JavaFX application.

SQLite does not require a separate database server installation.

---

### 19. Important Viva Questions

**Q1. What is RideMate?**

RideMate is a JavaFX-based desktop ride-sharing management system developed using Java OOP.

**Q2. Why JavaFX?**

To build a modern, interactive desktop GUI with FXML, CSS, controls and animations.

**Q3. What is JDBC?**

Java Database Connectivity, used to connect Java applications with databases.

**Q4. Why SQLite?**

It is lightweight, serverless and suitable for local desktop applications.

**Q5. What is FXML?**

An XML-based language used to define JavaFX UI layouts separately from Java code.

**Q6. What is Maven?**

A build automation and dependency management tool for Java projects.

**Q7. What is the Controller's responsibility?**

It handles user interactions and communicates with the Service Layer.

**Q8. What is the Service Layer?**

It contains the application's business logic and operational rules.

**Q9. What is PreparedStatement?**

A JDBC interface used to execute parameterized SQL queries safely.

**Q10. What is SQL Injection?**

A security attack where malicious SQL input attempts to manipulate database queries.

**Q11. What is a Transaction?**

A group of database operations that either complete together or roll back on failure.

**Q12. What is PBKDF2?**

A password-based key derivation function used for secure password hashing.

**Q13. What is Role-Based Access Control?**

A security mechanism that restricts system access according to user roles.

**Q14. How does the chat system work?**

Messages are stored in SQLite and the application polls the database every two seconds to check for updates.

**Q15. How does fare calculation work?**

It uses base fare, calculated distance, per-kilometer rate, vehicle multiplier and minimum fare.

**Q16. Why use OOP?**

To make code reusable, modular, organized and maintainable.

---

## Final Summary

RideMate demonstrates the practical application of:

- Java Object-Oriented Programming.
- JavaFX GUI development.
- FXML and CSS.
- SQLite database management.
- JDBC connectivity.
- MVC-style architecture.
- Authentication and security.
- CRUD operations.
- Role-based authorization.
- Database transactions.
- Ride-sharing business logic.
- Testing and debugging.

**Project Identity:** RideMate – JavaFX Ride-Sharing Management System.

**Core Technologies:** Java 25 + JavaFX 25 + SQLite + JDBC + Maven.

**Project Type:** Desktop Application | Java OOP Lab Project.
