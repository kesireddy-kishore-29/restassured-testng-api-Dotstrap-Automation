# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/auth/token]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[0]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 468 | `qa-ea778bb0-1bc8-45c6-8942-061f5fe54151` |
| 2 | `POST /v1/accounts` | 201 | 21 | `qa-b15318ca-8c48-46bc-ac93-78b7d4febec8` |
| 3 | `POST /v1/auth/token` | 200 | 62 | `qa-38eae765-f694-4fbe-b0af-84ba5aba4ce0` |
| 4 | `POST /v1/conversations` | 201 | 71 | `qa-010588cc-3058-45d3-9606-58140e37cbaf` |
| 5 | `POST /v1/auth/token` | 503 | 18 | `qa-e6e1828f-a59e-4db5-b745-0dd52d1bbee9` |
| 6 | `POST /v1/auth/token` | 200 | 49 | `qa-a95edb49-ec70-4756-9b26-a3ac5b750518` |
| 7 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-4180518d-f1e0-4c5e-9ccd-43af34351aa6` |
| 8 | `POST /v1/auth/token` | 401 | 24 | `qa-4091ef44-4617-41d1-b252-885c0f725e5e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 33 | `qa-7f34612e-0876-4461-8e7a-7aabe5910c80` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-b536fab5-6ee5-46b9-936f-fae861a38922` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ea778bb0-1bc8-45c6-8942-061f5fe54151

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea778bb0-1bc8-45c6-8942-061f5fe54151
Content-Type: application/json

--- request body ---
{"handle":"qa-f9d1cbf08bba","displayName":"QA f9d1cbf08bba","password":"****","region":"eu"}

--- response: 201 in 468 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea778bb0-1bc8-45c6-8942-061f5fe54151
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Location: /v1/accounts/qa-f9d1cbf08bba
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0d252f92-dfae-4b4f-bad1-58d078de820f","handle":"qa-f9d1cbf08bba","displayName":"QA f9d1cbf08bba","region":"eu","role":"user","createdAt":"2026-12-28T09:57:22.948755923Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b15318ca-8c48-46bc-ac93-78b7d4febec8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b15318ca-8c48-46bc-ac93-78b7d4febec8
Content-Type: application/json

--- request body ---
{"handle":"qa-1ee858e03b5c","displayName":"QA 1ee858e03b5c","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-b15318ca-8c48-46bc-ac93-78b7d4febec8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Location: /v1/accounts/qa-1ee858e03b5c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ab8b7ece-4027-4128-9c27-32a76b7edba2","handle":"qa-1ee858e03b5c","displayName":"QA 1ee858e03b5c","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.331499556Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-38eae765-f694-4fbe-b0af-84ba5aba4ce0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38eae765-f694-4fbe-b0af-84ba5aba4ce0
Content-Type: application/json

--- request body ---
{"handle":"qa-f9d1cbf08bba","password":"****"}

--- response: 200 in 62 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-38eae765-f694-4fbe-b0af-84ba5aba4ce0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0d252f92-dfae-4b4f-bad1-58d078de820f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-010588cc-3058-45d3-9606-58140e37cbaf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-010588cc-3058-45d3-9606-58140e37cbaf
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1ee858e03b5c","subject":"Error contract","message":"Hi"}

--- response: 201 in 71 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-010588cc-3058-45d3-9606-58140e37cbaf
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
Location: /v1/conversations/cnv_e711b063-eb12-47f4-82ba-e8737b084c29
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e711b063-eb12-47f4-82ba-e8737b084c29","subject":"Error contract","status":"open","region":"eu","participants":["qa-f9d1cbf08bba","qa-1ee858e03b5c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:23.550273472Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-e6e1828f-a59e-4db5-b745-0dd52d1bbee9

--- request headers ---
Accept: application/json
X-Fault-Key: 0f6479ce-a12b-4e3d-9c2a-c825451dddc8
X-Fault: unavailable-once
X-Correlation-Id: qa-e6e1828f-a59e-4db5-b745-0dd52d1bbee9
Content-Type: application/json

--- request body ---
{"handle":"qa-f9d1cbf08bba","password":"****"}

--- response: 503 in 18 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e6e1828f-a59e-4db5-b745-0dd52d1bbee9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 258

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/auth/token","correlationId":"qa-e6e1828f-a59e-4db5-b745-0dd52d1bbee9"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a95edb49-ec70-4756-9b26-a3ac5b750518

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a95edb49-ec70-4756-9b26-a3ac5b750518
Content-Type: application/json

--- request body ---
{"handle":"qa-1ee858e03b5c","password":"****"}

--- response: 200 in 49 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-a95edb49-ec70-4756-9b26-a3ac5b750518
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 547
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ab8b7ece-4027-4128-9c27-32a76b7edba2"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4180518d-f1e0-4c5e-9ccd-43af34351aa6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4180518d-f1e0-4c5e-9ccd-43af34351aa6
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4180518d-f1e0-4c5e-9ccd-43af34351aa6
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
correlation: qa-4091ef44-4617-41d1-b252-885c0f725e5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4091ef44-4617-41d1-b252-885c0f725e5e
Content-Type: application/json

--- request body ---
{"handle":"qa-1ee858e03b5c","password":"****"}

--- response: 401 in 24 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4091ef44-4617-41d1-b252-885c0f725e5e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 535
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4091ef44-4617-41d1-b252-885c0f725e5e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7f34612e-0876-4461-8e7a-7aabe5910c80

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f34612e-0876-4461-8e7a-7aabe5910c80
Content-Type: application/json

--- response: 204 in 33 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7f34612e-0876-4461-8e7a-7aabe5910c80
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-b536fab5-6ee5-46b9-936f-fae861a38922

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b536fab5-6ee5-46b9-936f-fae861a38922
Content-Type: application/json

--- request body ---
{"handle":"qa-f9d1cbf08bba","password":"****"}

--- response: 401 in 17 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b536fab5-6ee5-46b9-936f-fae861a38922
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 524
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b536fab5-6ee5-46b9-936f-fae861a38922"}
```
