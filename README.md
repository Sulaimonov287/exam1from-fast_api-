# ✅ Task Manager API — FastAPI

Asynchronous REST API for managing projects, employees and tasks.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?logo=sqlalchemy&logoColor=white)

## ✨ Features

- Full **CRUD** for projects, employees and tasks (`GET / POST / PUT / PATCH / DELETE`)
- Tasks have **status**, **priority** and **deadline**, and belong to a project and an employee
- **Async** endpoints with SQLAlchemy 2.0 (`Mapped`, `mapped_column`)
- Request/response validation with **Pydantic** schemas
- Clean structure: `models` / `schemas` / `crud` / `routers`
- Auto-generated docs: Swagger UI and ReDoc

## 🗂 Project structure

```
app/
├── main.py          # FastAPI app & routers
├── database.py      # engine, session, Base
├── models.py        # SQLAlchemy models
├── schemas.py       # Pydantic schemas
├── crud.py          # database operations
└── routers/
    ├── projects.py
    ├── employees.py
    └── tasks.py
```

## ▶️ Run locally

```bash
git clone https://github.com/Sulaimonov287/exam1from-fast_api-.git
cd exam1from-fast_api-
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install fastapi uvicorn sqlalchemy aiosqlite
uvicorn app.main:app --reload
```

Docs: `http://127.0.0.1:8000/docs`
