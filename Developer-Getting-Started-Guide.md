Alertly is fully containerized to ensure consistent development and testing environments.

## Prerequisites
- Git
- Docker
- Docker Compose

## Setup Steps
1. Clone the repository
2. Create environment files based on `.env.example`
3. Build and run the application using Docker Compose

```bash
docker compose up --build

Services

Backend API: http://localhost:4000

PostgreSQL Database: localhost:5432