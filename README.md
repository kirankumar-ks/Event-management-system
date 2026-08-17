# 🎪 Event Management System

A complete, modern, fully-functional **Event Management System** web application built for a college-level Computer Science project.

**Tech stack:** HTML5 · CSS3 · JavaScript (frontend) + **Spring Boot 3** (REST API) + **MySQL** (database) + **JWT** (authentication)

---

## ✨ Features

| Role | Capabilities |
|---|---|
| **Admin** | Dashboard, manage users / categories / venues, view all registrations, view payments, reports & overall statistics |
| **Organizer** | Create / edit / delete own events, manage status, view participants, view event statistics & revenue |
| **Participant** | Register & login, browse / search / filter events, book tickets, cancel bookings, view booking history & profile |

- Secure JWT authentication with **BCrypt** password hashing (never plain text)
- Role-based authorization (protected admin / organizer / user areas)
- Automatic `total_amount = number_of_tickets × ticket_price`
- Prevents duplicate registrations and over-capacity bookings
- Fully responsive UI (desktop / tablet / mobile), cards, tables, modals, toasts, pagination, filters, charts
- Frontend is served by the same Spring Boot application — **one command runs the whole project**

---

## 📁 Project Structure

```
event-management-system/
│
├── frontend/                     # HTML/CSS/JS single-page-style app
│   ├── index.html                # Home (hero, upcoming events, categories)
│   ├── login.html                # Login with demo role auto-fill
│   ├── register.html             # Registration (name, email, phone, password, role)
│   ├── events.html               # Browse + search + filter + pagination
│   ├── event-details.html        # Event details + Register/Book button
│   ├── booking.html              # Ticket booking + total calculation + confirmation
│   ├── create-event.html         # Create / edit event form (organizer)
│   ├── dashboard.html            # Role-aware dashboard (admin / organizer / user)
│   ├── css/style.css             # Global responsive stylesheet
│   ├── js/
│   │   ├── auth.js               # JWT storage, session, role guards
│   │   ├── api.js                # REST fetch wrapper (Authorization header)
│   │   ├── ui.js                 # Toasts, modals, confirm, loaders, pagination, formatting
│   │   ├── components.js         # Shared navbar + footer
│   │   ├── home.js · events.js · event-details.js · booking.js
│   │   ├── create-event.js · dashboard.js · login.js · register.js
│   └── images/                   # Logo + placeholder graphics
│
├── backend/                      # Spring Boot Maven project (contains Maven Wrapper)
│   ├── mvnw / mvnw.cmd           # Build without installing Maven
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/eventmanagement/
│       │   ├── config/           # SecurityConfig, WebConfig (serves frontend), DataSeeder
│       │   ├── controller/       # Auth, User, Event, Category, Venue, Registration, Payment, Stats
│       │   ├── service/          # Business logic (capacity, ownership, revenue)
│       │   ├── repository/       # Spring Data JPA interfaces
│       │   ├── model/            # User, Category, Venue, Event, Registration, Payment
│       │   ├── dto/              # Request/response objects with validation
│       │   ├── security/         # JwtUtil, JwtAuthenticationFilter, UserDetailsService
│       │   └── exception/        # Global error handler (consistent JSON errors)
│       └── resources/application.properties
│
├── database/
│   └── database.sql              # Full schema + sample data + 10 useful queries
│
└── README.md                     # You are here
```

---

## 🗄️ 1. Database Setup Instructions

