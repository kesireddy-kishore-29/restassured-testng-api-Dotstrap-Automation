# Transcript: The administrator gets the service statistics

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#theAdministratorGetsTheStatistics` |
| Features | FEAT-AUTHZ-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 14 | `qa-ae2f56ca-515d-4797-9086-d315db49d9b5` |
| 2 | `POST /v1/accounts` | 201 | 23 | `qa-b26a2da9-4d27-4c85-ada6-9cbe1cc227b6` |
| 3 | `POST /v1/auth/token` | 200 | 11 | `qa-46833afc-8b4f-46cc-910d-11381efba89f` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-0f62317f-d32b-4cb3-8d62-c53e5ecc15c2` |
| 5 | `POST /v1/auth/token` | 200 | 15 | `qa-02b5e751-91e7-4eb8-ad18-2b5b33f0a3d3` |
| 6 | `GET /v1/admin/stats` | 200 | 15 | `qa-de96e1da-2abe-449a-8821-d607f09ef1c8` |
| 7 | `POST /v1/auth/token` | 200 | 19 | `qa-3c645889-67d2-4374-81ac-839849dde5ef` |
| 8 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-aa15c5e2-89eb-4550-956d-458f46552a0a` |
| 9 | `POST /v1/auth/token` | 401 | 19 | `qa-2ee52e6d-4996-4466-b29a-87284bc63bdb` |
| 10 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-9cf23a0c-f7d6-4b65-a7bf-5b37e6ccca60` |
| 11 | `POST /v1/auth/token` | 401 | 12 | `qa-3c1e6316-197f-4fb0-9dd8-764e22e64872` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ae2f56ca-515d-4797-9086-d315db49d9b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae2f56ca-515d-4797-9086-d315db49d9b5
Content-Type: application/json

--- request body ---
{"handle":"qa-7c9da9143a3d","displayName":"QA 7c9da9143a3d","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae2f56ca-515d-4797-9086-d315db49d9b5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 319
RateLimit-Reset: 6
Location: /v1/accounts/qa-7c9da9143a3d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9e842062-55ed-4541-b145-6d9c1cd9427d","handle":"qa-7c9da9143a3d","displayName":"QA 7c9da9143a3d","region":"eu","role":"user","createdAt":"2026-12-26T08:47:56.685702799Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b26a2da9-4d27-4c85-ada6-9cbe1cc227b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b26a2da9-4d27-4c85-ada6-9cbe1cc227b6
Content-Type: application/json

--- request body ---
{"handle":"qa-64ca38c0384a","displayName":"QA 64ca38c0384a","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-b26a2da9-4d27-4c85-ada6-9cbe1cc227b6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 317
RateLimit-Reset: 6
Location: /v1/accounts/qa-64ca38c0384a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_951a432d-8970-4b51-af4a-373afa31d820","handle":"qa-64ca38c0384a","displayName":"QA 64ca38c0384a","region":"eu","role":"user","createdAt":"2026-12-26T08:47:56.713801797Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-46833afc-8b4f-46cc-910d-11381efba89f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46833afc-8b4f-46cc-910d-11381efba89f
Content-Type: application/json

--- request body ---
{"handle":"qa-7c9da9143a3d","password":"****"}

--- response: 200 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-46833afc-8b4f-46cc-910d-11381efba89f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 315
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9e842062-55ed-4541-b145-6d9c1cd9427d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0f62317f-d32b-4cb3-8d62-c53e5ecc15c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f62317f-d32b-4cb3-8d62-c53e5ecc15c2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-64ca38c0384a","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f62317f-d32b-4cb3-8d62-c53e5ecc15c2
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
Location: /v1/conversations/cnv_da09dc61-d4d1-49ca-8631-20cf4e43a35e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_da09dc61-d4d1-49ca-8631-20cf4e43a35e","subject":"Error contract","status":"open","region":"eu","participants":["qa-7c9da9143a3d","qa-64ca38c0384a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:56.752504861Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-02b5e751-91e7-4eb8-ad18-2b5b33f0a3d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02b5e751-91e7-4eb8-ad18-2b5b33f0a3d3
Content-Type: application/json

--- request body ---
{"handle":"admin","password":"****"}

--- response: 200 in 15 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-02b5e751-91e7-4eb8-ad18-2b5b33f0a3d3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 313
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b966e544-18a2-4cbb-ad57-68cec1950118"}
```

## 6. GET /v1/admin/stats

```text
#6 GET http://localhost:7070/v1/admin/stats
correlation: qa-de96e1da-2abe-449a-8821-d607f09ef1c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de96e1da-2abe-449a-8821-d607f09ef1c8
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-de96e1da-2abe-449a-8821-d607f09ef1c8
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
Content-Length: 46

{"accounts":6,"conversations":2,"purchases":0}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-3c645889-67d2-4374-81ac-839849dde5ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c645889-67d2-4374-81ac-839849dde5ef
Content-Type: application/json

--- request body ---
{"handle":"qa-64ca38c0384a","password":"****"}

--- response: 200 in 19 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c645889-67d2-4374-81ac-839849dde5ef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 303
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_951a432d-8970-4b51-af4a-373afa31d820"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-aa15c5e2-89eb-4550-956d-458f46552a0a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa15c5e2-89eb-4550-956d-458f46552a0a
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-aa15c5e2-89eb-4550-956d-458f46552a0a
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-2ee52e6d-4996-4466-b29a-87284bc63bdb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ee52e6d-4996-4466-b29a-87284bc63bdb
Content-Type: application/json

--- request body ---
{"handle":"qa-64ca38c0384a","password":"****"}

--- response: 401 in 19 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2ee52e6d-4996-4466-b29a-87284bc63bdb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 300
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2ee52e6d-4996-4466-b29a-87284bc63bdb"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9cf23a0c-f7d6-4b65-a7bf-5b37e6ccca60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cf23a0c-f7d6-4b65-a7bf-5b37e6ccca60
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9cf23a0c-f7d6-4b65-a7bf-5b37e6ccca60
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-3c1e6316-197f-4fb0-9dd8-764e22e64872

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c1e6316-197f-4fb0-9dd8-764e22e64872
Content-Type: application/json

--- request body ---
{"handle":"qa-7c9da9143a3d","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3c1e6316-197f-4fb0-9dd8-764e22e64872
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 296
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3c1e6316-197f-4fb0-9dd8-764e22e64872"}
```
