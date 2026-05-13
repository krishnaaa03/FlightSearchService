# Flights and Search Service

Manages all flight-related data in the Airline Booking system. Provides full CRUD operations for Cities, Airports, Airplanes, and Flights, plus a powerful search/filter endpoint used by clients to find flights by date, route, and price. Also serves as the internal data source for BookingService during the booking flow.

---

## Architecture Overview

```
API Gateway / BookingService
  |
  v
FlightsandSearch (Port 3000)
  |
  |-- Cities CRUD
  |-- Airports CRUD
  |-- Airplanes CRUD
  |-- Flights CRUD + Search/Filter
  |
  v
MySQL Database (Flights_Search_DB_DEV)
  |-- Cities
  |-- Airports
  |-- Airplanes
  |-- Flights
```

This service has no outbound HTTP calls and no message queue integration. It is a pure data service.

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Node.js + Express 5.2.1 | Server runtime and framework |
| Sequelize 6.37.7 | ORM for MySQL |
| mysql2 3.15.3 | MySQL driver |
| body-parser 2.2.1 | Request body parsing |
| dotenv 17.2.3 | Environment variable loading |
| nodemon 3.1.11 | Auto-restart in development |

---

## Database Design

**Database:** `Flights_Search_DB_DEV`

### Cities Table

| Column | Type | Constraints |
|---|---|---|
| id | INTEGER | Primary Key, Auto Increment |
| name | STRING | Required, Unique |
| createdAt | DATE | Auto-managed |
| updatedAt | DATE | Auto-managed |

### Airports Table

| Column | Type | Constraints |
|---|---|---|
| id | INTEGER | Primary Key, Auto Increment |
| name | STRING | Required |
| address | STRING | Optional |
| cityId | INTEGER | Required, FK → Cities (CASCADE delete) |
| createdAt | DATE | Auto-managed |
| updatedAt | DATE | Auto-managed |

### Airplanes Table

| Column | Type | Constraints |
|---|---|---|
| id | INTEGER | Primary Key, Auto Increment |
| modelNumber | STRING | Required |
| capacity | INTEGER | Required, Default: 200 |
| createdAt | DATE | Auto-managed |
| updatedAt | DATE | Auto-managed |

### Flights Table

| Column | Type | Constraints |
|---|---|---|
| id | INTEGER | Primary Key, Auto Increment |
| flightNumber | STRING | Required, Unique |
| airplaneId | INTEGER | Required, FK → Airplanes |
| departureAirportId | INTEGER | Required, FK → Airports |
| arrivalAirportId | INTEGER | Required, FK → Airports |
| arrivalTime | DATE | Required |
| departureTime | DATE | Required |
| price | INTEGER | Required |
| boardingGate | STRING | Optional |
| totalSeats | INTEGER | Required (set to airplane capacity on creation) |
| createdAt | DATE | Auto-managed |
| updatedAt | DATE | Auto-managed |

### Relationships

```
City ──(has many)──> Airport
Airport ──(belongs to)──> City

Airplane ──(has many)──> Flight
Flight ──(belongs to)──> Airplane

Airport ──(departure)──(has many)──> Flight
Airport ──(arrival)──(has many)──> Flight
Flight ──(belongs to)──> DepartureAirport
Flight ──(belongs to)──> ArrivalAirport
```

---

## API Endpoints

### CITY ENDPOINTS

#### `POST /flightservice/api/v1/city`
Create a new city.

**Request Body:**
```json
{ "name": "Mumbai" }
```

**Flow:** CityController → CityService → CityRepository → `City.create({ name })`

**Response (201):**
```json
{
  "success": true,
  "message": "Successfully created a city",
  "data": { "id": 1, "name": "Mumbai" }
}
```

---

#### `GET /flightservice/api/v1/city`
Get all cities. Supports optional query filters.

**Query Params:** Any City model field (e.g., `?name=Mumbai`)

**Flow:** `City.findAll({ where: queryParams })`

**Response (200):** Array of city objects.

---

#### `GET /flightservice/api/v1/city/:id`
Get a single city by ID.

**Response (200):** Single city object.

---

#### `PATCH /flightservice/api/v1/city/:id`
Update a city.

**Request Body:** `{ "name": "New Name" }`

**Flow:** `City.update(data, { where: { id } })` then fetch updated record.

**Response (200):** Updated city object.

---

#### `DELETE /flightservice/api/v1/city/:id`
Delete a city. Cascades to delete associated airports.

