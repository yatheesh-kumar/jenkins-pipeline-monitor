# Jenkins Pipeline Monitor

A React + TypeScript dashboard that monitors all your Spring Boot services from Jenkins pipelines and **automatically emails team leads** when any pipeline is not green.

---

## Features

| Feature | Details |
|---|---|
| **Live dashboard** | Displays status of all configured Spring Boot Jenkins jobs |
| **Auto-poll** | Refreshes every 30 s (configurable) |
| **Alert emails** | Automatically sends email to leads when a new failure is detected |
| **Manual alert** | One-click "Send Alert Email" button from the dashboard |
| **Filter tabs** | All / Failed / Green / Building |
| **Failure detail** | Last successful build link, error messages, build duration |
| **Email proxy** | Lightweight Express server that sends via SMTP (nodemailer) |

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     React Frontend (port 3000)               │
│                                                              │
│  ┌─────────────────┐   polls every 30s   ┌──────────────┐   │
│  │ usePipelineMonitor│ ────────────────▶ │ Jenkins API  │   │
│  │    (hook)         │                   │  (REST/JSON) │   │
│  └─────────────────┘                    └──────────────┘   │
│          │ failure detected                                  │
│          ▼                                                   │
│  ┌─────────────────┐  POST /send-alert  ┌──────────────┐   │
│  │  emailService   │ ─────────────────▶ │ Email Proxy  │   │
│  └─────────────────┘                   │ (port 3001)  │   │
│                                         └──────┬───────┘   │
└─────────────────────────────────────────────────┼───────────┘
                                                  │ SMTP
                                                  ▼
                                          Lead Email Inboxes
```

---

## Quick Start

### 1. Configure Jenkins jobs

Edit [`src/config/config.ts`](src/config/config.ts):

```ts
services: [
  { name: "Auth Service",   jobName: "spring-boot/auth-service" },
  { name: "Order Service",  jobName: "spring-boot/order-service" },
  // add more…
],

leads: [
  { name: "Alice Smith", email: "alice@yourcompany.com" },
  { name: "Bob Jones",   email: "bob@yourcompany.com" },
],
```

### 2. Set environment variables

```bash
cp .env.example .env
# Edit .env with your Jenkins URL and API token
```

```bash
cp server/.env.example server/.env
# Edit server/.env with your SMTP credentials
```

### 3. Start the React app

```bash
npm install
npm start
```

### 4. Start the email proxy server

```bash
cd server
npm install
npm start
```

---

## Configuration Reference

### React app (`src/config/config.ts` or `.env`)

| Variable | Description | Default |
|---|---|---|
| `REACT_APP_JENKINS_URL` | Jenkins base URL | `http://localhost:8080` |
| `REACT_APP_JENKINS_USER` | Jenkins username | `admin` |
| `REACT_APP_JENKINS_TOKEN` | Jenkins API token | — |
| `REACT_APP_POLL_INTERVAL_MS` | Polling interval (ms) | `30000` |
| `REACT_APP_EMAIL_PROXY_URL` | Email proxy endpoint | `http://localhost:3001/send-alert` |

### Email proxy server (`server/.env`)

| Variable | Description |
|---|---|
| `SMTP_HOST` | SMTP server hostname |
| `SMTP_PORT` | SMTP port (587 for TLS, 465 for SSL) |
| `SMTP_SECURE` | `true` for port 465 |
| `SMTP_USER` | SMTP username / email |
| `SMTP_PASS` | SMTP password or app password |
| `SMTP_FROM` | From address displayed in emails |
| `PORT` | Proxy server port (default `3001`) |

---

## Jenkins API Token

1. Log in to Jenkins → click your username (top right)
2. **Configure** → **API Token** → **Add new Token**
3. Copy the token into `REACT_APP_JENKINS_TOKEN`

---

## Jenkins Job Naming

- Simple job: `my-service-pipeline`
- In a folder: `spring-boot/auth-service`
- Nested folders: `team/spring-boot/auth-service`

---

## Project Structure

```
jenkins-pipeline-monitor/
├── src/
│   ├── config/
│   │   └── config.ts           # ← Edit Jenkins URL, jobs, leads here
│   ├── services/
│   │   ├── jenkinsApi.ts       # Jenkins REST API client
│   │   └── emailService.ts     # Email alert builder & sender
│   ├── hooks/
│   │   └── usePipelineMonitor.ts  # Polling + alert logic
│   └── components/
│       ├── Header.tsx          # Stats bar + refresh button
│       ├── PipelineCard.tsx    # Per-service status card
│       ├── AlertBanner.tsx     # Failure alert strip
│       ├── StatusBadge.tsx     # Coloured build result pill
│       └── LoadingSpinner.tsx
├── server/
│   ├── index.js               # Express email proxy
│   ├── package.json
│   └── .env.example
└── .env.example
```

---

## Alert Behaviour

- **Automatic**: When a poll detects a **newly** failed pipeline, an alert email is sent immediately.
- **De-duplicated**: Already-alerted failures are tracked; no repeat emails for the same failure unless the job recovers and then fails again.
- **Manual**: The red "Send Alert Email" button re-sends an alert for all currently failing pipelines.

---

## Email Preview

The alert email contains a table with:

| Service | Status | Build | Detected At |
|---|---|---|---|
| Auth Service | FAILURE | #42 | Jul 22, 2025 14:30:00 |
| Order Service | UNSTABLE | #17 | Jul 22, 2025 14:30:00 |

---

*Made with IBM Bob*
