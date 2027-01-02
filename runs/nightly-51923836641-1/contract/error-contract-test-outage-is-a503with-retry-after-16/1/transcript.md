# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/admin/stats]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[16]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-0e7786af-a635-403a-8763-633ebbe6ff76` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-78dd44c6-a351-45ca-abee-4106e687863d` |
| 3 | `POST /v1/auth/token` | 200 | 23 | `qa-4c3a9043-eebe-4c32-917d-259ed2a3e696` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-32433dc1-83c0-4074-9061-3c177551cd75` |
| 5 | `GET /v1/admin/stats` | 503 | 41 | `qa-8362340f-d18d-41e3-9ac5-02af1e247739` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-804e0507-7ce8-4b8a-a9d1-ab3d28e91481` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-f2e83243-7a32-42e7-8d23-b17f7362ee53` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-86d9f867-6121-46ed-9d8e-97ed4f48ba04` |
| 9 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-2b5e0ee7-e20f-484b-bef7-d956c68eb63e` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-7037e760-0b82-4ecf-a7ef-8d1d58605abf` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0e7786af-a635-403a-8763-633ebbe6ff76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e7786af-a635-403a-8763-633ebbe6ff76
Content-Type: application/json

--- request body ---
{"handle":"qa-7e47e04a39cc","displayName":"QA 7e47e04a39cc","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e7786af-a635-403a-8763-633ebbe6ff76
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 344
RateLimit-Reset: 7
Location: /v1/accounts/qa-7e47e04a39cc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d47f189e-4c88-4029-b670-c59403bdc706","handle":"qa-7e47e04a39cc","displayName":"QA 7e47e04a39cc","region":"eu","role":"user","createdAt":"2026-12-26T08:47:56.340500182Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-78dd44c6-a351-45ca-abee-4106e687863d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78dd44c6-a351-45ca-abee-4106e687863d
Content-Type: application/json

--- request body ---
{"handle":"qa-a26089e25cf5","displayName":"QA a26089e25cf5","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-78dd44c6-a351-45ca-abee-4106e687863d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 338
RateLimit-Reset: 7
Location: /v1/accounts/qa-a26089e25cf5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c2d70942-c5e6-4fe4-8954-916bbfc42890","handle":"qa-a26089e25cf5","displayName":"QA a26089e25cf5","region":"eu","role":"user","createdAt":"2026-12-26T08:47:56.382262297Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4c3a9043-eebe-4c32-917d-259ed2a3e696

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c3a9043-eebe-4c32-917d-259ed2a3e696
Content-Type: application/json

--- request body ---
{"handle":"qa-7e47e04a39cc","password":"****"}

--- response: 200 in 23 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c3a9043-eebe-4c32-917d-259ed2a3e696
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d47f189e-4c88-4029-b670-c59403bdc706"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-32433dc1-83c0-4074-9061-3c177551cd75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32433dc1-83c0-4074-9061-3c177551cd75
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a26089e25cf5","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-32433dc1-83c0-4074-9061-3c177551cd75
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
Location: /v1/conversations/cnv_c7f49a64-9321-4f17-ace9-bc9f0dafffe0
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c7f49a64-9321-4f17-ace9-bc9f0dafffe0","subject":"Error contract","status":"open","region":"eu","participants":["qa-7e47e04a39cc","qa-a26089e25cf5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:56.438385300Z"}
```

## 5. GET /v1/admin/stats

```text
#5 GET http://localhost:7070/v1/admin/stats
correlation: qa-8362340f-d18d-41e3-9ac5-02af1e247739

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 5098a6d4-8042-4fa5-9d01-aa6fc65ee1ec
X-Correlation-Id: qa-8362340f-d18d-41e3-9ac5-02af1e247739
Content-Type: application/json

--- response: 503 in 41 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8362340f-d18d-41e3-9ac5-02af1e247739
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/admin/stats","correlationId":"qa-8362340f-d18d-41e3-9ac5-02af1e247739"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-804e0507-7ce8-4b8a-a9d1-ab3d28e91481

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-804e0507-7ce8-4b8a-a9d1-ab3d28e91481
Content-Type: application/json

--- request body ---
{"handle":"qa-a26089e25cf5","password":"****"}

--- response: 200 in 31 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-804e0507-7ce8-4b8a-a9d1-ab3d28e91481
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 325
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c2d70942-c5e6-4fe4-8954-916bbfc42890"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f2e83243-7a32-42e7-8d23-b17f7362ee53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2e83243-7a32-42e7-8d23-b17f7362ee53
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f2e83243-7a32-42e7-8d23-b17f7362ee53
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
correlation: qa-86d9f867-6121-46ed-9d8e-97ed4f48ba04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86d9f867-6121-46ed-9d8e-97ed4f48ba04
Content-Type: application/json

--- request body ---
{"handle":"qa-a26089e25cf5","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-86d9f867-6121-46ed-9d8e-97ed4f48ba04
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 322
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-86d9f867-6121-46ed-9d8e-97ed4f48ba04"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2b5e0ee7-e20f-484b-bef7-d956c68eb63e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b5e0ee7-e20f-484b-bef7-d956c68eb63e
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2b5e0ee7-e20f-484b-bef7-d956c68eb63e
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
correlation: qa-7037e760-0b82-4ecf-a7ef-8d1d58605abf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7037e760-0b82-4ecf-a7ef-8d1d58605abf
Content-Type: application/json

--- request body ---
{"handle":"qa-7e47e04a39cc","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7037e760-0b82-4ecf-a7ef-8d1d58605abf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 321
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7037e760-0b82-4ecf-a7ef-8d1d58605abf"}
```
