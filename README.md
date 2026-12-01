# AATC-RMS: Reporting and Incident Management System (Frontend)

![RMS login](docs/screenshots/login-desktop.jpg)

**A role-based portal where facility vendors at the Afreximbank African Trade Centre (AATC), Abuja submit their daily incident and operations reports, and supervisors review them in one place.**

🔗 **Live:** [rms-drab.vercel.app](https://rms-drab.vercel.app) (login required) · **Backend API:** [prosper20/rms-backend](https://github.com/prosper20/rms-backend)

---

## The problem

AATC's facility-management vendors (for example security, cleaning and technical contractors) sent incident and activity reports by email and WhatsApp. Supervisors had no single place to find a vendor's reports, see what had been submitted that day, or track trends. RMS gives each vendor a dedicated report space and gives supervisors a dashboard across all of them.

## Features

- 🔐 **Authentication**: JWT access tokens with refresh-token rotation and persistent login, plus password reset
- 👥 **Roles**: `SUPER_USER` (supervisor), `ADMIN` and `VENDOR`. Vendors only see and upload to their own company's space.
- 📁 **Per-vendor report spaces**: upload reports (PDF, Word, Excel, images) straight to **AWS S3 via presigned URLs**, with infinite-scroll lists, search and file detail/preview pages
- 📊 **Dashboard**: daily and weekly report counts, plus a donut chart of report file types
- ⚙️ **Settings**: admins create users and assign them to vendors; users manage their profile and password
- 📱 Responsive UI

## Tech stack

React 18 · TypeScript · Vite · Tailwind CSS · React Router 6 · TanStack Query · React Hook Form + zod · react-auth-kit · axios · react-doc-viewer · Vercel

## Architecture

```mermaid
flowchart LR
  U[Vendor / Supervisor] --> FE[RMS Frontend<br/>React + Vite · Vercel]
  FE -- REST + JWT --> API[rms-backend<br/>Express + Prisma]
  FE -- presigned PUT --> S3[(AWS S3)]
  API --> DB[(PostgreSQL · Neon)]
  API -- presigned URLs --> S3
```

## Screenshots

| Login (mobile) | Password reset |
| --- | --- |
| <img src="docs/screenshots/login-mobile.png" width="260" alt="Mobile login"> | ![Reset](docs/screenshots/reset-desktop.png) |

> The dashboard and report screens are behind login. Screenshots with demo data are coming soon.

## Run locally

```bash
git clone https://github.com/prosper20/rms.git
cd rms
yarn install
```

Create `.env` in the project root:

```env
VITE_API_URL=http://localhost:4000     # rms-backend URL
VITE_APP_DOMAIN=http://localhost:3000
```

```bash
yarn dev      # http://localhost:3000
yarn build    # production build
```

## Project structure

```
src/
├── api/          # auth API calls
├── components/   # UI, layout, auth, settings, modals
├── context/      # app/session providers
├── hooks/        # data hooks (TanStack Query)
├── pages/        # auth, dashboard, reports, settings
├── types/ utils/ lib/
public/           # static assets, icons, PWA manifest
```

## My role

I designed and built both the frontend and the [backend API](https://github.com/prosper20/rms-backend) (about 24 of 26 commits), and deployed it for AATC.
