# ClinicQueue

A patient intake, triage and queue API for a clinic, built with TypeScript, Express and MongoDB.

A patient checks in without an account. The API validates their vitals, scores the visit with a rule-based triage engine, and adds them to a queue that clinic staff manage. Staff sign in with JWT and have roles (doctor, nurse, receptionist, admin).

> **Status:** the working project is in [`backend/`](backend). The `frontend/` and `shared/` folders are empty placeholders. Swagger UI at `/api-docs` is the test client.

## What it does

- **Check-in (public):** `POST /api/visits/check-in` validates the request with Zod and the vitals for clinical reasonableness, finds or creates the patient, scores the visit, creates the visit and its queue entry, and returns a tracking token. The patient, visit and queue entry are written in one MongoDB transaction, so a failure leaves nothing half-created.
- **Triage:** `src/utils/triage.ts` scores temperature, heart rate, blood pressure, pain level and symptom keywords. A score of 60 or more is `high`, 30 to 59 is `medium`, and anything lower is `low`.
- **Queue:** each queue entry is `waiting`, `in-progress`, `completed` or `cancelled`. Invalid status changes are rejected, and a unique index on the visit stops the same visit being queued twice. Doctors and nurses call the next patient, and admins can recalculate positions.
- **Wait estimates:** patients ahead in the queue multiplied by `AVG_CONSULT_MINUTES`, with a minimum of one consultation.
- **Staff and auth:** JWT sign-in, bcrypt password hashing, role checks on routes. The first account registered becomes the admin.
- **Cross-cutting:** Zod request validation, Helmet and CORS, rate limiting, request-ID logging, and one error handler that turns duplicate keys, validation errors, bad IDs and token errors into consistent 4xx responses.
- **Docs and health:** Swagger UI at `/api-docs` (JSON at `/api-docs/json`) and a health check at `/api/health`.

## API overview

| Area | Routes | Access |
|---|---|---|
| Health | `GET /api/health` | Public |
| Auth | `POST /api/auth/login`, `POST /api/auth/register` | Public (the first registration becomes admin) |
| Auth | `POST /api/auth/register-admin` | Admin |
| Auth | `POST /api/auth/verify` | Signed-in staff |
| Visits | `POST /api/visits/check-in` | Public |
| Visits | `GET /api/visits/:id` | Public in the current code |
| Visits | `GET /api/visits/patient/:patientId`, `PATCH /api/visits/:id`, `GET /api/visits/stats/overview` | Signed-in staff |
| Queue | `GET /api/queue`, `/current`, `/stats`, `PATCH /api/queue/:id` | Signed-in staff |
| Queue | `POST /api/queue/call-next` | Doctor or nurse |
| Queue | `POST /api/queue/recalculate` | Admin |
| Patients | `GET/POST /api/patients`, `GET /search`, `GET/PATCH /:id`, `GET /:id/visits` | Signed-in staff |
| Appointments | `/api/appointments` (list, availability, by doctor, create, update, cancel) | Signed-in staff |
| Staff | `GET /api/staff`, `GET/DELETE /:id`, `PATCH /:id` | Admin |
| Staff | `GET /api/staff/doctors`, `GET/PATCH /api/staff/me` | Signed-in staff |

The Swagger UI lists every route with its schema.

## Run it locally

You need Node.js 18 or newer and a MongoDB deployment that supports transactions (MongoDB Atlas, or a local replica set). A standalone `mongod` rejects the check-in transaction.

```bash
cd backend
npm install
cp .env.example .env     # then set MONGODB_URI and JWT_SECRET
npm run seed:dev         # sample staff, patients, appointments and visits (see src/seed.ts)
npm run dev              # http://localhost:5000/api-docs
```

### Environment variables

| Variable | Required | Notes |
|---|---|---|
| `MONGODB_URI` | Yes | Connection string for your database |
| `JWT_SECRET` | Yes | At least 32 characters when `NODE_ENV=production` |
| `DB_NAME` | No | Defaults to `clinic_queue_development` |
| `PORT` | No | Defaults to `5000` |
| `JWT_EXPIRES_IN`, `BCRYPT_SALT_ROUNDS` | No | Token lifetime and hashing cost |
| `FRONTEND_URL`, `ALLOWED_ORIGINS` | No | CORS; `ALLOWED_ORIGINS` is comma-separated |
| `AVG_CONSULT_MINUTES` | No | Used for wait estimates; defaults to `15` |
| `LOG_LEVEL` | No | Logging verbosity |

### Scripts (in `backend/`)

| Command | What it does |
|---|---|
| `npm run dev` | Start with auto-reload |
| `npm run build` / `npm start` | Compile to `dist/` and run it |
| `npm run type-check` / `npm run lint` | Type-check and lint |
| `npm test` | Run the Jest suites |
| `npm run seed:dev` | Seed sample data |

## Tests

Jest with Supertest. Unit suites cover triage scoring, JWT handling, password hashing, validation, models, queue logic and appointments; integration suites cover auth and visit check-in.

> **Use a throwaway database.** The test setup connects to `MONGODB_URI` (or `mongodb://localhost:27017/clinic_queue_test`) and empties every collection after each test.

## Deployment

`backend/render.yaml` describes a Render web service with a `/api/health` health check. Secrets are not stored in the file: `MONGODB_URI` is set in the Render dashboard and `JWT_SECRET` is generated by Render.

## Project layout

```text
backend/src
  config/       database connection, Swagger setup
  controllers/  request handlers
  services/     business logic (visits, queue, patients, staff, appointments, auth)
  models/       Mongoose models (Patient, Staff, Visit, Queue, Appointment)
  routes/       route definitions and per-route middleware
  middleware/   auth, validation, rate limiting, security, logging, error handling
  utils/        triage, JWT, password and environment helpers
  docs/         Swagger definitions
  tests/        unit and integration tests
```
