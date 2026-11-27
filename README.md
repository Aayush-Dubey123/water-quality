# AquaMonitor Pro — Water Quality Monitoring Platform

Real-time industrial water quality monitoring and analytics dashboard built with Next.js, React, Tailwind CSS, and Recharts.

## What Was Built

- **Dashboard (`/`)**: Overview statistics, live parameter cards, water quality trend charts, recent alerts, and system status monitoring.
- **Parameters (`/parameters`)**: Detailed parameter views and tabbed breakdowns.
- **Devices (`/devices`)**: Sensor/device inventory table with filtering and loading skeletons.
- **Alerts (`/alerts`)**: Alert management table with filtering.
- **Reports (`/reports`)**: Water quality reporting table and filters.
- **Settings (`/settings`)**: General, notification, threshold, and system configuration along with user management.
- **UI & Theming**: Responsive sidebar navigation, dark/light theme support (`next-themes`), and reusable Radix UI + Tailwind CSS components under `components/`.

## Tech Stack

- **Framework**: Next.js 15 (App Router) & React 18
- **Language**: TypeScript
- **Styling**: Tailwind CSS, Radix UI primitives, Lucide icons
- **Charts & Forms**: Recharts, React Hook Form, Zod

## Getting Started

```bash
npm install
npm run dev
```

Available scripts in `package.json`:
- `npm run dev` — Start the development server
- `npm run build` — Build for production
- `npm run start` — Start the production server
- `npm run lint` — Run Next.js linting
