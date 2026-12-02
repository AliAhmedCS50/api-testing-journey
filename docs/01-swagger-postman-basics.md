# Lesson 1 — Swagger + Postman basics (Petstore CRUD)

**Goal:** read an API from its Swagger docs, import it into Postman, and run a full create → read → update → delete (CRUD) flow with basic tests.

**API:** Swagger Petstore — `https://petstore.swagger.io/v2`

---

## Part A — Explore the API in Swagger UI (15 min)

**What Swagger/OpenAPI is:** OpenAPI is a standard file (JSON/YAML) that describes an API: every endpoint, method, parameter, request body, response and status code. Swagger UI turns that file into interactive docs. As a tester, **the spec is your requirements document**: you test the API against it.

1. Open https://petstore.swagger.io
2. Note the three groups: **pet**, **store**, **user**.
3. Expand **POST /pet** → click **Try it out** → **Execute**.
4. Look at: the generated **curl**, the **Request URL**, the **response code** and **response body**.
5. Expand **GET /pet/{petId}**, enter the `id` returned in step 3, Execute.

**Concepts to note**

| Term | Example from Petstore |
|------|-----------------------|
| Base URL | `https://petstore.swagger.io/v2` |
| Endpoint / path | `/pet`, `/pet/{petId}` |
| Path parameter | `{petId}` in `/pet/12345` |
| Query parameter | `?status=available` in `/pet/findByStatus` |
| Request body | The pet JSON you send in POST/PUT |
| Method | GET read · POST create · PUT update · DELETE remove |
| Status codes | 200 OK · 400 bad input · 404 not found · 405 invalid input |

✍️ **Exercise A1:** In `notes/lesson-01.md`, write: (a) which endpoints use a path parameter, (b) which use a query parameter, (c) which status codes the spec lists for `GET /pet/{petId}`.

---

## Part B — Import into Postman (10 min)

1. Postman → **Import** → paste `https://petstore.swagger.io/v2/swagger.json` → Import as a **Postman Collection**.
   Postman builds a request for every endpoint, straight from the spec.
2. Also import the two files from this repo:
   - `postman/collections/petstore-lesson1.postman_collection.json`
   - `postman/environments/petstore.postman_environment.json`
3. Top-right environment dropdown → select **Petstore**.

**Collection vs environment**
- **Collection** = a folder of saved requests (+ their tests).
- **Environment** = a set of variables such as `baseUrl`. Switch environments (dev, staging, prod) without editing requests.
- `{{baseUrl}}` in a URL is replaced with the variable's value at send time.

---

## Part C — Run the starter requests (20 min)

Open the **Petstore - Lesson 1** collection. Two requests are complete as examples:

**1. Create pet (POST /pet)**
- *Pre-request* tab: makes a unique `petId` (`Date.now()`) so every run creates a new pet.
- *Body* tab: the pet JSON, using `{{petId}}`.
- *Tests* (Scripts → Post-response) tab: checks status 200, response time, that the name and id match what was sent.

**2. Get pet by id (GET /pet/{{petId}})**
- Uses the `petId` saved by request 1. This is **request chaining**.

Send request 1, then request 2. Open the **Test Results** tab under the response for each.

**How a Postman test reads**
```javascript
pm.test("Status code is 200", () => {
    pm.response.to.have.status(200);
});
pm.test("Name is correct", () => {
    const pet = pm.response.json();          // parse the JSON body
    pm.expect(pet.name).to.eql("Bruno");     // assert a value
});
```

> **Note:** Petstore is a shared public demo. Occasionally a GET right after a POST returns 404 because requests hit different servers. Send again — and note it, because flaky environments are a real testing problem.

---

## Part D — Your exercises

Add these requests to the **Petstore - Lesson 1** collection yourself (right-click collection → Add request). Use the two examples as a model. Each one needs at least 2 tests.

| # | Request | Method + URL | Tests to write |
|---|---------|--------------|----------------|
| D1 | Update pet | `PUT {{baseUrl}}/pet` — same body, change `name` and `status` to `sold` | status 200; name and status updated in response |
| D2 | Verify update | `GET {{baseUrl}}/pet/{{petId}}` | status is `sold` |
| D3 | Find by status | `GET {{baseUrl}}/pet/findByStatus?status=sold` | status 200; response is an array; every item has `status` = `sold` |
| D4 | Delete pet | `DELETE {{baseUrl}}/pet/{{petId}}` | status 200 |
| D5 | Get deleted pet | `GET {{baseUrl}}/pet/{{petId}}` | status 404; body `message` = `Pet not found` |
| D6 | Negative: invalid id | `GET {{baseUrl}}/pet/abc` | What does the API return? Is it right per the spec? Write the test for what **should** happen |
| D7 | Negative: bad body | `POST {{baseUrl}}/pet` with body `{"name": 123}` | What happens? Log it in your notes as a finding if it looks wrong |

**Hints**
- Array check: `pm.expect(pm.response.json()).to.be.an("array");`
- Loop check: `pm.response.json().forEach(p => pm.expect(p.status).to.eql("sold"));`

Then run the whole collection in order: right-click collection → **Run collection** → Run. All tests should pass (except where you found a real defect — note those).

---

## Part E — Save to GitHub

1. Postman → collection `...` → **Export** → v2.1 → overwrite `postman/collections/petstore-lesson1.postman_collection.json`.
2. Commit:
```powershell
git checkout -b lesson-01-petstore-crud
git add .
git commit -m "Lesson 1: Petstore CRUD collection with tests"
git push -u origin lesson-01-petstore-crud
```
3. On GitHub: open a Pull Request → Merge. Update the Progress table in `README.md` to ✅.

## Done when
- [ ] `notes/lesson-01.md` answers Exercise A1 and lists any findings from D6/D7
- [ ] Collection has 9 requests, all with tests
- [ ] Collection runner: all tests green (or failures explained as findings)
- [ ] Exported collection committed and merged to `main`
