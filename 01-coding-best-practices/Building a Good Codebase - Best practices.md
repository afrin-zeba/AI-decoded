# Building a Good Codebase - Best practices&#32;

## Why codebase structure matters

**A good codebase lets anyone find, change and test one thing without breaking another.**&#32;

Structure decides how fast you can add features six months from now, how easily a new teammate (or an AI agent) understands the code, and how safely you can change it.

Every decision in this guide serves four goals:

| Goal | What it means | What breaks without it |
| --- | --- | --- |
| Findable | You can guess where code lives from its name | Time lost searching; duplicated code |
| Changeable | One feature changes without touching others | Small fixes cause bugs elsewhere |
| Testable | Logic can be tested without a browser, server or real database | Slow, flaky tests, or no tests |
| Scalable | The team (and AI tools) share one plan of what to build | Rework, mismatched frontend and backend |

---

## Step 1: Lay the foundation

| Piece | What to set up | Why |
| --- | --- | --- |
| Git + `.gitignore` | Repo + ignore `node_modules/`, `dist/`, `.env` | History, and no secrets or build junk in commits |
| README | What the app is, how to install, run and test it | Anyone can start in 5 minutes |
| Language + types | Add types to your code: TypeScript for JavaScript, type hints for Python | Many bugs are caught before code runs |
| Lint + format | Tools that check and auto-format code (ESLint + Prettier for JavaScript, Ruff for Python), set to run automatically every time you commit | Code looks the same no matter who wrote it |
| Config | `.env.example` committed, real `.env` ignored, values read and validated in one `config/` module | Secrets stay safe; a missing value fails at startup, not in production |
| Tests | Test runner installed (Vitest, Jest, pytest)&#32; | Testing is easy from the start, so it actually happens |
| CI | A pipeline that runs lint → type-check → test → build on every pull request | Ensure broken code can't reach the main branch |
| Database migrations | A migration tool (Prisma, Drizzle, Alembic): version control for the database structure. Each change is a numbered file the tool applies in order | Schema changes are versioned and repeatable |

Once this is in place, the repo root looks like this, before any features:

```
project/
├── .github/workflows/ci.yml
├── .env.example
├── .gitignore
├── README.md
├── docs/
└── package.json  (or pyproject.toml)
```

---

## Step 2: Folder conventions

**Folder names describe a role, so a reader can guess what is inside without opening it.** They come from three places: old Unix conventions, the MVC architecture pattern, and framework defaults. None are rules; they stick because everyone recognizes them.

### General-purpose folders

| Folder | What goes in it |
| --- | --- |
| `src` ("source") | The code you write, apart from config, docs and build output |
| `dist` / `build` | Compiled output generated from `src`; never edited, always git-ignored |
| `public` / `assets` | Files served as-is: images, fonts, favicon |
| `config``/``inde``x.ts` | One file that, when the app starts:<br>• **loads**: reads the values from `.env`<br>• **validates**: checks they exist and look right (Is the port a number? Does the key start with `sk_`?)<br>• **exports**: hands them to the rest of the app |
| `lib` | Setup code outside lib, written once so the rest of the app can import (e.g. import { stripe } from '../../lib/stripe';) |
| `utils` | Small generic helpers (date formatting, checking if an email address looks valid) |
| `scripts` | Dev tasks: filling the database with sample data, clearing old log files |
| `docs` | Specs, decision records, guides |
| `tests` | Integration and end-to-end tests |

### Role folders (from MVC and layered design)

Each name is a job in handling one request.

| Folder | What goes in it |  |
| --- | --- | --- |
| `controllers` | One file per feature that, for each request:<br>• **receives**: reads what came in (URL, body, logged-in user)<br>• **hands off**: calls the right service to do the work<br>• **replies**: sends back the result or an error code<br>e.g. `POST /orders` → `createOrder` → 201 Created |  |
| `services` | One file per feature that holds the actual logic:<br>• **decides**: applies the rules ("can't cancel a shipped order")<br>• **works with data**: reads and saves through the database<br>• **returns**: gives the result back to the controller<br>It never touches requests or responses, so it is easy to test. |  |
| `schemas` | One file per feature that describes what data is allowed in:<br>• **defines**: the fields and their types (email is text, quantity is a number)<br>• **checks**: incoming data against those rules (quantity at least 1)<br>• **rejects**: bad data with a clear error before it reaches the service |  |
| `middleware` | Small functions that run before every request reaches a controller:<br>• **auth**: is the user logged in?<br>• **logging**: record what was requested and when<br>• **limits**: block anyone sending too many requests |  |

