# Vehicle Inventory Management System

Tracks warehouse stock as it moves between the store and field vehicles. Crews take items out on a trip, record what comes back, and the app works out what was used.

<!-- Add a screenshot of the dashboard here: ![Dashboard](docs/dashboard.png) -->
<!-- Add a live demo link here if you deploy it -->

## Features

- **Items:** create, edit and delete stock items, unique SKU check, low-stock flags
- **Vehicles:** register vehicles and their type
- **Trips:** start a trip (stock goes down), return it (unused stock goes back), usage = taken minus returned
- **Dashboard:** stock overview, active trips, trip history, low-stock list

## Tech stack

Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 4 · Drizzle ORM · Neon PostgreSQL · Zod

## Run it locally

```bash
git clone https://github.com/Sohaib-aladawi/Inventory-Managemet-System.git
cd Inventory-Managemet-System
npm install
```

Create a free database on [Neon](https://neon.tech), then add a `.env` file in the project root:

```env
DATABASE_URL=your_neon_connection_string
```

Create the tables, add demo data (20 items, 6 vehicles) and start the app:

```bash
npx drizzle-kit push
npm run seed
npm run dev
```

Open http://localhost:3000.

To check the API: `npm run test:api`

## API

| Resource | Endpoints |
| --- | --- |
| Items | `GET/POST /api/items`, `GET/PATCH/DELETE /api/items/:id` |
| Vehicles | `GET/POST /api/vehicles`, `GET/PATCH/DELETE /api/vehicles/:id` |
| Trips | `GET /api/trips`, `GET /api/trips/:id`, `GET /api/trips/active`, `GET /api/trips/history`, `POST /api/trips/start`, `POST /api/trips/return` |
| Dashboard | `GET /api/dashboard` |

## Project structure

```text
app/          pages, API routes (app/api) and components
db/           schema, connection and seed script
lib/          shared helpers
scripts/      API test script
drizzle/      generated migrations
```

## Next steps

Barcode scanning · login and roles · stock audits · CSV/PDF reports
