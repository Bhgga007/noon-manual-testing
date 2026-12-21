# API Test Cases - GitHub REST API: Read-Only Contract Suite

| | |
| --- | --- |
| **Application** | GitHub REST API (v3) |
| **Base URL** | https://api.github.com |
| **Docs** | https://docs.github.com/en/rest |
| **Type** | API, black box, read-only, contract testing |
| **Environment** | Unauthenticated (no token), X-GitHub-Api-Version 2022-11-28, Postman / Newman 6.2.3 |
| **Scope** | Meta and rate limits, repositories, issues, pagination, pull requests and commits, users, search, auth failures, conditional requests |
| **Out of scope** | Any write (POST, PATCH, PUT, DELETE), authenticated-only endpoints, code search results, load and security testing |
| **Cases** | 59 in 11 sections |
| **Status** | All cases Not Run |

## How to read this file

Every case is **Not Run** and no result is recorded here. This file is the plan; the run happens against a live API with the Postman collection in this folder, and the actual results are filled in per case in `github-api-test-cases.xlsx`, which carries the same case IDs plus an execution summary.

Cases whose Notes name a `BUG-xx` are the ones that touch an issue recorded in [`../bug-reports/github-api-bugs.md`](../bug-reports/github-api-bugs.md). The note says what to look for while executing that case; it is not a result recorded in advance.

## Coverage

| Section | Cases | High | Medium | Low |
| --- | ---: | ---: | ---: | ---: |
| Meta and Rate Limits | 6 | 3 | 2 | 1 |
| Repository: Status and Shape | 8 | 3 | 4 | 1 |
| Issues: Response Shape and Filtering | 8 | 4 | 4 | 0 |
| Issues: Query Parameter Validation | 7 | 3 | 4 | 0 |
| Pagination | 5 | 4 | 1 | 0 |
| Pull Requests and Commits | 5 | 1 | 4 | 0 |
| Users | 4 | 0 | 3 | 1 |
| Search | 8 | 2 | 5 | 1 |
| Auth Failures | 3 | 2 | 1 | 0 |
| Conditional Requests | 3 | 1 | 2 | 0 |
| Error Bodies and Documentation Links | 2 | 0 | 2 | 0 |
| **Total** | **59** | **23** | **32** | **4** |

## Traceability

| Bug | Covered by |
| --- | --- |
| BUG-01 - Unknown direction and sort values are accepted with 200 and silently ignored while state=bogus returns 422 on the same endpoint | TC-024, TC-025 |
| BUG-02 - The issues Link header rewrites the path and mixes page= with after=, and page=99999 returns a 422 the pagination guide does not warn about | TC-032, TC-033, TC-034 |
| BUG-03 - /rate_limit advertises a code_search bucket identical to core while /search/code returns 401 Requires authentication | TC-003, TC-049 |
| BUG-04 - Error documentation_url mixes the legacy /v3/ path with the current /rest/ path on the same resource | TC-050, TC-058, TC-059 |
| BUG-05 - per_page=101 is clamped to 100 in core with the Link header rewritten, but search keeps per_page=101 in its Link header | TC-029, TC-051 |
| BUG-06 - per_page=abc and per_page=0 silently fall back to the default of 30 while since=notadate returns a clear 422 | TC-026, TC-027, TC-028 |

---

## 1. Meta and Rate Limits

