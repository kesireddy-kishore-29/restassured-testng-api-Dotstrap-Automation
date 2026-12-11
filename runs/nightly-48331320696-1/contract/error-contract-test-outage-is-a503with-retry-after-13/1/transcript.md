# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/balance]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[13]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-b6165a6e-b472-4bf6-a8e0-78226da9bdd2` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-96d7105b-e0e8-467c-bb76-336b5a07da7a` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-2cf4e770-95d9-4849-9a30-2c6eb57b5e89` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-999263ec-2a6b-4fb3-83bf-f54607d1043e` |
| 5 | `GET /v1/credits/balance` | 503 | 18 | `qa-bfe1370f-5fa9-4e00-ace7-daf74af9f8d1` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-298ae7fb-4650-47aa-bcb0-2e7538229b22` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-6b7cff98-93ea-4321-85dd-c5dbc7c1b040` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-904e3156-6420-4dd4-a590-47a8003f5cdb` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-a640bae9-1bc2-49bf-bc48-247485fe9f40` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-8cca92c1-f983-4b23-a16c-5541777f5302` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b6165a6e-b472-4bf6-a8e0-78226da9bdd2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6165a6e-b472-4bf6-a8e0-78226da9bdd2
Content-Type: application/json

--- request body ---
{"handle":"qa-759fa87fafcf","displayName":"QA 759fa87fafcf","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6165a6e-b472-4bf6-a8e0-78226da9bdd2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 368
RateLimit-Reset: 7
Location: /v1/accounts/qa-759fa87fafcf
X-Served-Region: eu
Content-Length: 178

{"id":"acc_d1705a6d-25a4-4c3e-9156-ffe9f9c904f7","handle":"qa-759fa87fafcf","displayName":"QA 759fa87fafcf","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.050438Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-96d7105b-e0e8-467c-bb76-336b5a07da7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96d7105b-e0e8-467c-bb76-336b5a07da7a
Content-Type: application/json

--- request body ---
{"handle":"qa-f4ec51ba4f36","displayName":"QA f4ec51ba4f36","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-96d7105b-e0e8-467c-bb76-336b5a07da7a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 358
RateLimit-Reset: 7
Location: /v1/accounts/qa-f4ec51ba4f36
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5bc96146-9a4f-41ce-bd49-fbf0eba02582","handle":"qa-f4ec51ba4f36","displayName":"QA f4ec51ba4f36","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.093731445Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2cf4e770-95d9-4849-9a30-2c6eb57b5e89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cf4e770-95d9-4849-9a30-2c6eb57b5e89
Content-Type: application/json

--- request body ---
{"handle":"qa-759fa87fafcf","password":"****"}

--- response: 200 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-2cf4e770-95d9-4849-9a30-2c6eb57b5e89
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 354
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d1705a6d-25a4-4c3e-9156-ffe9f9c904f7"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-999263ec-2a6b-4fb3-83bf-f54607d1043e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-999263ec-2a6b-4fb3-83bf-f54607d1043e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f4ec51ba4f36","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-999263ec-2a6b-4fb3-83bf-f54607d1043e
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
Location: /v1/conversations/cnv_d93c2151-7f53-42cf-b86a-4c9b1282dee7
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d93c2151-7f53-42cf-b86a-4c9b1282dee7","subject":"Error contract","status":"open","region":"eu","participants":["qa-759fa87fafcf","qa-f4ec51ba4f36"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:21.152745610Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-bfe1370f-5fa9-4e00-ace7-daf74af9f8d1

--- request headers ---
Accept: application/json
X-Fault-Key: 48f25547-59e0-4e30-a14c-8279476b1463
X-Fault: unavailable-once
X-Correlation-Id: qa-bfe1370f-5fa9-4e00-ace7-daf74af9f8d1
Content-Type: application/json

--- response: 503 in 18 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bfe1370f-5fa9-4e00-ace7-daf74af9f8d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 263

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/balance","correlationId":"qa-bfe1370f-5fa9-4e00-ace7-daf74af9f8d1"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-298ae7fb-4650-47aa-bcb0-2e7538229b22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-298ae7fb-4650-47aa-bcb0-2e7538229b22
Content-Type: application/json

--- request body ---
{"handle":"qa-f4ec51ba4f36","password":"****"}

--- response: 200 in 15 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-298ae7fb-4650-47aa-bcb0-2e7538229b22
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 337
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5bc96146-9a4f-41ce-bd49-fbf0eba02582"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6b7cff98-93ea-4321-85dd-c5dbc7c1b040

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b7cff98-93ea-4321-85dd-c5dbc7c1b040
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6b7cff98-93ea-4321-85dd-c5dbc7c1b040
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
correlation: qa-904e3156-6420-4dd4-a590-47a8003f5cdb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-904e3156-6420-4dd4-a590-47a8003f5cdb
Content-Type: application/json

--- request body ---
{"handle":"qa-f4ec51ba4f36","password":"****"}

--- response: 401 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-904e3156-6420-4dd4-a590-47a8003f5cdb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 332
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-904e3156-6420-4dd4-a590-47a8003f5cdb"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a640bae9-1bc2-49bf-bc48-247485fe9f40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a640bae9-1bc2-49bf-bc48-247485fe9f40
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a640bae9-1bc2-49bf-bc48-247485fe9f40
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
correlation: qa-8cca92c1-f983-4b23-a16c-5541777f5302

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8cca92c1-f983-4b23-a16c-5541777f5302
Content-Type: application/json

--- request body ---
{"handle":"qa-759fa87fafcf","password":"****"}

--- response: 401 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8cca92c1-f983-4b23-a16c-5541777f5302
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 328
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8cca92c1-f983-4b23-a16c-5541777f5302"}
```
