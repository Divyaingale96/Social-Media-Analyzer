# TrustScan — Social Media Analyzer
### Tech India Innovate Summit 2026

> **Killer Pitch:** *"In a nation of 900 million internet users, TrustScan is India's
> first AI-powered Digital Guardian — turning every social profile into a transparent
> trust contract, protecting democracy, children, and commerce from bots, deepfakes,
> and coordinated disinformation."*

---

## Project Structure

```
trustscan/
├── backend/
│   ├── main.py              ← FastAPI AI engine (Python)
│   ├── requirements.txt
│   └── .env.example         ← copy to .env and add your key
└── frontend/
    ├── index.html
    ├── package.json
    ├── vite.config.js
    └── src/
        ├── main.jsx
        └── App.jsx          ← entire React UI (single file)
```

---

## Prerequisites

| Tool    | Version | Install |
|---------|---------|---------|
| Python  | 3.11+   | python.org |
| Node.js | 18+     | nodejs.org |
| Redis   | 7+      | see below  |

### Install Redis

**macOS**
```bash
brew install redis && brew services start redis
```

**Ubuntu / WSL**
```bash
sudo apt install redis-server && sudo systemctl start redis
```

**Windows**
```bash
docker run -d -p 6379:6379 redis
```

Verify: `redis-cli ping` → should print `PONG`

---

## Step 1 — Backend Setup

```bash
cd trustscan/backend

# Create + activate virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Open .env and paste your Gemini API key
```

**Get a free Gemini API key:**
1. Go to https://aistudio.google.com
2. Click **Get API Key → Create API key**
3. Paste it into `.env` as `GEMINI_API_KEY=...`

**Start the server:**
```bash
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

✅ Open http://localhost:8000/docs — interactive Swagger UI

**Quick test (optional):**
```bash
curl -X POST http://localhost:8000/api/v1/scan \
  -H "Content-Type: application/json" \
  -d '{"handle":"@techsummit2026","platform":"twitter","privacy_mode":true}'
```

---

## Step 2 — Frontend Setup

```bash
cd trustscan/frontend

# Install all packages
npm install

# Start dev server
npm run dev
```

✅ Open http://localhost:5173

---

## Using the App

1. Open http://localhost:5173
2. Type any handle (e.g. `@narendramodi`, `@elonmusk`, `@techsummit2026`)
3. Select platform (Twitter / Instagram / LinkedIn / Facebook)
4. Toggle **Privacy-First Mode** ON for DPDP Act 2023 compliance
5. Click **SCAN**
6. Watch the 4 widgets populate with live AI analysis

> **Demo Mode:** If the backend is offline, the app automatically uses
> realistic mock data — all 4 widgets still animate and work perfectly.
> Great for presenting without a live internet connection.

---

## Features

| Feature | Tech |
|---------|------|
| Digital Trust Score (0–100) | Weighted ML formula |
| Sentiment Timeline | Recharts AreaChart |
| Bot & Deepfake Risk bars | Heuristic ML feature scoring |
| Crisis Alert Feed | Redis pub/sub → WebSocket push |
| Privacy-First Mode | DPDP Act 2023 PII anonymisation |
| Real-time scan progress | WebSocket streaming |
| Personality profiling | Google Gemini 1.5 Pro |
| 1-hour result caching | Redis |

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| `redis.exceptions.ConnectionError` | Start Redis (see above) |
| `httpx.HTTPStatusError 400` | Check GEMINI_API_KEY in .env |
| `ModuleNotFoundError` | Re-run pip install inside venv |
| CORS error in browser | Ensure backend on :8000, frontend on :5173 |
| Blank page in browser | Check browser console; run `npm install` again |