### Top-level and grouping names

- **`frontend/` + `backend/`** split the repo by where code runs: the browser vs the server. Same idea as `client/` + `server/` or, in monorepos, `apps/web/` + `apps/api/`.
- **`features/`** (also called `modules/` or `domains/`) groups code by business area: auth, orders, payments.
- **`shared/`** holds code that two or more features really use.
- **`api`** means "the part programs talk to": routes on the backend, but the functions that *call* the backend on the frontend.

---

## Step 3: What lives where

**Group code by feature first, then by role inside each feature.** Grouping only by type (`controllers/`, `services/`, `models/` at the top) works for tiny apps, but one feature ends up scattered across five folders as the app grows.

### The full layout

```
project/
├── docs/specs/                 # one spec per feature
├── api/openapi.yaml            # the API contract (Step 5)
│
├── frontend/                   # runs in the browser
│   └── src/
│       ├── features/
│       │   └── orders/
│       │       ├── components/     # OrderList.tsx, OrderForm.tsx
│       │       ├── hooks/          # useOrders.ts
│       │       ├── api.ts          # calls the backend
│       │       └── index.ts        # the feature's public interface
│       ├── components/         # shared UI: Button, Modal
│       ├── pages/              # screens / routes
│       └── main.tsx            # entry point
│
├── backend/                    # runs on the server
│   ├── src/
│   │   ├── features/
│   │   │   └── orders/
│   │   │       ├── orders.routes.ts      # HTTP layer
│   │   │       ├── orders.service.ts     # business rules
│   │   │       ├── orders.repository.ts  # database queries
│   │   │       ├── orders.schema.ts      # input validation
│   │   │       ├── orders.test.ts
│   │   │       └── index.ts
│   │   ├── shared/             # db client, errors, middleware
│   │   ├── config/             # env vars, validated once
│   │   └── main.ts             # wires the app together
│   └── migrations/
│
├── shared/                     # types both sides import
└── tests/e2e/                  # full user flows
```

In a full-stack framework such as Next.js, server and UI code live in one app folder, so skip the `frontend/` / `backend/` split and keep the feature folders.

### The three backend layers

Every request passes down through the same layers, and each layer only calls the one below it:

1. **Routes / controllers** parse the request, call the service and return the response. No business logic.
2. **Services** hold the business rules ("an order total can't be negative"). They don't know about HTTP, so a test, a CLI or a background job can call them too.
3. **B****ackend** is the only place that talks to the database. Switching databases means changing only this layer.

&#91;embedded content: one request through the backend layers\]

Only the service holds business rules, so it can be tested without HTTP or a real database.

---

## Step 4: Keep it modular

**A modular codebase lets you change, test or delete one feature without touching the rest.** Folders alone don't guarantee this; these rules do.

- **One front door per feature - **Each feature folder has an `index.ts` (Python: `__init__.py`) that re-exports only what others may use. Other code imports `features/orders`, never `features/orders/orders.repository.ts`. Anything not exported stays private.
- **Dependencies flow one way - ** Features may import `shared/`; `shared/` never imports a feature.
- **Sharing -** Move code to `shared/` once a second feature needs it, not before. Duplicating twice is cheaper than the wrong abstraction.
- **Enforce it with tools -  eg:** Add a rule to your linter that stops the build if one feature imports another feature's private files. Mistakes get caught automatically, not in code review.

### How big should files be?

**Many small, single-purpose files beat a few large ones.** The rule is one responsibility per file, not the fewest files.

