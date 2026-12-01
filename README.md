<p align="center">
  <img src="frontend/src/assets/logo-lockup-tagline.svg" alt="Treffest – Keep your team in sync" width="320" />
</p>

<h1 align="center">Treffest – Scrum Meeting Board</h1>

<p align="center">
  <strong>An open-source desktop web app for running efficient Scrum stand-ups.</strong><br/>
  Manage turn timers, track who presented, and visualise your sprint board — all in one screen.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-blue" alt="Version 1.0.0" />
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License" />
  <img src="https://img.shields.io/badge/node-%3E%3D18-brightgreen" alt="Node >= 18" />
  <img src="https://img.shields.io/badge/mysql-8.0-orange" alt="MySQL 8.0" />
</p>

---

## ✨ Features

| Area | Highlights |
|---|---|
| **Per-member timer** | Countdown with chromatic traffic light (black → yellow → red). Configurable per team. |
| **Automated turn flow** | Auto-advance on timeout or skip. Visual status: 🕒 Pending · ✅ Completed · ❌ Skipped. |
| **Native Scrum Board** | Drag & Drop across *To Do → In Progress → Code Review → Done*. Story points, assignees. |
| **i18n** | English (default), Spanish, German — add more with a single file. |
| **Stand-up guide** | Built-in help modal with the 3 key Scrum questions, localised. |
| **E2E ready** | Exhaustive `data-testid` selectors for Playwright / Java automation. |

---

## 🏗 Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React 18 · Vite 6 · Tailwind CSS 3 · Lucide React |
| **Backend** | Node.js 18+ · Express 4 · mysql2/promise |
| **Database** | MySQL 8.0 (Docker) |
| **Icons & Fonts** | Lucide icons · Inter (Google Fonts) |

---

## 📋 Prerequisites

