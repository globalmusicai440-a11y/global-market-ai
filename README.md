# Global Market AI

**Un equipo inteligente trabajando por ti.** A multi-tenant SaaS workspace for businesses to manage customer relationships, marketing work, tasks and AI-assisted commercial operations.

## Included functional modules
- Multilingual responsive application (English, Spanish, Portuguese, French, German, Italian and Chinese language selector; core workspace dictionaries currently fully authored in English/Spanish/Portuguese, with other languages falling back to English).
- Account registration/login, password hashing, signed HTTP-only sessions.
- Isolated business workspaces and tenant-scoped data access.
- CRM: create, list, search, update status and delete contacts.
- Campaign manager: create, list, schedule/status changes and delete campaigns.
- Task manager: create, list, status changes and delete tasks.
- AI business assistant with persistent conversations, tenant business context and OpenAI-compatible API.
- Business profile settings, activity log, dashboard metrics and platform admin metrics.
- Subscription record/Free tier and protected scheduled-campaign activation endpoint.
- PostgreSQL schema auto-initialized by the application on first database query.

## External services and honest activation boundaries
The core workspace, CRM, campaigns, tasks and dashboard run on the configured PostgreSQL database. Live AI requires `AI_API_KEY` (and optionally `AI_BASE_URL`, `AI_MODEL`). Campaign creation and scheduling are functional, but outbound email/WhatsApp/social publishing are not falsely represented as connected: they require approved provider credentials and channel authorization. Paid subscription collection requires a billing provider integration and product/price IDs; the application does not charge customers in this release. `ADMIN_EMAILS` controls platform admin access. `CRON_SECRET` protects `/api/automation`.

## Local setup
1. Use Node.js 20.9+ (Node 22 recommended) and PostgreSQL 14+.
2. Copy `.env.example` to `.env.local`, set `DATABASE_URL` and a random `AUTH_SECRET` (32+ chars).
3. Optional: set `AI_API_KEY` to enable live AI.
4. `npm install`, then `npm run dev`.
5. Open `http://localhost:3000`. Schema is initialized automatically on first DB request.

## Render deployment
Create a PostgreSQL database and a Node Web Service. Add `DATABASE_URL`, `AUTH_SECRET`, `AI_API_KEY`, `AI_BASE_URL`, `AI_MODEL`, `ADMIN_EMAILS`, and `CRON_SECRET`. Build: `npm install && npm run build`; Start: `npm run start`; health check: `/api/health`. The included `render.yaml` is a service blueprint; review instance pricing before deployment.

## Security
Passwords are bcrypt-hashed; sessions are HTTP-only and SameSite=Lax. All business data endpoints resolve the authenticated tenant server-side. Never commit secrets. Before public launch, complete independent security testing, rate limiting/WAF, email verification, password recovery, staff invitation flow, audit/retention policy, Stripe webhook verification, provider OAuth and data protection/legal review.
