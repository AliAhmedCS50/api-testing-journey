# API Testing Journey

Hands-on learning project for API testing and automation, built step by step.
Current stage: **Postman test suite for the Swagger Petstore API** (full CRUD flow with automated assertions).

## What's implemented

### Petstore CRUD suite — `postman/collections/petstore-lesson1.postman_collection.json`

A chained end-to-end flow: each request uses data created by the one before it.
**9 requests · 2 automated tests · all passing in the Collection Runner.**
**Negative tests: 2 requests, 5 defects found**

| # | Request | Method + endpoint | What the tests check |
|---|---------|-------------------|----------------------|
| 1 | Create pet | `POST /pet` | Status 200, response time < 2 s, JSON content type, returned id matches sent id, name and status correct (5) |
| 2 | Get pet by id | `GET /pet/{petId}` | Status 200, returns the created pet, all required fields present, field types correct (4) |
| 3 | Update pet | `PUT /pet` | Status 200, name changed to "Bruno Updated" and status to "sold" (2) |
| 4 | Verify update | `GET /pet/{petId}` | Status 200, update was actually saved (2) |
| 5 | Find by status | `GET /pet/findByStatus?status=sold` | Status 200, response is an array, every pet is "sold", created pet is in the list (4) |
| 6 | Delete pet | `DELETE /pet/{petId}` | Status 200, response confirms the deleted id (2) |
| 7 | Get deleted pet | `GET /pet/{petId}` | Status 404, error message "Pet not found" (2) |

### Techniques used

- **Request chaining** — a pre-request script on *Create pet* generates a unique `petId` (`Date.now()`) and stores it as a collection variable; every later request reuses it.
- **Environments** — `baseUrl` lives in the `Petstore` environment, so the same collection can run against another server by switching environments.
- **Variable scopes** — environment (`baseUrl`, `api_key`), collection (`petId`, `petName`), and local script variables.
- **Assertions** — status codes, response time, headers, body values, required fields, data types, arrays (`forEach`, `some`).
- **Positive and negative checks** — including verifying that a deleted resource returns 404.

## Project structure

```
api-testing-journey/
├── docs/
│   ├── 00-setup.md                      # tools to install, repo setup
│   └── 01-swagger-postman-basics.md     # Lesson 1 guide + exercises
├── notes/
│   └── lesson-01.md                     # my notes and findings
└── postman/
    ├── collections/
    │   └── petstore-lesson1.postman_collection.json
    └── environments/
        └── petstore.postman_environment.json
```

## How to run

1. Install [Postman](https://www.postman.com/downloads/).
2. **Import** both files from the `postman/` folder.
3. Select the **Petstore** environment (top-right dropdown).
4. Right-click **Petstore - Lesson 1** → **Run collection** → **Run**. Keep the requests in order 1 to 7.

> The API under test is the public [Swagger Petstore](https://petstore.swagger.io) demo (`https://petstore.swagger.io/v2`). It is shared by many users, so an occasional failure can come from the environment rather than the tests; re-run before logging a defect.

## Progress

| # | Lesson | Status |
|---|--------|--------|
| 0 | [Setup: Postman, Git, GitHub repo](docs/00-setup.md) | ✅ |
| 1 | [Swagger + Postman basics: Petstore CRUD](docs/01-swagger-postman-basics.md) | ✅ CRUD flow done; negative tests (D6, D7) and notes pending |
| 2 | Postman scripting: dynamic data, schema validation, reusable tests | ⬜ |
| 3 | Authentication types: API key, Basic, Bearer, JWT, OAuth 2.0 | ⬜ |
| 4 | Data-driven runs, Newman CLI, HTML reports | ⬜ |
| 5 | CI: run the suite on every push with GitHub Actions | ⬜ |
| 6 | Other API types: GraphQL, SOAP, WebSocket, gRPC | ⬜ |
| 7 | AI for API testing: Postman MCP + Claude | ⬜ |
| 8 | REST Assured (Java) basics | ⬜ |
| 9 | REST Assured framework | ⬜ |
| 10 | Advanced: mocking, contract, performance, security testing | ⬜ |

✅ done · 🟡 in progress · ⬜ not started

## Tools

| Tool | Status |
|------|--------|
| Swagger UI / OpenAPI | In use |
| Postman (collections, environments, scripts, Collection Runner) | In use |
| Git + GitHub | In use |
| Newman, GitHub Actions | Coming in Lessons 4–5 |
| Java, Maven, REST Assured, JUnit 5 | Coming in Lessons 8–9 |
