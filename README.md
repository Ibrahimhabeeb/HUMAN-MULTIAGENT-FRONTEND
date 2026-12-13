# Secure Coding Room — Frontend

## Participate in the study

To take part in the study, open the [Secure Coding Room](https://securecoding.greengamingexchange.se/).

The frontend is the study interface. Start the backend first by following the [backend README](../backend/README.md), then run the frontend in a second terminal.

## Requirements

- Node.js 24 (includes npm)
- The backend installed and running at `http://127.0.0.1:8000`

## Install and start (Windows)

Open PowerShell in this repository (`code/human-agent-frontend`). Install the dependencies:

```powershell
npm ci
```

Start the development server:

```powershell
npm run dev
```

Leave this terminal running and open **http://127.0.0.1:5001** in a browser. The frontend forwards `/api` requests to the backend automatically; no API key is needed in the frontend.

If the page cannot connect, check that the backend is running and visit `http://127.0.0.1:8000/ready`.

Press `Ctrl+C` in the terminal to stop the frontend.