| ID | Title | Priority | Severity | Given | When | Then | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-001 | GET / returns 200 with the resource index | High | Medium | The collection variable baseUrl is set to https://api.github.com and no token is configured | The tester sends GET / | The response is 200 with a JSON body that lists the resource URL templates (repository_url, user_url, issues_url, rate_limit_url) as non-empty strings | Not Run |  |
| TC-002 | The response is served by the pinned API version | High | Medium | The request sends the header X-GitHub-Api-Version: 2022-11-28 | Any versioned endpoint answers | The response header X-GitHub-Api-Version-Selected reads 2022-11-28, so the contract under test is the pinned one and not the moving default | Not Run | Checked on GET /, /meta and every repository and issue request in the suite |
| TC-003 | /rate_limit reports every bucket with a usable quota | High | High | No token is configured, so the caller is unauthenticated | The tester sends GET /rate_limit | The body carries rate{limit, remaining, used, reset} and a resources object; core and search are present with a positive limit, and core.limit reads 60 | Not Run | The same response is the evidence for BUG-03: the code_search bucket is advertised with the same 60 as core while GET /search/code answers 401 |
| TC-004 | Rate limit headers on a normal response agree with /rate_limit | Medium | Medium | The remaining quota was read from /rate_limit a moment earlier | The tester sends GET /repos/octocat/Hello-World | X-RateLimit-Limit, X-RateLimit-Remaining, X-RateLimit-Used and X-RateLimit-Reset are present and numeric, X-RateLimit-Resource reads core, and the limit matches the core bucket | Not Run | The suite asserts the headers are numeric and on the right bucket; it does not assert an exact remaining value, which changes with every call |
| TC-005 | GET /zen answers in plain text, not JSON | Low | Low | The request sends Accept: text/plain | The tester sends GET /zen | The response is 200 with Content-Type text/plain, a non-empty sentence in the body, and no JSON envelope | Not Run | A client that calls a JSON parser on every response breaks here; the suite parses the body as text for this request |
| TC-006 | /meta returns the documented shape | Medium | Low | No token is configured | The tester sends GET /meta | The response is 200 with verifiable_password_authentication as a boolean, ssh_key_fingerprints as an object, api as an array and the hooks and web sections present | Not Run | The addresses inside change over time, so nothing is asserted on a value |

## 2. Repository: Status and Shape

| ID | Title | Priority | Severity | Given | When | Then | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-007 | GET a repository returns 200 with the documented fields | High | High | The repository octocat/Hello-World exists and is public | The tester sends GET /repos/octocat/Hello-World | The response is 200 with id, name, full_name, private, fork, owner, html_url, default_branch, has_issues and archived, each with the documented type | Not Run |  |
| TC-008 | The repository body validates against the documented schema | High | High | The response from GET /repos/{owner}/{repo} is available | The tester validates the body against a JSON schema with the required fields id, name, full_name, owner, private and html_url | The body validates: every required field is present, owner itself requires login, id and type, and no field has the wrong type | Not Run | The suite runs this with pm.response.to.have.jsonSchema; a schema check catches a removed or retyped field that a single field assertion misses |
| TC-009 | full_name, owner and html_url agree with each other | Medium | Medium | A repository response is available | The tester compares full_name with owner.login + / + name, and html_url with https://github.com/ + full_name | Both comparisons hold, so a client can build the web link from the API fields | Not Run | Checked against octocat/Hello-World, where owner.type is User |
| TC-010 | A repository read returns an ETag | Medium | Medium | No token is configured | The tester sends GET /repos/octocat/Hello-World and reads the response headers | An ETag header is present and non-empty, ready to be sent back as If-None-Match | Not Run | The value is stored as the collection variable conditional_etag for the conditional-request cases |
| TC-011 | The branches list respects per_page and the sha format | Medium | Medium | per_page is set to 2 in the collection variables | The tester sends GET /repos/octocat/Hello-World/branches?per_page=2 | The response is 200, an array of at most 2 branches, and every branch has a name, a 40-character hexadecimal commit sha and a protected boolean | Not Run | Nothing is asserted on a branch name, which can change |
| TC-012 | The language breakdown is a map, not an array | Low | Low | The repository is public | The tester sends GET /repos/octocat/Hello-World/languages | The response is 200 with a JSON object whose values are byte counts; an empty object is accepted because this repository has no recognised source files | Not Run | The empty map is the case that breaks a client expecting an array |
| TC-013 | The raw media type returns the file instead of the JSON envelope | Medium | Medium | The request sends Accept: application/vnd.github.raw+json | The tester sends GET /repos/octocat/Hello-World/readme | The response is 200 with a Content-Type containing application/vnd.github.raw and a body that is the file itself, not a JSON object | Not Run | Same endpoint, different media type, different body shape |
| TC-014 | A repository that does not exist returns the standard 404 body | High | Medium | The repository octocat/does-not-exist-xyz does not exist | The tester sends GET /repos/octocat/does-not-exist-xyz | The response is 404 with message Not Found, a documentation_url on docs.github.com and a status field reading 404 as a string | Not Run |  |