| Pattern | Verdict |
| --- | --- |
| `orders.service.ts`, `orders.repository.ts`, `orders.schema.ts`, each 50–300 lines | Good: easy to find, test and review |
| One 3,000-line `utils.js` | Bad: hard to test, constant merge conflicts |
| Every function in its own file, eight folders deep | Bad: navigating costs more than it saves |

Split a file when it does two jobs or passes roughly 300–400 lines. Keep a component, its test and its styles side by side.

---

## Step 5: Design the API

**The API is the agreement between frontend and backend, so define it in a file before writing either side.** That file is the OpenAPI contract (`api/openapi.yaml`): a standard description of every endpoint, its inputs, outputs and errors. From it, tools generate TypeScript types, a mock server for the frontend, interactive docs (Swagger UI or Scalar) and contract tests.

- Example: a small openapi.yaml for orders

  This file describes two endpoints: list orders and get one order. Each says what it accepts, what it returns, and what errors it can give.

  ```yaml
  openapi: 3.1.0
  info:
    title: Shop API
    version: 1.0.0
  
  paths:
    /orders:
      get:
        summary: List the current user's orders
        parameters:
          - name: status
            in: query
            required: false
            schema: { type: string, enum: [pending, paid, shipped] }
        responses:
          '200':
            description: A list of orders
            content:
              application/json:
                schema:
                  type: array
                  items: { $ref: '#/components/schemas/Order' }
  
    /orders/{id}:
      get:
        summary: Get one order
        parameters:
          - name: id
            in: path
            required: true
            schema: { type: string }
        responses:
          '200':
            description: The order
            content:
              application/json:
                schema: { $ref: '#/components/schemas/Order' }
          '404':
            description: Order not found
  
  components:
    schemas:
      Order:                       # defined once, reused above
        type: object
        required: [id, total, status]
        properties:
          id:     { type: string, example: 'ord_123' }
          total:  { type: number, example: 499 }
          status: { type: string, enum: [pending, paid, shipped] }
  ```

### Design rules

- **Nouns in URLs, verbs in HTTP methods:** `GET /orders/123`, not `/getOrder?id=123`.

  The URL names the *thing* (a resource, like orders); the HTTP method says *what to do* with it. That way one URL serves several actions, and anyone can guess the API without reading docs:
  - `GET /orders`: list orders
  - `GET /orders/123`: read one order
  - `POST /orders`: create an order
  - `DELETE /orders/123`: delete an order

  Putting verbs in URLs (`/getOrder`, `/createOrder`, `/deleteOrder`) creates a new URL for every action, and every team names them differently. For an action that isn't plain create, read, update or delete, use a noun-like sub-resource: `POST /orders/123/cancel`.
- **Plural, lowercase, shallow:** `/users/42/orders`, nested at most one level.
- **One naming style** for JSON fields (camelCase or snake\_case), everywhere.
- **Filter and sort with query parameters:** `?status=paid&sort=-createdAt`.

### Status codes

| Code | Use for |
| --- | --- |
| 200&#32; | Success&#32; |
| 400&#32; | Malformed request / validation failed |
| 401 / 403 | Not logged in / logged in but not allowed |
| 404&#32; | Not found / conflict (e.g. duplicate) |
| 500 | Rate limited / unexpected server error |

### Errors in one standard shape

Use RFC 9457 "Problem Details" (`application/problem+json`) so every error looks the same:

```json
{
  "type": "https://api.example.com/errors/validation-failed",
  "title": "Validation failed",
  "status": 422,
  "detail": "quantity must be at least 1"
}
```

Never leak stack traces, SQL or credentials in an error.

### Reliability and security

