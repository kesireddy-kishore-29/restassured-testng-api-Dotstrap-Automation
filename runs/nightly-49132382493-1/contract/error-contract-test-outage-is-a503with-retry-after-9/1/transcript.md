# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[9]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 50 | `qa-c7f0bc0d-f003-4ccd-be39-11f120f35dc6` |
| 2 | `POST /v1/accounts` | 201 | 55 | `qa-817ed77b-9c92-4da5-b717-0841da1d661e` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-13d0598e-4fb0-4e22-9b37-808f64a2a89d` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-f43491f8-4960-49fc-97d8-21eb6a7ff817` |
| 5 | `GET /v1/conversations/{id}/messages` | 503 | 12 | `qa-ba47d65b-9731-4a9e-b680-07e0c97814b2` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-23e078b0-de08-4660-8446-753a7ee3198c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-792d4ed7-a70d-474b-be06-dbd5078a7258` |
| 8 | `POST /v1/auth/token` | 401 | 22 | `qa-f924b795-10f9-416c-b67d-820ddf5103fe` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-cff1ffd9-fd16-4b29-b40e-9d6edca86fae` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-cc1181f1-9880-4da1-93d8-984e5ff1ddfe` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c7f0bc0d-f003-4ccd-be39-11f120f35dc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7f0bc0d-f003-4ccd-be39-11f120f35dc6
Content-Type: application/json

--- request body ---
{"handle":"qa-597685960805","displayName":"QA 597685960805","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7f0bc0d-f003-4ccd-be39-11f120f35dc6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 411
RateLimit-Reset: 7
Location: /v1/accounts/qa-597685960805
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d1681316-3fb9-4a97-b05c-a401ca611cc1","handle":"qa-597685960805","displayName":"QA 597685960805","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.829161394Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-817ed77b-9c92-4da5-b717-0841da1d661e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-817ed77b-9c92-4da5-b717-0841da1d661e
Content-Type: application/json

--- request body ---
{"handle":"qa-e641145b62cb","displayName":"QA e641145b62cb","password":"****","region":"eu"}

--- response: 201 in 55 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-817ed77b-9c92-4da5-b717-0841da1d661e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 404
RateLimit-Reset: 7
Location: /v1/accounts/qa-e641145b62cb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4b2b10a1-ee98-4696-add3-03e766b83ee7","handle":"qa-e641145b62cb","displayName":"QA e641145b62cb","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.891576308Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-13d0598e-4fb0-4e22-9b37-808f64a2a89d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13d0598e-4fb0-4e22-9b37-808f64a2a89d
Content-Type: application/json

--- request body ---
{"handle":"qa-597685960805","password":"****"}

--- response: 200 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-13d0598e-4fb0-4e22-9b37-808f64a2a89d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 394
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d1681316-3fb9-4a97-b05c-a401ca611cc1"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f43491f8-4960-49fc-97d8-21eb6a7ff817

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f43491f8-4960-49fc-97d8-21eb6a7ff817
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e641145b62cb","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-f43491f8-4960-49fc-97d8-21eb6a7ff817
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
Location: /v1/conversations/cnv_b77781a0-c19b-4a1a-8d89-9032833815d0
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b77781a0-c19b-4a1a-8d89-9032833815d0","subject":"Error contract","status":"open","region":"eu","participants":["qa-597685960805","qa-e641145b62cb"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:41.004201801Z"}
```

## 5. GET /v1/conversations/{id}/messages

```text
#5 GET http://localhost:7070/v1/conversations/cnv_b77781a0-c19b-4a1a-8d89-9032833815d0/messages
correlation: qa-ba47d65b-9731-4a9e-b680-07e0c97814b2

--- request headers ---
Accept: application/json
X-Fault-Key: 5d352094-9ac0-4900-86c2-301df8c5df31
X-Fault: unavailable-once
X-Correlation-Id: qa-ba47d65b-9731-4a9e-b680-07e0c97814b2
Content-Type: application/json

--- response: 503 in 12 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ba47d65b-9731-4a9e-b680-07e0c97814b2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_b77781a0-c19b-4a1a-8d89-9032833815d0/messages","correlationId":"qa-ba47d65b-9731-4a9e-b680-07e0c97814b2"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-23e078b0-de08-4660-8446-753a7ee3198c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23e078b0-de08-4660-8446-753a7ee3198c
Content-Type: application/json

--- request body ---
{"handle":"qa-e641145b62cb","password":"****"}

--- response: 200 in 29 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-23e078b0-de08-4660-8446-753a7ee3198c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 383
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4b2b10a1-ee98-4696-add3-03e766b83ee7"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-792d4ed7-a70d-474b-be06-dbd5078a7258

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-792d4ed7-a70d-474b-be06-dbd5078a7258
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-792d4ed7-a70d-474b-be06-dbd5078a7258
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
correlation: qa-f924b795-10f9-416c-b67d-820ddf5103fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f924b795-10f9-416c-b67d-820ddf5103fe
Content-Type: application/json

--- request body ---
{"handle":"qa-e641145b62cb","password":"****"}

--- response: 401 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f924b795-10f9-416c-b67d-820ddf5103fe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 376
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f924b795-10f9-416c-b67d-820ddf5103fe"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cff1ffd9-fd16-4b29-b40e-9d6edca86fae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cff1ffd9-fd16-4b29-b40e-9d6edca86fae
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cff1ffd9-fd16-4b29-b40e-9d6edca86fae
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
correlation: qa-cc1181f1-9880-4da1-93d8-984e5ff1ddfe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc1181f1-9880-4da1-93d8-984e5ff1ddfe
Content-Type: application/json

--- request body ---
{"handle":"qa-597685960805","password":"****"}

--- response: 401 in 18 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cc1181f1-9880-4da1-93d8-984e5ff1ddfe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 369
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cc1181f1-9880-4da1-93d8-984e5ff1ddfe"}
```
