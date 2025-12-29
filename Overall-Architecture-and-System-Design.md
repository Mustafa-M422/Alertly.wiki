# Overall Architecture and System Design

Alertly follows a layered architecture that clearly separates concerns between presentation, application logic, and data persistence.

## Architecture Layers

### Presentation Layer
- React + TypeScript frontend
- Responsible for user interaction and visualization only
- No business logic embedded in UI components

### Application Layer
- Node.js + Express backend
- Handles request validation, business rules, reminder logic, and analytics
- Exposes a REST API consumed by the frontend

### Data Layer
- PostgreSQL database
- Prisma ORM for schema definition, migrations, and type-safe queries

This layered design improves maintainability, testability, and extensibility.
