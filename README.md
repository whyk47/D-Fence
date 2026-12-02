# D-Fence

**A web platform that ranks dengue and pest risk in Singapore and turns it into verified, crew-ready dispatch routes.**

![Node.js 20 or later](https://img.shields.io/badge/Node.js-%3E%3D20-339933?logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![React 18](https://img.shields.io/badge/React-18-20232A?logo=react&logoColor=61DAFB)
![PostGIS](https://img.shields.io/badge/PostgreSQL-PostGIS-4169E1?logo=postgresql&logoColor=white)

![Operations map with crew dispatch routes across Singapore, each route in its own colour](docs/coursework/presentation-w13/assets/v2/manager-routes-map.png)

| Resident: pest risk map | Operations: dispatch planning |
| --- | --- |
| ![Resident map showing pest risk areas in Singapore](docs/coursework/presentation-w13/assets/v2/resident-map.png) | ![Dispatch planning screen](docs/coursework/presentation-w13/assets/app-dispatch.png) |

The screenshots come from the course presentation material.

## Contents

- [The problem](#the-problem)
- [Key features](#key-features)
- [How it works](#how-it-works)
- [Scoring and route planning](#scoring-and-route-planning)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Run locally](#run-locally)
- [Configuration](#configuration)
- [Testing](#testing)
- [Project structure](#project-structure)
- [Deployment](#deployment)
- [Engineering practices](#engineering-practices)
- [Documentation](#documentation)
- [Team and credits](#team-and-credits)
- [Licence](#licence)

## The problem

An operations team has more possible sites than its crews can visit. The evidence is also spread out:
official dengue clusters, rainfall, weather forecasts, wildlife sightings and reports from residents.

D-Fence brings this evidence together. It scores each subject, shows the reasons for the score, and
plans work that a crew can reach with the staff, vehicles and time that it has.

## Key features

The application has three roles: Resident, Operations Manager and Cleaning Crew.

**Residents**

- See risk areas on a map and save locations such as home or work.
- Report a site with a photograph. An optional Gemini vision step suggests a detection. Manual
  reporting works without it.
- Follow their reports and set alerts. Telegram delivery is optional.

**Operations managers**

- Review and moderate reports, including possible duplicates that are close to each other.
- See an explainable priority score. The [default weights](config/scoring.default.json) cover case
  size, case growth, time since the last treatment, rainfall, verified reports and premises mix.
- Plan dispatch routes for one to seven days, edit assignments, and manage staff and vehicles.
- Create work orders and authority referrals, and read analytics and audit records.

**Cleaning crews**

- See assigned jobs and record completion evidence.

**Platform**

- Ingests public data: dengue clusters, rainfall, forecasts, the vector control operator registry,
  Gravitrap high-Aedes areas and iNaturalist observations. The application stores the Gravitrap
  areas but does not use them in a score.
- Holds [pest profiles](config/pests.default.json) for mosquitoes and other pests, each with its own
  handling rules.
- Installs as a progressive web app.

The route planner uses **priority-first greedy insertion with bounded local search**. It checks staff
capability, vehicle load, road and walking access, and a four-hour route limit. It does not prove that
a plan is the shortest one, and it can leave a task unassigned.
[Read how the planner works](docs/design/ROUTING-ALGORITHM-STE100.md).

## How it works

D-Fence follows one report from a resident to a verified field outcome:
observe, prioritise, plan, execute, verify. Evidence and accountability connect every stage.

| Role | Does |
| --- | --- |
| Resident | Reports and follows a site: local map, saved places, photographs, alerts. |
| Operations manager | Reviews evidence, reads priorities, manages staff and vehicles, dispatches and verifies. |
| Cleaning crew | Takes assigned jobs and records progress, completion photographs and notes. |

The server checks each role's permissions, in addition to the route guards in the browser.

**Data flow.** Two kinds of evidence feed one operational loop.

- *Public feeds:* gateway, ingestion, database, then scoring history.
- *Resident reports:* form and photograph, validation, triage, then manager review or automatic
  verification where policy permits. Photograph recognition helps with entry. It is not proof.
- *Operations:* eligible task, plan, assignment, crew evidence, then verification. Later cycles use
  the updated records. A completed job does not cause an instant fixed score drop.

**Priority score.** `Priority = 100 × severity × urgency`. Urgency combines normalised drivers, such
as case counts and rainfall, with weights and evidence tiers. The application shows each
contribution and discloses missing inputs. A critical rule can raise the tier while the numeric score
stays unchanged. Mosquito reports use the seven-driver dengue model. [Scoring and route planning](#scoring-and-route-planning) gives the full method.

**Work order lifecycle.** A transition table defines the allowed moves, the actors and the evidence
that each move needs. *Completed* means the crew submitted evidence. *Verified* means a manager
accepted it.

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Assigned: manager assigns
    Assigned --> Accepted: assigned crew
    Accepted --> InProgress: assigned crew
    InProgress --> Completed: photographs and notes
    Completed --> Verified: manager reviews
    Completed --> Rejected: manager rejects with a reason
    Rejected --> InProgress: assigned crew resumes
    Verified --> [*]
```

Verified and Cancelled are final states. A manager can also cancel an order before it is verified. This is a table-driven state machine, not a set of State
classes. The code is in `src/control/WorkOrderTransitionTable.ts`.

## Scoring and route planning

Two algorithms turn raw evidence into crew work. The scorer decides *what matters most*. The planner
decides *who goes where, and in what order*. The code is in `src/control/`.

### Priority scoring

```text
Priority = 100 x severity x urgency          (0 to 100, one decimal place)
```

1. **Pick the drivers.** Each pest has an evidence tier that sets which drivers count and their
   weights. Weights in a tier sum to 1.0. They live in `config/`, not in code.

   | Tier | Used for | Drivers and weights |
   | --- | --- | --- |
   | A | Mosquito (government dengue cluster feed) | case size 0.30, case growth 0.20, days since treatment 0.15, 72 h rainfall 0.12, verified open reports 0.10, 24 h rainfall 0.08, premises mix 0.05 |
   | B | Pests with some external observation data | verified open reports 0.30, report velocity 0.20, external observation density 0.20, days since treatment 0.15, corroboration density 0.10, response capacity deficit 0.05 |
   | C | Pests with reports only (for example rats, macaques) | verified open reports 0.35, report velocity 0.25, days since treatment 0.20, corroboration density 0.15, response capacity deficit 0.05 |

2. **Normalise each driver to 0 to 1.** A fixed reference ceiling keeps a score comparable from one
   day to the next. A ceiling taken from today's largest cluster would not.

   | Driver | Method |
   | --- | --- |
   | Case size, case growth | Log scale, `log(1 + x) / log(1 + ceiling)`, ceilings 300 and 40. One large cluster does not flatten the rest. A shrinking cluster counts as zero growth. |
   | Rainfall, report count | Linear up to a cap: 50 mm (24 h), 120 mm (72 h), 5 reports. |
   | Days since treatment | Rises with time and saturates at 60 days. A never-treated site scores 1.0. |
   | Premises mix | Used as given. |

3. **Combine into urgency.** Urgency is the weighted mean of the available drivers. A missing or
   stale input is left out and the remaining weights are rescaled to 1.0. It is never read as zero,
   so a failed rainfall feed cannot make a wet area look dry. The score is flagged *degraded* and
   names the missing drivers.
4. **Apply severity.** Each pest profile has a multiplier, scaled so the most severe pest is 1.0
   (mosquito 1.0, macaque 0.92). One queue then ranks all pests together.
5. **Assign a tier.** High from 70.0, Medium from 40.0, Low below. A score exactly on a threshold
   takes the higher tier.
6. **Check the critical rules.** Rules in configuration, such as wildlife reported indoors or an
   injury, apply to *verified* reports only. A match raises the tier to Critical and leaves the
   number unchanged. A single snake report stays a low score and still reaches the top of the
   queue, and the row shows which rule fired.
7. **Rank.** Critical first, then score (high to low), then severity, then verified open reports,
   then locality name. The last key makes the order total, so equal rows do not reshuffle between
   refreshes.

The application stores each driver's raw value, normalised value, weight and contribution, so any
score can be explained later. The weights are a team proposal, not fitted values.

### Route planning

The planner assigns scored jobs to crews and orders each crew's stops. It is a greedy,
priority-first insertion heuristic with a bounded improvement pass. It is not a global optimum,
and the code says so.

**Inputs.** Jobs with a priority tier, task type, required capability, crew size and effort
estimate. Crew pools with a depot, capabilities, headcount, availability and an optional on-call
lag. A vehicle fleet with seats, payload, cargo volume and cargo dimensions.

**Constraints.**

- Priority is a hard rule, not a travel penalty. A route never visits a lower tier before a
  higher one.
- A crew must have the capability and enough free staff, and stay within its stop limit.
- Effort, travel and on-call lag together must fit a four-hour shift.
- A vehicle from the same depot must seat the crew. The route's packing list must fit its payload,
  volume and cargo dimensions.
- Every route must be verified on the road network before the planner accepts it.

**Steps.**

1. **Order the jobs.** Sort by tier (Critical, High, Medium, Low). Within a tier, take the job with
   the fewest capable crews first, then the smaller effort times crew size, then the higher score.
2. **Generate candidates.** For one job, try every insertion position in every capable crew's
   existing route, and also a new route for each capable pool. Reject any candidate that breaks a
   constraint above.
3. **Shortlist by estimated travel.** Rank candidates by the added straight-line travel time at
   about 35 km/h, with a three-minute minimum per leg. This is a cheap filter only.
4. **Verify by road.** Check the best few candidates with OneMap road routing. Compare the first
   two that verify and fit. Keep the one with the smaller added road time. A route with no verified
   road path is never accepted. Its job is marked road-unverified and retried later. Road legs are
   cached because OneMap carries no live traffic.
5. **Repeat.** After each assignment, restart from the highest pending tier. A shorter route can
   free capacity for a job that failed earlier.
6. **Improve.** Run a bounded local search. Reverse a stop sequence within one tier of a route. Swap
   or relocate jobs between routes of the same tier. Accept a move only if both routes stay
   feasible and total road time falls.
7. **Build the output.** Each route gets its stop order, cumulative times, packing list, vehicle,
   load percentages, share of the four-hour cap used, and a colour for the map.

Effort and crew size use provisional planning defaults by task or pest, for example fogging at 45
minutes with three staff, and wild boar at 75 minutes with four. They are not an operational
staffing standard.

**Code:** `PriorityScoringEngine.ts`, `scoring/`, `normalisation/` and `PriorityRanking.ts` for
scoring. `RouteOptimizationService.ts`, `DispatchPlanService.ts` and `routing/` for planning.

## Architecture

The server follows Boundary-Control-Entity (BCE). Interfaces in `src/ports` separate much of the
control layer from storage and external services. Each store has a PostgreSQL or an in-memory
implementation. `src/server.ts` is the composition root that connects them.

```mermaid
flowchart LR
    SPA["React PWA<br/>client/"]

    subgraph server["Node.js server: src/server.ts wires the parts"]
        HTTP["Boundary: HTTP routes<br/>src/boundary/http"]
        CONTROL["Control: scoring, routing,<br/>ingestion, reports, dispatch<br/>src/control"]
        ENTITY["Entity: domain model<br/>src/entity"]
        PORTS["Ports: interfaces<br/>src/ports"]
        GATEWAYS["Boundary: gateways<br/>src/boundary/gateways"]
        PG["PostgreSQL repositories<br/>src/persistence"]
        MEM["In-memory stores<br/>src/persistence"]
    end

    DB[("PostgreSQL + PostGIS<br/>on Supabase")]
    EXT["data.gov.sg and NEA feeds, OneMap,<br/>iNaturalist, Gemini, Telegram,<br/>Supabase Storage"]

    SPA -->|"JSON over HTTP"| HTTP
    HTTP --> CONTROL
    CONTROL --> ENTITY
    CONTROL --> PORTS
    CONTROL -->|"some direct imports"| GATEWAYS
    PG -.->|implements| PORTS
    MEM -.->|implements| PORTS
    GATEWAYS -.->|implements| PORTS
    PG --> DB
    GATEWAYS --> EXT
```

The separation is not complete. Some classes in `src/control`, mainly in routing, vision and
ingestion, import gateway classes or types directly.

Ingestion and scoring run on timers inside the web server process. `src/scheduler.ts` is an
unfinished stub for a separate scheduler process.

Patterns in the code include Strategy (score normalisation, routing and vision), Factory, a shared
base class for ingestion jobs, transition tables for report and work order states, and an observer
for domain events. See [design patterns](docs/design/DESIGN-PATTERNS.md).

## Tech stack

| Area | Tools |
| --- | --- |
| Language | TypeScript |
| Client | React 18, Leaflet with the OneMap basemap, Tailwind CSS 4, esbuild, PWA service worker |
| Server | Node.js, Express 4 |
| Data | PostgreSQL with PostGIS (hosted on Supabase), `pg`, SQL migrations, Supabase Storage for photographs |
| Authentication | The application's own provider with salted scrypt password hashes and server sessions |
| Services | data.gov.sg, OneMap, iNaturalist, optional Gemini vision, optional Telegram |
| Testing | Vitest, Testing Library, jsdom, Playwright with axe-core |
| Delivery | GitHub Actions |

## Run locally

You need Node.js 20 or later. CI uses Node.js 24.

```bash
git clone https://github.com/whyk47/D-Fence.git
cd D-Fence
npm ci
npm run typecheck
npm run build
npm start
```

Open <http://localhost:3000>. To set another port, set the `PORT` environment variable.

You do not need credentials to build. Without `DATABASE_URL`, the server keeps data in memory and
loses it on restart. The server still requests public data feeds, so it needs network access.
Features that need OneMap, Gemini, Telegram or Supabase Storage need their credentials.

The server creates a first manager account, `manager@d-fence.local`. Set
`DFENCE_SEED_MANAGER_PASSWORD` to choose its password. If you do not, the server uses a development
default from [`src/server.ts`](src/server.ts) and prints it at start-up. Never expose a server that
uses the default. The server creates a resident account only if you set
`DFENCE_SEED_RESIDENT_PASSWORD`. A manager creates crew accounts in the application. The local
authentication provider does not send email.

For development, `npm run serve` builds the client and runs the server from source.
`npm run dev:server` restarts the server when a file changes.

The install, type check and build commands were run on Windows with Node.js 24. The start commands
were not run while this README was prepared.

## Configuration

Copy [`src/.env.example`](src/.env.example) to `src/.env`. Git ignores `src/.env`. A process
environment variable overrides the same name in the file. All values below are optional for a build.

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string. Empty means in-memory storage. |
| `SUPABASE_URL` | Supabase project URL, for photograph storage. |
| `SUPABASE_SERVICE_KEY` | Server-side storage key. Never send it to the browser. |
| `SUPABASE_ANON_KEY` | Used by the Supabase check tool. The running server does not use it. |
| `ONE_MAP_TOKEN` | OneMap access token. |
| `ONE_MAP_EMAIL`, `ONE_MAP_PASSWORD` | OneMap account, so that the server can refresh the token. |
| `TELEGRAM_BOT_TOKEN` | Enables Telegram alerts. Without it, the server only records alerts. |
| `TELEGRAM_CHAT_ID` | Used only by the live Telegram check tool. |
| `DFENCE_VISION_PROVIDER` | `gemini-developer` (default) or `vertex-express`. |
| `DFENCE_VISION_API_KEY` | Enables photograph detection. Without it, a mock strategy is used. |
| `DFENCE_VISION_MODEL` | Model name. Choose one that your provider account supports. |
| `DFENCE_SEED_MANAGER_EMAIL`, `DFENCE_SEED_MANAGER_PASSWORD` | First manager account. |
| `DFENCE_SEED_RESIDENT_EMAIL`, `DFENCE_SEED_RESIDENT_PASSWORD` | Optional resident account. |

The server reads these variables from the process environment only, not from `src/.env`:

| Variable | Purpose |
| --- | --- |
| `PORT` | HTTP port. Default: 3000. |
| `DFENCE_REQUIRE_HTTPS` | Set to `true` on a host that uses HTTPS. |
| `DFENCE_REPORT_CLUSTER_DISTANCE_METRES` | Distance limit to group possible duplicate reports. Default: 100. |
| `DFENCE_TEST_LIVE_DB` | Set to `true` to run the database tests. Use a disposable database only. |
| `DFENCE_DEV_PRINCIPAL` | Development fallback in the route handler. Leave it unset. |

Scoring weights, thresholds, ingestion intervals and data sources are in
[`config/`](config/).

To use a database, set `DATABASE_URL` and run `npx tsx src/tools/migrate.ts`. The connection uses TLS
with the Supabase certificate authority in `src/certs`. Another PostgreSQL host needs a matching
certificate setup.

## Testing

| Command | What it does |
| --- | --- |
| `npm run typecheck` | Checks TypeScript types. |
| `npm test` | Runs the Vitest unit, component and in-memory tests in `tests/`. |
| `npm run ui:check` | Runs the Playwright and axe-core screen sweep in `tests-ui/`. It uses Microsoft Edge. |
| `npm run uat` | Runs the acceptance script against a running server. |

Database tests are skipped unless `DFENCE_TEST_LIVE_DB` is `true`. They write and replace data, so
never point them at a database that you want to keep. CI runs them against a temporary PostGIS
service.

On Windows, a checkout with CRLF line endings makes the client bundle larger. This can affect the
client transfer-time test in `tests/performance-client.test.tsx`.

## Project structure

```text
client/          React single-page application and PWA assets
config/          Default scoring and pest configuration
docs/            Requirements, design, operations, reviews and coursework
src/
  boundary/      HTTP routes and external service gateways
  control/       Use-case logic: scoring, routing, ingestion, reports, dispatch
  entity/        Domain model
  ports/         Interfaces for storage and external services
  persistence/   PostgreSQL repositories, in-memory stores, migrations
  config/        Configuration loader
  presentation/  Shared display helpers
  tools/         Operational, check and demonstration scripts
  server.ts      Composition root
tests/           Vitest tests
tests-ui/        Playwright screen sweep
tools/           Build, release and CI scripts
```

## Deployment

The project deployed one checked ZIP package to Azure App Service, with a Supabase database. The
Azure resources are deprovisioned, so **there is no live site**. The
[deployment record](docs/operations/DEPLOY.md) and [CI/CD notes](docs/operations/CI-CD.md) describe
the former setup.

## Engineering practices

The [GitHub Actions workflow](.github/workflows/deploy.yml) has these stages:

1. **Workflow lint** with a version of actionlint that is pinned and checked by SHA-256.
2. **Migration guard.** CI fails if a change edits, renames or deletes a released SQL migration.
3. **Migrations and SQL tests** on a temporary PostGIS service with TLS.
4. **Test and package.** It rejects tracked environment files, installs from the lock file, checks
   types, builds, tests, packages the release and smoke-tests the package.
5. **Deploy** from `main` only. It applies additive migrations before the new code and contract
   migrations after the health and file-hash checks. It has a rollback input.

Third-party actions are pinned by commit SHA, and the default workflow permission is read-only.

This README has no CI status badge. The deploy stage needs Azure secrets that are not configured, so
a run on `main` can fail at that stage even when the check stages pass.

**Traceability.** Many source and test files name the requirement numbers that they implement. See
the [requirements](docs/requirements/REQUIREMENTS.md).

## Documentation

| Folder | Contents |
| --- | --- |
| [docs/requirements](docs/requirements/) | [Requirements](docs/requirements/REQUIREMENTS.md), [epics and stories](docs/requirements/EPICS-STORIES.md), [backlog](docs/requirements/BACKLOG.md) |
| [docs/design](docs/design/) | [Design patterns](docs/design/DESIGN-PATTERNS.md), [scoring](docs/design/SCORING-SPEC.md), [pest priority model](docs/design/PEST-PRIORITY-MODEL.md), [pest scope](docs/design/PEST-SCOPE-EXPANSION.md), [routing](docs/design/ROUTING-ALGORITHM-STE100.md) |
| [docs/operations](docs/operations/) | [CI/CD](docs/operations/CI-CD.md), [deployment](docs/operations/DEPLOY.md), [dispatch demonstration flows](docs/operations/demo-dispatch-flows.md) |
| [docs/reviews](docs/reviews/) | [Project review, 5 September 2026](docs/reviews/REVIEW-2026-09-05.md) |
| [docs/coursework](docs/coursework/) | Course submissions for labs 1 to 5, and presentation material |
| [client/DESIGN.md](client/DESIGN.md) | Interface design notes |

These documents are records from different stages of the course. Some figures, paths and status
statements in them are out of date, including references to a live site. Where they disagree with the
code or this README, check the code.

## Team and credits

D-Fence is a **team course project** for SC2006 Software Engineering. This README does not assign
individual roles. The Git history alone does not show how the team divided its work.

See [CONTRIBUTING.md](CONTRIBUTING.md) to propose a change.

Data and services come from their providers, including data.gov.sg and NEA, OneMap and iNaturalist.
Their terms and attribution rules apply.

## Licence

This repository has no licence file. The team members keep their copyright, and no permission to
reuse, change or distribute the work is granted. Third-party packages, data and images keep their own
terms.