## 3. Issues: Response Shape and Filtering

| ID | Title | Priority | Severity | Given | When | Then | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-015 | The issues list returns exactly per_page items | High | High | per_page is set to 2 in the collection variables | The tester sends GET /repos/octocat/Hello-World/issues?per_page=2 | The response is 200 with a JSON array of exactly 2 items | Not Run |  |
| TC-016 | Every issue carries the fields a client needs | High | High | The issues list response is available | The tester reviews each item | Each item has number, id, title, state, user.login, labels as an array, created_at and an html_url that ends in the issue or pull number | Not Run | html_url ends in /issues/{n} for an issue and /pull/{n} for a pull request, because this endpoint returns both |
| TC-017 | state defaults to open when no filter is sent | Medium | Medium | The request sends no state parameter | The tester sends GET /repos/octocat/Hello-World/issues?per_page=2 | Every returned item has state open | Not Run |  |
| TC-018 | The list mixes issues and pull requests | Medium | Medium | The issues list response is available | The tester checks whether any item carries a pull_request object | The page can contain both plain issues and pull requests, and the suite picks the first plain issue as its chained issue number | Not Run | This is documented behaviour and the reason a client must filter on pull_request before treating an item as an issue |
| TC-019 | state=closed returns only closed issues | High | High | The repository has closed issues | The tester sends GET /repos/octocat/Hello-World/issues?state=closed&per_page=2 | The response is 200, every item has state closed, and every item carries a closed_at timestamp | Not Run | Proves the filter is honoured, not just accepted |
| TC-020 | One issue by number matches the number that was requested | High | High | An issue number was read from the issues list | The tester sends GET /repos/octocat/Hello-World/issues/{number} | The response is 200, number equals the requested number, body is text or null, comments is a number and html_url ends in /issues/{number} | Not Run | Chained from TC-015; the body can legitimately be null on an issue with no description |
| TC-021 | The comments collection is tied to its issue | Medium | Medium | An issue number is known | The tester sends GET /repos/octocat/Hello-World/issues/{number}/comments?per_page=2 | The response is 200 with at most 2 comments, and every comment has id, body, user.login, created_at and an issue_url that points back to the same issue | Not Run | An issue with no comments returns an empty array, which is a pass |
| TC-022 | An issue that does not exist returns the standard 404 | Medium | Medium | Issue 999999 does not exist in the repository | The tester sends GET /repos/octocat/Hello-World/issues/999999 | The response is 404 with message Not Found, documentation_url and status 404 | Not Run |  |

## 4. Issues: Query Parameter Validation

