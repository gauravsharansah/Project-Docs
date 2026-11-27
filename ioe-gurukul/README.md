**Overview** · [Architecture](ARCHITECTURE.md)

# IOE Gurukul

An online preparation platform for the IOE (Institute of Engineering) B.E./B.Arch entrance examination in Nepal. Students take timed tests that follow the IOE pattern, review detailed results and track their rank. Administrators manage the question bank, tests, students and announcements.

**Live:** [ioegurukul.vercel.app](https://ioegurukul.vercel.app)<br>
**Source:** private

![IOE Gurukul demo: a scroll through the landing page](assets/demo.gif)

## Highlights

- **Server-controlled exams.** Questions arrive without answers, scoring happens on the server, and the server enforces the time limit.
- **No lost attempts.** Answers are autosaved, and an abandoned exam is scored automatically from the last save.
- **Live updates.** Classroom messages, presence and notifications are delivered over Server-Sent Events.
- **Load tested** with Locust against the live deployment ([results](#performance)).
- **Automated delivery.** GitHub Actions runs the tests, deploys the backend and runs the scheduled jobs.

## Features

### For students

| Area | Description |
|---|---|
| Mock test | 100 questions, 140 marks, 120 minutes, in the IOE subject pattern, with 10% negative marking |
| Daily practice | 50 questions, 70 marks, 60 minutes, no negative marking; a new set is prepared every night |
| Weekly test | Scheduled within a time window, with 10% negative marking |
| Chapter practice | Custom tests by chapter with instant feedback |
| Old questions | Previous years' papers with 10% negative marking |
| Results and analytics | Per-question review with solutions, subject and chapter performance, trends, pacing and percentile |
| Rank predictor | Estimates a rank from performance |
| Leaderboards | Overall, per weekly test and per day |
| Classroom | Subject rooms with live messages and presence |
| Notifications | Announcements pushed to every open session |
| Maths rendering | Equations are typeset with KaTeX |

### For administrators

- Question bank with search, duplicate detection and reviewed bulk import
- Management of passages, old question sets, weekly tests and the daily rotation
- A question set generator that exports Word documents with native Word equations
- Student management: registration approval, activation, access control and classroom moderation
- Analytics, chapter reports, contact messages, notifications and a system health page

### Planned

**Guru**, an AI study assistant limited to IOE subjects, is not yet enabled on the live site.

## Screenshots

| Landing page | Exam structure |
|---|---|
| ![Landing page](assets/home.png) | ![Exam structure by subject](assets/exam-structure.png) |
| **Test modes** | **Sign in** |
| ![Available test modes](assets/exam-modes.png) | ![Sign-in page](assets/sign-in.png) |

### Signed-in views

| Student dashboard | Admin panel |
|---|---|
| ![Student dashboard](assets/dashboard-student.png) | ![Admin panel](assets/dashboard-admin.png) |


## Technology

| Layer | Components |
|---|---|
| Frontend | React 18, React Router 7, Vite 5, Tailwind CSS 3, Axios, KaTeX, Chart.js; installable as a PWA |
| Backend | FastAPI, Uvicorn, Motor / PyMongo, Pydantic, JWT, bcrypt |
| Data | MongoDB Atlas; Redis (optional, for running several instances) |
| Hosting | Vercel (frontend), Oracle Cloud VM (API) |
| Quality | pytest, Locust, GitHub Actions |

## Performance

Figures come from a staged Locust run on 1 November 2026 against the live deployment, which used a free-tier Oracle Cloud VM (E2.1.Micro). Simulated students signed in, took exams with autosave, browsed results and used the classroom. The values are for each stage's steady period, excluding the sign-in and sign-out ramps.

| Concurrent students | Median | 95th percentile | Failed requests |
|---:|---:|---:|---:|
| 50 | 73 ms | 220 ms | 0% |
| 150 | 73 ms | 256 ms | 0% |
| 250 | 219 ms | 2.3 s | 0% |
| 400 | 6.1 s | 18.9 s | 0% |
| 500 | 14.4 s | 110 s | 0.31% |

**Reading the results:** the single small instance stayed responsive at 150 students and usable at 250. At 400 and above it was saturated. Sign-in bursts were slower than the steady period; at 250 students the 95th percentile during sign-in was 12.3 s.

## My contribution

I designed and built the whole project: frontend, backend, data model, tests, load testing and deployment.
