# Deploying to Render (quick guide)

This project includes a backend FastAPI app and a static frontend. The repository
contains a `render.yaml` and a `backend/Dockerfile` to simplify deployment on Render.

## Steps

1. Push your project to GitHub (or connect your Git provider) and make sure the
   repo contains this workspace root with `backend/` and `frontend/`.

2. Create a Render account at https://render.com and connect your GitHub repo.

3. Import `render.yaml` when creating a new service — Render will create two
   services for you:
   - `logiclords-backend` (Docker web service) — builds from `backend/Dockerfile`
   - `logiclords-frontend` (Static site) — publishes files from `frontend/`

4. Set environment variables for the backend service (`logiclords-backend`):

```
DATABASE_URL=postgres://<user>:<pass>@<host>:5432/<db>
JWT_SECRET=your_jwt_secret_here
# Optional
SOME_OTHER_SECRET=value
```

Render exposes `$PORT` to the container. The provided `backend/Dockerfile` starts
Uvicorn with `--port $PORT` so no additional start command is required.

5. If you don't have a managed Postgres but want persistence, create a managed
   Postgres (Render offers one) or use Supabase/ElephantSQL and paste the
   `DATABASE_URL` into Render's environment.

6. Deploy. After build finishes the static site will be available at its
   Render URL, and the backend will be accessible via its own service URL.

## Single-service alternative
If you prefer to serve the frontend from the backend, copy the `frontend` build
into `backend/static` and serve from FastAPI's StaticFiles. Then create a
single web service using the same `backend/Dockerfile`.

## Security & Production notes
- Use a strong `JWT_SECRET` and never commit it.
- Use Postgres for production (not SQLite).
- Increase bcrypt rounds in production.
- Restrict CORS origins to your frontend domain.