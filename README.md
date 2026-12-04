# Agrovia

Agrovia is an AI farming assistant for Turkish farmers. Farmers chat with **Agro**, an advisor that learns their region, crop and field size through a natural conversation and then gives short, practical recommendations.

The long-term goal is a full AI farm platform that also acts as the farmer's accountant, tracking income and expenses and giving financial advice.

Live site: [agrovia.online](https://agrovia.online)

## Structure

```
agrovia/
├── frontend/   Landing page and chat UI (HTML, CSS, vanilla JS)
└── backend/    Node.js + Express API that talks to Claude
```

## Running locally

```bash
cd backend
cp .env.example .env      # add your ANTHROPIC_API_KEY
npm install
npm start                 # http://localhost:3000
```

Open `frontend/index.html` in a browser. The chat calls the backend's `POST /ai` endpoint; to use your local backend, change `API_URL` in `frontend/index.html` and `frontend/script.js` to `http://localhost:3000/ai`.

## Roadmap

- [ ] Read the port from `process.env.PORT` and the API URL from config instead of hard-coding them
- [ ] Keep conversation history per user on the server
- [ ] Add tests for the `/ai` endpoint
- [ ] Farm accounting: income and expense tracking per crop and season
- [ ] AI bookkeeping assistant: Agro reads the ledger, answers questions like "Was wheat profitable this year?" and flags unusual costs
- [ ] Grow Agrovia from a chat assistant into an AI-powered farm management platform
