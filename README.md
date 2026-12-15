# API testing with Postman — Restful Booker

A Postman collection with automated assertions against [Restful Booker](https://restful-booker.herokuapp.com), a public practice API for QA work. It covers health checks, token authentication, full CRUD on bookings, filtering, and the negative cases that matter: wrong credentials, unknown ids, and writes without a token.

The collection runs two ways: by hand in Postman, and headless through Newman, both locally and in GitHub Actions on every push.

**Status:** the suite passes. 14 requests, 35 assertions, 0 failures.

## What is in the repository

```
RestfulBooker.postman_collection.json        the tests
RestfulBooker.qa.postman_environment.json    baseUrl, credentials, captured ids
.github/workflows/newman.yml                 runs the suite on push, on PR, weekly, or on demand
```

## Test strategy

The API is a booking service with token authentication, so the suite is built in layers that depend on each other, in this order:

1. **Health first.** `GET /ping` runs before anything else. If the service is down, every later failure would be noise, so this is the gate.
2. **Authentication, positive and negative.** `POST /auth` with the documented credentials, and again with a deliberately wrong password. This API answers `200 OK` even when the login fails, so the negative test asserts on the response body — no token, `reason: "Bad credentials"` — rather than the status code. That is the kind of thing a status-code-only test would miss.
3. **Read paths.** List all bookings, read one by id, filter by first name. The list request captures a real `bookingid` into the environment so the next request reads something that exists rather than a hardcoded guess.
4. **Write paths, chained.** Create a booking, then update it with `PUT`, then `PATCH` a single field, then delete it. Each request captures the id it needs into the environment, so the chain is self-contained and repeatable.
5. **Negative and access control.** After the delete, the same id must return `404`, which proves the delete actually removed the record rather than returning success and doing nothing. An unknown id must also return `404`. Two access-control cases sit beside each other: creating a booking without a token is allowed by this API, while updating an existing booking without a token returns `403`.

### What the assertions check

- Status codes for every request, including the two that are unusual for this API (`201` on delete, `200` on a failed login).
- `Content-Type` is JSON.
- Response shape: `bookingid` present on list items, the documented booking fields present on a single booking, `bookingdates` nested with `checkin` and `checkout`, `totalprice` is a number.
- Round trip: a created booking echoes back the values that were sent, and a `PATCH` changes only the field that was sent while leaving the others alone.
- Response time under 2000 ms on the two endpoints where latency would matter to a user.

### Deliberate choices

- **No hardcoded booking ids.** Every id comes from a previous response. The public data set changes, so a fixed id would fail eventually for reasons unrelated to the code.
- **Counts are not asserted.** The filter test checks that the answer is an array, not that it contains N items. Asserting a count on shared public data makes a suite that breaks for no reason.
- **Credentials live in the environment file, not the collection.** They are the documented public credentials for this practice API (`admin` / `password123`), but keeping them in the environment is the habit that matters when the target is real.

## Running it

### In Postman

1. Import `RestfulBooker.postman_collection.json`.
2. Import `RestfulBooker.qa.postman_environment.json` and select it in the environment picker.
3. Open the collection runner and run the folders in order. The write folder depends on the token and ids captured by the earlier folders.

### Locally with Newman

```bash
npm install -g newman newman-reporter-htmlextra

newman run RestfulBooker.postman_collection.json \
  -e RestfulBooker.qa.postman_environment.json \
  --reporters cli,htmlextra \
  --reporter-htmlextra-export newman-report.html
```

### In CI

`.github/workflows/newman.yml` runs on every push to `main`, on pull requests, weekly on a schedule, and on demand from the Actions tab. It installs Newman, runs the collection, and uploads the generated `newman-report.html` as a build artifact you can download and open. The report is built on every run rather than committed, so it always reflects the latest code.

## Results from a real run

Local run, this machine, against the live practice API:

```
┌─────────────────────────┬───────────────────┬───────────────────┐
│                         │          executed │            failed │
├─────────────────────────┼───────────────────┼───────────────────┤
│              iterations │                 1 │                 0 │
│                requests │                14 │                 0 │
│            test-scripts │                14 │                 0 │
│      prerequest-scripts │                 0 │                 0 │
│              assertions │                35 │                 0 │
├─────────────────────────┴───────────────────┴───────────────────┤
│ total run duration: 1524ms                                      │
│ average response time: 87ms [min: 74ms, max: 252ms, s.d.: 45ms] │
└─────────────────────────────────────────────────────────────────┘
```

## Notes and limits

- This is a practice API, not a product. It is a Heroku free tier app, so the first request of the day can be slow while it wakes up. The health check exists partly for that reason.
- The suite does not test load, security beyond the token cases, or the UI. It tests the API contract.
- The two access-control cases are observations about this API, not bugs. Creating without a token is intended for a shared sandbox; in a real product it would be a finding worth raising.

## Links

- Repository: https://github.com/Gsj0/api-testing-postman
- More writing: https://dev.to/usifz
- X: https://x.com/usifZcs
- Tags: #QA #API #Postman #Newman #TestAutomation
