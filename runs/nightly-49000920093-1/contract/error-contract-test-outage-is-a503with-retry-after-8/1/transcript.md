# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[8]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 41 | `qa-e9e35b5d-c283-4ebc-ae91-1cde17891769` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-7684024c-96f7-40ba-b4c5-ce8e32e2c5ff` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-906bd56c-486b-4c21-bd68-e1dbf0a796dd` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-ab1cc11a-11fc-45d8-a524-a3204241b200` |
| 5 | `GET /v1/conversations/{id}` | 503 | 17 | `qa-8b54cc3b-f6b4-434c-b33d-aebb0a4ae4e6` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-57f86a4d-b4d0-4b81-97dd-7cf1691c5186` |
| 7 | `DELETE /v1/accounts/me` | 204 | 43 | `qa-8639ce8e-6cb3-4d77-82b4-0542d3300596` |
| 8 | `POST /v1/auth/token` | 401 | 7 | `qa-516a37ab-0ad5-4997-aed2-8441f1c70ffd` |
| 9 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-b18eb367-8b61-4d1e-a631-d0d9c29988aa` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-6ebbfb08-b05e-45c4-a82c-6c20229a3aa4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e9e35b5d-c283-4ebc-ae91-1cde17891769

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9e35b5d-c283-4ebc-ae91-1cde17891769
Content-Type: application/json

--- request body ---
{"handle":"qa-eecb40d4dfa2","displayName":"QA eecb40d4dfa2","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9e35b5d-c283-4ebc-ae91-1cde17891769
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 413
RateLimit-Reset: 8
Location: /v1/accounts/qa-eecb40d4dfa2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9a9cf784-4a6a-413b-8bc5-8468e46a58d9","handle":"qa-eecb40d4dfa2","displayName":"QA eecb40d4dfa2","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.365708964Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7684024c-96f7-40ba-b4c5-ce8e32e2c5ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7684024c-96f7-40ba-b4c5-ce8e32e2c5ff
Content-Type: application/json

--- request body ---
{"handle":"qa-e707084d438c","displayName":"QA e707084d438c","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-7684024c-96f7-40ba-b4c5-ce8e32e2c5ff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 404
RateLimit-Reset: 8
Location: /v1/accounts/qa-e707084d438c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a1a605f8-285f-4097-ba1e-62e68fbf7d86","handle":"qa-e707084d438c","displayName":"QA e707084d438c","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.414257027Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-906bd56c-486b-4c21-bd68-e1dbf0a796dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-906bd56c-486b-4c21-bd68-e1dbf0a796dd
Content-Type: application/json

--- request body ---
{"handle":"qa-eecb40d4dfa2","password":"****"}

--- response: 200 in 32 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-906bd56c-486b-4c21-bd68-e1dbf0a796dd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 396
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9a9cf784-4a6a-413b-8bc5-8468e46a58d9"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ab1cc11a-11fc-45d8-a524-a3204241b200

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab1cc11a-11fc-45d8-a524-a3204241b200
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e707084d438c","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab1cc11a-11fc-45d8-a524-a3204241b200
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
Location: /v1/conversations/cnv_ff863981-5c57-4501-b095-ae7ccb44ea7f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ff863981-5c57-4501-b095-ae7ccb44ea7f","subject":"Error contract","status":"open","region":"eu","participants":["qa-eecb40d4dfa2","qa-e707084d438c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:10.499797654Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_ff863981-5c57-4501-b095-ae7ccb44ea7f
correlation: qa-8b54cc3b-f6b4-434c-b33d-aebb0a4ae4e6

--- request headers ---
Accept: application/json
X-Fault-Key: c883ee6e-40be-49bd-a2e8-63332396147a
X-Fault: unavailable-once
X-Correlation-Id: qa-8b54cc3b-f6b4-434c-b33d-aebb0a4ae4e6
Content-Type: application/json

--- response: 503 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8b54cc3b-f6b4-434c-b33d-aebb0a4ae4e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 302

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_ff863981-5c57-4501-b095-ae7ccb44ea7f","correlationId":"qa-8b54cc3b-f6b4-434c-b33d-aebb0a4ae4e6"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-57f86a4d-b4d0-4b81-97dd-7cf1691c5186

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57f86a4d-b4d0-4b81-97dd-7cf1691c5186
Content-Type: application/json

--- request body ---
{"handle":"qa-e707084d438c","password":"****"}

--- response: 200 in 21 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-57f86a4d-b4d0-4b81-97dd-7cf1691c5186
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a1a605f8-285f-4097-ba1e-62e68fbf7d86"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8639ce8e-6cb3-4d77-82b4-0542d3300596

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8639ce8e-6cb3-4d77-82b4-0542d3300596
Content-Type: application/json

--- response: 204 in 43 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8639ce8e-6cb3-4d77-82b4-0542d3300596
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
correlation: qa-516a37ab-0ad5-4997-aed2-8441f1c70ffd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-516a37ab-0ad5-4997-aed2-8441f1c70ffd
Content-Type: application/json

--- request body ---
{"handle":"qa-e707084d438c","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-516a37ab-0ad5-4997-aed2-8441f1c70ffd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 377
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-516a37ab-0ad5-4997-aed2-8441f1c70ffd"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b18eb367-8b61-4d1e-a631-d0d9c29988aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b18eb367-8b61-4d1e-a631-d0d9c29988aa
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b18eb367-8b61-4d1e-a631-d0d9c29988aa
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
correlation: qa-6ebbfb08-b05e-45c4-a82c-6c20229a3aa4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ebbfb08-b05e-45c4-a82c-6c20229a3aa4
Content-Type: application/json

--- request body ---
{"handle":"qa-eecb40d4dfa2","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6ebbfb08-b05e-45c4-a82c-6c20229a3aa4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 369
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6ebbfb08-b05e-45c4-a82c-6c20229a3aa4"}
```
