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
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-201aee08-c29e-4576-991d-24eaeb7908a3` |
| 2 | `POST /v1/accounts` | 201 | 34 | `qa-0e692725-efe3-48a8-9975-fe7b4eefd7c6` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-e5f4591d-efda-4c2f-9c76-116185651f2a` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-965c3858-b232-43b0-be4f-91797a1763f2` |
| 5 | `POST /v1/conversations` | 503 | 19 | `qa-fc2a78e3-1434-45e5-a458-ec42411be7aa` |
| 6 | `POST /v1/auth/token` | 200 | 50 | `qa-2c8e1d29-2e44-483f-92fc-37ac4e39238b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-d484c174-d23f-4f85-b10c-ae556e4dc2e3` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-80e0edff-992a-4bb3-aa42-b7d5db7c6988` |
| 9 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-efc3ac82-e6b0-405c-87ab-65a971082a14` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-04c57020-0719-46c0-ae21-bab0fca98aa4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-201aee08-c29e-4576-991d-24eaeb7908a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-201aee08-c29e-4576-991d-24eaeb7908a3
Content-Type: application/json

--- request body ---
{"handle":"qa-642433857b06","displayName":"QA 642433857b06","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-201aee08-c29e-4576-991d-24eaeb7908a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 463
RateLimit-Reset: 8
Location: /v1/accounts/qa-642433857b06
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ab16a096-9861-4d06-8989-fe5bdbdf9d2d","handle":"qa-642433857b06","displayName":"QA 642433857b06","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.402837414Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0e692725-efe3-48a8-9975-fe7b4eefd7c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e692725-efe3-48a8-9975-fe7b4eefd7c6
Content-Type: application/json

--- request body ---
{"handle":"qa-f9438eeb3ad2","displayName":"QA f9438eeb3ad2","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e692725-efe3-48a8-9975-fe7b4eefd7c6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 455
RateLimit-Reset: 8
Location: /v1/accounts/qa-f9438eeb3ad2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_076e6e13-b0b6-4cce-9385-cc1c0fccc8fa","handle":"qa-f9438eeb3ad2","displayName":"QA f9438eeb3ad2","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.453993184Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e5f4591d-efda-4c2f-9c76-116185651f2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5f4591d-efda-4c2f-9c76-116185651f2a
Content-Type: application/json

--- request body ---
{"handle":"qa-642433857b06","password":"****"}

--- response: 200 in 24 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5f4591d-efda-4c2f-9c76-116185651f2a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 451
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ab16a096-9861-4d06-8989-fe5bdbdf9d2d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-965c3858-b232-43b0-be4f-91797a1763f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-965c3858-b232-43b0-be4f-91797a1763f2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f9438eeb3ad2","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-965c3858-b232-43b0-be4f-91797a1763f2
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
Location: /v1/conversations/cnv_79d316b5-c872-461f-b631-007b9d82822e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_79d316b5-c872-461f-b631-007b9d82822e","subject":"Error contract","status":"open","region":"eu","participants":["qa-642433857b06","qa-f9438eeb3ad2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:19.538380735Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-fc2a78e3-1434-45e5-a458-ec42411be7aa

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: f4d0113c-ffb0-421a-a8e6-e58968c1f585
X-Correlation-Id: qa-fc2a78e3-1434-45e5-a458-ec42411be7aa
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-642433857b06","subject":"Probe","message":"Hi"}

--- response: 503 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fc2a78e3-1434-45e5-a458-ec42411be7aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-fc2a78e3-1434-45e5-a458-ec42411be7aa"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2c8e1d29-2e44-483f-92fc-37ac4e39238b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c8e1d29-2e44-483f-92fc-37ac4e39238b
Content-Type: application/json

--- request body ---
{"handle":"qa-f9438eeb3ad2","password":"****"}

--- response: 200 in 50 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c8e1d29-2e44-483f-92fc-37ac4e39238b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 432
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_076e6e13-b0b6-4cce-9385-cc1c0fccc8fa"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d484c174-d23f-4f85-b10c-ae556e4dc2e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d484c174-d23f-4f85-b10c-ae556e4dc2e3
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d484c174-d23f-4f85-b10c-ae556e4dc2e3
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
correlation: qa-80e0edff-992a-4bb3-aa42-b7d5db7c6988

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80e0edff-992a-4bb3-aa42-b7d5db7c6988
Content-Type: application/json

--- request body ---
{"handle":"qa-f9438eeb3ad2","password":"****"}

--- response: 401 in 20 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-80e0edff-992a-4bb3-aa42-b7d5db7c6988
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 429
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-80e0edff-992a-4bb3-aa42-b7d5db7c6988"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-efc3ac82-e6b0-405c-87ab-65a971082a14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-efc3ac82-e6b0-405c-87ab-65a971082a14
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-efc3ac82-e6b0-405c-87ab-65a971082a14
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
correlation: qa-04c57020-0719-46c0-ae21-bab0fca98aa4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04c57020-0719-46c0-ae21-bab0fca98aa4
Content-Type: application/json

--- request body ---
{"handle":"qa-642433857b06","password":"****"}

--- response: 401 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-04c57020-0719-46c0-ae21-bab0fca98aa4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 417
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-04c57020-0719-46c0-ae21-bab0fca98aa4"}
```