| ID | Title | Priority | Severity | Given | When | Then | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-023 | An invalid state value is rejected with a structured 422 | High | High | state is documented as open, closed or all | The tester sends GET /repos/octocat/Hello-World/issues?state=bogus | The response is 422 with message Validation Failed and an errors array whose first entry names field state, value bogus, a resource and a code, plus a documentation_url and status 422 | Not Run | This is the reference behaviour the other two enum parameters fail to match (BUG-01) |
| TC-024 | An invalid direction value is rejected | High | Medium | direction is documented as asc or desc only | The tester sends GET /repos/octocat/Hello-World/issues?direction=bogus&per_page=2 | The request is refused the same way state=bogus is refused, with 422 and an errors entry naming direction | Not Run | Look for BUG-01. On 21 December 2026 the request returned 200 with 2 issues and the parameter was silently ignored |
| TC-025 | An invalid sort value is rejected | High | Medium | sort is documented as created, updated or comments only | The tester sends GET /repos/octocat/Hello-World/issues?sort=bogus&per_page=2 | The request is refused with 422 and an errors entry naming sort | Not Run | Look for BUG-01. On 21 December 2026 the request returned 200 and the parameter was silently ignored |
| TC-026 | A malformed since value is rejected with the expected format | Medium | Medium | since takes an ISO 8601 timestamp | The tester sends GET /repos/octocat/Hello-World/issues?since=notadate | The response is 422 and the message states the ISO 8601 format including YYYY-MM-DDTHH:MM:SSZ | Not Run | This is the strictness the numeric parameters do not have (BUG-06) |
| TC-027 | A non-numeric per_page is rejected | Medium | Low | per_page takes an integer | The tester sends GET /repos/octocat/Hello-World/issues?per_page=abc | The request is refused with a 422 that names per_page, or the response documents a fallback; a caller never silently receives a different page size than it asked for | Not Run | Look for BUG-06. On 21 December 2026 the request returned 200 with the default 30 items and no error |
| TC-028 | per_page=0 is rejected | Medium | Low | per_page takes a positive integer | The tester sends GET /repos/octocat/Hello-World/issues?per_page=0 | The request is refused, or the response states which page size was applied instead of 0 | Not Run | Look for BUG-06. On 21 December 2026 the request returned 200 with the default 30 items |
| TC-029 | per_page above the maximum is clamped to 100 | Medium | Low | The documented maximum for per_page is 100 | The tester sends GET /repos/octocat/Hello-World/issues?per_page=101 | The response is 200 with 100 items, and the next link in the Link header is rewritten to per_page=100 | Not Run | The clamp itself works in core; the Link header is not rewritten in search (BUG-05) |

## 5. Pagination

| ID | Title | Priority | Severity | Given | When | Then | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-030 | Page 2 with page and per_page returns a full page | High | High | The repository has more than 3 issues | The tester sends GET /repos/octocat/Hello-World/issues?per_page=3&page=2 | The response is 200 with exactly 3 items that differ from page 1 | Not Run |  |
| TC-031 | The Link header offers next and prev | High | Medium | A paginated response is available | The tester reads the Link response header | The header contains a rel=next and a rel=prev URL, each absolute | Not Run |  |
| TC-032 | The next link keeps the resource path and one pagination scheme | High | Medium | The Link header from page 2 of issues is available | The tester inspects the rel=next URL | The URL addresses the same resource as the request that produced it and carries either page= or after=, not both | Not Run | Look for BUG-02. On 21 December 2026 the next URL was https://api.github.com/repositories/1296269/issues?per_page=3&page=3&after=..., so the path changed to the numeric repository form and both schemes were present |
| TC-033 | Following the next link returns the following page | High | High | The rel=next URL from page 2 of issues is available | The tester requests that URL exactly as the header gives it | The response is 200 with 3 items and the first item is not the first item of page 2 | Not Run | The link is still usable even though the path changes; the suite rebuilds the request from the path and the two query values it parsed out of the header |
| TC-034 | A very large page number is refused with a documented error | Medium | Medium | The repository has far fewer than 99,999 pages | The tester sends GET /repos/octocat/Hello-World/issues?page=99999 | The response is a documented 4xx that the pagination guide warns about, and following the Link header still works for the same data | Not Run | Look for BUG-02. On 21 December 2026 the response was 422 saying page pagination is not supported for large datasets, a limit the pagination guide does not mention |

## 6. Pull Requests and Commits

