# Equipment & Asset Maintenance Tracker — Requirements (Microservices)

A system for logging tools, electronics, and office equipment, tracking warranties, and recording service history, built as a set of small services behind an API gateway.

---

## 1. Tech Stack

| Concern            | Technology |
|--------------------|------------|
| Front end          | React.js (Vite), React Router, Axios, React Hook Form |
| Services           | ASP.NET Core Web API (.NET 8+), one project per service |
| API gateway        | YARP (Yet Another Reverse Proxy) |
| ORM                | Entity Framework Core + Npgsql |
| Database           | PostgreSQL, **one database per service** (same server is fine for local/dev) |
| Messaging          | RabbitMQ + MassTransit (with EF Core transactional outbox) |
| Auth               | ASP.NET Core Identity + JWT (RS256, public keys exposed via JWKS) |
| File storage       | MinIO (S3-compatible); local disk acceptable for dev |
| Local orchestration| .NET Aspire (alternative: Docker Compose) |
| Observability      | OpenTelemetry (traces, metrics, logs), Aspire dashboard / Seq |
| API docs           | Swagger / OpenAPI per service |

---

## 2. Architecture Overview

```
                    ┌──────────────┐
                    │  React App   │
                    └──────┬───────┘
                           │ HTTPS (JWT)
                    ┌──────▼───────┐
                    │ API Gateway  │  YARP: routing, JWT validation,
                    │              │  CORS, rate limiting
                    └──────┬───────┘
     ┌──────────────┬──────┴───────┬────────────────┐
     ▼              ▼              ▼                ▼
┌─────────┐   ┌──────────┐   ┌─────────────┐   ┌──────────┐
│Identity │   │  Asset   │   │ Maintenance │   │   File   │
│ Service │   │ Service  │   │   Service   │   │ Service  │
└────┬────┘   └────┬─────┘   └──────┬──────┘   └────┬─────┘
     │             │                │               │
 identity_db    asset_db     maintenance_db      file_db + MinIO
                   │                │               │
                   └────────► RabbitMQ ◄────────────┘
                         (integration events)
```

### Architecture rules
- **AR-1** Each service owns its data. No service reads or writes another service's database.
- **AR-2** The React app talks **only** to the gateway.
- **AR-3** Cross-service data changes travel as **asynchronous events** via RabbitMQ. Synchronous service-to-service HTTP calls are avoided.
- **AR-4** Services keep **local read-only copies** of the data they need from other services, updated by events.
- **AR-5** Events are published through the **transactional outbox**, so a state change and its event are saved together.
- **AR-6** Event consumers are **idempotent** (handling the same event twice has no extra effect).
- **AR-7** Shared code is limited to a `Contracts` project (event definitions) and an optional `BuildingBlocks` project (auth setup, logging, health checks). No shared business logic.

---

## 3. User Roles & Permissions

| Action                                   | Admin | Staff |
|------------------------------------------|:-----:|:-----:|
| Log in / view own profile                | ✅    | ✅    |
| View asset list & details                | ✅    | ✅    |
| Create / update asset                    | ✅    | ❌    |
| Retire asset                             | ✅    | ❌    |
| Delete asset (hard delete)               | ✅    | ❌    |
| Upload / replace asset photo             | ✅    | ❌    |
| Upload / delete asset documents (PDF)    | ✅    | ❌    |
| Create maintenance record                | ✅    | ✅    |
| Update / delete maintenance record       | ✅    | ❌    |
| Manage users & roles                     | ✅    | ❌    |

- Roles `Admin` and `Staff` are seeded by the Identity Service; a default Admin is seeded from configuration.
- The gateway rejects missing or invalid tokens (`401`). **Each service also validates the JWT and enforces roles itself** (`403`), so a request that bypasses the gateway is still protected.

---

## 4. Services

### 4.1 Identity Service
**Responsibility:** users, roles, login, token issuing.

