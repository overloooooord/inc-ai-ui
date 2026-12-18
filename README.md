# INC AI — Frontend UI (`index.html`)

Single-file Vanilla HTML/CSS/JS frontend (RU / KK bilingual) for the **INC AI** Personal Researcher AI Agent & LMS platform.

- Main file: `index.html` (no React/npm build step; works standalone in preview mode or connected to the INC AI Python backend).
- Backend REST contract:
  - `GET /api/state`, `GET /api/health`
  - `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/demo`, `POST /api/auth/logout`
  - `POST /api/profile`, `POST /api/orcid/sync`
  - `GET /api/openalex/works`, `GET /api/openalex/sources`, `GET /api/crossref/doi`
  - `POST /api/watches`, `POST /api/watches/run`, `DELETE /api/watches/{id}`
  - `POST /api/manuscripts`, `PATCH /api/manuscripts/{id}`, `DELETE /api/manuscripts/{id}`, `POST /api/manuscripts/audit`
  - `POST /api/kb`, `POST /api/kb/upload`, `DELETE /api/kb/{id}`
  - `POST /api/grants`, `POST /api/collaborators`, `POST /api/tasks`, `POST /api/tasks/toggle`
  - `GET /api/report`, `GET /api/report/docx`, `POST /api/pilot/benchmarks`
  - `POST /api/agent`, `POST /api/agent/clear`
  - `POST /api/lms/submit_assignment`, `POST /api/lms/submit_quiz`, `GET /api/lms/certificate`
