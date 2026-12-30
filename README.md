<img width="100%" alt="Vehicle Inventory" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:3b5bdb,100:70a5fd&height=200&section=header&text=Vehicle%20Inventory&fontSize=46&fontColor=ffffff&fontAlignY=35&desc=Warehouse%20%E2%86%92%20Trips%20%E2%86%92%20Usage&descSize=18&descAlignY=55&animation=fadeIn" />

<div align="center">

<img alt="Next.js 16" src="https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
<img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" />
<img alt="Drizzle ORM" src="https://img.shields.io/badge/Drizzle_ORM-C5F74F?style=for-the-badge&logo=drizzle&logoColor=black" />
<img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />

<p><i>Track stock as it moves between the warehouse and field vehicles, and see exactly what each trip used.</i></p>

</div>

## 📖 About

Crews take stock out of the warehouse on a vehicle, do the job, and bring back what they didn't use. This app records each trip and **works out the real usage automatically** (`taken − returned`), so the warehouse always knows what is on the shelf and what is out in the field.

## ✨ Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📦 Items</h3>
      Create, edit and delete stock items<br />
      Unique SKU / barcode check<br />
      Low-stock flags
    </td>
    <td width="50%" valign="top">
      <h3>🚚 Vehicles</h3>
      Register vehicles and their type<br />
      See which vehicles are out on a trip
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🧭 Trips</h3>
      Start a trip: stock goes down<br />
      Return it: unused stock goes back<br />
      Usage = taken − returned
    </td>
    <td width="50%" valign="top">
      <h3>📊 Dashboard</h3>
      Stock overview<br />
      Active trips and trip history<br />
      Low-stock list
    </td>
  </tr>
</table>

## 🔄 How a trip works

```mermaid
flowchart LR
    A[🏬 Warehouse stock] -- start trip --> B[🚚 Items on vehicle]
    B -- return trip --> C{Returned?}
    C -- unused --> A
    C -- used --> D[📊 Usage = taken − returned]
```

## 🛠️ Tech stack

<p align="center">
  <img alt="Tech stack" src="https://skillicons.dev/icons?i=nextjs,react,ts,tailwind,postgres" />
</p>

| Layer | Tools |
| :-- | :-- |
| Frontend | Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 4 |
| Backend | Next.js Route Handlers · Zod validation |
| Database | Neon PostgreSQL · Drizzle ORM |

## 🚀 Getting started

```bash
git clone https://github.com/Sohaib-aladawi/Inventory-Managemet-System.git
cd Inventory-Managemet-System
npm install
```

Create a free database on [Neon](https://neon.tech), then add a `.env` file in the project root:

```env
DATABASE_URL=your_neon_connection_string
```

Create the tables, load demo data (20 items, 6 vehicles) and start the app:

```bash
npx drizzle-kit push
npm run seed
npm run dev
```

Open **http://localhost:3000** 🎉  ·  Test the API with `npm run test:api`

## 🔌 API

| Resource | Endpoints |
| :-- | :-- |
| 📦 Items | `GET/POST /api/items` · `GET/PATCH/DELETE /api/items/:id` |
| 🚚 Vehicles | `GET/POST /api/vehicles` · `GET/PATCH/DELETE /api/vehicles/:id` |
| 🧭 Trips | `GET /api/trips` · `GET /api/trips/:id` · `GET /api/trips/active` · `GET /api/trips/history` · `POST /api/trips/start` · `POST /api/trips/return` |
| 📊 Dashboard | `GET /api/dashboard` |

## 📁 Project structure

```text
app/          pages, API routes (app/api) and components
db/           schema, connection and seed script
lib/          shared helpers
scripts/      API test script
drizzle/      generated migrations
```

## 🗺️ Roadmap

- [ ] Barcode scanning
- [ ] Login and roles
- [ ] Stock audits
- [ ] CSV / PDF reports

## 👤 Author

<table>
  <tr>
    <td><img src="https://github.com/Sohaib-aladawi.png" width="80" alt="Sohaib Al-Adawi" /></td>
    <td>
      <b>Sohaib Al-Adawi</b><br />
      Full-stack web developer · Oman 🇴🇲<br />
      <a href="https://github.com/Sohaib-aladawi">GitHub</a> · <a href="https://linkedin.com/in/sohaib-aladawi">LinkedIn</a>
    </td>
  </tr>
</table>

<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:70a5fd,50:3b5bdb,100:0f172a&height=100&section=footer" />