- **FR-ID1** Log in with email + password; return a JWT access token (and optional refresh token).
- **FR-ID2** JWT claims: `sub` (user id), `email`, `name`, `role`. Expiry configurable (e.g. 60 min).
- **FR-ID3** Tokens signed with RS256; public keys exposed at `/.well-known/jwks.json` so other services validate without sharing a secret.
- **FR-ID4** Admin can create users, assign roles, and deactivate users.

**Database `identity_db`:** standard ASP.NET Core Identity tables, with `FullName` and `IsActive` added to users.

**Publishes:** `UserCreated`, `UserUpdated` (optional; lets other services show names without calling Identity).

### 4.2 Asset Service
**Responsibility:** asset register, lifecycle (active / in repair / retired), warranty and ownership-cost calculations.

- **FR-AS1** Create asset: name, category, serial number, brand, model, location, purchase date, purchase price, warranty expiry date, notes.
- **FR-AS2** List assets with pagination, search (name / serial), filters (category, status, warranty status), and `includeRetired` toggle.
- **FR-AS3** Get asset details including calculated values (see §6).
- **FR-AS4** Update asset fields (not allowed when retired).
- **FR-AS5** Retire asset: `Status = Retired`, `RetiredDate`, optional reason. Publishes `AssetRetired`.
- **FR-AS6** Hard delete asset (Admin). Publishes `AssetDeleted`; other services clean up their data.
- **FR-AS7** Serial number unique.
- **FR-AS8** Keeps `TotalMaintenanceCost` per asset up to date from maintenance events.
- **FR-AS9** Keeps `PhotoUrl` / `HasPhoto` per asset up to date from file events.
- **FR-AS10** Dashboard summary endpoint: counts by status, warranties expiring within 30 days, total maintenance spend.

**Database `asset_db`**

`Assets`
| Field                 | Type          | Notes |
|-----------------------|---------------|-------|
| Id                    | uuid          | PK |
| Name                  | varchar(150)  | required |
| Category              | varchar(50)   | Tool, Electronics, Office, … |
| SerialNumber          | varchar(100)  | unique |
| Brand / Model         | varchar(100)  | |
| Location              | varchar(150)  | |
| PurchaseDate          | date          | required |
| PurchasePrice         | numeric(12,2) | ≥ 0 |
| WarrantyExpiryDate    | date          | nullable |
| Status                | varchar(20)   | `Active`, `InRepair`, `Retired` |
| RetiredDate           | date          | nullable |
| RetiredReason         | text          | nullable |
| TotalMaintenanceCost  | numeric(12,2) | **updated from events**, default 0 |
| PhotoFileId           | uuid          | nullable, **updated from events** |
| Notes                 | text          | nullable |
| CreatedById           | text          | user id from JWT |
| CreatedAt / UpdatedAt | timestamptz   | |
| Version               | xid / int     | optimistic concurrency |

`ProcessedMaintenanceRecords` (for correct, idempotent cost totals)
| Field     | Type          | Notes |
|-----------|---------------|-------|
| RecordId  | uuid          | PK (maintenance record id) |
| AssetId   | uuid          | |
| Cost      | numeric(12,2) | last known cost of the record |

Plus MassTransit outbox/inbox tables.

**Publishes:** `AssetCreated`, `AssetUpdated`, `AssetRetired`, `AssetDeleted`
**Consumes:** `MaintenanceRecordCreated`, `MaintenanceRecordUpdated`, `MaintenanceRecordDeleted`, `AssetPhotoUploaded`, `AssetPhotoDeleted`

### 4.3 Maintenance Service
**Responsibility:** maintenance, repair and inspection records.

