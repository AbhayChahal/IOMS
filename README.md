# Inventory & Order Management System (IOMS)

A full-stack inventory and order management application.

- **Frontend:** React (Vite) + Tailwind CSS + React Router + Axios
- **Backend:** FastAPI + SQLAlchemy + Pydantic
- **Database:** PostgreSQL
- **Containerization:** Docker + Docker Compose

## Features

- **Products:** create, list, edit, delete. Unique SKU, non-negative stock.
- **Customers:** create, list, delete. Unique email.
- **Orders:** create with multiple items, view details, delete. Stock is validated and reduced automatically; the total is computed by the backend. Deleting an order restores stock.
- **Dashboard:** total products, customers, orders, and a low-stock list.

## Project Structure

```
ioms/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── database.py
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── routes/
│   │   ├── services/
│   │   └── utils/
│   ├── requirements.txt
│   ├── Dockerfile
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   ├── components/
│   │   ├── context/
│   │   └── api/
│   ├── package.json
│   ├── Dockerfile
│   ├── nginx.conf
│   ├── vercel.json
│   └── .env.example
├── docker-compose.yml
├── render.yaml
└── .env.example
```

## Quick Start with Docker

The fastest way to run everything (frontend, backend, database):

```bash
cp .env.example .env
docker compose up --build
```

Then open:

- Frontend: http://localhost:3000
- Backend API docs: http://localhost:8000/docs

To stop:

```bash
docker compose down
```

To remove the database volume as well:

```bash
docker compose down -v
```

## Local Development (without Docker)

### Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # edit DATABASE_URL if needed
uvicorn app.main:app --reload
```

The backend expects a running PostgreSQL instance. The easiest option is to start just the database with Docker:

```bash
docker compose up postgres
```

API runs at http://localhost:8000 (docs at `/docs`).

### Frontend

```bash
cd frontend
npm install
cp .env.example .env            # set VITE_API_URL=http://localhost:8000
npm run dev
```

App runs at http://localhost:5173.

## API Reference

### Products
- `POST /products`
- `GET /products`
- `GET /products/{id}`
- `PUT /products/{id}`
- `DELETE /products/{id}`

### Customers
- `POST /customers`
- `GET /customers`
- `GET /customers/{id}`
- `DELETE /customers/{id}`

### Orders
- `POST /orders`
- `GET /orders`
- `GET /orders/{id}`
- `DELETE /orders/{id}`

### Other
- `GET /dashboard` — summary stats and low-stock products

Example order payload:

```json
{
  "customer_id": 1,
  "items": [
    { "product_id": 1, "quantity": 2 },
    { "product_id": 3, "quantity": 1 }
  ]
}
```

## Deployment

### Frontend (Vercel)

1. Import the repository in Vercel and set the **Root Directory** to `frontend`.
2. Vercel auto-detects Vite. `vercel.json` handles SPA routing.
3. Add an environment variable `VITE_API_URL` pointing to your deployed backend URL.
4. Deploy.

### Backend (Render)

1. The included `render.yaml` provisions a web service and a PostgreSQL database.
2. In Render, create a new Blueprint from the repo; it reads `render.yaml`.
3. Set `CORS_ORIGINS` to your Vercel frontend URL (comma-separated for multiple).
4. `DATABASE_URL` is injected automatically from the managed database.

For Railway/Fly.io the same backend works: provide `DATABASE_URL` and `CORS_ORIGINS` env vars and use the start command:

```
uvicorn app.main:app --host 0.0.0.0 --port $PORT
```

## Environment Variables

| Variable | Used by | Description |
|----------|---------|-------------|
| `DATABASE_URL` | backend | PostgreSQL connection string |
| `CORS_ORIGINS` | backend | Comma-separated allowed origins |
| `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB` | postgres | Database credentials |
| `VITE_API_URL` | frontend | Backend base URL (build-time) |

## Notes

- Tables are auto-created on backend startup for simplicity. For real migrations, add Alembic.
- Low-stock threshold is 10 (see `backend/app/utils/stats.py`).
