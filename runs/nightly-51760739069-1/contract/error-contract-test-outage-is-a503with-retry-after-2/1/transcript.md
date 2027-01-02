# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[2]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 456 | `qa-c0c4b6ad-5c32-46c2-a80a-f2995f0233a9` |
| 2 | `POST /v1/accounts` | 201 | 71 | `qa-3c4c6e8b-d40b-4b6f-9c61-af977a4dc2dd` |
| 3 | `POST /v1/auth/token` | 200 | 91 | `qa-6a6ad3aa-7b3b-48b4-8e6f-fc69850718e1` |
| 4 | `POST /v1/conversations` | 201 | 80 | `qa-5bb384d7-1110-4b05-bfa4-92b890022ef5` |
| 5 | `GET /v1/accounts/me` | 503 | 17 | `qa-2d699f8f-5ef0-46b3-8dbd-08c70ea2360f` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-25a9998d-2476-4dc1-9aaf-64a96c20b082` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-c4db10e6-5fb9-4126-b6bf-344a98d825cc` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-0c7227e1-3c63-4b87-a2f4-d6e01983cffa` |
| 9 | `DELETE /v1/accounts/me` | 204 | 39 | `qa-b09083aa-b961-4177-851f-56568a7d904c` |
| 10 | `POST /v1/auth/token` | 401 | 31 | `qa-aa88e6a3-6b3c-4500-9144-54c928ec838b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c0c4b6ad-5c32-46c2-a80a-f2995f0233a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0c4b6ad-5c32-46c2-a80a-f2995f0233a9
Content-Type: application/json

--- request body ---
{"handle":"qa-7ccf7161c205","displayName":"QA 7ccf7161c205","password":"****","region":"eu"}

--- response: 201 in 456 ms ---
Date: Fri, 25 Dec 2026 09:11:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0c4b6ad-5c32-46c2-a80a-f2995f0233a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Location: /v1/accounts/qa-7ccf7161c205
X-Served-Region: eu
Content-Length: 181

{"id":"acc_22811897-c606-4499-994c-a53fa93d774e","handle":"qa-7ccf7161c205","displayName":"QA 7ccf7161c205","region":"eu","role":"user","createdAt":"2026-12-25T09:11:11.454077146Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3c4c6e8b-d40b-4b6f-9c61-af977a4dc2dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c4c6e8b-d40b-4b6f-9c61-af977a4dc2dd
Content-Type: application/json

--- request body ---
{"handle":"qa-014173ae7fc2","displayName":"QA 014173ae7fc2","password":"****","region":"eu"}

--- response: 201 in 71 ms ---
Date: Fri, 25 Dec 2026 09:11:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c4c6e8b-d40b-4b6f-9c61-af977a4dc2dd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Location: /v1/accounts/qa-014173ae7fc2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6e74c984-be01-4dea-b11a-bd9240ab3cf2","handle":"qa-014173ae7fc2","displayName":"QA 014173ae7fc2","region":"eu","role":"user","createdAt":"2026-12-25T09:11:11.933646437Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6a6ad3aa-7b3b-48b4-8e6f-fc69850718e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a6ad3aa-7b3b-48b4-8e6f-fc69850718e1
Content-Type: application/json

--- request body ---
{"handle":"qa-7ccf7161c205","password":"****"}

--- response: 200 in 91 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a6ad3aa-7b3b-48b4-8e6f-fc69850718e1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_22811897-c606-4499-994c-a53fa93d774e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5bb384d7-1110-4b05-bfa4-92b890022ef5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bb384d7-1110-4b05-bfa4-92b890022ef5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-014173ae7fc2","subject":"Error contract","message":"Hi"}

--- response: 201 in 80 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-5bb384d7-1110-4b05-bfa4-92b890022ef5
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
Location: /v1/conversations/cnv_e54b8b7f-1632-483e-9191-9796a2da8ae8
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e54b8b7f-1632-483e-9191-9796a2da8ae8","subject":"Error contract","status":"open","region":"eu","participants":["qa-7ccf7161c205","qa-014173ae7fc2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:12.185256134Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-2d699f8f-5ef0-46b3-8dbd-08c70ea2360f

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 361e8830-fe01-42ff-b5cb-7084877e1d96
X-Correlation-Id: qa-2d699f8f-5ef0-46b3-8dbd-08c70ea2360f
Content-Type: application/json

--- response: 503 in 17 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2d699f8f-5ef0-46b3-8dbd-08c70ea2360f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-2d699f8f-5ef0-46b3-8dbd-08c70ea2360f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-25a9998d-2476-4dc1-9aaf-64a96c20b082

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25a9998d-2476-4dc1-9aaf-64a96c20b082
Content-Type: application/json

--- request body ---
{"handle":"qa-014173ae7fc2","password":"****"}

--- response: 200 in 24 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-25a9998d-2476-4dc1-9aaf-64a96c20b082
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 546
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6e74c984-be01-4dea-b11a-bd9240ab3cf2"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c4db10e6-5fb9-4126-b6bf-344a98d825cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4db10e6-5fb9-4126-b6bf-344a98d825cc
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c4db10e6-5fb9-4126-b6bf-344a98d825cc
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
correlation: qa-0c7227e1-3c63-4b87-a2f4-d6e01983cffa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c7227e1-3c63-4b87-a2f4-d6e01983cffa
Content-Type: application/json

--- request body ---
{"handle":"qa-014173ae7fc2","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0c7227e1-3c63-4b87-a2f4-d6e01983cffa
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0c7227e1-3c63-4b87-a2f4-d6e01983cffa"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b09083aa-b961-4177-851f-56568a7d904c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b09083aa-b961-4177-851f-56568a7d904c
Content-Type: application/json

--- response: 204 in 39 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b09083aa-b961-4177-851f-56568a7d904c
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
correlation: qa-aa88e6a3-6b3c-4500-9144-54c928ec838b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa88e6a3-6b3c-4500-9144-54c928ec838b
Content-Type: application/json

--- request body ---
{"handle":"qa-7ccf7161c205","password":"****"}

--- response: 401 in 31 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aa88e6a3-6b3c-4500-9144-54c928ec838b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 521
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-aa88e6a3-6b3c-4500-9144-54c928ec838b"}
```