- **FR-MS1** Log a record for an asset: date, type (`Maintenance`, `Repair`, `Inspection`), description, cost, performed by, logged by (from JWT).
- **FR-MS2** List an asset's history, newest first.
- **FR-MS3** Reject new records for assets that are unknown, deleted, or retired. Checked against the **local asset copy**, not by calling the Asset Service.
- **FR-MS4** Cost ≥ 0; date not in the future and not before the asset's purchase date.
- **FR-MS5** Admin can update or delete a record; each change publishes an event with the cost.
- **FR-MS6** "Recent activity" endpoint (latest N records across all assets) for the dashboard.

**Database `maintenance_db`**

`MaintenanceRecords`
| Field        | Type          | Notes |
|--------------|---------------|-------|
| Id           | uuid          | PK |
| AssetId      | uuid          | refers to the asset copy (no cross-database FK) |
| Date         | date          | required |
| Type         | varchar(20)   | `Maintenance`, `Repair`, `Inspection` |
| Description  | text          | required |
| Cost         | numeric(12,2) | ≥ 0 |
| PerformedBy  | varchar(150)  | technician / vendor |
| LoggedById   | text          | from JWT `sub` |
| LoggedByName | varchar(150)  | from JWT `name` (stored copy) |
| CreatedAt    | timestamptz   | |

`AssetReplica` (local copy)
| Field        | Type         | Notes |
|--------------|--------------|-------|
| AssetId      | uuid         | PK |
| Name         | varchar(150) | for display in recent activity |
| PurchaseDate | date         | for date validation |
| Status       | varchar(20)  | |

Plus MassTransit outbox/inbox tables.

**Publishes:** `MaintenanceRecordCreated`, `MaintenanceRecordUpdated`, `MaintenanceRecordDeleted`
**Consumes:** `AssetCreated`, `AssetUpdated`, `AssetRetired`, `AssetDeleted`

### 4.4 File Service
**Responsibility:** asset photos and PDF documents (details and storage).

- **FR-FS1** One photo per asset (JPEG/PNG/WebP, ≤ 5 MB). Uploading again replaces the old one.
- **FR-FS2** Multiple PDFs per asset, each tagged `Receipt`, `Manual`, `WarrantyCertificate` or `Other` (≤ 10 MB each).
- **FR-FS3** Validate content type **and** file signature (magic bytes).
- **FR-FS4** Store objects in MinIO under generated keys (`assets/{assetId}/{guid}`); keep original filename in DB.
- **FR-FS5** Download/view through authenticated endpoints (streamed by the service, or a short-lived pre-signed URL).
- **FR-FS6** Reject uploads for unknown or retired assets (checked against the local asset copy).
- **FR-FS7** On `AssetDeleted`, delete all of that asset's files and their database rows.

**Database `file_db`**

`StoredFiles`
| Field            | Type         | Notes |
|------------------|--------------|-------|
| Id               | uuid         | PK |
| AssetId          | uuid         | |
| Kind             | varchar(20)  | `Photo`, `Document` |
| DocumentType     | varchar(30)  | `Receipt`, `Manual`, `WarrantyCertificate`, `Other` (documents only) |
| OriginalFileName | varchar(255) | |
| ObjectKey        | varchar(300) | storage key |
| ContentType      | varchar(100) | |
| SizeBytes        | bigint       | |
| UploadedById     | text         | from JWT |
| UploadedAt       | timestamptz  | |

`AssetReplica`: `AssetId` (PK), `Status`.

Plus MassTransit outbox/inbox tables.

**Publishes:** `AssetPhotoUploaded`, `AssetPhotoDeleted`, `AssetDocumentAdded`, `AssetDocumentRemoved`
**Consumes:** `AssetCreated`, `AssetRetired`, `AssetDeleted`

### 4.5 API Gateway
- **FR-GW1** Single entry point for the React app; routes by path (see §7).
- **FR-GW2** Validates JWT (signature via Identity JWKS, issuer, audience, expiry) before forwarding; forwards the `Authorization` header.
- **FR-GW3** CORS allowed only for the front-end origin.
- **FR-GW4** Rate limiting on `/api/auth/login`.
- **FR-GW5** Adds or forwards a correlation id (`traceparent`) on every request.
- **FR-GW6** Health endpoint that reports the status of all services.

