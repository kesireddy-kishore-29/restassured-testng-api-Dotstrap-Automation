# Transcript: Requests are served by the home region, whichever edge they arrive at [IN, eu]

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#servedByTheHomeRegionFromAnyEdge[0]` |
| Features | FEAT-REGION-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 430 | `qa-45d07fe0-0303-41a8-bb94-4484d0c804b0` |
| 2 | `POST /v1/auth/token` | 200 | 95 | `qa-3f02bc98-a15f-428a-bde5-16ab32c03b6e` |
| 3 | `GET /v1/accounts/me` | 200 | 48 | `qa-4a6bf312-76c8-4ff5-a35b-a726d5805ac7` |
| 4 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-23cd3424-c76b-450a-8201-ed54f14fc563` |
| 5 | `POST /v1/auth/token` | 401 | 24 | `qa-cfc3b72b-dcbc-4291-9486-31fcec6b436a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-45d07fe0-0303-41a8-bb94-4484d0c804b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45d07fe0-0303-41a8-bb94-4484d0c804b0
Content-Type: application/json

--- request body ---
{"handle":"qa-e9b93b825291","displayName":"QA e9b93b825291","password":"****","region":"in"}

--- response: 201 in 430 ms ---
Date: Thu, 31 Dec 2026 09:35:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-45d07fe0-0303-41a8-bb94-4484d0c804b0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-e9b93b825291
X-Served-Region: in
Content-Length: 181

{"id":"acc_1c2008ec-4356-418c-bfd6-70d0eb3b838a","handle":"qa-e9b93b825291","displayName":"QA e9b93b825291","region":"in","role":"user","createdAt":"2026-12-31T09:35:30.862710144Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-3f02bc98-a15f-428a-bde5-16ab32c03b6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f02bc98-a15f-428a-bde5-16ab32c03b6e
Content-Type: application/json

--- request body ---
{"handle":"qa-e9b93b825291","password":"****"}

--- response: 200 in 95 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f02bc98-a15f-428a-bde5-16ab32c03b6e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1c2008ec-4356-418c-bfd6-70d0eb3b838a"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-4a6bf312-76c8-4ff5-a35b-a726d5805ac7

--- request headers ---
Accept: application/json
X-Edge-Region: eu
X-Correlation-Id: qa-4a6bf312-76c8-4ff5-a35b-a726d5805ac7
Content-Type: application/json

--- response: 200 in 48 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a6bf312-76c8-4ff5-a35b-a726d5805ac7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
X-Edge-Region: eu
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: in
Content-Length: 181

{"id":"acc_1c2008ec-4356-418c-bfd6-70d0eb3b838a","handle":"qa-e9b93b825291","displayName":"QA e9b93b825291","region":"in","role":"user","createdAt":"2026-12-31T09:35:30.862710144Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-23cd3424-c76b-450a-8201-ed54f14fc563

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23cd3424-c76b-450a-8201-ed54f14fc563
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-23cd3424-c76b-450a-8201-ed54f14fc563
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 10
X-Served-Region: in
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-cfc3b72b-dcbc-4291-9486-31fcec6b436a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfc3b72b-dcbc-4291-9486-31fcec6b436a
Content-Type: application/json

--- request body ---
{"handle":"qa-e9b93b825291","password":"****"}

--- response: 401 in 24 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cfc3b72b-dcbc-4291-9486-31fcec6b436a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cfc3b72b-dcbc-4291-9486-31fcec6b436a"}
```