1. **Install MySQL** (8.x recommended). On Windows use the [MySQL Installer](https://dev.mysql.com/downloads/installer/); on Ubuntu: `sudo apt install mysql-server`.
2. **Start the MySQL service** (MySQL Installer usually does this automatically; on Linux run `sudo systemctl start mysql`).
3. Open a terminal and import the script:

```bash
# Windows (cmd)
mysql -u root -p < database/database.sql

# Linux / macOS
mysql -u root -p < database/database.sql
```

Enter your MySQL root password when prompted. This creates the `event_management_system` database, all tables, sample data, and leaves 10 ready-to-run useful queries at the bottom of the file.

> 💡 If you skip this step, the application creates the tables automatically and seeds the same demo data on first launch via `DataSeeder`.

## ⚙️ 2. MySQL Configuration

Backend settings live in `backend/src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/event_management_system?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true
spring.datasource.username=root
spring.datasource.password=root
```

Change `username` / `password` to your local MySQL credentials. (On a typical Windows MySQL install the root password is whatever you chose during installation.)

## 🍃 3. Spring Boot Configuration

Key settings in `application.properties`:

| Property | Purpose |
|---|---|
| `server.port=8080` | HTTP port of the application |
| `spring.datasource.*` | MySQL connection |
| `spring.jpa.hibernate.ddl-auto=update` | Auto-creates/updates tables if `database.sql` wasn't imported |
| `app.jwt.secret` | JWT signing secret (≥ 32 bytes) |
| `app.jwt.expiration-ms=86400000` | Token validity (24 hours) |
| `app.frontend-dir=../frontend/` | Where the frontend static files are served from |

## ▶️ 4. How to Run the Backend

> Requirement: **Java 17+** (Java 21 recommended). Maven is **not** required — the Maven Wrapper is included.

```bash
cd backend
mvnw spring-boot:run        # Windows
./mvnw spring-boot:run      # Linux / macOS
```

The app starts on **http://localhost:8080**. A login screen is served automatically.

To build a runnable JAR instead:

```bash
mvnw -DskipTests package
java -jar target/event-management-backend-1.0.0.jar
```

> ⚠️ Run the JAR from inside the `backend/` folder so the relative `../frontend/` path resolves.

## 🖥️ 5. How to Run the Frontend

No separate server needed — the frontend is served by the backend.

1. Start the backend (step 4).
2. Open **http://localhost:8080** in your browser.

The frontend calls the same-origin REST API (`/api/...`) automatically. For development you can also open the `frontend/*.html` files directly — just note that the API base URL must then point to the backend (see `js/api.js`).

## 🔑 6. API Documentation

Base URL: `http://localhost:8080` · Auth header: `Authorization: Bearer <token>`

### Authentication (public)
| Method | Endpoint | Body | Description |
|---|---|---|---|
| POST | `/api/auth/register` | `{fullName, email, phone, password, role}` | Create account → returns JWT |
| POST | `/api/auth/login` | `{email, password}` | Login → returns JWT |

### Users
| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/api/users/me` | any user | Own profile |
| PUT | `/api/users/me` | any user | Update own profile |
| GET | `/api/users` | admin | List all users |
| GET | `/api/users/{id}` | admin / owner | Get user |
| PUT | `/api/users/{id}` | admin / owner | Update user |
| DELETE | `/api/users/{id}` | admin | Delete user |

### Events
| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/api/events?categoryId=&status=&search=` | public | List/filter events |
| GET | `/api/events/upcoming?limit=6` | public | Upcoming events |
| GET | `/api/events/{id}` | public | Event details (incl. available seats) |
| POST | `/api/events` | organizer / admin | Create event |
| PUT | `/api/events/{id}` | owner / admin | Edit event |
| DELETE | `/api/events/{id}` | owner / admin | Delete event (no registrations) |
| GET | `/api/events/{id}/participants` | owner / admin | Participant list |

### Categories & Venues
| Method | Endpoint | Access |
|---|---|---|
| GET | `/api/categories` / `/api/venues` | public |
| POST · PUT · DELETE | `/api/categories` · `/api/categories/{id}` · `/api/venues` · `/api/venues/{id}` | admin |

### Registrations (bookings)
| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/api/registrations` | any user | Book tickets `{eventId, numberOfTickets, paymentMethod}` |
| GET | `/api/registrations/user/{userId}` | owner / admin | User booking history |
| GET | `/api/registrations/event/{eventId}` | owner / admin | Registrations for an event |
| GET | `/api/registrations` | admin | All registrations |
| DELETE | `/api/registrations/{id}` | owner / admin | Cancel booking (frees seats) |

### Payments
| Method | Endpoint | Access |
|---|---|---|
| POST | `/api/payments` | any user (payment is auto-created with a registration) |
| GET | `/api/payments/{id}` | any user |

### Statistics / Dashboards
| Method | Endpoint | Access |
|---|---|---|
| GET | `/api/stats/admin` | admin |
| GET | `/api/stats/organizer` | organizer |
| GET | `/api/stats/user` | any user |

### Validation & rules enforced by the backend
- Required fields, valid email, phone format (`7–15 digits`), password ≥ 6 chars
- Event date cannot be in the past; end time after start time; capacity ≥ 1; price ≥ 0
- Tickets ≥ 1; cannot exceed available seats (event full → blocked)
- Duplicate registration for the same event blocked
- `total_amount` auto-computed as `tickets × ticket_price`
- Organizers can only manage their own events; users only their own bookings

## 👤 7. Sample Login Credentials

| Role | Email | Password |
|---|---|---|
| **Admin** | `admin@ems.com` | `Admin@123` |
| **Organizer** | `sarah@ems.com` | `Organizer@123` |
| **Organizer** | `mike@ems.com` | `Organizer@123` |
| **Participant** | `john@ems.com` | `User@123` |
| **Participant** | `emma@ems.com` | `User@123` |
| **Participant** | `liam@ems.com` | `User@123` |
| **Participant** | `olivia@ems.com` | `User@123` |
| **Participant** | `noah@ems.com` | `User@123` |
| **Participant** | `ava@ems.com` | `User@123` |

> On the login page, selecting a **Role** automatically fills the matching demo credentials.

## 🧾 8. SQL Database Script

`database/database.sql` contains:

- `CREATE DATABASE event_management_system`
- All 6 tables with primary/foreign keys, UNIQUE, NOT NULL, CHECK constraints and indexes
- Sample users, categories, venues, events, registrations and payments
- 10 useful queries (upcoming events, available seats, booking history, participants, total revenue, most popular events, events by category, organizer stats, monthly revenue, total registrations)

## 🔗 9. Database Relationships

```
users ──1:N── events ──N:1── categories
  │              │
  │              └────N:1── venues
  │
  └────1:N── registrations ──N:1── events
                 │
                 └────1:1── payments
```

- **One user organizes many events** — `events.organizer_id → users.user_id` (RESTRICT on delete)
- **One category contains many events** — `events.category_id → categories.category_id`
- **One venue hosts many events** — `events.venue_id → venues.venue_id`
- **One user has many registrations** — `registrations.user_id → users.user_id`; `UNIQUE(event_id, user_id)` stops duplicates
- **One event has many registrations** — `registrations.event_id → events.event_id`
- **One registration has one payment** — `payments.registration_id → registrations.registration_id` (UNIQUE)
- All foreign keys use `ON UPDATE CASCADE`; delete rules use `RESTRICT` (payments use `CASCADE` when a registration is removed)

## ✅ 10. What Was Verified

- Backend compiles and boots against MySQL 8.4 (`BUILD SUCCESS`)
- Public pages + static assets served at `/`
- Login returns a JWT; protected endpoints reject missing/invalid tokens (401)
- Admin-only endpoints reject users/participants (403); organizer cannot edit another organizer's event (403)
- Booking computes the correct total, reduces available seats, blocks duplicates & over-capacity, and cancellation frees seats
- Search/filter endpoints return correct results

---

**License:** MIT — free to use for academic projects.
