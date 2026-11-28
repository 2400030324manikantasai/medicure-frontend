# MediCure Frontend

React + TypeScript + Vite + Tailwind CSS frontend for the **MediCure** Spring Boot Microservices backend.

## Backend API Integration

Requests to `/api/**` are proxied in development (`vite.config.ts`) to the MediCure API Gateway at `http://localhost:8080` (or set `VITE_API_BASE_URL` in `.env` for production/custom origins):

- **Auth Service** (`/api/auth/**`): Register (`PATIENT`, `DOCTOR`, `ADMIN`), login, JWT validation, user lookup.
- **Doctor Service** (`/api/doctors/**`, `/api/schedules/**`): Directory, specialization search, CRUD, single & batch schedule slot publishing, availability toggling.
- **Appointment Service** (`/api/appointments/**`): Slot-aware booking, double-booking prevention, appointment details, status updates (`SCHEDULED`, `COMPLETED`, `CANCELLED`), cancellation with slot release.
- **Billing Service** (`/api/billings/**`): Automated and manual invoices, payment status updates (`PENDING`, `PAID`, `FAILED`).

## Running Locally

```bash
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173).

> If the Spring Boot microservices are not running yet, use the **Demo Mode** buttons on the Sign In screen to preview the full Patient, Doctor, and Admin workflows locally.
