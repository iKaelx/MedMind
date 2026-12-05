# 🩺 MedMind: AI Doctor Assistant

An offline-first medical assistant with cloud sync and AI features powered by Groq.

> ⚠️ **Work in progress.** MedMind is not a certified medical device. Do not use it with real patient data in its current state. AI output must be verified by a qualified professional.

## Features

### Available
- 🔐 User registration and login (JWT, bcrypt password hashing)
- 👥 Patient management: add, edit, delete and search
- 📴 Offline-first storage with IndexedDB
- 🔄 Background sync every 30 seconds

### In development
- 📝 Consultation recording and management
- 💊 Prescription creation and tracking
- 🤖 AI patient summaries and Q&A (backend endpoints exist, the AI screen is not built yet)
- 📊 Dashboard analytics
- 💾 Data backup and restore

## Tech stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS, shadcn/ui |
| State and storage | Zustand, IndexedDB |
| Backend | FastAPI, SQLAlchemy, Pydantic |
| Database | SQLite (development), PostgreSQL (production) |
| AI | Groq API |

## Getting started

Run these commands from the project root.

### Frontend

```bash
pnpm install
```

Create `.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

```bash
pnpm dev
```

The app runs at <http://localhost:3000>.

### Backend

```bash
python3 -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r backend/requirements.txt
```

Set the environment variables in your shell:

```bash
export DATABASE_URL=sqlite:///./doctors.db
export SECRET_KEY=replace-with-a-long-random-value
export GROQ_API_KEY=your-groq-api-key
```

```bash
uvicorn backend.main:app --reload
```

The API runs at <http://localhost:8000>, with interactive docs at <http://localhost:8000/docs>.

### Demo data (local testing only)

```bash
python backend/seed_demo.py
```

This creates demo accounts with known passwords, including `demo@example.com` / `password123`. Never run it against a deployed database.

## API endpoints

| Resource | Endpoints |
|---|---|
| Auth | `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me` |
| Patients | `GET, POST /api/patients/` · `GET, PUT, DELETE /api/patients/{id}` |
| Consultations | `GET, POST /api/consultations/` · `GET, PUT, DELETE /api/consultations/{id}` |
| Prescriptions | `GET, POST /api/prescriptions/` · `GET, PUT, DELETE /api/prescriptions/{id}` |
| AI | `POST /api/ai/summarize`, `POST /api/ai/query` |

## Offline sync

1. Changes are saved locally in IndexedDB.
2. They are added to a sync queue.
3. Every 30 seconds, pending items are sent to the backend.
4. Successful items are cleared from the queue; failed ones are retried.

## Security status

Before any real deployment:

- Set a strong `SECRET_KEY` (the code has an insecure fallback).
- Restrict CORS, which currently allows all origins.
- Move the auth token out of a JavaScript-readable cookie into an HTTP-only cookie.
- Review the privacy and legal requirements for patient data, including data sent to Groq.

Access tokens expire after 12 hours.

## Roadmap

- Multi-doctor and multi-clinic support
- Real-time sync with WebSockets
- Mobile app
- PDF prescriptions
- Voice input
- Two-factor authentication
- Full-text search