| Problem | How to avoid it |
| --- | --- |
| Slow or skipped results on large lists | Return results in pages: `GET /orders?limit=20&cursor=abc`. The cursor marks where the last page ended, so the next page starts exactly there. |
| Duplicate orders or payments when a client retries | The client sends a unique `Idempotency-Key` with each create request. If the server has already seen that key, it returns the first result instead of creating a second one. |
| Breaking existing clients | Put a version in the URL (`/v1/orders`). Make breaking changes in `/v2/` and keep `/v1/` running for a few months. |
| Bad data reaching the service layer | Check every request against its schema in the controller, and reject bad data with a 422 before the service runs. |
| Users reading each other's data | On every request, check the item belongs to the logged-in user (`order.userId === user.id`), not just that someone is logged in. |
| The most common attacks (see the OWASP API Security Top 10) | Use HTTPS only, limit requests per user (e.g. 100 a minute), allow only your own websites to call the API (CORS), and keep secrets in env vars. |
| Debugging in production | Give each request an ID and include it in every log line. Add a `/health` URL that monitoring tools check every minute. |

---

## Step 6: Test at the right levels

**Most tests should be small and fast; only a few should run the whole app.** This shape is called the test pyramid.

| Level | What it checks | Speed | How many |
| --- | --- | --- | --- |
| Unit | One function or service, with its dependencies faked | Milliseconds | Many (most of your tests) |
| Integration | A route + service + a real test database working together | Seconds | Some, one per key path |
| End-to-end (E2E) | A real user flow in a browser: log in, place order, cancel | Seconds to minutes | Few, only critical flows |

**What to fake (mock):** anything outside your app that is slow, costs money or does something real. For example, don't send real emails or charge real cards in a test; use a fake that just records "an email was sent".

**What to keep real:** your own code, and in integration tests, a test database, because many bugs hide in how data is saved and read.

Tools: Vitest or Jest (JavaScript), pytest (Python), Playwright for E2E. Unit tests sit next to the code (`orders.test.ts`); integration and E2E tests live in `tests/`.

---

## Step 7: Environments and deployment

**The same code runs in several places, and only its settings change between them.**

| Environment | Who uses it | Data | Purpose |
| --- | --- | --- | --- |
| Local (dev) | You, on your laptop | Fake seed data | Build and debug |
| Staging | The team, testers | Copy-like test data | Check a release before users see it |
| Production | Real users | Real data | The live app |

Rules that keep this safe:

- **Package the app with Docker -** A `Dockerfile` describes how to build and run the app, so it behaves the same on every machine. `docker-compose.yml` starts the app plus its database locally with one command.
- **Deploy through CI, not by hand - **Merging to main deploys to staging automatically; production gets a deliberate approval step.
- **Migrations run as part of each deploy -** so every environment's database matches the code.

New root files: `Dockerfile`, `docker-compose.yml`, `.dockerignore`, and a deploy job in `.github/workflows/`.

---

## Spec-driven development: what it is

**Spec-driven development (SDD) means you write down what a feature must do, and agree on it, before any code exists.** The spec becomes the source of truth. Code, tests and the API contract are built from it and checked against it. If the plan changes, you change the spec first, then the code.

### Why it matters now

AI coding agents write code fast but guess badly when intent is vague. SDD went mainstream in 2026, led by GitHub's open-source [Spec Kit](https://github.github.com/spec-kit/), which works with agents such as GitHub Copilot, Claude Code and Gemini CLI.

- The **spec** lives in `docs/specs/`.
- The **plan** names which feature folder and layers change (Steps 2–4).
- The **API contract** goes into `api/openapi.yaml` (Step 5).
- **Acceptance criteria** become tests, which CI runs on every pull request (Step 1).

---

## Spec-driven development: how to do it

**Work moves through six stages, each producing a file the next stage builds on.**&#32;

&#91;embedded content: the six SDD stages\]

| Stage | Question it answers | Output | Where it lives |
| --- | --- | --- | --- |
| 1. Constitution | What rules apply to every feature? | Stack, coding standards, testing and security rules. Written once per project | `docs/constitution.md` |
| 2. Specify | What are we building, and why? | User stories, acceptance criteria, edge cases. No tech details | `docs/specs/NNN-feature.md` |
| 3. Clarify | What is still unclear? | Open questions answered and added to the spec | Same spec file |
| 4. Plan | How will we build it? | Folders and layers touched, data model, API changes | `docs/specs/NNN-feature.plan.md` + `api/openapi.yaml` |
| 5. Tasks | In what small steps? | A checklist of units, each testable on its own | `docs/specs/NNN-feature.tasks.md` |
| 6. Implement | Does the code meet the spec? | Code + tests, task by task, in a pull request | Feature folders |

