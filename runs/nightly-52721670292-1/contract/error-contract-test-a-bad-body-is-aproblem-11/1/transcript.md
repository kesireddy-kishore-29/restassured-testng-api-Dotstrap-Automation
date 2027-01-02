# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[11]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-7064c576-f430-477d-9ebb-62364d5930e8` |
| 2 | `POST /v1/accounts` | 201 | 15 | `qa-e38333a4-846f-4445-9f04-aa96665dff2d` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-6bb6f8ce-32b2-4fcc-a0a8-0ffa162fa2ed` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-a71174ee-298d-48a8-8973-af95d2b3dce1` |
| 5 | `POST /v1/conversations` | 422 | 6 | `qa-7f14f52c-73cf-4cdf-bbfb-27d16877a064` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-19ab4035-b266-46ba-9619-1bd6c58251ec` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-84425ec8-6a75-4576-9ca1-450d7d4cf61e` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-6cdf34e6-e2a8-4592-8dc8-76458fb092be` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-f53b4541-3ebf-4147-b6e3-a35028061cf7` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-4bf2d80c-2267-491d-9297-89fdb86e82bf` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7064c576-f430-477d-9ebb-62364d5930e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7064c576-f430-477d-9ebb-62364d5930e8
Content-Type: application/json

--- request body ---
{"handle":"qa-ff744cb05608","displayName":"QA ff744cb05608","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-7064c576-f430-477d-9ebb-62364d5930e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 416
RateLimit-Reset: 8
Location: /v1/accounts/qa-ff744cb05608
X-Served-Region: eu
Content-Length: 181

{"id":"acc_06d4e654-d318-4682-ac12-1be70f043f1a","handle":"qa-ff744cb05608","displayName":"QA ff744cb05608","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.680953172Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e38333a4-846f-4445-9f04-aa96665dff2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e38333a4-846f-4445-9f04-aa96665dff2d
Content-Type: application/json

--- request body ---
{"handle":"qa-73dacf246677","displayName":"QA 73dacf246677","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-e38333a4-846f-4445-9f04-aa96665dff2d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 412
RateLimit-Reset: 8
Location: /v1/accounts/qa-73dacf246677
X-Served-Region: eu
Content-Length: 181

{"id":"acc_65be930a-177c-4cd5-8b88-1c2b6ae1e03d","handle":"qa-73dacf246677","displayName":"QA 73dacf246677","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.711937497Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6bb6f8ce-32b2-4fcc-a0a8-0ffa162fa2ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6bb6f8ce-32b2-4fcc-a0a8-0ffa162fa2ed
Content-Type: application/json

--- request body ---
{"handle":"qa-ff744cb05608","password":"****"}

--- response: 200 in 22 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-6bb6f8ce-32b2-4fcc-a0a8-0ffa162fa2ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 411
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06d4e654-d318-4682-ac12-1be70f043f1a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a71174ee-298d-48a8-8973-af95d2b3dce1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a71174ee-298d-48a8-8973-af95d2b3dce1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-73dacf246677","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-a71174ee-298d-48a8-8973-af95d2b3dce1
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
Location: /v1/conversations/cnv_ca0f523f-e223-4106-9677-6cee5fa898de
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ca0f523f-e223-4106-9677-6cee5fa898de","subject":"Error contract","status":"open","region":"eu","participants":["qa-ff744cb05608","qa-73dacf246677"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:18.764990303Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-7f14f52c-73cf-4cdf-bbfb-27d16877a064

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f14f52c-73cf-4cdf-bbfb-27d16877a064
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-73dacf246677","subject":" ","message":"Hi"}

--- response: 422 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7f14f52c-73cf-4cdf-bbfb-27d16877a064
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations","correlationId":"qa-7f14f52c-73cf-4cdf-bbfb-27d16877a064","errors":[{"field":"subject","message":"1-120 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-19ab4035-b266-46ba-9619-1bd6c58251ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19ab4035-b266-46ba-9619-1bd6c58251ec
Content-Type: application/json

--- request body ---
{"handle":"qa-73dacf246677","password":"****"}

--- response: 200 in 28 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-19ab4035-b266-46ba-9619-1bd6c58251ec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 392
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_65be930a-177c-4cd5-8b88-1c2b6ae1e03d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-84425ec8-6a75-4576-9ca1-450d7d4cf61e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84425ec8-6a75-4576-9ca1-450d7d4cf61e
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-84425ec8-6a75-4576-9ca1-450d7d4cf61e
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
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-6cdf34e6-e2a8-4592-8dc8-76458fb092be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6cdf34e6-e2a8-4592-8dc8-76458fb092be
Content-Type: application/json

--- request body ---
{"handle":"qa-73dacf246677","password":"****"}

--- response: 401 in 21 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6cdf34e6-e2a8-4592-8dc8-76458fb092be
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 382
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6cdf34e6-e2a8-4592-8dc8-76458fb092be"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f53b4541-3ebf-4147-b6e3-a35028061cf7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f53b4541-3ebf-4147-b6e3-a35028061cf7
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f53b4541-3ebf-4147-b6e3-a35028061cf7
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-4bf2d80c-2267-491d-9297-89fdb86e82bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4bf2d80c-2267-491d-9297-89fdb86e82bf
Content-Type: application/json

--- request body ---
{"handle":"qa-ff744cb05608","password":"****"}

--- response: 401 in 15 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4bf2d80c-2267-491d-9297-89fdb86e82bf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 375
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4bf2d80c-2267-491d-9297-89fdb86e82bf"}
```
