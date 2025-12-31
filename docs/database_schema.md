# Database Schema & API Design (FitPulse)

## 1. Hybrid Database Architecture

Since you have a **JD Cloud Server**, this is the perfect production-grade setup.

| Database | Technology | Usage |
| :--- | :--- | :--- |
| **Relational** | **MySQL 8.0** | User accounts, Bookings, Subscriptions, Devices (Inventory). |
| **Time-Series** | **MongoDB** | High-volume IoT data (Heart rate logs every 3 seconds), Chat logs (AI history). |
| **Cache** | **Redis** | Real-time WebSocket sessions, API caching. |

---

## 2. Security Configuration (JD Cloud)

> [!IMPORTANT]
> **Do not open Port 3306/27017 to the whole world (0.0.0.0).**

**Recommended Setup**:
1.  **Install Docker** on JD Cloud.
2.  Run the databases in Docker containers.
3.  **Option A (Safest)**: Use an SSH Tunnel to connect from your local laptop.
4.  **Option B (Easier)**: In JD Cloud Security Group, allow Traffic to Port 3306 *only from your Home IP*.

---

## 3. Data Models

### A. Core Relational Data (Prisma / MySQL)

**User**
*   `id`: UUID
*   `email`: String (Unique)
*   `role`: Enum (MEMBER, COACH, ADMIN)
*   `profile`: JSON (Height, Weight, Age)

**GymEquipment** (The "inventory" entry)
*   `id`: UUID
*   `serialNumber`: String (BLE Mac Address)
*   `type`: Enum (TREADMILL, BIKE, ROWER)
*   `status`: Enum (ONLINE, OFFLINE, MAINTENANCE)

**Booking**
*   `id`: UUID
*   `userId`: FK
*   `classId`: FK
*   `startTime`: DateTime
*   `status`: Enum (CONFIRMED, CANCELLED)

### B. IoT Data (Mongoose / MongoDB)

**DeviceTelemetry** (Time Series Collection)
*   `deviceId`: String (Indexed)
*   `timestamp`: Date
*   `metrics`: Object
    *   `heartRate`: Number
    *   `speed`: Number
    *   `wattage`: Number
    *   `incline`: Number

**AIChatLog**
*   `sessionId`: String
*   `messages`: Array of Objects [{ role: 'user', text: '...' }, { role: 'ai', text: '...' }]

---

## 4. API Structure (NestJS)

We will use a standard **REST + WebSocket** approach.

### REST Endpoints
*   `POST /auth/login`
*   `GET /users/profile`
*   `POST /bookings` (Book a class)
*   `GET /devices` (Admin: List all machines)

### WebSocket (Gateway)
*   **Event**: `data:telemetry`
    *   **Payload**: `{ bpm: 140, speed: 12 }`
    *   **Action**: Backend saves to MongoDB -> Broadcasts to `Dashboard` (Vue3) via Socket.io.

---

## 5. Next Steps
1.  Install MySQL/Mongo on your Cloud Server (using Docker is best).
2.  Configure `.env` in `apps/api`.
3.  Set up **Prisma** in `apps/api`.
