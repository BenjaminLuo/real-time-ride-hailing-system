# Rebu (Real-Time Ride-Hailing System)

Rebu is a Singapore-based taxi-hailing application built to explore real-time event streaming. It pairs a customer app, a driver app, and a fleet simulation demo app over Apache Kafka and WebSockets, using live public taxi coordinates from Singapore's `data.gov.sg` API.

Built for NUS `SWE 5003` (Architecting Real-Time Systems for Data Processing).

## Architecture

Each Next.js frontend talks to the Spring Boot backend over REST endpoints and subscribes to live updates over SockJS/STOMP WebSockets. Kafka carries the event streams (`BookingEvent`, `DispatchEvent`, `TaxiLocatorEvent`, `ChatEvent`), while MongoDB stores persistent records (`Booking`, `Customer`, `Driver`, `Review`, `Taxi`).

```mermaid
flowchart LR
    C[customer-app<br/>Next.js PWA] <-->|REST + WebSockets| S[Spring Boot Backend]
    D[driver-app<br/>Next.js] <-->|REST + WebSockets| S
    M[demo-app<br/>Next.js] <-->|REST + WebSockets| S
    S <--> K[(Apache Kafka<br/>Stream Events)]
    S <--> DB[(MongoDB<br/>Batch Data)]
    GOV[data.gov.sg API<br/>30s Taxi Feed] --> S
    GM[Google Maps API] --- C
```

## What It Does

- Pulls live taxi availability across Singapore from the `data.gov.sg` API every 30 seconds to simulate an active fleet.
- Lets riders search pickup and drop-off addresses via Google Maps autocomplete, pick a taxi tier (`regular` or `plus`), and book a ride.
- Routes incoming booking requests to the 6 nearest available drivers in real time over Kafka and STOMP WebSockets.
- Tracks the dispatched driver's route and ETA live on the map, sends pickup notifications, and exports downloadable PDF receipts.
- Supports rider profiles, saved locations (Home, Work, favorites), payment methods, trip history, and driver ratings.

## Tech Stack

- **Frontend:** Next.js 13 (TypeScript), Tailwind CSS, Recoil, React Hook Form, Google Maps API v3, SockJS / STOMP, `next-pwa`
- **Backend:** Java 17+, Spring Boot 3, Spring Kafka, Spring WebSocket, Lombok, Gson
- **Data & Messaging:** Apache Kafka, Zookeeper, MongoDB
- **External APIs:** Google Maps API, Singapore Taxi Availability API (`data.gov.sg`)

## Getting Started

### Prerequisites

- Node.js and npm
- JDK 17+
- Apache Kafka and Zookeeper
- MongoDB Community Server
- A Google Maps API key

### 1. Configure Environment Variables

Create `.env.local` in `customer-app/`, `driver-app/`, and `demo-app/`:

```env
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=your_google_maps_api_key
```

Create `src/main/resources/.env` for the Spring Boot backend:

```env
MONGO_DATABASE=rebu
MONGO_USER=
MONGO_PASSWORD=
MONGO_CLUSTER=localhost:27017
```

### 2. Set Up MongoDB

Create a database named `rebu` with five collections (`Booking`, `Customer`, `Driver`, `Review`, `Taxi`) and import the stub data from `data-models/` into `Driver` and `Taxi`.

### 3. Run the Services

```bash
git clone https://github.com/BenjaminLuo/real-time-ride-hailing-system.git
cd real-time-ride-hailing-system

# Start Zookeeper, Kafka, and the Spring Boot backend (separate terminals)
zookeeper-server-start.sh config/zookeeper.properties
kafka-server-start.sh config/server.properties
./mvnw spring-boot:run

# Start the frontend apps (separate terminals)
cd customer-app && npm install && npm run dev   # http://localhost:3000
cd driver-app   && npm install && npm run dev   # http://localhost:3001
cd demo-app     && npm install && npm run dev   # http://localhost:3002
```

> **Note:** To test live matching without a second user, click the magnifying glass icon on the matching screen to mock a driver and start the trip. Passwords are stored in plain text for local testing, so do not use real credentials. For the full data schemas, API reference, and walkthrough, see [`docs/USER_MANUAL.md`](docs/USER_MANUAL.md).

## Project Structure

```text
.
├── customer-app/    # Rider Next.js PWA (booking, live tracking, PDF receipts)
├── driver-app/      # Driver Next.js app (incoming requests, trip status)
├── demo-app/        # Fleet simulation and admin demo view
├── data-models/     # Stub data and external API schemas
├── docs/            # Detailed user manual and data model reference
├── src/             # Spring Boot backend, Kafka producers/consumers, WebSockets
└── pom.xml          # Maven build configuration
```

## License

Licensed under the [MIT License](LICENSE).
