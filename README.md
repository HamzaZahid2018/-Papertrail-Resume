# Papertrail Resume
Papertrail Resume is a full-stack resume builder that helps users create, save, and download polished CVs through a guided multi-step experience.
## Features
- Guided 7-step resume builder
- Live preview while editing
- Save resume drafts and records
- Download resume output
- Modern dashboard for managing resumes
- Authentication-ready API structure
## Tech Stack

### Frontend

- React 19 + Vite
- TypeScript
- Tailwind CSS
- React Hook Form
- TanStack Query
- Lucide icons

### Backend

- FastAPI
- SQLAlchemy
- Pydantic
- Alembic
- PostgreSQL

## Project Structure

```text
CV-Maker/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── core/
│   │   ├── models/
│   │   ├── repositories/
│   │   ├── schemas/
│   │   └── services/
│   ├── alembic/
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── hooks/
│   │   ├── pages/
│   │   ├── schemas/
│   │   └── services/
│   └── package.json
└── docs/
```

## Screenshots

Add your screenshots to the docs folder and update the image links below once you have them ready.

![Dashboard preview](docs/images/dashboard.svg)
![Builder preview](docs/images/builder.svg)

## Getting Started

### 1. Backend

```bash
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file and configure your database connection.

Run the API:

```bash
uvicorn app.main:app --reload
```

### 2. Frontend

```bash
cd frontend
npm install
npm run dev
```
Open http://localhost:5173

## API Docs

Once the backend is running, open:

- http://127.0.0.1:8000/docs

## Notes

This repository is ready to be pushed to GitHub. If you want, you can also add screenshots under the docs/images folder to make the README visually richer.

---

## 📅 Daily Updates

- 2026-10-07: README refreshed.

- 2026-10-08: README refreshed.
- 2026-10-13: README refreshed.

- 2026-10-15: README refreshed.

- 2026-10-18: README refreshed.
- 2026-10-19: README refreshed.

- 2026-10-20: README refreshed.
- 2026-10-22: README refreshed.
- 2026-10-24: README refreshed.

- 2026-10-25: README refreshed.
- 2026-10-26: README refreshed.

- 2026-10-28: README refreshed.

- 2026-10-29: README refreshed.

- 2026-10-30: README refreshed.
- 2026-10-31: README refreshed.
- - 2026-11-01: README refreshed.

- 2026-11-04: README refreshed.

- 2026-11-06: README refreshed.
- 2026-11-07: README refreshed.
- 2026-11-08: README refreshed.

- 2026-11-11: README refreshed.

- 2026-12-23: README refreshed.

- 2026-12-27: README refreshed.
- 2026-12-29: README refreshed.
- 2026-12-30: README refreshed.
- 2026-12-31: README refreshed.

- 2027-01-01: README refreshed.
