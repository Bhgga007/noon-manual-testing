# API Testing - GitHub REST API

A read-only contract suite for the GitHub REST API, built in Postman and runnable from the command line with Newman.

- Base URL: `https://api.github.com`
- Docs: https://docs.github.com/en/rest
- Pinned API version: `2022-11-28`
- 40 requests, 189 assertions, 9 folders. Every request carries its own test script.

Nothing in this folder writes to the API: no POST, PATCH, PUT or DELETE, no token in any file, no load testing. The one token-shaped string in the collection is a made-up `ghp_0000...` value used to prove the API answers `401 Bad credentials`, not a real credential.

## Files

| File | What it is |
| --- | --- |
| `github-rest-api.postman_collection.json` | The collection: 9 folders, 40 requests, 189 assertions |
| `github-rest-api.postman_environment.json` | Environment: base URL, API version header, `per_page`, empty `token` placeholder |
| `test-cases/github-api-test-cases.xlsx` | 59 test cases in Given / When / Then, all Not Run, with the execution summary sheet |
| `test-cases/github-api-test-cases.md` | The same cases as Markdown |
| `bug-reports/github-api-bug-reports.xlsx` | 6 bug reports in ticket format |
| `bug-reports/github-api-bugs.md` | The same reports as Markdown |

## What is covered

| Folder | Requests | What the assertions check |
| --- | ---: | --- |
| 1. Meta and rate limits | 4 | API root and its resource templates, `/rate_limit` buckets, `X-RateLimit-*` headers, `/meta`, a `text/plain` endpoint |
| 2. Repositories | 5 | Repository schema and field types, owner and `html_url` invariants, ETag, branches with `per_page`, a map-shaped languages response, the raw README media type, the 404 body |
| 3. Issues: filtering and validation | 12 | Page size, default `state`, `state=closed` filtering, single issue, comments, 404, `state=bogus` 422 with a structured `errors[]`, `direction` and `sort` ignoring bad values, `since` validation, `per_page` clamping and fallbacks |
| 4. Pagination | 2 | `page` + `per_page`, the `Link` header next and prev, following the next link, the very large page number |
| 5. Pull requests and commits | 4 | Pull list across states, pull detail, `merged` / `merged_at` agreement, commit list shas, commit detail with `files[]` and `stats` that add up |
| 6. Users | 3 | User field types, `html_url` built from the login, a user's repositories on page 2, the 404 |
| 7. Search | 6 | The `total_count` / `incomplete_results` / `items` envelope, relevance `score`, qualifier search, user stubs, the separate search rate bucket, code search 401, qualifier-only commit search 422, `per_page` in the search `Link` header |
| 8. Auth failures | 2 | `401 Requires authentication` without a token, `401 Bad credentials` with a bad one |
| 9. Conditional requests | 2 | `ETag` on a 200, `304` with an empty body on `If-None-Match`, and the fact that a client must not parse that body as JSON |

Chained requests: the issue number comes from the issue list, the pull number from the pull list, the commit sha from the commit list, the user login from the user read, and the pagination request is rebuilt from the `Link` header of the page-2 request. Run the folders in order; a chained request fails loudly if the request that feeds it did not run.

Tests whose name starts with `BUG-0x check` pin the behaviour recorded in `bug-reports/`: they pass against the API as it behaves today. If GitHub fixes one of those defects the matching test starts failing, which is the signal to update the bug report. The details are in the request descriptions.

## Import into Postman

1. Open Postman, choose **Import**, and drop in both JSON files at once (the collection and the environment).
2. Pick the environment **GitHub REST API - public (no token)** in the environment selector, top right.
3. Open the collection. The variables `baseUrl`, `per_page`, `apiVersion`, `owner` and `repo` are set at collection level, so the base URL and the page size are set once and every request uses them. Change `per_page` to 5 and every list request follows.
4. Send any single request to see its assertions in the **Test Results** tab.

## Run the whole suite from the Postman runner

1. Select the collection, open the **...** menu, and choose **Run collection**.
2. In the runner: **Iterations 1**, **Delay 200 ms**, and leave the environment set to the one above.
3. Press **Run**. The summary shows 40 requests and 189 assertions.

Do not reorder the folders. The chains and the stored variables depend on the order the folders run in.

## Run it from the command line (Newman)

```bash
npm install -g newman

newman run api-testing/github-rest-api.postman_collection.json \
  -e api-testing/github-rest-api.postman_environment.json \
  --delay-request 200
```

One folder only:

```bash
newman run api-testing/github-rest-api.postman_collection.json \
  -e api-testing/github-rest-api.postman_environment.json \
  --folder "3. Issues: filtering and validation"
```

Several folders:

```bash
newman run api-testing/github-rest-api.postman_collection.json \
  -e api-testing/github-rest-api.postman_environment.json \
  --folder "1. Meta and rate limits" --folder "2. Repositories"
```

The run exits non-zero when an assertion fails, so it drops straight into CI.

## Rate limits, and what happens without a token

- Unauthenticated: **60 requests an hour** per IP address.
- With a token: **5,000 requests an hour** (documented at https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api).
- Search has its own bucket: **10 requests a minute** unauthenticated. It is counted separately from core, which is why the collection spaces its search requests and reports `X-RateLimit-Resource: search`.
- A full run costs about **40 core requests and 5 search requests**, so unauthenticated you get roughly one full run an hour. Run single folders when you are short of quota.

Some requests fail without a token, and that is the point of the auth folder:

- `GET /user` returns `401 Requires authentication`.
- `GET /search/code` returns `401 Requires authentication`.
- Anything private returns 404 or 401 for an unauthenticated caller.

The two requests that would need a token to return data are not in the suite: an authenticated `GET /user` and a real code search result. They are left out rather than asserted on a result nobody observed.

A `403` with `API rate limit exceeded` is not a defect: you are out of quota. Read `X-RateLimit-Reset` (epoch seconds) or call `/rate_limit` and wait.

## The token

The environment file ships with `token` set to an empty string. If you want the higher limit:

1. Create a token with no scopes at https://github.com/settings/tokens (a read-only public token needs no scopes).
2. Paste it into the `token` value in Postman, or into your local copy of the environment file.
3. Open the collection, go to **Authorization**, set type **Bearer Token** and value `{{token}}`.

**Never commit the environment file with a value in `token`.** Keep the value empty in the repository, keep the token in Postman's own storage or in a local untracked file, and revoke it when you are done with it. The negative requests in folder 8 are set to **No Auth** on purpose, so they keep asserting the 401 even after you add a token.

## What the suite deliberately does not do

- No writes. Everything is a GET on public resources.
- No authenticated-only behaviour is asserted, because it was not observed.
- No load, no concurrency, no fuzzing.
- No assertion on a value that changes: follower counts, star counts, `total_count`, issue numbers, timestamps. The assertions are on status, shape, types, headers and relationships between fields.
