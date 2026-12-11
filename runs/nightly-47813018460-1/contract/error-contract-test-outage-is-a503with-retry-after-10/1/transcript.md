# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[10]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-2c7e625a-0638-439a-9851-d828521d249a` |
| 2 | `POST /v1/accounts` | 201 | 51 | `qa-209938ef-b757-4142-a57a-522297f5862a` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-8a3852fa-6213-437a-b8ad-f56bff4b4b81` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-2750e968-fd16-4c15-8957-a4e10b8b615a` |
| 5 | `POST /v1/conversations/{id}/messages` | 503 | 36 | `qa-95339533-2155-4577-aa74-41ded7ac1840` |
| 6 | `POST /v1/auth/token` | 200 | 34 | `qa-e2956b19-3355-4e87-a7db-dc88f21664c2` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-601b65ad-f0c3-41f1-b528-7b9f66d28c57` |
| 8 | `POST /v1/auth/token` | 401 | 23 | `qa-6b1fb033-d6dc-4907-a193-9137546cd095` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-6bc866cd-4e17-4012-9f52-3512ba379ae3` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-3ffea334-4891-4c3b-b261-c1d84c85b8d9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2c7e625a-0638-439a-9851-d828521d249a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c7e625a-0638-439a-9851-d828521d249a
Content-Type: application/json

--- request body ---
{"handle":"qa-c80ed439eb3f","displayName":"QA c80ed439eb3f","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c7e625a-0638-439a-9851-d828521d249a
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
Location: /v1/accounts/qa-c80ed439eb3f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_040494c5-a229-49e7-a9a6-de6b76fbb2d9","handle":"qa-c80ed439eb3f","displayName":"QA c80ed439eb3f","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.792740817Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-209938ef-b757-4142-a57a-522297f5862a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-209938ef-b757-4142-a57a-522297f5862a
Content-Type: application/json

--- request body ---
{"handle":"qa-59bdd99739ff","displayName":"QA 59bdd99739ff","password":"****","region":"eu"}

--- response: 201 in 51 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-209938ef-b757-4142-a57a-522297f5862a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 399
RateLimit-Reset: 7
Location: /v1/accounts/qa-59bdd99739ff
X-Served-Region: eu
Content-Length: 181

{"id":"acc_88a51ed8-6b29-41c5-b5f0-d8147d965cf6","handle":"qa-59bdd99739ff","displayName":"QA 59bdd99739ff","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.878024690Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8a3852fa-6213-437a-b8ad-f56bff4b4b81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a3852fa-6213-437a-b8ad-f56bff4b4b81
Content-Type: application/json

--- request body ---
{"handle":"qa-c80ed439eb3f","password":"****"}

--- response: 200 in 35 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a3852fa-6213-437a-b8ad-f56bff4b4b81
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 391
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_040494c5-a229-49e7-a9a6-de6b76fbb2d9"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2750e968-fd16-4c15-8957-a4e10b8b615a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2750e968-fd16-4c15-8957-a4e10b8b615a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-59bdd99739ff","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-2750e968-fd16-4c15-8957-a4e10b8b615a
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
Location: /v1/conversations/cnv_9c9531f6-79ce-49b2-9466-2e0502fac120
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9c9531f6-79ce-49b2-9466-2e0502fac120","subject":"Error contract","status":"open","region":"eu","participants":["qa-c80ed439eb3f","qa-59bdd99739ff"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:51.987525011Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_9c9531f6-79ce-49b2-9466-2e0502fac120/messages
correlation: qa-95339533-2155-4577-aa74-41ded7ac1840

--- request headers ---
Accept: application/json
X-Fault-Key: 8174290f-47ea-48cb-9b8e-f0441f65e5b3
X-Fault: unavailable-once
X-Correlation-Id: qa-95339533-2155-4577-aa74-41ded7ac1840
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 503 in 36 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-95339533-2155-4577-aa74-41ded7ac1840
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_9c9531f6-79ce-49b2-9466-2e0502fac120/messages","correlationId":"qa-95339533-2155-4577-aa74-41ded7ac1840"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e2956b19-3355-4e87-a7db-dc88f21664c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2956b19-3355-4e87-a7db-dc88f21664c2
Content-Type: application/json

--- request body ---
{"handle":"qa-59bdd99739ff","password":"****"}

--- response: 200 in 34 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-e2956b19-3355-4e87-a7db-dc88f21664c2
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_88a51ed8-6b29-41c5-b5f0-d8147d965cf6"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-601b65ad-f0c3-41f1-b528-7b9f66d28c57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-601b65ad-f0c3-41f1-b528-7b9f66d28c57
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-601b65ad-f0c3-41f1-b528-7b9f66d28c57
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
correlation: qa-6b1fb033-d6dc-4907-a193-9137546cd095

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b1fb033-d6dc-4907-a193-9137546cd095
Content-Type: application/json

--- request body ---
{"handle":"qa-59bdd99739ff","password":"****"}

--- response: 401 in 23 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6b1fb033-d6dc-4907-a193-9137546cd095
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 361
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6b1fb033-d6dc-4907-a193-9137546cd095"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6bc866cd-4e17-4012-9f52-3512ba379ae3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6bc866cd-4e17-4012-9f52-3512ba379ae3
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6bc866cd-4e17-4012-9f52-3512ba379ae3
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
correlation: qa-3ffea334-4891-4c3b-b261-c1d84c85b8d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ffea334-4891-4c3b-b261-c1d84c85b8d9
Content-Type: application/json

--- request body ---
{"handle":"qa-c80ed439eb3f","password":"****"}

--- response: 401 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3ffea334-4891-4c3b-b261-c1d84c85b8d9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 354
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3ffea334-4891-4c3b-b261-c1d84c85b8d9"}
```
