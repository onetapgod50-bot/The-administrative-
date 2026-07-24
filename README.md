# Attendo — College Attendance System (Frontend)

React + Vite + Tailwind CSS frontend for a BLE-beacon-based college attendance system, with a Teacher dashboard for running live sessions and an Admin dashboard for beacon/device management.

## Stack
- React 18 + Vite
- Tailwind CSS (custom design tokens in `tailwind.config.js`)
- lucide-react icons
- socket.io-client for real-time attendance events
- axios for REST calls

## Getting started

```bash
npm install
cp .env.example .env   # point at your backend
npm run dev
```

The app runs fully standalone with mock data (`src/lib/mockData.js`) if no backend is reachable yet — every API call has a graceful fallback so you can demo the UI immediately, then swap in a real backend without touching components.

## Project structure

```
src/
  components/
    ui/            Button, Card, Badge — shared primitives
    teacher/        SessionController, AttendanceGrid, StudentCard, TeacherDashboard
    admin/          BeaconTable, DeviceUnbindPanel, ExportSection, AdminDashboard
  hooks/
    useAttendanceSession.js   session lifecycle + socket wiring
  lib/
    api.js          axios instance + endpoint helpers
    socket.js        socket.io-client singleton
    mockData.js      local fallback data for offline demos
```

## Backend contract expected

REST (`VITE_API_URL`, default `http://localhost:4000/api`):
- `POST /sessions/start` `{ courseId, durationMin }` → `{ id, courseId, durationMin, startedAt, course }`
- `POST /sessions/:id/stop`
- `PATCH /sessions/:id/students/:studentId` `{ status }` — manual override
- `GET /courses`
- `GET/POST/PUT/DELETE /beacons`
- `GET /students/:roll/device`
- `POST /students/:roll/device/unbind`
- `GET /export/attendance.csv?courseId=&from=&to=` → CSV file stream

Socket.io (`VITE_SOCKET_URL`, default `http://localhost:4000`):
- Client emits `session:join` with `{ sessionId }` after starting a session
- Server emits `attendance:marked` with `{ studentId, timestamp }` when a student checks in from the mobile app — the Attendance Grid animates that card to "Present" in real time
- Server emits `session:ended` when a session's duration elapses

## Design notes
- Status colors: emerald (present), amber (pending check-in), red (absent) — consistent across badges, cards, and the beacon table.
- Present cards get a one-shot "scan sweep" animation to mimic a BLE beacon detecting a device, respecting `prefers-reduced-motion`.
- Manual overrides are optimistic in the UI, then reconciled with the server.