**Response (200):** `{ "success": true, "message": "Successfully deleted" }`

---

### AIRPORT ENDPOINTS

#### `POST /flightservice/api/v1/airport`
Create a new airport linked to a city.

**Request Body:**
```json
{
  "name": "Chhatrapati Shivaji Maharaj International Airport",
  "address": "Terminal 2, Mumbai",
  "cityId": 1
}
```

**Response (201):** Created airport object.

---

#### `GET /flightservice/api/v1/airport`
Get all airports.

**Response (200):** Array of airport objects.

---

#### `GET /flightservice/api/v1/airport/:id`
Get a single airport with its city details (eager loaded).

**Response (200):**
```json
{
  "id": 1,
  "name": "CSMIA",
  "address": "Terminal 2, Mumbai",
  "cityId": 1,
  "City": { "id": 1, "name": "Mumbai" }
}
```

---

#### `PATCH /flightservice/api/v1/airport/:id`
Update an airport's details.

**Response (200):** Updated airport object.

---

#### `DELETE /flightservice/api/v1/airport/:id`
Delete an airport.

**Response (200):** Success message.

---

### AIRPLANE ENDPOINTS

#### `POST /flightservice/api/v1/airplane`
Register a new airplane model.

**Request Body:**
```json
{
  "modelNumber": "Boeing 737",
  "capacity": 180
}
```

**Response (201):** Created airplane object.

---

#### `GET /flightservice/api/v1/airplane`
Get all airplanes.

**Response (200):** Array of airplane objects.

---

#### `GET /flightservice/api/v1/airplane/:id`
Get a single airplane.

**Response (200):** Airplane object.

---

#### `PATCH /flightservice/api/v1/airplane/:id`
Update airplane details.

**Response (200):** Updated airplane object.

---

#### `DELETE /flightservice/api/v1/airplane/:id`
Delete an airplane.

**Response (200):** Success message.

---

### FLIGHT ENDPOINTS

#### `POST /flightservice/api/v1/flights`
Create a new flight.

**Middleware:** `validateCreateFlight` — checks all required fields are present.

**Request Body:**
```json
{
  "flightNumber": "AI-202",
  "airplaneId": 1,
  "departureAirportId": 1,
  "arrivalAirportId": 2,
  "departureTime": "2026-04-01T06:00:00.000Z",
  "arrivalTime": "2026-04-01T08:30:00.000Z",
  "price": 4900
}
```

**Flow:**
1. `validateCreateFlight` middleware validates all fields present.
2. Fetches airplane by `airplaneId` to get `capacity`.
3. Sets `totalSeats = airplane.capacity`.
4. Validates `arrivalTime > departureTime` → 400 if not.
5. Creates flight record.

**Response (201):**
```json
{
  "success": true,
  "message": "Successfully created a flight",
  "data": {
    "id": 10,
    "flightNumber": "AI-202",
    "airplaneId": 1,
    "departureAirportId": 1,
    "arrivalAirportId": 2,
    "departureTime": "2026-04-01T06:00:00.000Z",
    "arrivalTime": "2026-04-01T08:30:00.000Z",
    "price": 4900,
    "totalSeats": 180
  }
}
```

**Error Responses:**
- `400` — Missing required fields
- `400` — Arrival time is before departure time
- `500` — DB error

---

#### `GET /flightservice/api/v1/flights`
Search and filter flights.

**Query Params:**

| Param | Type | Description |
|---|---|---|
| `departureAirportId` | number | Filter by departure airport |
| `arrivalAirportId` | number | Filter by arrival airport |
| `departureDate` or `date` | ISO date string | Filter flights departing on this date |
| `minPrice` | number | Minimum price filter |
| `maxPrice` | number | Maximum price filter |

All params are optional. If no params are provided, all flights are returned.

**Flow:**
1. Controller passes query params to FlightService.
2. FlightService calls the private `#createFilter()` method:
   - Maps `date` → `departureDate` for consistency.
   - If `departureDate` is set: converts to UTC day range
     (`>= start of day` AND `< start of next day`) using `Op.gte` / `Op.lte`.
   - If `minPrice` and/or `maxPrice` set: builds `price: { [Op.between]: [min, max] }` or individual `gte`/`lte`.
   - Passes `departureAirportId`, `arrivalAirportId` directly to where clause.
3. FlightRepository runs `findAll({ where: filter })`.
4. Returns matching flights.

