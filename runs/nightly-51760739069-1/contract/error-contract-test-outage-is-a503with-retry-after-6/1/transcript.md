# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[6]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-b737dd2b-77dc-4cfe-895f-2f65f20e3a16` |
| 2 | `POST /v1/accounts` | 201 | 54 | `qa-66bdc7c1-be62-4ad3-99db-11c06ee182c5` |
| 3 | `POST /v1/auth/token` | 200 | 38 | `qa-21154506-f7f2-458e-aae1-931a9a8f6d41` |
| 4 | `POST /v1/conversations` | 201 | 38 | `qa-53a2ef1a-3ad8-4060-b0d7-4c68882a5b22` |
| 5 | `POST /v1/conversations` | 503 | 26 | `qa-3015f9c8-8393-4bd0-9a19-b534775fdc77` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-35263c06-fdd2-49d1-9f61-170e378e4b76` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-43026af8-7b77-41c9-89e1-d94e897392fc` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-ac7bd0e7-41b0-4012-8719-3e84e4fabfe2` |
| 9 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-8fe97307-4bce-404d-9f0f-da518c092784` |
| 10 | `POST /v1/auth/token` | 401 | 30 | `qa-3635750a-4129-4d74-bfe7-266cffa9b739` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b737dd2b-77dc-4cfe-895f-2f65f20e3a16

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b737dd2b-77dc-4cfe-895f-2f65f20e3a16
Content-Type: application/json

--- request body ---
{"handle":"qa-3a1e1c3ca504","displayName":"QA 3a1e1c3ca504","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-b737dd2b-77dc-4cfe-895f-2f65f20e3a16
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 497
RateLimit-Reset: 8
Location: /v1/accounts/qa-3a1e1c3ca504
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a1a9b1bd-2ce1-4b93-9423-dac46f2d48d7","handle":"qa-3a1e1c3ca504","displayName":"QA 3a1e1c3ca504","region":"eu","role":"user","createdAt":"2026-12-25T09:11:13.520564026Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-66bdc7c1-be62-4ad3-99db-11c06ee182c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66bdc7c1-be62-4ad3-99db-11c06ee182c5
Content-Type: application/json

--- request body ---
{"handle":"qa-0dbbdaf29332","displayName":"QA 0dbbdaf29332","password":"****","region":"eu"}

--- response: 201 in 54 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-66bdc7c1-be62-4ad3-99db-11c06ee182c5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 490
RateLimit-Reset: 8
Location: /v1/accounts/qa-0dbbdaf29332
X-Served-Region: eu
Content-Length: 181

{"id":"acc_03bca721-5e21-447a-9f69-be66ba8b4a25","handle":"qa-0dbbdaf29332","displayName":"QA 0dbbdaf29332","region":"eu","role":"user","createdAt":"2026-12-25T09:11:13.588566112Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-21154506-f7f2-458e-aae1-931a9a8f6d41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21154506-f7f2-458e-aae1-931a9a8f6d41
Content-Type: application/json

--- request body ---
{"handle":"qa-3a1e1c3ca504","password":"****"}

--- response: 200 in 38 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-21154506-f7f2-458e-aae1-931a9a8f6d41
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 482
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a1a9b1bd-2ce1-4b93-9423-dac46f2d48d7"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-53a2ef1a-3ad8-4060-b0d7-4c68882a5b22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53a2ef1a-3ad8-4060-b0d7-4c68882a5b22
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0dbbdaf29332","subject":"Error contract","message":"Hi"}

--- response: 201 in 38 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-53a2ef1a-3ad8-4060-b0d7-4c68882a5b22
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
Location: /v1/conversations/cnv_b02c8d5b-a5a3-4d2f-aae8-67e9a10d8fbf
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b02c8d5b-a5a3-4d2f-aae8-67e9a10d8fbf","subject":"Error contract","status":"open","region":"eu","participants":["qa-3a1e1c3ca504","qa-0dbbdaf29332"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:13.688112376Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-3015f9c8-8393-4bd0-9a19-b534775fdc77

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 8597ed02-2603-4711-a5a7-568d2c4ed42a
X-Correlation-Id: qa-3015f9c8-8393-4bd0-9a19-b534775fdc77
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3a1e1c3ca504","subject":"Probe","message":"Hi"}

--- response: 503 in 26 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3015f9c8-8393-4bd0-9a19-b534775fdc77
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-3015f9c8-8393-4bd0-9a19-b534775fdc77"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-35263c06-fdd2-49d1-9f61-170e378e4b76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35263c06-fdd2-49d1-9f61-170e378e4b76
Content-Type: application/json

--- request body ---
{"handle":"qa-0dbbdaf29332","password":"****"}

--- response: 200 in 35 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-35263c06-fdd2-49d1-9f61-170e378e4b76
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 465
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_03bca721-5e21-447a-9f69-be66ba8b4a25"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-43026af8-7b77-41c9-89e1-d94e897392fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43026af8-7b77-41c9-89e1-d94e897392fc
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-43026af8-7b77-41c9-89e1-d94e897392fc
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
correlation: qa-ac7bd0e7-41b0-4012-8719-3e84e4fabfe2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac7bd0e7-41b0-4012-8719-3e84e4fabfe2
Content-Type: application/json

--- request body ---
{"handle":"qa-0dbbdaf29332","password":"****"}

--- response: 401 in 21 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ac7bd0e7-41b0-4012-8719-3e84e4fabfe2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 459
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ac7bd0e7-41b0-4012-8719-3e84e4fabfe2"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8fe97307-4bce-404d-9f0f-da518c092784

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fe97307-4bce-404d-9f0f-da518c092784
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8fe97307-4bce-404d-9f0f-da518c092784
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
correlation: qa-3635750a-4129-4d74-bfe7-266cffa9b739

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3635750a-4129-4d74-bfe7-266cffa9b739
Content-Type: application/json

--- request body ---
{"handle":"qa-3a1e1c3ca504","password":"****"}

--- response: 401 in 30 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3635750a-4129-4d74-bfe7-266cffa9b739
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 446
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3635750a-4129-4d74-bfe7-266cffa9b739"}
```
