# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[7]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-c4a7b465-05f3-41c2-a306-e8e2dc7a1bf6` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-86b3893c-e332-4fc3-9c42-542adec281eb` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-0d3f8bd2-7cda-41c0-9f09-ff7454562c96` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-4a1feeba-e4e4-41b3-bffa-72151c96f5d0` |
| 5 | `GET /v1/conversations` | 503 | 17 | `qa-ce275c4c-9d19-4e04-8d33-db4c356ec4a5` |
| 6 | `POST /v1/auth/token` | 200 | 30 | `qa-dd26bdfc-8d7d-491b-bdd1-21bb26276422` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-fd7cb899-acf1-4d90-ad00-5845f6e0bac2` |
| 8 | `POST /v1/auth/token` | 401 | 8 | `qa-6527e0ad-a02b-4537-9e93-b323ebc876a6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-cd691866-9e25-44f0-9b20-d7f9694712e0` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-768b208f-69fc-40f2-85d2-d928ba3bff25` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c4a7b465-05f3-41c2-a306-e8e2dc7a1bf6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4a7b465-05f3-41c2-a306-e8e2dc7a1bf6
Content-Type: application/json

--- request body ---
{"handle":"qa-b09eb1b63f70","displayName":"QA b09eb1b63f70","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-c4a7b465-05f3-41c2-a306-e8e2dc7a1bf6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 468
RateLimit-Reset: 8
Location: /v1/accounts/qa-b09eb1b63f70
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9aa1bfb3-45ce-42a0-a18b-314810b50354","handle":"qa-b09eb1b63f70","displayName":"QA b09eb1b63f70","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.290993425Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-86b3893c-e332-4fc3-9c42-542adec281eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86b3893c-e332-4fc3-9c42-542adec281eb
Content-Type: application/json

--- request body ---
{"handle":"qa-cb0377f38a44","displayName":"QA cb0377f38a44","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-86b3893c-e332-4fc3-9c42-542adec281eb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 457
RateLimit-Reset: 8
Location: /v1/accounts/qa-cb0377f38a44
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bc6b34f1-d648-4862-9686-bd37670cc017","handle":"qa-cb0377f38a44","displayName":"QA cb0377f38a44","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.341787639Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0d3f8bd2-7cda-41c0-9f09-ff7454562c96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d3f8bd2-7cda-41c0-9f09-ff7454562c96
Content-Type: application/json

--- request body ---
{"handle":"qa-b09eb1b63f70","password":"****"}

--- response: 200 in 33 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d3f8bd2-7cda-41c0-9f09-ff7454562c96
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 448
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9aa1bfb3-45ce-42a0-a18b-314810b50354"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4a1feeba-e4e4-41b3-bffa-72151c96f5d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a1feeba-e4e4-41b3-bffa-72151c96f5d0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cb0377f38a44","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a1feeba-e4e4-41b3-bffa-72151c96f5d0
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
Location: /v1/conversations/cnv_b8c2412f-bc21-477e-ab22-a6df27a8042c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b8c2412f-bc21-477e-ab22-a6df27a8042c","subject":"Error contract","status":"open","region":"eu","participants":["qa-b09eb1b63f70","qa-cb0377f38a44"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:20.418974284Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-ce275c4c-9d19-4e04-8d33-db4c356ec4a5

--- request headers ---
Accept: application/json
X-Fault-Key: b667d7ee-5f34-4ca2-9bb7-03d112728a43
X-Fault: unavailable-once
X-Correlation-Id: qa-ce275c4c-9d19-4e04-8d33-db4c356ec4a5
Content-Type: application/json

--- response: 503 in 17 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ce275c4c-9d19-4e04-8d33-db4c356ec4a5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-ce275c4c-9d19-4e04-8d33-db4c356ec4a5"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-dd26bdfc-8d7d-491b-bdd1-21bb26276422

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd26bdfc-8d7d-491b-bdd1-21bb26276422
Content-Type: application/json

--- request body ---
{"handle":"qa-cb0377f38a44","password":"****"}

--- response: 200 in 30 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd26bdfc-8d7d-491b-bdd1-21bb26276422
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 431
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bc6b34f1-d648-4862-9686-bd37670cc017"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fd7cb899-acf1-4d90-ad00-5845f6e0bac2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd7cb899-acf1-4d90-ad00-5845f6e0bac2
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fd7cb899-acf1-4d90-ad00-5845f6e0bac2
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
correlation: qa-6527e0ad-a02b-4537-9e93-b323ebc876a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6527e0ad-a02b-4537-9e93-b323ebc876a6
Content-Type: application/json

--- request body ---
{"handle":"qa-cb0377f38a44","password":"****"}

--- response: 401 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6527e0ad-a02b-4537-9e93-b323ebc876a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 420
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6527e0ad-a02b-4537-9e93-b323ebc876a6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cd691866-9e25-44f0-9b20-d7f9694712e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd691866-9e25-44f0-9b20-d7f9694712e0
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cd691866-9e25-44f0-9b20-d7f9694712e0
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
correlation: qa-768b208f-69fc-40f2-85d2-d928ba3bff25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-768b208f-69fc-40f2-85d2-d928ba3bff25
Content-Type: application/json

--- request body ---
{"handle":"qa-b09eb1b63f70","password":"****"}

--- response: 401 in 17 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-768b208f-69fc-40f2-85d2-d928ba3bff25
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-768b208f-69fc-40f2-85d2-d928ba3bff25"}
```