| Tool | Min. Version | Purpose |
|---|---|---|
| [Docker & Docker Compose](https://docs.docker.com/get-docker/) | Docker 24+ / Compose v2+ | MySQL 8.0 container |
| [Node.js](https://nodejs.org/) | 18.x (20 LTS recommended) | Backend & frontend runtime |
| npm | 9+ | Package management |

---

## 🚀 Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/NehemiasMLGT/scrum-board-project.git
cd scrum-board-project

# 2. Start the MySQL database (Docker)
docker compose up -d

# 3. Set up and start the backend API
cd backend
cp .env.example .env      # adjust credentials if needed
npm install
npm run dev                # → http://localhost:5000

# 4. In a new terminal, start the frontend
cd frontend
npm install
npm run dev                # → http://localhost:3000
```

Open **http://localhost:3000** in Chrome or Safari — you're ready to run your first stand-up! 🎉

---

## 🗄 Database

### Schema & seed data

The file [`backend/db/init.sql`](backend/db/init.sql) is automatically executed by Docker on first start. It creates four tables and inserts demo data:

| Table | Purpose |
|---|---|
| `teams` | Team configuration (name, timer, presentation mode) |
| `team_members` | Roster with turn status (`pending`, `completed`, `skipped`) |
| `board_columns` | Kanban columns per team (default: 4) |
| `tasks` | Sprint tasks with story points and drag-and-drop position |

### Resetting the database

```bash
docker compose down -v && docker compose up -d
```

This deletes the Docker volume and re-runs `init.sql` from scratch.

---

## 🔌 REST API

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/teams` | List all teams |
| `GET` | `/api/teams/:id` | Full team with members, columns, tasks |
| `POST` | `/api/teams` | Create team (auto-creates 4 columns) |
| `PUT` | `/api/teams/:id` | Update team settings |
| `DELETE` | `/api/teams/:id` | Delete team (cascades) |
| `POST` | `/api/teams/:teamId/members` | Add member |
| `PUT` | `/api/members/:id` | Edit member name |
| `DELETE` | `/api/members/:id` | Remove member |
| `PATCH` | `/api/members/:id/status` | Update status (`pending` / `completed` / `skipped`) |
| `POST` | `/api/teams/:teamId/members/reset-status` | Reset all members to `pending` |
| `POST` | `/api/teams/:teamId/members/reorder` | Re-sort members (alphabetical / random) |
| `GET` | `/api/teams/:teamId/columns` | List columns with tasks |
| `POST` | `/api/tasks` | Create task |
| `PUT` | `/api/tasks/:id` | Update task |
| `PATCH` | `/api/tasks/:id/move` | Move task between columns (transactional) |
| `DELETE` | `/api/tasks/:id` | Delete task |

---

## 🌍 Adding a New Language

1. Create `frontend/src/i18n/locales/<code>.js` copying the structure from `en.js`.
2. Open `frontend/src/i18n/I18nContext.jsx`.
3. Import the file, add it to `TRANSLATIONS`, and register it in `AVAILABLE_LANGUAGES`:

```js
import fr from './locales/fr';

const TRANSLATIONS = { en, es, de, fr };

export const AVAILABLE_LANGUAGES = [
  // ...existing entries
  { code: 'fr', label: 'Français', flag: '🇫🇷' },
];
```

The new language appears automatically in the header selector.

---

## 🏢 Production Build

```bash
cd frontend
npm run build        # outputs to frontend/dist/
```

Serve the `dist/` folder with any static file server (Nginx, Caddy, Apache, Cloudflare Pages, etc.). The backend runs as a plain Node.js process — use **pm2** or a systemd unit in production.

---

## 🧪 E2E Testing

Every interactive element has a stable `data-testid` attribute (see [`docs/RUNBOOK.md`](docs/RUNBOOK.md) for the full catalogue). Tests can target elements without coupling to CSS classes or DOM structure.

Example with **Playwright (Java)**:

```java
page.getByTestId("timer-btn-toggle").click();       // Start the timer
page.getByTestId("timer-btn-skip").click();          // Skip the current turn
page.getByTestId("btn-create-task").click();         // Open new-task modal
page.getByTestId("language-select-dropdown")
    .selectOption("es");                              // Switch to Spanish
```

---

## 📂 Project Structure

```
scrum-board-project/
├── backend/
│   ├── db/
│   │   └── init.sql            # Schema & seed data
│   ├── src/
│   │   └── server.js           # Express API
│   ├── .env.example            # Environment template
│   └── package.json
├── frontend/
│   ├── public/                 # Favicon & static assets
│   ├── src/
│   │   ├── assets/             # SVG logos
│   │   ├── components/         # React components
│   │   │   ├── CenterPanel/    # Scrum Board (Drag & Drop)
│   │   │   ├── Header/         # Timer, controls, i18n, help
│   │   │   ├── LeftPanel/      # Members, modes, actions
│   │   │   └── Modal/          # Reusable confirmation modal
│   │   ├── i18n/               # Internationalization
│   │   │   ├── locales/        # en.js, es.js, de.js
│   │   │   └── I18nContext.jsx
│   │   ├── api/client.js       # Axios / fetch wrapper
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── index.html
│   └── package.json
├── docs/
│   ├── ARCHITECTURE.md         # Full software architecture document
│   └── RUNBOOK.md              # Operations guide & data-testid catalogue
├── docker-compose.yml          # MySQL 8.0 service
├── LICENSE                     # MIT License
└── README.md                   # ← You are here
```

---

## 🤝 Contributing

Contributions are welcome! To get started:

1. **Fork** the repository.
2. Create a feature branch: `git checkout -b feature/my-feature`.
3. Make your changes and ensure the app runs locally (Quick Start above).
4. Commit with a descriptive message: `git commit -m "feat: add my feature"`.
5. Push and open a **Pull Request**.

Please follow the existing code style (Tailwind utility classes, `data-testid` conventions, i18n keys).

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Manuel Morales**  
GitHub: [@NehemiasMLGT](https://github.com/NehemiasMLGT)

---

## ⚠️ Disclaimer

This software is provided **"as is"**, without warranty of any kind. It is intended as a productivity tool for Scrum ceremonies. The authors are not responsible for any loss or damage arising from the use of this software. Use it at your own risk.

Treffest is not affiliated with or endorsed by Atlassian (Jira), Scrum.org, or the Scrum Alliance.