**Example Request:**
```
GET /flightservice/api/v1/flights?departureAirportId=1&arrivalAirportId=2&date=2026-04-01&maxPrice=6000
```

**Response (200):**
```json
{
  "success": true,
  "message": "Successfully fetched all flights",
  "data": [...]
}
```

---

#### `GET /flightservice/api/v1/flights/:id`
Get a single flight by ID. Used by BookingService during booking flow.

**Response (200):** Single flight object with all columns.

---

#### `PATCH /flightservice/api/v1/flights/:id`
Update a flight. Used by BookingService to decrement `totalSeats` after a booking.

**Request Body:**
```json
{ "totalSeats": 178 }
```

**Response (200):** Updated flight object.

---

#### `DELETE /flightservice/api/v1/flights/:id`
Delete a flight.

**Response (200):** Success message.

---

## Middleware

### `validateCreateFlight`
Runs before `POST /flights`.

Checks that all required fields exist in `req.body`:
- `flightNumber`, `airplaneId`, `departureAirportId`, `arrivalAirportId`, `arrivalTime`, `departureTime`, `price`

Returns `400 Bad Request` if any field is missing.

---

## Architecture Pattern

The service uses a layered architecture:

```
Routes → Controllers → Services → Repositories → Sequelize Models → MySQL
```

**Base Classes:**
- `CrudRepository` — generic `create`, `destroy`, `get`, `getAll`, `update` methods using Sequelize
- `CrudService` — generic service wrapping repository calls
- `FlightRepository extends CrudRepository` — adds `#createFilter()` for complex search queries
- `FlightService extends CrudService` — passes filter to repository

This avoids code duplication across City, Airport, Airplane, and Flight resources.

---

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `PORT` | Yes | Port the service listens on (e.g., 3000) |

**.env example:**
```
PORT=3000
```

---

## Database Setup

```bash
# Install dependencies
npm install

# Create the database
cd src
npx sequelize db:create

# Run all migrations
npx sequelize db:migrate

# Seed initial data (if seeders exist)
npx sequelize db:seed:all
```

### Creating a new seed file:
```bash
npx sequelize seed:create --name add-sample-flights
```

**Database config** in `src/config/config.json`:
```json
{
  "development": {
    "username": "YOUR_DB_USER",
    "password": "YOUR_DB_PASSWORD",
    "database": "Flights_Search_DB_DEV",
    "host": "127.0.0.1",
    "dialect": "mysql"
  }
}
```

---

## Running the Service

```bash
# Development
npx nodemon src/index.js

# Production
node src/index.js
```

---

## Project Structure

```
FlightsandSearch/
├── package.json
├── src/
│   ├── index.js                        # Express app entry point
│   ├── config/
│   │   └── config.json                 # Sequelize DB config
│   ├── controllers/
│   │   ├── city-controller.js
│   │   ├── airport-controller.js
│   │   ├── airplane-controller.js
│   │   └── flight-controller.js
│   ├── middlewares/
│   │   └── flight-middlewares.js       # validateCreateFlight
│   ├── migrations/                     # Sequelize migration files
│   ├── models/
│   │   ├── index.js                    # Model loader
│   │   ├── city.js
│   │   ├── airport.js
│   │   ├── airplane.js
│   │   └── flight.js
│   ├── repositories/
│   │   ├── crud-repository.js          # Base CRUD repository
│   │   ├── city-repository.js
│   │   ├── airport-repository.js
│   │   ├── airplane-repository.js
│   │   └── flight-repository.js        # Extends with #createFilter()
│   ├── routes/
│   │   └── v1/
│   │       └── index.js                # All route definitions
│   ├── seeders/                        # Seed files for test data
│   ├── services/
│   │   ├── crud-service.js             # Base CRUD service
│   │   ├── city-service.js
│   │   ├── airport-service.js
│   │   ├── airplane-service.js
│   │   └── flight-service.js           # Extends with search filter logic
│   └── utils/
│       └── error-codes.js              # Error constants
```

---

## Inter-Service Communication

This service is called by other services but makes no outbound calls itself.

| Called by | Endpoint | Why |
|---|---|---|
| BookingService | GET /api/v1/flights/:id | Validate flight + get price and seat count |
| BookingService | PATCH /api/v1/flights/:id | Decrement totalSeats after booking |
| BookingService | GET /api/v1/airport/:id | Get airport names for notification emails |
| API Gateway | All endpoints | All traffic routed via gateway |