| ID | Title | Priority | Severity | Given | When | Then | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-035 | state=all returns open and closed pull requests | Medium | Medium | The repository has both open and closed pull requests | The tester sends GET /repos/octocat/Hello-World/pulls?state=all&per_page=2 | The response is 200 with at most 2 pulls, and every pull has number, state open or closed, head.ref, base.ref and user.login | Not Run | state=all is the only way to see closed pulls on this endpoint |
| TC-036 | One pull request matches the number that was requested | Medium | Medium | A pull number was read from the pull list | The tester sends GET /repos/octocat/Hello-World/pulls/{number} | The response is 200, number equals the requested number, head.sha is a 40-character hexadecimal sha and base.ref is a branch name | Not Run | Chained from TC-035. Note that pull 1347 does not exist in this repository, so the number has to come from the list |
| TC-037 | merged and merged_at agree with each other | Medium | Low | A single pull request response is available | The tester compares merged with merged_at | When merged is true merged_at is a timestamp, and when merged is false merged_at is null | Not Run |  |
| TC-038 | Every commit in the list carries a full sha and a message | High | Medium | The repository has commits | The tester sends GET /repos/octocat/Hello-World/commits?per_page=2 | The response is 200 with at most 2 commits, each with a 40-character hexadecimal sha, commit.message, commit.author.date and a parents array | Not Run |  |
| TC-039 | A single commit adds files and stats that add up | Medium | Medium | A commit sha was read from the commit list | The tester sends GET /repos/octocat/Hello-World/commits/{sha} | The response is 200, sha equals the requested sha, files is an array, commit.tree.sha is a 40-character sha, and stats.total equals stats.additions plus stats.deletions | Not Run | The list view leaves files out; the detail view adds it |

## 7. Users

| ID | Title | Priority | Severity | Given | When | Then | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-040 | GET a user returns the documented fields | Medium | Medium | The account octocat exists | The tester sends GET /users/octocat | The response is 200 with login, id, type, site_admin, public_repos, public_gists, followers, created_at, html_url and avatar_url, each with the documented type | Not Run |  |
| TC-041 | html_url is built from the login and counts are non-negative | Low | Low | A user response is available | The tester compares html_url with https://github.com/ plus login, and reviews the counts | html_url matches, type reads User, and public_repos, public_gists, followers and following are all zero or more | Not Run | Follower counts change, so no exact number is asserted |
| TC-042 | Page 2 of a user's repositories stays with that user and is public | Medium | Medium | The login was read from the previous request | The tester sends GET /users/octocat/repos?per_page=2&page=2 | The response is 200 with at most 2 repositories, every full_name starts with the login, owner.login matches and private is false | Not Run |  |
| TC-043 | A user that does not exist returns the standard 404 | Medium | Low | The login this-user-does-not-exist-xyz123 does not exist | The tester sends GET /users/this-user-does-not-exist-xyz123 | The response is 404 with message Not Found, documentation_url and status 404 | Not Run |  |

## 8. Search

| ID | Title | Priority | Severity | Given | When | Then | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-044 | Search repositories returns the search envelope | High | High | No token is configured | The tester sends GET /search/repositories?q=postman+in:name&per_page=2 | The response is 200 with total_count as a number, incomplete_results as a boolean and items as an array of 2 hits, and total_count is at least the number of items | Not Run | The envelope is not the plain array the rest of the API returns |
| TC-045 | Every search hit carries a relevance score | Medium | Low | A search response is available | The tester reviews the items | Each hit has full_name, id and a numeric score, which the resource endpoints do not return | Not Run |  |
| TC-046 | Search issues honours a repository qualifier | Medium | Medium | The qualifier repo:octocat/Hello-World is used | The tester sends GET /search/issues?q=repo:octocat/Hello-World+is:issue&per_page=2 | The response is 200, every hit has number, state open or closed, and a repository_url that points at octocat/Hello-World | Not Run |  |
| TC-047 | Search users returns stubs, not full user objects | Low | Low | A user search response is available | The tester reviews the items | Each hit has login, id and score, and does not carry public_repos, so a client cannot treat a search hit as a full user | Not Run |  |
| TC-048 | Search requests are counted on the search bucket | Medium | Medium | No token is configured | The tester sends a request to /search/repositories and reads the response headers | X-RateLimit-Resource reads search and X-RateLimit-Limit reads 10, which is the documented unauthenticated search limit of 10 requests a minute | Not Run | The search bucket is separate from core and much smaller, which is why the suite spaces its search requests |
| TC-049 | Code search without a token returns 401 | High | Medium | No token is configured and the request is set to No Auth | The tester sends GET /search/code?q=addClass+in:file+repo:octocat/Hello-World | The response is 401 with message Requires authentication and status 401 | Not Run | Look for BUG-03. /rate_limit advertises a usable code_search bucket for the same unauthenticated caller |
| TC-050 | A qualifier-only commit search is refused with a clear message | Medium | Low | The query uses a repository qualifier and no search text | The tester sends GET /search/commits?q=repo:octocat/Hello-World | The response is 422 with message Validation Failed and an errors entry on field q saying search text is required | Not Run | Look for BUG-04. The documentation_url on this 422 is the legacy /v3/search/ path |
| TC-051 | Search rewrites per_page in its Link header | Medium | Low | per_page is documented as capped at 100 | The tester sends GET /search/repositories?q=test&per_page=101 | The response is 200 with 100 items and the rel=next URL carries per_page=100 | Not Run | Look for BUG-05. On 21 December 2026 the items were clamped to 100 but the Link header still said per_page=101 |

