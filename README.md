# AgriOps — Farm Management Platform

AgriOps is a private full-stack farm management platform designed to support day-to-day agricultural operations in one system. It combines field and crop documentation, inventory and stock movements, trade documents, price analytics, spatial field data, machinery records, livestock management, and agricultural calculations.

This repository is a **public engineering showcase** of the project. The production source code is maintained in separate private backend and frontend repositories; this repository contains a high-level architecture overview and selected screenshots using demo or anonymized data.

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS |
| Maps & spatial UI | Leaflet, React Leaflet, Leaflet Geoman, Turf.js |
| Charts & analytics | Recharts |
| Backend | C#, ASP.NET Core, .NET 10 |
| Application architecture | API / Application / Domain / Infrastructure layers |
| Persistence | Entity Framework Core, PostgreSQL |
| Spatial data | PostGIS, NetTopologySuite |
| Authentication | JWT Bearer authentication |
| API documentation | OpenAPI / Swagger |
| Testing | xUnit, EF Core InMemory / SQLite test infrastructure |

## Architecture overview

```text
┌───────────────────────────────────────────────┐
│                 Next.js frontend              │
│ React · TypeScript · Leaflet · Recharts      │
└───────────────────────┬───────────────────────┘
                        │ REST API
                        ▼
┌───────────────────────────────────────────────┐
│               ASP.NET Core API                │
│ Authentication · Validation · Controllers    │
└───────────────────────┬───────────────────────┘
                        │
                        ▼
┌───────────────────────────────────────────────┐
│              Application layer                │
│ Use cases · Queries · Commands · DTOs        │
└───────────────────────┬───────────────────────┘
                        │
             ┌──────────┴──────────┐
             ▼                     ▼
┌──────────────────────┐  ┌──────────────────────┐
│     Domain layer     │  │ Infrastructure layer │
│ Entities · business  │  │ EF Core · imports ·  │
│ rules · abstractions │  │ auth · integrations  │
└──────────────────────┘  └──────────┬───────────┘
                                     │
                                     ▼
                          ┌──────────────────────┐
                          │ PostgreSQL + PostGIS │
                          └──────────────────────┘
```

The backend follows a layered architecture with separate **API**, **Application**, **Domain**, and **Infrastructure** projects. Business-facing services are exposed through an ASP.NET Core REST API, while persistence and spatial operations are implemented with Entity Framework Core, PostgreSQL/PostGIS, and NetTopologySuite.

The frontend is a separate Next.js application responsible for the operational UI, interactive maps, data visualization, and communication with the backend API.

## Main modules

### Farm and field management
- farms and agricultural parcels,
- field boundaries and spatial data,
- interactive map-based field management,
- crop and variety assignments,
- field history and operational context.

### Crop documentation
- field operation history,
- crop protection and fertilizer records,
- field cards and agricultural documentation,
- machinery and personnel used during operations,
- soil test records.

### Inventory
- inventory locations,
- stock movements,
- product lots,
- consumption linked to field operations,
- agricultural products and materials.

### Trade documents and pricing
- purchase and sales documents,
- document inbox/import workflows,
- price history,
- product and cost analytics,
- links between trade documents and inventory movements.

### Livestock
- cattle records,
- animal groups and memberships,
- housing and locations,
- livestock sales and trade batches,
- livestock-related imports,
- natural fertilizer / manure calculations based on livestock data.

### Reference data and imports
- plant and variety catalogs,
- fertilizers and plant-protection products,
- external catalog imports,
- agricultural worklog imports,
- reference-data bootstrapping.

## Engineering highlights

- **Spatial farm data** — field geometry is stored and processed using PostgreSQL/PostGIS and NetTopologySuite.
- **Layered backend design** — domain logic, application services, infrastructure, and HTTP API concerns are separated into dedicated projects.
- **Authentication and API security** — JWT-based authentication, configurable CORS, production-secret validation, and rate limiting for authentication endpoints.
- **Database migrations** — schema evolution is managed through Entity Framework Core migrations.
- **Operational integrations** — the platform includes import workflows for external agricultural data and catalogs.
- **Automated tests** — the backend contains xUnit tests supported by EF Core InMemory and SQLite test infrastructure.
- **Rich web mapping** — the frontend uses Leaflet-based tooling for interactive field geometry and spatial workflows.

## Project status

AgriOps is under **active development**. The architecture and feature set continue to evolve as new farm-management workflows are added.

A public demo environment is planned so selected functionality can be explored without exposing the private source code or production data.

## Screenshots

### Dashboard

<img width="1914" height="660" alt="AgriOps dashboard" src="https://github.com/user-attachments/assets/957b6800-5a9e-4d9d-bfdb-767ec9775b3b" />

### Field documentation

<img width="1915" height="945" alt="AgriOps field documentation" src="https://github.com/user-attachments/assets/7846bff4-f896-40fd-a105-78ecb04dbb44" />

<img width="1906" height="729" alt="AgriOps field operations" src="https://github.com/user-attachments/assets/9252c351-1b76-4065-8046-783da0e4d671" />

### Maps and spatial field management

<img width="1917" height="943" alt="AgriOps field map" src="https://github.com/user-attachments/assets/ddbe9bf6-7380-4759-831b-b1d6c9dcbb14" />

### Price analytics

<img width="1459" height="888" alt="AgriOps price analytics" src="https://github.com/user-attachments/assets/155d68e3-aa40-4f03-810b-ab4250ebbf4d" />

### Livestock module

<img width="1914" height="944" alt="AgriOps livestock module" src="https://github.com/user-attachments/assets/e7c4eafc-a076-4846-9396-dce5f2abe506" />

## About this repository

This repository is intentionally limited to a portfolio-oriented overview. The screenshots contain demo or anonymized data. Source code, production configuration, credentials, database contents, and internal deployment details are not publicly available.
