# ARCHITECTURE.md — TODO + Time Tracking

## 0. Principios
- Arquitectura hexagonal ligera + endpoints REST.  
- Multi‑tenancy por `workspace_id` (obligatorio en toda consulta).  
- Seguridad por defecto: JWT corto (15m) + refresh, roles RBAC.  
- **AI‑Protocol**: la IA debe confirmar que leyó y obedecerá este documento antes de generar código.

## 1. Stack
- Backend: Ruby 3.3, Rails 7.1 (API‑only), RSpec, Sidekiq para jobs.  
- Frontend: React 18 + Vite, React Query, Jest/RTL.  
- DB: Postgres 15, UUIDs, partición opcional por `workspace_id`.  
- Infra: Docker Compose local, despliegue en ECS Fargate, IaC con Terraform.

## 2. Dominio
- **User**: identidad global.  
- **Workspace**: espacio/proyecto (tenant).  
- **Membership** (`user_id`, `workspace_id`, `role`). Roles: `owner`, `admin`, `member`, `viewer`.  
- **TaskList**: lista dentro de un workspace.  
- **Task**: `{ title, description, status, assignee_id?, due_date? }`.  
- **TimeEntry**: registro consolidado `{task_id, user_id, started_at, ended_at, seconds}`.  
- **TimerSession**: sesión en curso/histórico para capturar pausas/reanudaciones.

**Invariantes**
- Un `Task` pertenece a exactamente un `Workspace` (por `task_list.workspace_id`).  
- `TimeEntry.seconds` = suma de `TimerSession` aprobadas.  
- Un `User` sólo accede a recursos de `workspaces` donde tenga `Membership`.

## 3. Datos
- Todas las tablas multi‑tenant incluyen `workspace_id` + índice compuesto.  
- Timestamps en UTC; front muestra en TZ del usuario.  
- Soft delete en `Task` vía `deleted_at` (índice parcial).

## 4. Seguridad
- Auth: JWT (15m) + Refresh (7d) en `/auth/refresh`.  
- RBAC:
  - `owner/admin`: CRUD de workspace, membresías, listas, tareas.  
  - `member`: CRUD de tareas propias; lectura global.
  - `viewer`: sólo lectura.  
- Validación de entrada (Strong Params / dry‑validation).  
- Rate limiting: 60 req/min usuario + 600 req/min tenant.  
- CORS restringido a orígenes conocidos.

## 5. Observabilidad
- Log JSON: `timestamp, level, trace_id, user_id, workspace_id, route, latency_ms`.  
- Métricas: P95 < 300ms `GET /tasks`, error rate < 1%.  
- Trazas: cada request con `trace_id` propagado a jobs.

## 6. Testing
- **AI‑TDD obligatorio**:
  - Backend (RSpec): casos de éxito/validación/seguridad por endpoint.  
  - Frontend (Jest/RTL): render, interacción, errores y XSS.  
- Contratos: tests consumer‑driven para React con `msw`.

## 7. Endpoints (resumen)
- `POST /auth/signup/login/refresh/logout`  
- `GET/POST /workspaces`  
- `POST /workspaces/:id/memberships` (RBAC)  
- `GET/POST /task_lists`  
- `GET/POST/PATCH /tasks` (filtros: status, assignee, due)  
- `POST /tasks/:id/timer/start|pause|resume|stop`  
- `GET /tasks/:id/time_entries`  
- `GET /reports/time?workspace_id&from&to&user_id?&task_id?`

## 8. Reglas de negocio (extracto)
- Timer: sólo una `TimerSession` activa por usuario en el mismo `workspace`.  
- Stop = consolidar en `TimeEntry` (redondeo configurable: 1, 5, 15 minutos).
- Cierre de mes: `TimeEntry` se bloquea (sólo admin puede reabrir con motivo).

## 9. CI/CD
- Gates: RuboCop/ESLint, RSpec/Jest, cobertura ≥ 85%, Brakeman, Bundler‑Audit, Snyk.  
- Migraciones: expand → migrate → contract.  
- Deploy: blue‑green, health‑checks, migrations previas.

## 10. Prompts (IA)
**Arranque**: “Confirma que entendés y obedecés `ARCHITECTURE.md`. Generá sólo código conforme.”  
**Adversario**: “Actuá como hacker: intenta saltar RBAC, inyectar SQL, romper rate‑limit, exfiltrar PII, manipular timers.”