### Rules that make it work

- **Specs are reviewed like code.** Put them in the repo and merge them through pull requests.
- **Every acceptance criterion becomes at least one test.** That is how you prove the code meets the spec.
- **Contract first for APIs.** Update `openapi.yaml` in the Plan stage, so the frontend can build against a mock while the backend is written.
- **Change the spec, not just the code.** When requirements shift mid-build, edit the spec, regenerate the plan and tasks, then continue.
- **Keep specs short.** One feature per spec, one to two pages. A spec nobody reads is waste.

### Giving AI agents the context

**An agent context file tells AI coding agents how your codebase works, so they follow your structure instead of guessing.** Agents read it automatically at the start of every session. `AGENTS.md` is the tool-neutral name; Claude Code reads `CLAUDE.md`.

It sits at the repo root and points to everything this guide set up. Keep it short (under about 150 lines) and link to details rather than copying them:

```markdown
# ShopLite

- Run tests: npm test
- Code lives in src/features/<feature>/
- Read the spec in docs/specs/ before coding
- Update api/openapi.yaml before changing an endpoint
- Never commit .env or secrets
```

---

## Putting it together: one feature, start to finish

### The complete folder structure

```
shop/
├── AGENTS.md                      ★ how AI agents should work in this repo
├── README.md                      how to install, run, test
├── .env.example                   list of settings needed (no values)
├── .gitignore
├── Dockerfile                     how to package the app
├── docker-compose.yml             run app + database locally
├── .github/workflows/
│   ├── ci.yml                     lint → types → test → build on every PR
│   └── deploy.yml                 deploy to staging / production
│
├── docs/
│   ├── constitution.md            ★ rules every feature follows
│   └── specs/                     ★ one set of files per feature
│       ├── 007-cancel-order.md          what + why + acceptance criteria
│       ├── 007-cancel-order.plan.md     how: folders, data, API changes
│       └── 007-cancel-order.tasks.md    small checklist of steps
│
├── api/
│   └── openapi.yaml               ★ the API contract, updated before code
│
├── frontend/
│   └── src/
│       ├── features/
│       │   └── orders/
│       │       ├── components/    OrderList.tsx, CancelButton.tsx
│       │       ├── hooks/         useOrders.ts
│       │       ├── api.ts         calls the backend
│       │       └── index.ts       what other features may use
│       ├── components/            shared UI: Button, Modal
│       ├── pages/                 screens
│       └── main.tsx
│
├── backend/
│   ├── src/
│   │   ├── features/
│   │   │   └── orders/
│   │   │       ├── orders.controller.ts   receive, hand off, reply
│   │   │       ├── orders.service.ts      the actual rules
│   │   │       ├── orders.schema.ts       what data is allowed in
│   │   │       ├── orders.repository.ts   database queries (optional)
│   │   │       ├── orders.test.ts         one test per acceptance criterion
│   │   │       └── index.ts
│   │   ├── middleware/            auth, logging, rate limits
│   │   ├── lib/                   setup for outside libraries (db, stripe)
│   │   ├── utils/                 small helpers
│   │   ├── config/index.ts        load + validate + export settings
│   │   └── main.ts                wires everything together
│   └── migrations/                numbered database changes
│
├── shared/                        types both frontend and backend use
└── tests/e2e/                     full user flows in a browser
```

**How one feature moves through it:**

1. `docs/specs/007-…md`: write the spec
2. `007-…plan.md` + `api/openapi.yaml`: plan it and update the contract
3. `007-…tasks.md`: break it into steps
4. `frontend/…/orders/` + `backend/…/orders/` + `migrations/`: build it
5. `orders.test.ts` + `tests/e2e/`: prove each acceptance criterion
6. `ci.yml`: checks everything on the pull request

`AGENTS.md` and `constitution.md` sit above all of this, so every feature follows the same rules, whether a person or an AI agent builds it. The walkthrough below follows this exact path for one feature.

### 
