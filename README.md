# Broker Submission Tracker: Full-Stack Case Study

> A read-only web workspace where operations staff filter insurance-style broker submissions, inspect their details and export results to CSV.

**Period:** Aug 2019 – Nov 2021 · **Role:** Full Stack Engineer · **Team:** Product engineering team

## Overview

Operations teams that handle broker submissions need a fast way to find a specific submission among many. They filter by status, broker, company, date range, and whether a submission has documents or notes. The system is a single-page web application backed by a REST API. It gives operators a searchable, paginated list, a detail view for each submission, and a CSV export of everything that matches the current filters.

The work was delivered as a take-home style engagement. It centred on a full-stack submission workspace, with a second API-focused scaffold that was specified but not built out.

## My contribution

- Built the filterable list and detail API with query optimizations that avoid N+1 queries
- Implemented secure session handling with in-memory access tokens and rotated httpOnly refresh tokens
- Built the frontend with URL-driven list state and CSV export, plus backend tests and Docker Compose setup

## Architecture

The system is a client-server application. A React single-page frontend talks to a Django REST API over bearer-token authenticated calls. The API reads from a relational database and publishes an OpenAPI description of its endpoints. Authentication uses a short-lived access token held in memory, plus a refresh token that lives in an httpOnly cookie.

```mermaid
flowchart LR
    n_user(["Operations user"])
    subgraph sg1["Client"]
        n_frontend["React single-page frontend"]
    end
    subgraph sg2["Backend"]
        n_api["REST API service"]
        n_auth["Token auth with refresh cookie"]
        n_docs["Interactive API docs"]
    end
    subgraph sg3["Data"]
        n_db[("Relational database")]
    end
    n_user -->|browse and filter submissions| n_frontend
    n_frontend -->|login and token refresh| n_auth
    n_frontend -->|bearer-token REST calls| n_api
    n_api -->|optimised ORM queries| n_db
    n_api -->|OpenAPI schema| n_docs
```

### How it works

1. An operator signs in. The frontend keeps the access token in memory, and the server sets a rotating refresh cookie.
2. The list screen stores its filters and page number in the URL. Changes trigger a data fetch through a caching data layer.
3. The API applies the filters, annotates each row with counts and a latest-note preview, and returns a paginated, camelCase response.
4. Opening a submission loads a detail endpoint that returns contacts, documents and notes together.
5. Export requests every row that matches the current filters and downloads it as CSV.
6. On logout, the refresh token is blacklisted.

## Key capabilities

**Browsing and filtering**
- Paginated list, newest first.
- Filters for status, broker, company text search, created-date range, has-documents and has-notes.
- Filters and page live in the URL, so views can be shared and survive reloads.
- Debounced company search.
- Responsive layout with a table and cards, plus loading, empty and error states.

**Detail view**
- Summary, status, priority, people, contacts, documents and notes.
- Handling for empty sections, retries and not-found submissions.

**Export**
- CSV export of all rows matching the active filters.

**Authentication**
- Token-based login with refresh-cookie rotation and blacklisting on logout.

**Developer experience**
- Deterministic seed data with a rebuild option.
- Interactive API documentation.
- Containerised local environment.

## Engineering highlights

- **Query efficiency:** joins, prefetching and annotations are used to avoid N+1 queries on list and detail endpoints.
- **Contract consistency:** camelCase conversion keeps API responses, query parameters and the generated schema aligned.
- **Schema-first documentation:** the OpenAPI schema is generated from the code and served through interactive docs.
- **Secure session design:** the access token stays in memory, the refresh token is httpOnly, and rotation and blacklisting are applied.
- **URL as state:** list state is kept in the URL, with server state managed by a caching data-fetching layer.
- **Testing:** backend tests cover filters, response shapes, 404s, the broker list and the schema.
- **Reproducible environments:** Docker Compose runs the database, API (migrating and seeding on start) and frontend.
- **Code quality tooling:** linting and formatting are configured for the frontend.

## Tech stack

| Layer | Technology |
|---|---|
| Languages | Python, TypeScript |
| Backend | Django 5, Django REST Framework, django-filter |
| Auth | SimpleJWT with httpOnly refresh cookie |
| API docs | drf-spectacular (Swagger UI, ReDoc) |
| Database | PostgreSQL 16, SQLite for local runs |
| Frontend | Next.js 16, React 19, Material UI |
| Data fetching | TanStack React Query, Axios |
| Infrastructure | Docker Compose |
| Tooling | ESLint, Prettier |

## About this repository

The source code for this project is proprietary and is not included; this repository contains only the case study.
