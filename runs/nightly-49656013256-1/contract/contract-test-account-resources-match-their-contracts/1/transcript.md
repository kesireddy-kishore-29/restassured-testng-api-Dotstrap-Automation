# Transcript: Account, token and public profile match their schemas

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#accountResourcesMatchTheirContracts` |
| Features | FEAT-CONTRACT-01, FEAT-ACCT-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 336 | `qa-4fa25463-70f0-4654-bfbb-ab2297f7007d` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-b3a180c9-57c6-4f0d-b522-4bb0f297cd0a` |
| 3 | `POST /v1/auth/token` | 200 | 36 | `qa-1bc87cbd-28e1-46c4-b7b3-c8b1b5223a55` |
| 4 | `POST /v1/auth/token` | 200 | 27 | `qa-fd1db252-f8de-417c-80ff-fbfe5d4b727c` |
| 5 | `GET /v1/accounts/me` | 200 | 19 | `qa-952f2680-c2a3-4be3-964a-8015ff564eb8` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 29 | `qa-23fef9e2-5b42-4ccf-8b1b-06a8591d3268` |
| 7 | `POST /v1/auth/token` | 200 | 11 | `qa-8b4352d6-95cc-4120-861d-e62395588eaa` |
| 8 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-3c8e5fc7-7e32-4b74-91c4-90fd48f65810` |
| 9 | `POST /v1/auth/token` | 401 | 7 | `qa-a98e5972-b938-482d-9beb-90a1b9b3929d` |
| 10 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-3c38d2b6-bb27-497d-a3cf-95db3f2555ba` |
| 11 | `POST /v1/auth/token` | 401 | 4 | `qa-dab17400-d400-44e0-b758-81cfd1145e19` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4fa25463-70f0-4654-bfbb-ab2297f7007d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fa25463-70f0-4654-bfbb-ab2297f7007d
Content-Type: application/json

--- request body ---
{"handle":"qa-60ae8c75d323","displayName":"QA 60ae8c75d323","password":"****","region":"eu"}

--- response: 201 in 336 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-4fa25463-70f0-4654-bfbb-ab2297f7007d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-60ae8c75d323
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d8a11c96-1a83-4fab-827c-b36198522e5b","handle":"qa-60ae8c75d323","displayName":"QA 60ae8c75d323","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.414010032Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b3a180c9-57c6-4f0d-b522-4bb0f297cd0a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3a180c9-57c6-4f0d-b522-4bb0f297cd0a
Content-Type: application/json

--- request body ---
{"handle":"qa-ccd6cf06e11d","displayName":"QA ccd6cf06e11d","password":"****","region":"us"}

--- response: 201 in 25 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3a180c9-57c6-4f0d-b522-4bb0f297cd0a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-ccd6cf06e11d
X-Served-Region: us
Content-Length: 181

{"id":"acc_bb957e7b-5acd-43d5-b598-7a4f070d1ac4","handle":"qa-ccd6cf06e11d","displayName":"QA ccd6cf06e11d","region":"us","role":"user","createdAt":"2026-12-15T21:50:24.693397810Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1bc87cbd-28e1-46c4-b7b3-c8b1b5223a55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1bc87cbd-28e1-46c4-b7b3-c8b1b5223a55
Content-Type: application/json

--- request body ---
{"handle":"qa-60ae8c75d323","password":"****"}

--- response: 200 in 36 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-1bc87cbd-28e1-46c4-b7b3-c8b1b5223a55
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d8a11c96-1a83-4fab-827c-b36198522e5b"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-fd1db252-f8de-417c-80ff-fbfe5d4b727c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd1db252-f8de-417c-80ff-fbfe5d4b727c
Content-Type: application/json

--- request body ---
{"handle":"qa-60ae8c75d323","password":"****"}

--- response: 200 in 27 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd1db252-f8de-417c-80ff-fbfe5d4b727c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d8a11c96-1a83-4fab-827c-b36198522e5b"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-952f2680-c2a3-4be3-964a-8015ff564eb8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-952f2680-c2a3-4be3-964a-8015ff564eb8
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-952f2680-c2a3-4be3-964a-8015ff564eb8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d8a11c96-1a83-4fab-827c-b36198522e5b","handle":"qa-60ae8c75d323","displayName":"QA 60ae8c75d323","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.414010032Z"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-ccd6cf06e11d
correlation: qa-23fef9e2-5b42-4ccf-8b1b-06a8591d3268

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23fef9e2-5b42-4ccf-8b1b-06a8591d3268
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-23fef9e2-5b42-4ccf-8b1b-06a8591d3268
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
X-Served-Region: eu
Content-Length: 74

{"handle":"qa-ccd6cf06e11d","displayName":"QA ccd6cf06e11d","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-8b4352d6-95cc-4120-861d-e62395588eaa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b4352d6-95cc-4120-861d-e62395588eaa
Content-Type: application/json

--- request body ---
{"handle":"qa-ccd6cf06e11d","password":"****"}

--- response: 200 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b4352d6-95cc-4120-861d-e62395588eaa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bb957e7b-5acd-43d5-b598-7a4f070d1ac4"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3c8e5fc7-7e32-4b74-91c4-90fd48f65810

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c8e5fc7-7e32-4b74-91c4-90fd48f65810
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3c8e5fc7-7e32-4b74-91c4-90fd48f65810
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: us
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-a98e5972-b938-482d-9beb-90a1b9b3929d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a98e5972-b938-482d-9beb-90a1b9b3929d
Content-Type: application/json

--- request body ---
{"handle":"qa-ccd6cf06e11d","password":"****"}

--- response: 401 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a98e5972-b938-482d-9beb-90a1b9b3929d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a98e5972-b938-482d-9beb-90a1b9b3929d"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3c38d2b6-bb27-497d-a3cf-95db3f2555ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c38d2b6-bb27-497d-a3cf-95db3f2555ba
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3c38d2b6-bb27-497d-a3cf-95db3f2555ba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-dab17400-d400-44e0-b758-81cfd1145e19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dab17400-d400-44e0-b758-81cfd1145e19
Content-Type: application/json

--- request body ---
{"handle":"qa-60ae8c75d323","password":"****"}

--- response: 401 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dab17400-d400-44e0-b758-81cfd1145e19
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dab17400-d400-44e0-b758-81cfd1145e19"}
```
