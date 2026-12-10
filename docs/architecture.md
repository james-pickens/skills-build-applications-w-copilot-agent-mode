# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

Record your plan here before editing code.

- Presentation tier decision: Add a shared API client in `octofit-tracker/frontend/src` that calls relative `/api` paths. Each route renders loading, empty, success, and error states, with errors shown in a `role="alert"` element.
- Logic tier decision: Keep validation and business rules in Express routes/services in `octofit-tracker/backend/src`. Invalid input returns a deliberate 4xx (400 for bad input, 404 for unknown users), never a 500 or 501.
- Data tier decision: Add required fields, references, and validation to the Mongoose User, Team, Activity, and Workout models first, and keep the seed script idempotent and consistent with them.
- Activity tracking approach: `GET /api/activities` lists records. `POST /api/activities` validates that `userId` and `teamId` are well-formed IDs for an existing user and team, then stores `user`, `team`, `type`, and `minutes` with computed `points` and `occurredAt`.
- Team management approach: `GET /api/teams` lists teams with members. `POST /api/teams` requires a name (400 without one) and keeps the submitted `name`, `mascot`, and `members`.
- Leaderboard approach: `GET /api/leaderboard` sums activity points per team, sorts highest first, and returns `teamName`, `totalPoints`, and a 1-based `rank`.
- Workout suggestions approach: `GET /api/workouts/suggestions/:userEmail` looks up the user by email (404 if not found) and returns suggestions whose first entry's `focus` matches the user's goal or recent activity, with a `reason`.

## Test plan

Record the commands you run and what each failure means.

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend` — baseline 4 of 5 failed. The models lack required-field validation for users, teams, activities, and workouts. The seed test passes.
- API command: `npm run test:api --prefix octofit-tracker/backend` — baseline 4 of 4 failed. Activity and team routes return 501 instead of 400, the leaderboard returns an empty list, and workout suggestions return the wrong recommendation.
- Frontend command: `npm test --prefix octofit-tracker/frontend` — baseline 15 of 15 failed. All four routes show "Implementation pending" with no API data, empty state, or accessible error alert.
- Backend build command: `npm run build --prefix octofit-tracker/backend` — run after the backend tests pass, to confirm the TypeScript compiles.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend` — run after the frontend tests pass, to confirm the production build succeeds.