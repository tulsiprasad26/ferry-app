# FerryOps — Operations & Passenger Management System

A single-file, dark-mode ferry operations dashboard for port authorities. No build tools, no dependencies — just open `index.html` in a browser.

---

## Quick Start

```bash
# Clone or download the project
# Rename ferry-ops.html → index.html (already done)

# Open with Live Server (VS Code)
# Right-click index.html → Open with Live Server

# Or just double-click index.html in your file explorer
```

---

## What's Inside

| Section | Description |
|---|---|
| **Dashboard** | Live stat cards, route map, active ferry list, recent alerts |
| **Fleet** | Full vessel table — status, capacity, load %, ETA |
| **Bookings** | Passenger list with search, status filter tabs, new booking modal |
| **Analytics** | Revenue, trip count, on-time rate, sparkline, route capacity bars |
| **Users** | Role-based user list — Admin / Ops Staff / Staff / User |
| **Alerts** | Full alert log with severity colour coding |
| **Admin** | Route config form, fare settings, system toggles |

---

## File Structure

```
project/
├── index.html        # Entire app — self-contained, no dependencies
└── README.md         # This file
```

Everything — HTML, CSS, and JavaScript — lives in `index.html`. No npm install, no bundler, no framework.

---

## Mock Data

All data is hardcoded mock data defined in the `<script>` block at the bottom of `index.html`. To connect real data:

- Replace the `ferries`, `alerts`, `allBookings`, and `users` arrays with API fetch calls
- For real-time vessel tracking, integrate **Socket.io**
- For the live map, drop in **Leaflet.js** or **Mapbox GL**

---

## Extending the App

### Add a real backend
The app is structured to map cleanly onto a REST API:

| Mock data | Suggested endpoint |
|---|---|
| `ferries` | `GET /api/vessels` |
| `allBookings` | `GET /api/bookings` |
| `alerts` | `GET /api/alerts` |
| `users` | `GET /api/users` |

### Add real-time updates
```js
// Socket.io example
const socket = io('http://localhost:5000');
socket.on('vessel-update', (data) => {
  // update ferries array and re-render
});
```

### Add a map
```html
<!-- Add Leaflet to <head> -->
<link rel="stylesheet" href="https://unpkg.com/leaflet/dist/leaflet.css">
<script src="https://unpkg.com/leaflet/dist/leaflet.js"></script>
```

---

## Planned Features (TODO)

- [ ] Connect to Node/Express backend
- [ ] Socket.io real-time vessel positions
- [ ] Leaflet/Mapbox interactive route map
- [ ] JWT authentication (Admin / Staff / User roles)
- [ ] PDF ticket generation on booking confirm
- [ ] PWA support (offline mode)
- [ ] SMS alerts via Twilio

---

## Tech Stack (current)

- Vanilla HTML, CSS, JavaScript
- Zero dependencies
- Dark mode by default

## Tech Stack (full build — see architecture doc)

- **Frontend:** Next.js + Tailwind CSS
- **Backend:** Node.js + Express + Socket.io
- **Database:** MongoDB
- **Auth:** JWT
- **Infra:** Docker + Nginx

---

## License

MIT
 