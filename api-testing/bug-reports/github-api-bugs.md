# Bug Reports - GitHub REST API: Contract Inconsistencies

| | |
| --- | --- |
| **Application** | GitHub REST API (v3) |
| **Base URL** | https://api.github.com |
| **Type** | API, black box, read-only |
| **Environment** | Unauthenticated (no token), https://api.github.com, X-GitHub-Api-Version 2022-11-28, curl and Newman 6.2.3, Cairo, 21 December 2026 |
| **Reported** | 21 December 2026 |
| **Reports** | 6 |

Six defects found while testing the read-only endpoints of the GitHub REST API. Every report gives the exact requests to re-run it, and every claim in it was reproduced against the live API on 21 December 2026. Nothing authenticated, nothing written, no load.

| ID | Title | Status | Priority | Severity |
| --- | --- | --- | --- | --- |
| [BUG-01](#bug-01) | Unknown direction and sort values are accepted with 200 and silently ignored while state=bogus returns 422 on the same endpoint | Open | High | Medium |
| [BUG-02](#bug-02) | The issues Link header rewrites the path and mixes page= with after=, and page=99999 returns a 422 the pagination guide does not warn about | Open | Medium | Medium |
| [BUG-03](#bug-03) | /rate_limit advertises a code_search bucket identical to core while /search/code returns 401 Requires authentication | Open | Medium | Low |
| [BUG-04](#bug-04) | Error documentation_url mixes the legacy /v3/ path with the current /rest/ path on the same resource | Open | Low | Low |
| [BUG-05](#bug-05) | per_page=101 is clamped to 100 in core with the Link header rewritten, but search keeps per_page=101 in its Link header | Open | Low | Low |
| [BUG-06](#bug-06) | per_page=abc and per_page=0 silently fall back to the default of 30 while since=notadate returns a clear 422 | Open | Low | Low |

Severity is the impact on a client that integrates with the API when the defect is hit. Priority is how soon it should be fixed, which also weighs how many clients hit it and how silently it fails.

---


## BUG-01
### Unknown direction and sort values are accepted with 200 and silently ignored while state=bogus returns 422 on the same endpoint

| Field | Value |
| --- | --- |
| **Status** | Open |
| **Assignees** | Mostafa Bahgat |
| **Priority** | High |
| **Severity** | Medium |
| **Area** | Issues - query parameter validation |
| **Environment** | Unauthenticated (no token), https://api.github.com, X-GitHub-Api-Version 2022-11-28, curl and Newman 6.2.3, Cairo, 21 December 2026 |
| **Reproducibility** | Consistent: reproduced on two separate passes on 21 December 2026, once with curl and once through the Newman run of the collection |

**Description:**

Given a caller lists issues on GET /repos/octocat/Hello-World/issues and sends an unknown value for a documented enum parameter

When direction=bogus or sort=bogus is sent, the endpoint answers 200 and ignores the parameter, while state=bogus on the same endpoint answers 422 Validation Failed

Then a client that mistypes direction or sort gets the default ordering back with no error and no way to notice, while the same class of mistake on state is caught

**Steps:**

- send GET https://api.github.com/repos/octocat/Hello-World/issues?direction=bogus&per_page=2  
- observe 200 with 2 issues and no error in the body  
- send GET https://api.github.com/repos/octocat/Hello-World/issues?sort=bogus&per_page=2  
- observe 200 with 2 issues and no error in the body  
- send GET https://api.github.com/repos/octocat/Hello-World/issues?state=bogus&per_page=2  
- observe 422 with errors[0] = {value: bogus, resource: Issue, field: state, code: invalid}  

**Expected Result:**

state, sort and direction are all documented as fixed enums, so all three are validated the same way: a 422 with an errors entry naming the parameter. If any of them is meant to be ignored, that has to be documented, because a silently ignored sort changes the result order a client relies on.

**Notes:**

Evidence on 21 December 2026. state=bogus returned 422 with message Validation Failed, errors[0] field state, value bogus, code invalid, documentation_url https://docs.github.com/v3/issues/#list-issues. direction=bogus returned 200 with 2 issues. sort=bogus returned 200 with 2 issues. Impact: a client sending direction=ascending instead of asc, or sort=creation instead of created, gets the default order and treats it as the order it asked for. Covered by TC-024 and TC-025; pinned in the collection by the two tests named BUG-01 check.

---

## BUG-02
### The issues Link header rewrites the path and mixes page= with after=, and page=99999 returns a 422 the pagination guide does not warn about

| Field | Value |
| --- | --- |
| **Status** | Open |
| **Assignees** | Mostafa Bahgat |
| **Priority** | Medium |
| **Severity** | Medium |
| **Area** | Issues - pagination |
| **Environment** | Unauthenticated (no token), https://api.github.com, X-GitHub-Api-Version 2022-11-28, curl and Newman 6.2.3, Cairo, 21 December 2026 |
| **Reproducibility** | Consistent: reproduced on two separate passes on 21 December 2026, once with curl and once through the Newman run of the collection |

**Description:**

Given a caller pages through GET /repos/octocat/Hello-World/issues with per_page=3

When page 2 is requested, the rel=next URL in the Link header points at /repositories/1296269/issues instead of /repos/octocat/Hello-World/issues and carries both page=3 and an opaque after= cursor; requesting page=99999 returns 422 saying page pagination is not supported for large datasets

Then a client that reads the path from the Link header, or that builds page numbers itself, breaks: the path is a different form of the same resource, the two pagination schemes are mixed in one URL, and the page limit is undocumented

**Steps:**

- send GET https://api.github.com/repos/octocat/Hello-World/issues?per_page=3&page=2  
- read the Link response header: rel=next is https://api.github.com/repositories/1296269/issues?per_page=3&page=3&after=Y3Vyc29yOnYyOpLPAAABoo7wbTjPAAAAAaiYmuc%3D  
- notice the path is /repositories/1296269/issues and that page= and after= are both present  
- send GET https://api.github.com/repos/octocat/Hello-World/issues?page=99999  
- observe 422 with message Pagination with the page parameter is not supported for large datasets, please use cursor based pagination (after/before)  

**Expected Result:**

The Link header addresses the same resource as the request that produced it, using one pagination scheme per URL. If page-based pagination has an upper bound, the pagination guide states it, so a client knows before it hits a 422.

**Notes:**

Evidence on 21 December 2026. Page 2 returned issues 12026, 12024, 12023 and the next URL above. Following that URL exactly returned 200 with 12022, 12021, 12020, so the link works, but only if the client uses it verbatim. page=99999 returned 422 with documentation_url https://docs.github.com/rest/issues/issues#list-repository-issues. The pagination guide at docs.github.com/en/rest/using-the-rest-api/using-pagination-in-the-rest-api presents page with no upper bound and its own example Link header uses the /repositories/{id} form without a cursor. Impact: pagination clients that parse the path, or that compute page numbers, break on a repository whose issue count crosses whatever the undocumented threshold is. Covered by TC-032, TC-033 and TC-034; pinned by the two tests named BUG-02 check.

---

## BUG-03
### /rate_limit advertises a code_search bucket identical to core while /search/code returns 401 Requires authentication

| Field | Value |
| --- | --- |
| **Status** | Open |
| **Assignees** | Mostafa Bahgat |
| **Priority** | Medium |
| **Severity** | Low |
| **Area** | Rate limits - code search |
| **Environment** | Unauthenticated (no token), https://api.github.com, X-GitHub-Api-Version 2022-11-28, curl and Newman 6.2.3, Cairo, 21 December 2026 |
| **Reproducibility** | Consistent: reproduced on two separate passes on 21 December 2026, once with curl and once through the Newman run of the collection |

**Description:**

Given an unauthenticated caller reads its quota from GET /rate_limit

When the resources object is compared with what the caller can actually use, code_search is reported with the same 60 requests per hour as core, while GET /search/code answers 401 Requires authentication

Then the quota report describes a bucket the caller cannot spend, so a client that budgets its code search against 60 requests an hour is budgeting for calls that always fail

**Steps:**

- send GET https://api.github.com/rate_limit  
- read resources.code_search: limit 60, the same as resources.core  
- send GET https://api.github.com/search/code?q=addClass+in:file+repo:octocat/Hello-World  
- observe 401 with message Requires authentication  

**Expected Result:**

For an unauthenticated caller, the code_search bucket is reported as unavailable, for example limit 0, or code search works within the advertised 60. The search documentation states code search requires authentication, so the quota report and the endpoint should agree.

**Notes:**

Evidence on 21 December 2026. /rate_limit returned resources.code_search {limit: 60, remaining: 57, used: 3} next to resources.core {limit: 60, remaining: 57, used: 3}, while the search bucket correctly reported limit 10. The same request answered 401 {message: Requires authentication, documentation_url: https://docs.github.com/rest, status: 401}. Covered by TC-003 and TC-049; pinned by the test named BUG-03 check in the rate limit request.

---

## BUG-04
### Error documentation_url mixes the legacy /v3/ path with the current /rest/ path on the same resource

| Field | Value |
| --- | --- |
| **Status** | Open |
| **Assignees** | Mostafa Bahgat |
| **Priority** | Low |
| **Severity** | Low |
| **Area** | Errors - documentation links |
| **Environment** | Unauthenticated (no token), https://api.github.com, X-GitHub-Api-Version 2022-11-28, curl and Newman 6.2.3, Cairo, 21 December 2026 |
| **Reproducibility** | Consistent: reproduced on two separate passes on 21 December 2026, once with curl and once through the Newman run of the collection |

**Description:**

Given a caller triggers two errors on the issues resource, a 422 for state=bogus and a 404 for a missing issue

When the documentation_url of each response is read, the 422 points at https://docs.github.com/v3/issues/#list-issues and the 404 points at https://docs.github.com/rest/issues/issues#get-an-issue

Then the same resource documents its errors on two different URL schemes, and the legacy one lands on the general issues reference rather than the operation that failed

**Steps:**

- send GET https://api.github.com/repos/octocat/Hello-World/issues?state=bogus  
- read documentation_url: https://docs.github.com/v3/issues/#list-issues  
- send GET https://api.github.com/repos/octocat/Hello-World/issues/999999  
- read documentation_url: https://docs.github.com/rest/issues/issues#get-an-issue  
- send GET https://api.github.com/search/commits?q=repo:octocat/Hello-World  
- read documentation_url: https://docs.github.com/v3/search/  

**Expected Result:**

Every documentation_url points at the current /rest/ documentation for the operation that failed, on one consistent path scheme, so a client that surfaces the link to a developer sends them to the right page.

**Notes:**

Evidence on 21 December 2026, three responses from the same API version. The 422 on state=bogus and the 422 on the commit search both use /v3/, which is the legacy scheme; the 404 on the issue uses /rest/. Impact is on whoever follows the link: /v3/issues/#list-issues redirects to the general issues reference, not to the list-issues operation. Covered by TC-059 and TC-058; pinned by the test named BUG-04 check in the issue 404 request.

---

## BUG-05
### per_page=101 is clamped to 100 in core with the Link header rewritten, but search keeps per_page=101 in its Link header

| Field | Value |
| --- | --- |
| **Status** | Open |
| **Assignees** | Mostafa Bahgat |
| **Priority** | Low |
| **Severity** | Low |
| **Area** | Pagination - per_page clamping |
| **Environment** | Unauthenticated (no token), https://api.github.com, X-GitHub-Api-Version 2022-11-28, curl and Newman 6.2.3, Cairo, 21 December 2026 |
| **Reproducibility** | Consistent: reproduced on two separate passes on 21 December 2026, once with curl and once through the Newman run of the collection |

**Description:**

Given per_page is documented as capped at 100

When per_page=101 is sent to an issues endpoint and to a search endpoint, both return 100 items, but the core Link header is rewritten to per_page=100 while the search Link header still advertises per_page=101

Then a client that follows the search Link header keeps asking for a page size the API has already refused to honour, so the two endpoints disagree about the size of the same page

**Steps:**

- send GET https://api.github.com/repos/octocat/Hello-World/issues?per_page=101  
- observe 100 items and a rel=next URL containing per_page=100  
- send GET https://api.github.com/search/repositories?q=test&per_page=101  
- observe 100 items and rel=next and rel=last URLs still containing per_page=101  

**Expected Result:**

Search rewrites its Link header the way core does, so every URL it hands back describes a page size the API will honour.

**Notes:**

Evidence on 21 December 2026. Core next URL: https://api.github.com/repositories/1296269/issues?per_page=100&after=...&page=2. Search next URL: https://api.github.com/search/repositories?q=test&per_page=101&page=2, with rel=last also carrying per_page=101. Covered by TC-029 and TC-051; pinned by the test named BUG-05 check in the search request.

---

## BUG-06
### per_page=abc and per_page=0 silently fall back to the default of 30 while since=notadate returns a clear 422

| Field | Value |
| --- | --- |
| **Status** | Open |
| **Assignees** | Mostafa Bahgat |
| **Priority** | Low |
| **Severity** | Low |
| **Area** | Issues - query parameter validation |
| **Environment** | Unauthenticated (no token), https://api.github.com, X-GitHub-Api-Version 2022-11-28, curl and Newman 6.2.3, Cairo, 21 December 2026 |
| **Reproducibility** | Consistent: reproduced on two separate passes on 21 December 2026, once with curl and once through the Newman run of the collection |

**Description:**

Given a caller sends an invalid value for a query parameter on GET /repos/octocat/Hello-World/issues

When per_page=abc or per_page=0 is sent, the endpoint answers 200 with the default 30 items and no error, while since=notadate on the same endpoint answers 422 with the expected ISO 8601 format

Then the same endpoint validates one parameter strictly and another silently, so a client cannot tell an accepted page size from a rejected one

**Steps:**

- send GET https://api.github.com/repos/octocat/Hello-World/issues?per_page=abc  
- observe 200 with 30 items and no error  
- send GET https://api.github.com/repos/octocat/Hello-World/issues?per_page=0  
- observe 200 with 30 items and no error  
- send GET https://api.github.com/repos/octocat/Hello-World/issues?since=notadate  
- observe 422 with message The since parameter needs to be in ISO 8601 format: YYYY-MM-DDTHH:MM:SSZ  

**Expected Result:**

per_page is validated the way since is: a non-numeric or out-of-range value returns 422 naming the parameter and the accepted range, or the response documents the fallback so a caller can see which page size it got.

**Notes:**

Evidence on 21 December 2026. per_page=abc and per_page=0 both returned 200 with exactly 30 items. since=notadate returned 422 with documentation_url https://docs.github.com/rest/issues/issues#list-repository-issues. Impact: a caller that asks for 0 rows, for example to read only the total, receives 30 rows of data it did not ask for and may not be prepared to handle. Covered by TC-026, TC-027 and TC-028; pinned by the two tests named BUG-06 check.

---
