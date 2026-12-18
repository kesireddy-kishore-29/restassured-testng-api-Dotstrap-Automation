# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/{handle}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[5]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 50 | `qa-1e07f247-7138-48ea-9b7f-95e196775fd1` |
| 2 | `POST /v1/accounts` | 201 | 46 | `qa-7cd3035d-327e-4e94-abc3-7d8d62b28bce` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-c351f277-eac6-4fc5-99f3-0242d703549f` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-08d731c3-9a2f-4f74-9b9d-d816c7ae47c5` |
| 5 | `GET /v1/accounts/{handle}` | 503 | 57 | `qa-fc124c26-3dd7-40e4-8a6c-1308857b2d9b` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-0d6ce096-2c13-47af-ae49-60d83ef52020` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-db0121ed-c308-4c12-aae9-196d32627686` |
| 8 | `POST /v1/auth/token` | 401 | 8 | `qa-054dd1cd-fbfc-4abd-93c7-42227115532b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-28b10954-b07f-4912-afac-dd41afaf2708` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-42685b83-d9bf-4eb9-b686-8152d42c69eb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1e07f247-7138-48ea-9b7f-95e196775fd1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e07f247-7138-48ea-9b7f-95e196775fd1
Content-Type: application/json

--- request body ---
{"handle":"qa-fe113c9b1d59","displayName":"QA fe113c9b1d59","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e07f247-7138-48ea-9b7f-95e196775fd1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 472
RateLimit-Reset: 8
Location: /v1/accounts/qa-fe113c9b1d59
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f5bf5b22-1217-4887-b6b9-c01743657a9f","handle":"qa-fe113c9b1d59","displayName":"QA fe113c9b1d59","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.450454689Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7cd3035d-327e-4e94-abc3-7d8d62b28bce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7cd3035d-327e-4e94-abc3-7d8d62b28bce
Content-Type: application/json

--- request body ---
{"handle":"qa-e44ed5af86a0","displayName":"QA e44ed5af86a0","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-7cd3035d-327e-4e94-abc3-7d8d62b28bce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 461
RateLimit-Reset: 8
Location: /v1/accounts/qa-e44ed5af86a0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d694c081-d783-4d2b-ab6c-4ae3f2982ca5","handle":"qa-e44ed5af86a0","displayName":"QA e44ed5af86a0","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.500746586Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c351f277-eac6-4fc5-99f3-0242d703549f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c351f277-eac6-4fc5-99f3-0242d703549f
Content-Type: application/json

--- request body ---
{"handle":"qa-fe113c9b1d59","password":"****"}

--- response: 200 in 33 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-c351f277-eac6-4fc5-99f3-0242d703549f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 453
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f5bf5b22-1217-4887-b6b9-c01743657a9f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-08d731c3-9a2f-4f74-9b9d-d816c7ae47c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08d731c3-9a2f-4f74-9b9d-d816c7ae47c5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e44ed5af86a0","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-08d731c3-9a2f-4f74-9b9d-d816c7ae47c5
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
Location: /v1/conversations/cnv_2767b413-73f7-440d-81d2-9083a6af705d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2767b413-73f7-440d-81d2-9083a6af705d","subject":"Error contract","status":"open","region":"eu","participants":["qa-fe113c9b1d59","qa-e44ed5af86a0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:31.587426416Z"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-fe113c9b1d59
correlation: qa-fc124c26-3dd7-40e4-8a6c-1308857b2d9b

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 8243abff-ec33-4656-aaec-df1035bb6e88
X-Correlation-Id: qa-fc124c26-3dd7-40e4-8a6c-1308857b2d9b
Content-Type: application/json

--- response: 503 in 57 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fc124c26-3dd7-40e4-8a6c-1308857b2d9b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 272

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/qa-fe113c9b1d59","correlationId":"qa-fc124c26-3dd7-40e4-8a6c-1308857b2d9b"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0d6ce096-2c13-47af-ae49-60d83ef52020

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d6ce096-2c13-47af-ae49-60d83ef52020
Content-Type: application/json

--- request body ---
{"handle":"qa-e44ed5af86a0","password":"****"}

--- response: 200 in 16 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d6ce096-2c13-47af-ae49-60d83ef52020
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 439
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d694c081-d783-4d2b-ab6c-4ae3f2982ca5"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-db0121ed-c308-4c12-aae9-196d32627686

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db0121ed-c308-4c12-aae9-196d32627686
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-db0121ed-c308-4c12-aae9-196d32627686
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
correlation: qa-054dd1cd-fbfc-4abd-93c7-42227115532b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-054dd1cd-fbfc-4abd-93c7-42227115532b
Content-Type: application/json

--- request body ---
{"handle":"qa-e44ed5af86a0","password":"****"}

--- response: 401 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-054dd1cd-fbfc-4abd-93c7-42227115532b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 431
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-054dd1cd-fbfc-4abd-93c7-42227115532b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-28b10954-b07f-4912-afac-dd41afaf2708

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28b10954-b07f-4912-afac-dd41afaf2708
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-28b10954-b07f-4912-afac-dd41afaf2708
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
correlation: qa-42685b83-d9bf-4eb9-b686-8152d42c69eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42685b83-d9bf-4eb9-b686-8152d42c69eb
Content-Type: application/json

--- request body ---
{"handle":"qa-fe113c9b1d59","password":"****"}

--- response: 401 in 21 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-42685b83-d9bf-4eb9-b686-8152d42c69eb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 426
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-42685b83-d9bf-4eb9-b686-8152d42c69eb"}
```