---

## 5. Integration Events

All events live in the shared `Contracts` project and carry `EventId` (uuid) and `OccurredAt` (UTC).

| Event | Publisher | Payload | Consumers → effect |
|-------|-----------|---------|--------------------|
| `AssetCreated` | Asset | AssetId, Name, PurchaseDate, Status | Maintenance, File → insert replica |
| `AssetUpdated` | Asset | AssetId, Name, PurchaseDate, Status | Maintenance → update replica |
| `AssetRetired` | Asset | AssetId, RetiredDate | Maintenance, File → mark replica retired (block new records/uploads) |
| `AssetDeleted` | Asset | AssetId | Maintenance → delete records + replica; File → delete files + replica |
| `MaintenanceRecordCreated` | Maintenance | RecordId, AssetId, Cost | Asset → add cost to `TotalMaintenanceCost` |
| `MaintenanceRecordUpdated` | Maintenance | RecordId, AssetId, NewCost | Asset → adjust total by the difference from the stored cost |
| `MaintenanceRecordDeleted` | Maintenance | RecordId, AssetId | Asset → subtract the stored cost |
| `AssetPhotoUploaded` | File | AssetId, FileId | Asset → set `PhotoFileId` |
| `AssetPhotoDeleted` | File | AssetId | Asset → clear `PhotoFileId` |
| `AssetDocumentAdded` / `Removed` | File | AssetId, FileId, DocumentType | (optional) Asset → document count |
| `UserCreated` / `UserUpdated` | Identity | UserId, FullName, Email | (optional) any service → user name lookup |

**Messaging rules**
- Publish through the MassTransit EF Core outbox; consume with the inbox (dedupe by message id).
- Retry policy: immediate + exponential back-off; failed messages go to an error queue for inspection.
- Cost totals are computed from `ProcessedMaintenanceRecords`, never by blindly adding, so totals stay correct when events repeat or arrive out of order.
- **Eventual consistency is accepted:** totals and replicas may lag by a moment. The UI does not assume an immediate update.

---

## 6. Calculations (Asset Service)

- **Total Ownership Cost** = `PurchasePrice + TotalMaintenanceCost`
- **Remaining Warranty Days** = `WarrantyExpiryDate − Today` (days)
  - No expiry date → `null` ("No warranty")
  - Negative → `isWarrantyExpired = true`, show "Expired"
  - ≤ 30 days → `warrantyStatus = "ExpiringSoon"`
- Computed when building the response DTO (not stored). "Today" comes from an injected `TimeProvider` for testability.

### Example `GET /api/assets/{id}` response
```json
{
  "id": "6f1c2e0a-...",
  "name": "Dell Latitude 5440",
  "category": "Electronics",
  "serialNumber": "DL5440-00921",
  "purchaseDate": "2025-03-01",
  "purchasePrice": 1200.00,
  "warrantyExpiryDate": "2027-03-01",
  "status": "Active",
  "photoUrl": "/api/assets/6f1c2e0a-.../photo",
  "totalMaintenanceCost": 150.00,
  "totalOwnershipCost": 1350.00,
  "remainingWarrantyDays": 443,
  "isWarrantyExpired": false,
  "warrantyStatus": "Valid"
}
```

---

## 7. Public API (through the gateway)

Base URL: `/api`. The gateway routes on path prefix; **more specific routes are matched first**.

