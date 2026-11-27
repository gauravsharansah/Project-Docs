[Overview](README.md) · **Architecture**

# IOE Gurukul: Architecture

## System overview

```mermaid
flowchart LR
    U["Students and admins<br/>React PWA"]
    V["Vercel<br/>static frontend and /api rewrite"]
    A["FastAPI application<br/>Oracle Cloud VM"]
    M[("MongoDB Atlas")]
    R[("Redis, optional")]
    S["SMTP<br/>one-time codes and approval mail"]
    G["GitHub Actions<br/>scheduled jobs"]
    O["Google sign-in"]

    U --> V
    V -->|REST| A
    A -.->|Server-Sent Events| U
    U --> O
    A --> M
    A -.-> R
    A --> S
    G -->|secret-protected HTTPS| A
```

## Design decisions

| Decision | Reason |
|---|---|
| Stateless API instances | Sessions, tokens and rate limits live in MongoDB, so any instance can serve any request |
| No in-process timers | Scheduled work is triggered over HTTP and is idempotent, so it stays safe with any number of instances |
| Optional Redis | Without it the app runs as one instance; with it, live events and presence are shared. If Redis fails, delivery narrows to the local instance and the app keeps serving |
| Separate admin chunks | Students do not download the admin pages |
| Concurrent database reads | Mock test generation fetches its question pools in parallel with `asyncio.gather`, then selects questions in memory |

## Key flows

### Taking an exam

```mermaid
sequenceDiagram
    participant S as Student browser
    participant A as API
    participant D as MongoDB
    participant C as Scheduler

    S->>A: Start test
    A->>D: Select questions and create exam session
    A-->>S: Questions without answers or solutions
    loop After answer changes and every 30 seconds
        S->>A: Autosave
        A->>D: Store answers if within the time limit
    end
    alt Student submits
        S->>A: Submit
        A->>D: Score on the server and store result
        A-->>S: Result
    else Tab closed or device lost
        C->>A: Finalize abandoned sessions
        A->>D: Score from the last autosave
    end
```

- A save or submission that arrives more than 120 seconds after the deadline cannot change the answers.
- Late and automatically closed exams are marked as such in the stored result.

### Sign-in and sessions

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as API
    B->>A: Google sign-in, or email and password
    A-->>B: Short-lived access token and HttpOnly refresh cookie
    B->>A: API request with access token
    A-->>B: 401 when the token has expired
    B->>A: Refresh, with CSRF header
    A-->>B: New access token
    Note over B,A: Signing in on another device ends the earlier session
```

Accounts are created through Google sign-in, with optional administrator approval. Password sign-in becomes available once the user sets a password through an emailed one-time code.

### Scheduled jobs

| Job | Schedule | Purpose |
|---|---|---|
| Finalize sessions | Every 30 minutes | Scores abandoned exams |
| Prepare daily set | Nightly, with a second attempt in the morning | Builds the daily practice sets in advance |

## Source layout

```text
ioe-gurukul/
├── backend/
│   ├── main.py              Application, middleware and routers
│   ├── config.py            Environment settings and exam patterns
│   ├── database.py          MongoDB connection and indexes
│   ├── routes/              API routers: auth, tests, results, leaderboard, classroom, admin
│   ├── utils/               Auth, realtime bus, caching, email, test generation
│   ├── models/              Request and response models
│   └── test_suite.py        Integration tests
├── frontend/
│   ├── src/
│   │   ├── pages/           Public, student and admin pages
│   │   ├── components/      Layout and exam components
│   │   ├── contexts/        Authentication, exam, theme, notifications
│   │   └── utils/           API client with token refresh
│   └── public/              PWA manifest, service worker, icons
├── loadtest/                Locust scenarios, test-user seeding, run records
└── .github/workflows/       CI with deployment, and the scheduler
```

## Data model

Main MongoDB collections: users, questions, passages, exam sessions, results, weekly tests, old question sets and one-time passcodes. Compound indexes support the leaderboard, result history and session finalization queries.

## Security

- Access tokens expire after 15 minutes; refresh tokens are kept in an `HttpOnly`, `Secure` cookie with idle and absolute expiry
- CSRF header required for refresh and logout
- bcrypt password hashing with limited concurrency, so sign-in bursts do not stall other traffic
- Rate limits stored in MongoDB, so they apply across instances and survive restarts
- One active session per account, with revocation pushed to open sessions
- Per-route request size limits and strict validation of exam payloads
- Server-side checks on all admin routes; API documentation is disabled by default
- Content-Security-Policy and other security headers on the frontend

## Testing and delivery

```mermaid
flowchart LR
    P["Push or pull request"] --> T["Backend tests<br/>pytest"]
    P --> F["Frontend production build"]
    T -->|"main branch, backend changed"| D["Deploy API over SSH<br/>to Oracle Cloud"]
```

- The integration tests start the real application with in-memory replacements for MongoDB and Redis. They cover sign-in, sessions, live events across simulated instances, scoring, the time limit, rankings, abuse limits and security headers.
- Dependency vulnerability checks run in CI without blocking the build.
- The deployment key is restricted to running the deployment script.
