# Secure Coding Room — Frontend

This repository contains the React and TypeScript interface for the Secure Coding Room study. For a local run, the backend must be running in a separate terminal first.

## Start the project locally (Windows)

### Prerequisites

- Node.js 24 (includes npm)
- The sibling `code/backend` repository, with its dependencies installed and backend running; see the [backend README](../backend/README.md)

### 1. Install frontend dependencies

Open PowerShell in this repository (`code/human-agent-frontend`) and run:

```powershell
npm ci
```

This installs the exact dependency versions recorded in `package-lock.json`. It is normally needed only for the first setup, or after the lockfile changes.

### 2. Start the frontend

```powershell
npm run dev
```

Leave this window running and open **http://127.0.0.1:5001** in a browser. The development server forwards `/api` requests to the backend at `http://127.0.0.1:8000` automatically, so no frontend API key or separate API URL configuration is needed.

If the page cannot connect to the API, confirm the backend terminal is still running and visit `http://127.0.0.1:8000/ready` to check that it is ready.

## Stop

Press `Ctrl+C` in the frontend terminal. Stop the backend separately with `Ctrl+C` in its terminal.

## Hosted deployment

The frontend is served by Caddy in the production Docker Compose setup. Domain, HTTPS and deployment steps are documented in the [backend deployment guide](../backend/DEPLOYMENT.md).