| Method | Public route | Role | Routed to |
|--------|--------------|------|-----------|
| POST   | `/auth/login` | Public | Identity |
| POST   | `/auth/refresh` | Public | Identity |
| GET    | `/auth/me` | Any | Identity |
| GET/POST | `/users` | Admin | Identity |
| PUT    | `/users/{id}` | Admin | Identity |
| GET    | `/assets` | Any | Asset |
| GET    | `/assets/{id}` | Any | Asset |
| POST   | `/assets` | Admin | Asset |
| PUT    | `/assets/{id}` | Admin | Asset |
| PATCH  | `/assets/{id}/retire` | Admin | Asset |
| DELETE | `/assets/{id}` | Admin | Asset |
| GET    | `/dashboard/summary` | Any | Asset |
| GET    | `/assets/{id}/maintenance` | Any | Maintenance |
| POST   | `/assets/{id}/maintenance` | Admin, Staff | Maintenance |
| PUT    | `/maintenance/{recordId}` | Admin | Maintenance |
| DELETE | `/maintenance/{recordId}` | Admin | Maintenance |
| GET    | `/maintenance/recent?take=10` | Any | Maintenance |
| GET    | `/assets/{id}/photo` | Any | File |
| POST   | `/assets/{id}/photo` | Admin | File |
| DELETE | `/assets/{id}/photo` | Admin | File |
| GET    | `/assets/{id}/documents` | Any | File |
| POST   | `/assets/{id}/documents` | Admin | File |
| GET    | `/documents/{fileId}` | Any | File |
| DELETE | `/documents/{fileId}` | Admin | File |

Uploads use `multipart/form-data`. Errors from every service use RFC 7807 `ProblemDetails`.

---

## 8. Front End (React)

| Route | Access | Contents | Calls |
|-------|--------|----------|-------|
| `/login` | Public | Login form | Identity |
| `/` | Any | Summary cards, expiring warranties, recent maintenance | Asset + Maintenance |
| `/assets` | Any | Table/grid, search, filters, pagination, thumbnail, warranty badge | Asset (+ File for thumbnails) |
| `/assets/new` | Admin | Create form; photo uploaded after asset is created | Asset, then File |
| `/assets/:id` | Any | Details, photo, cost summary, warranty countdown, documents, maintenance history | Asset, File, Maintenance (in parallel) |
| `/assets/:id/edit` | Admin | Edit form, retire, delete | Asset |
| `/assets/:id/maintenance/new` | Admin, Staff | Log maintenance form | Maintenance |
| `/users` | Admin | List / create users, assign roles | Identity |

**Requirements**
- One Axios client pointed at the gateway; interceptor attaches JWT and redirects to `/login` on `401`.
- `ProtectedRoute` checks authentication and role; actions the user can't perform are hidden.
- Each section of the asset detail page loads independently, so one failing service doesn't blank the page.
- After logging maintenance, the cost total may update a moment later: refetch the asset or show the new record's cost optimistically.
- Warranty badges: green (> 30 days), amber (≤ 30), red (expired), grey (none).
- Loading, empty and error states on every data view; client-side validation mirrors the API.

---

## 9. Validation Rules

| Field | Rule | Enforced by |
|-------|------|-------------|
| Asset name | Required, ≤ 150 chars | Asset |
| Serial number | Required, unique | Asset |
| Purchase price | Required, ≥ 0 | Asset |
| Purchase date | Required, not in the future | Asset |
| Warranty expiry | Optional, ≥ purchase date | Asset |
| Maintenance cost | Required, ≥ 0 | Maintenance |
| Maintenance date | Required, ≥ asset purchase date, not in the future | Maintenance (uses replica) |
| Photo | JPEG/PNG/WebP, ≤ 5 MB | File |
| Document | PDF only, ≤ 10 MB | File |

---

## 10. Non-Functional Requirements

- **Security**
  - Secrets (DB connection strings, signing keys, RabbitMQ/MinIO credentials, seed admin) come from User Secrets / environment variables and are never committed.
  - Services are not exposed publicly; only the gateway is.
  - Files are never served from `wwwroot`; access always goes through File Service authorization.
- **Resilience**
  - HTTP calls use `Microsoft.Extensions.Http.Resilience` (retry, timeout, circuit breaker).
  - Message retries plus error queues; a service that is down catches up from its queue when it restarts.
