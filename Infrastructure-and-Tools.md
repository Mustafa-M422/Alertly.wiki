# Infrastructure and Tools

This page documents the engineering tools, frameworks, and infrastructure choices for **Alertly**, along with the rationale and where each tool is used.

---

## Frontend Tools

### React + TypeScript
**Decision Rationale:**
- Component-based UI fits dashboards and data-driven screens
- Type safety improves maintainability and reduces runtime errors
- Strong ecosystem for charts, forms, validation, and routing
- Good integration with modern tooling and testing

**Use Cases:**
- Subscription and bill management screens
- Authentication pages (login/register)
- Analytics dashboard (spending totals, trends, categories)
- Settings and account management UI

---

### Vite
**Decision Rationale:**
- Fast dev server and build performance for small teams
- Simple project setup and strong TypeScript support
- Easy integration with React and modern frontend tooling

**Use Cases:**
- Frontend development environment
- Production builds of the web client

---

### Tailwind CSS (optional but recommended)
**Decision Rationale:**
- Utility-first approach accelerates UI development
- Consistent design system with minimal custom CSS
- Great for responsive layouts and dashboard-style pages

**Use Cases:**
- Responsive layouts (desktop + mobile)
- Consistent styling for buttons, tables, forms, and cards
- Rapid iteration during UI/UX changes

---

## Backend Tools

### Node.js + TypeScript
**Decision Rationale:**
- Strong fit for REST API development and JSON-based services
- Shared TypeScript types across frontend/backend improves consistency
- Large ecosystem for validation, authentication, and logging
- Supports background job patterns for reminders and retry logic

**Use Cases:**
- REST API for subscriptions, bills, payments, reminders
- Business rules: bill generation, status transitions, retry scheduling
- Synthetic Data Engine endpoints and configuration
- Logging and analytics event capture

---

### Express
**Decision Rationale:**
- Lightweight and flexible HTTP server framework
- Simple routing and middleware structure
- Mature ecosystem and widely understood patterns

**Use Cases:**
- API routes: `/auth`, `/subscriptions`, `/bills`, `/reminders`, `/analytics`
- Middleware for auth, validation, error handling, request logging

---

### Prisma ORM
**Decision Rationale:**
- Type-safe database queries and schema management
- Migrations reduce schema drift across environments
- Encourages clean data modeling and maintainable persistence layer

**Use Cases:**
- Database schema definition and migrations
- CRUD operations for core entities (users, subscriptions, bills)
- Complex queries for analytics summaries
- Seeded test data support

---

## Database Technology

### PostgreSQL
**Decision Rationale:**
- Strong relational integrity for billing data and audit trails
- ACID compliance and reliable transaction behavior
- Great support for analytics queries and time-based reporting
- JSONB support useful for event logs and synthetic simulation outputs

**Use Cases:**
- Users, subscriptions, bills, payment attempts, reminders
- Event logs for analytics and debugging
- Synthetic run configurations and deterministic outputs

---

### pgAdmin (local development tool)
**Decision Rationale:**
- Easy GUI for inspecting tables and data during development
- Helpful for debugging migrations and verifying constraints

**Use Cases:**
- View and verify database schema
- Inspect rows for debugging and demos

---

## Security and Authentication

### JWT Authentication (with role-based access)
**Decision Rationale:**
- Stateless authentication works well for REST APIs
- Standard practice for API security
- Supports role-based access control (e.g., admin/viewer)

**Use Cases:**
- Protect API endpoints
- Enforce user-level data isolation
- Authorization rules (who can view/edit what)

---

### Password Hashing (bcrypt)
**Decision Rationale:**
- Industry standard for hashing passwords securely
- Strong protection against offline password attacks

**Use Cases:**
- Securely store user passwords in `users.password_hash`

---

### Input Validation (Zod recommended)
**Decision Rationale:**
- Prevents invalid or malicious input
- Improves API reliability and error reporting
- Works cleanly with TypeScript types

**Use Cases:**
- Validate request bodies and params for all endpoints
- Validate environment variables at startup

---

## Logging and Observability

### Pino (structured JSON logs)
**Decision Rationale:**
- Fast structured logging suitable for Node.js APIs
- Enables consistent log levels and machine-parsable logs
- Supports future analytics pipelines and debugging workflows

**Use Cases:**
- Request logging and error logging
- Business event logs: `subscription_created`, `bill_generated`, `reminder_sent`, `payment_failed`
- Debugging background jobs and retry flows

---

## Testing Tools

### Jest + Supertest
**Decision Rationale:**
- Strong ecosystem for Node.js testing
- Supertest supports API integration testing easily
- Works well with CI environments

**Use Cases:**
- Unit tests for core business logic (billing rules, reminder scheduling)
- Integration tests for API endpoints
- Regression tests to prevent breaking changes

---

## Development Tools

### Version Control: Git + GitHub
**Decision Rationale:**
- Standard tooling for collaboration and traceability
- Integrates with Issues, Projects, Wiki, and Actions

**Use Cases:**
- Branch-based workflow (feature branches → PRs)
- Issues linked to commits and PRs
- Documentation in Wiki and README

---

### Package Management
**Backend:** npm  
**Frontend:** npm

**Decision Rationale:**
- Simplifies onboarding and dependency consistency
- Works cleanly with TypeScript tooling

---

### Code Quality
**Tools:** ESLint, Prettier

**Decision Rationale:**
- Consistent style across the codebase
- Improves readability and reduces code review overhead

**Use Cases:**
- Run locally in development
- Enforced via CI on PRs

---

## Deployment Strategy

### Containerization: Docker + Docker Compose
**Decision Rationale:**
- Consistent dev/test environments across machines
- Simplifies onboarding and grading demos
- Allows multi-service local setup (API + DB + optional pgAdmin)

**Use Cases:**
- Local development and testing environment
- Repeatable demo setup for presentations

---

### CI/CD: GitHub Actions
**Decision Rationale:**
- Automated checks improve reliability and professionalism
- Provides traceable proof of engineering practices for grading

**Use Cases:**
- Run lint and tests on every pull request
- Prevent merges when checks fail

---

### Environment Management
**Decision Rationale:**
- Secrets and configuration should not be committed
- Enables dev/staging/production configurations if needed

**Use Cases:**
- `.env.example` templates for onboarding
- Environment variables for DB connection, JWT secret, etc.
