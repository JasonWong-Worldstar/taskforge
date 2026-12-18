# TaskForge

**Live Demo:** https://taskforge-demo.onrender.com 
**API Docs:** https://taskforge-demo.onrender.com/docs 

TaskForge is a full-stack project and issue-tracking application built for a developer portfolio. It helps small software teams manage workspaces, projects, tasks, bugs, features, priorities, assignees, comments, activity history, and filtered issue queues.

> All seeded users, projects, issues, comments, and activities are simulated demonstration data. They are not real client records, real employees, or real production work.

## Demo Credentials

- **Email:** `demo@taskforge.dev`
- **Password:** `demo1234`

## Screenshots

`assets/screenshots/` 

## Architecture



- Frontend stores only the demo token in browser localStorage and calls the FastAPI REST API through a small typed API client.
- Backend initializes a local SQLite database, seeds demonstration records, validates request payloads with Pydantic, checks bearer-token authentication on protected routes, and records meaningful activity entries for user actions.
- Docker Compose orchestrates backend and database services.
- Alembic manages database migrations.

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React, TypeScript, Vite, responsive CSS, Fetch API |
| Backend | Python, FastAPI, Pydantic validation, REST API |
| Database | SQLite (PostgreSQL-ready schema), SQLAlchemy, Alembic |
| Auth | JWT, password hashing, token-based demo sessions |
| DevOps | Docker, Docker Compose, Git, GitHub |
| Testing | Pytest (8 backend tests), Vitest (2 frontend tests), TypeScript build |

## Features

- Demo authentication checked by the backend with token-based session handling.
- Dashboard statistics calculated from SQLite records.
- Workspace and project views with create, edit, archive-status, and delete flows.
- Issue CRUD for tasks, bugs, features, and improvements.
- Search and filters by project, status, priority, assignee, and issue type.
- Status, priority, assignee, labels, and due-date management.
- Chronological comments with protected deletion for the signed-in demo user.
- Activity history for project creation, issue edits, status changes, assignee changes, comments, and demo resets.
- Protected demo reset endpoint and frontend confirmation control.
- Loading, empty, validation, error, and destructive-action confirmation states.
- Responsive dark admin interface with accessible focus styles and semantic HTML.

## API Endpoints (20)

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Health check |
| POST | `/auth/login` | Demo login |
| GET | `/dashboard` | Dashboard statistics |
| GET | `/workspaces` | List workspaces |
| GET | `/projects` | List projects |
| POST | `/projects` | Create project |
| GET | `/projects/{id}` | Get project |
| PUT | `/projects/{id}` | Update project |
| DELETE | `/projects/{id}` | Delete project |
| GET | `/issues` | List issues |
| POST | `/issues` | Create issue |
| GET | `/issues/{id}` | Get issue |
| PUT | `/issues/{id}` | Update issue |
| DELETE | `/issues/{id}` | Delete issue |
| GET | `/issues/{id}/comments` | List comments |
| POST | `/issues/{id}/comments` | Add comment |
| DELETE | `/issues/{id}/comments/{comment_id}` | Delete comment |
| GET | `/activity` | Activity history |
| GET | `/users` | List users |
| POST | `/admin/reset-demo-data` | Reset demo data |

Full interactive documentation is available at `/docs` (Swagger UI) when the backend is running.

## Repository Structure

## Local Installation

Install backend dependencies from the repository root:

```bash
python -m pip install -r requirements.txt
## Deployment Notes

The app is ready for later deployment without paid services. A typical deployment path is:

- Backend: Render, Railway, Fly.io, or a Python-capable VPS.
- Database: SQLite for small demos, or PostgreSQL if the app grows.
- Frontend: Netlify, Vercel, Cloudflare Pages, or GitHub Pages with an API URL configured.

Do not commit real secrets. Use environment variables for deployment-specific values.

## Future Improvements

- Add role-based permissions beyond the demonstration token.
- Add drag-and-drop board transitions.
- Add pagination for larger issue lists.
- Add project-level reporting charts.
- Add real deployment configuration and CI workflow.