- **Observability**
  - OpenTelemetry tracing across gateway → service → RabbitMQ → consumer.
  - Structured logs with correlation/trace id.
  - `/health/live` and `/health/ready` on every service (DB, RabbitMQ, MinIO checks).
- **Data**
  - EF Core code-first migrations per service, applied on startup in dev.
  - Optimistic concurrency on assets.
- **Architecture inside each service:** Controllers → Application services → EF Core; DTOs only at the API boundary.
- **Documentation:** Swagger per service in Development; README with run instructions and an event diagram.

---

## 11. Solution Structure

```
inventory/
├── src/
│   ├── AppHost/                    # .NET Aspire orchestration
│   ├── ServiceDefaults/            # OpenTelemetry, health checks, resilience
│   ├── Gateway/                    # YARP
│   ├── Services/
│   │   ├── Identity/Identity.Api/
│   │   ├── Asset/Asset.Api/
│   │   ├── Maintenance/Maintenance.Api/
│   │   └── File/File.Api/
│   └── Shared/
│       ├── Contracts/              # integration events only
│       └── BuildingBlocks/         # JWT validation setup, ProblemDetails, etc.
├── tests/
│   ├── Asset.UnitTests/
│   ├── Maintenance.UnitTests/
│   ├── File.UnitTests/
│   └── IntegrationTests/           # Testcontainers: PostgreSQL, RabbitMQ
├── frontend/                       # React app
└── docker-compose.yml              # optional, for non-Aspire runs
```

Local infrastructure (started by Aspire or Compose): PostgreSQL (4 databases), RabbitMQ (with management UI), MinIO.

---

## 12. Testing

- **Unit:** warranty-days and ownership-cost calculations (expired, today, future, null); cost-total event handlers (create, update, delete, duplicate event); file signature validation.
- **Integration (Testcontainers):** each service against real PostgreSQL and RabbitMQ; outbox publishes after commit.
- **Contract:** event schemas in `Contracts` covered by serialization tests so publisher and consumer stay compatible.
- **End-to-end flow:** create asset → log maintenance → asset total updates → retire asset → new maintenance is rejected → delete asset → files and records are removed.
- **Auth:** Staff receives `403` on asset create/update/delete, both through the gateway and when calling the service directly.
- **Front end (Vitest + React Testing Library):** login, protected routes, role-based UI.

---

## 13. Milestones

1. **Foundation:** Aspire AppHost, ServiceDefaults, PostgreSQL, RabbitMQ, MinIO, empty services with health checks.
2. **Identity + Gateway:** login, JWKS, role seeding, YARP routing and JWT validation; React login and protected routes.
3. **Asset Service:** CRUD, retire, delete, calculations; React asset pages.
4. **Maintenance Service + messaging:** records, asset replica, outbox, cost-total events.
5. **File Service:** photo and PDF upload/download, MinIO, deletion on `AssetDeleted`.
6. **Dashboard:** summary + recent activity.
7. **Hardening:** resilience policies, tracing, integration and end-to-end tests, README.

---

## 14. Acceptance Criteria

- [ ] All services run with one command (Aspire or Docker Compose).
- [ ] Each service has its own PostgreSQL database; no cross-database queries.
- [ ] React app reaches services only through the gateway.
- [ ] Admin can create, edit, retire, and delete assets; Staff can view and log maintenance but gets `403` on asset changes.
- [ ] Logging, updating or deleting maintenance updates the asset's Total Ownership Cost through events.
- [ ] Retiring an asset blocks new maintenance records and uploads for it.
- [ ] Deleting an asset removes its maintenance records and files in the other services.
- [ ] Each asset shows its photo and can list/download its PDFs.
- [ ] Remaining Warranty Days shows correctly, including "Expired" and "No warranty".
- [ ] A request can be traced across gateway, services and RabbitMQ.
- [ ] Unit tests for calculations and event handlers pass.