## 9. Auth Failures

| ID | Title | Priority | Severity | Given | When | Then | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-052 | An unauthenticated /user returns 401 Requires authentication | High | High | The request is set to No Auth so no token is sent | The tester sends GET /user | The response is 401 with message Requires authentication, a documentation_url and status 401 | Not Run | Requires authentication and Not Found are different answers and a client has to tell them apart |
| TC-053 | An invalid token returns 401 Bad credentials | High | High | The request sends Authorization: Bearer with a made-up token | The tester sends GET /user | The response is 401 with message Bad credentials, which is not Requires authentication | Not Run | The different message proves the header was read and rejected, which is the case a client answers by asking for a new token rather than a login |
| TC-054 | Every 401 body uses the same three-field error shape | Medium | Medium | A 401 response is available | The tester inspects the body | The body has message, documentation_url and status, with status repeating the HTTP code as a string | Not Run |  |

## 10. Conditional Requests

| ID | Title | Priority | Severity | Given | When | Then | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-055 | A 200 read returns an ETag that can be reused | Medium | Medium | No token is configured | The tester sends GET /repos/octocat/Hello-World and stores the ETag | The response is 200 with a non-empty ETag header | Not Run |  |
| TC-056 | Sending the ETag back returns 304 with an empty body | High | Medium | The ETag from the previous read is available | The tester sends GET /repos/octocat/Hello-World with If-None-Match set to that ETag | The response is 304, the ETag comes back unchanged and the body is empty | Not Run | A 304 is a success for a cache-aware client, not an error |
| TC-057 | A client must not parse the 304 body as JSON | Medium | Low | A 304 response is available | The tester tries to parse its body as JSON | Parsing fails because the body is empty, so a suite that calls a JSON parser on every response breaks here | Not Run | The collection asserts this by expecting the parse to throw |

## 11. Error Bodies and Documentation Links

| ID | Title | Priority | Severity | Given | When | Then | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-058 | 422 and 404 on the same resource share one error shape | Medium | Medium | Both a 422 from state=bogus and a 404 from a missing issue are available | The tester compares the two bodies | Both carry message, documentation_url and status, and both documentation_url values point at docs.github.com | Not Run |  |
| TC-059 | Error documentation links use the current documentation path | Medium | Low | The 422 from state=bogus, the 404 from a missing issue and the 422 from a qualifier-only commit search are available | The tester compares their documentation_url values | Every documentation_url points at the current /rest/ documentation for the operation that failed, on one consistent path scheme | Not Run | Look for BUG-04. On 21 December 2026 the state=bogus 422 and the commit search 422 both used the legacy /v3/ path while the issue 404 used /rest/issues/issues#get-an-issue |
