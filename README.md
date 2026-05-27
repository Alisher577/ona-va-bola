# Smart Pregnancy Guidance and Reminder System with AI Chatbot

Full-stack graduation project: web application for pregnant women and doctors.

## Features

- **Patient registration and login** — JWT-based auth
- **Doctor registration and login** — Same auth with role `Doctor`
- **Patient profile with pregnancy data** — Due date, LMP, blood type, notes, trimester
- **AI chatbot** — OpenAI-powered, simple English; no medical diagnosis; urgent-symptom warning
- **Doctor dashboard** — List patients, view patient details, create appointments
- **Appointment reminders** — Stored per patient; doctor creates appointments
- **Safe handling of urgent symptoms** — Keyword detection shows emergency warning and advises visiting a doctor

## Tech Stack

- **Backend:** Python 3.10+, FastAPI, SQLAlchemy (async), SQLite (or PostgreSQL via `DATABASE_URL`)
- **Frontend:** React 18, Vite, React Router, i18next (English first; ready for Uzbek/Russian)
- **AI:** OpenAI API (chat completions)

## Setup

### Backend

```bash
cd backend
python -m venv venv
# Windows:
venv\Scripts\activate
# macOS/Linux:
# source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Edit .env: set SECRET_KEY and OPENAI_API_KEY
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

- Frontend: http://localhost:5173  
- API: http://localhost:8000  
- API docs: http://localhost:8000/docs  

The frontend proxies `/api` to the backend when using Vite dev server.

### Environment (backend `.env`)

| Variable         | Description                    |
|------------------|--------------------------------|
| `DATABASE_URL`   | e.g. `sqlite+aiosqlite:///./pregnancy_guidance.db` |
| `SECRET_KEY`     | JWT signing secret             |
| `OPENAI_API_KEY` | OpenAI API key for chatbot     |

## Usage

1. **Register** as Patient or Doctor (role chosen at registration).
2. **Patient:** Log in → Dashboard (chat + appointments/reminders summary) → Profile (pregnancy data + add reminders).
3. **Doctor:** Log in → Doctor dashboard → List patients, view patient, add appointments.
4. **Chatbot:** Patients can ask pregnancy-related questions. The bot does not diagnose; for urgent-symptom keywords the app shows an emergency warning and advises visiting a doctor.

## Adding Uzbek and Russian

- Add translation files under `frontend/src/i18n/locales/` (e.g. `uz.json`, `ru.json`).
- Use `i18next` and `react-i18next` (already installed); add resources and a language switcher.
- Backend chatbot can be extended to accept a `locale` and instruct the model to respond in the requested language.

## License

Graduation project — use as required by your institution.
