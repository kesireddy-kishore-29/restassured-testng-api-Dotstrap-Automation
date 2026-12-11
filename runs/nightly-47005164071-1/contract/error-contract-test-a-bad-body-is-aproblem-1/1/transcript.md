# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[1]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-05dcaea7-76e7-4bde-870f-23704cb9bb5d` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-44b4f566-0961-4a42-8c70-b5d19848ac6c` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-8e9bbd6a-eb82-4f37-908f-cbaa55d00c6f` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-0718dd4e-8d86-464b-875f-49bad0283e7a` |
| 5 | `POST /v1/auth/token` | 415 | 46 | `qa-3eb3102f-9609-45fa-8cad-dc49b7082c1c` |
| 6 | `POST /v1/auth/token` | 200 | 42 | `qa-58e9f828-451e-423d-a29d-c135a6cd96a3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-bceaf15c-738c-4ac8-827a-bab6eebe2537` |
| 8 | `POST /v1/auth/token` | 401 | 46 | `qa-28f93690-c5e9-44ed-8579-8a2f508deba3` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-39a81624-7abd-4484-9b0a-c7c58ee1e4cd` |
| 10 | `POST /v1/auth/token` | 401 | 40 | `qa-cbf3dd22-1d94-451c-acfa-bf3bebc5f58f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-05dcaea7-76e7-4bde-870f-23704cb9bb5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05dcaea7-76e7-4bde-870f-23704cb9bb5d
Content-Type: application/json

--- request body ---
{"handle":"qa-b5826d82528a","displayName":"QA b5826d82528a","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-05dcaea7-76e7-4bde-870f-23704cb9bb5d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Location: /v1/accounts/qa-b5826d82528a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_580833ff-ff36-401f-9385-260569196eab","handle":"qa-b5826d82528a","displayName":"QA b5826d82528a","region":"eu","role":"user","createdAt":"2026-12-03T00:40:39.907081458Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-44b4f566-0961-4a42-8c70-b5d19848ac6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44b4f566-0961-4a42-8c70-b5d19848ac6c
Content-Type: application/json

--- request body ---
{"handle":"qa-590f6ffc0f53","displayName":"QA 590f6ffc0f53","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-44b4f566-0961-4a42-8c70-b5d19848ac6c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 10
Location: /v1/accounts/qa-590f6ffc0f53
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5a29b036-64f0-42fc-8a2a-fbb3c2c04360","handle":"qa-590f6ffc0f53","displayName":"QA 590f6ffc0f53","region":"eu","role":"user","createdAt":"2026-12-03T00:40:39.956621431Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8e9bbd6a-eb82-4f37-908f-cbaa55d00c6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e9bbd6a-eb82-4f37-908f-cbaa55d00c6f
Content-Type: application/json

--- request body ---
{"handle":"qa-b5826d82528a","password":"****"}

--- response: 200 in 29 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e9bbd6a-eb82-4f37-908f-cbaa55d00c6f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 553
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_580833ff-ff36-401f-9385-260569196eab"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0718dd4e-8d86-464b-875f-49bad0283e7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0718dd4e-8d86-464b-875f-49bad0283e7a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-590f6ffc0f53","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-0718dd4e-8d86-464b-875f-49bad0283e7a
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
Location: /v1/conversations/cnv_c570cd6b-3b1c-4888-a4cd-4a6133b7d123
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c570cd6b-3b1c-4888-a4cd-4a6133b7d123","subject":"Error contract","status":"open","region":"eu","participants":["qa-b5826d82528a","qa-590f6ffc0f53"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:40.038327474Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-3eb3102f-9609-45fa-8cad-dc49b7082c1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3eb3102f-9609-45fa-8cad-dc49b7082c1c
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 46 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3eb3102f-9609-45fa-8cad-dc49b7082c1c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 536
RateLimit-Reset: 9
Content-Length: 254

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/auth/token","correlationId":"qa-3eb3102f-9609-45fa-8cad-dc49b7082c1c"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-58e9f828-451e-423d-a29d-c135a6cd96a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58e9f828-451e-423d-a29d-c135a6cd96a3
Content-Type: application/json

--- request body ---
{"handle":"qa-590f6ffc0f53","password":"****"}

--- response: 200 in 42 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-58e9f828-451e-423d-a29d-c135a6cd96a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 522
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5a29b036-64f0-42fc-8a2a-fbb3c2c04360"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bceaf15c-738c-4ac8-827a-bab6eebe2537

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bceaf15c-738c-4ac8-827a-bab6eebe2537
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bceaf15c-738c-4ac8-827a-bab6eebe2537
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
correlation: qa-28f93690-c5e9-44ed-8579-8a2f508deba3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28f93690-c5e9-44ed-8579-8a2f508deba3
Content-Type: application/json

--- request body ---
{"handle":"qa-590f6ffc0f53","password":"****"}

--- response: 401 in 46 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-28f93690-c5e9-44ed-8579-8a2f508deba3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 502
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-28f93690-c5e9-44ed-8579-8a2f508deba3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-39a81624-7abd-4484-9b0a-c7c58ee1e4cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39a81624-7abd-4484-9b0a-c7c58ee1e4cd
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-39a81624-7abd-4484-9b0a-c7c58ee1e4cd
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
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-cbf3dd22-1d94-451c-acfa-bf3bebc5f58f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbf3dd22-1d94-451c-acfa-bf3bebc5f58f
Content-Type: application/json

--- request body ---
{"handle":"qa-b5826d82528a","password":"****"}

--- response: 401 in 40 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cbf3dd22-1d94-451c-acfa-bf3bebc5f58f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 482
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cbf3dd22-1d94-451c-acfa-bf3bebc5f58f"}
```
