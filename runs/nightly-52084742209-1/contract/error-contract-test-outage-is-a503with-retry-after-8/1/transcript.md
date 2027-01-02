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
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-20389404-5c50-419a-94be-d4f9a77e3f4c` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-9d794271-f391-44e0-a2dc-140ea3e08b8f` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-b678a771-e195-4ee9-b089-6beecafa83f7` |
| 4 | `POST /v1/conversations` | 201 | 6 | `qa-35199f45-a097-4c44-9fbb-fdd9376f5c55` |
| 5 | `GET /v1/conversations/{id}` | 503 | 23 | `qa-7aaf3f7d-762d-4bda-876f-eb2931abec03` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-6fea6e72-041c-48f6-bdd2-67813010118d` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-83f6ae75-4214-4b38-b115-c1c9d8467f84` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-8a1eec33-33e3-4613-bf98-b40e842bdec7` |
| 9 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-7f6475b6-9f23-4c64-991f-c725c8e1b0db` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-a70e3eb0-9d0c-446a-acac-b20701428350` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-20389404-5c50-419a-94be-d4f9a77e3f4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20389404-5c50-419a-94be-d4f9a77e3f4c
Content-Type: application/json

--- request body ---
{"handle":"qa-2210b34f37df","displayName":"QA 2210b34f37df","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-20389404-5c50-419a-94be-d4f9a77e3f4c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 432
RateLimit-Reset: 9
Location: /v1/accounts/qa-2210b34f37df
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ad2e4d63-a837-4a19-bc8f-4ce43dbec04e","handle":"qa-2210b34f37df","displayName":"QA 2210b34f37df","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.950138783Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9d794271-f391-44e0-a2dc-140ea3e08b8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d794271-f391-44e0-a2dc-140ea3e08b8f
Content-Type: application/json

--- request body ---
{"handle":"qa-c6d0ee52e574","displayName":"QA c6d0ee52e574","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d794271-f391-44e0-a2dc-140ea3e08b8f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 423
RateLimit-Reset: 8
Location: /v1/accounts/qa-c6d0ee52e574
X-Served-Region: eu
Content-Length: 181

{"id":"acc_427aecf5-2593-4a72-b675-8f07d3045926","handle":"qa-c6d0ee52e574","displayName":"QA c6d0ee52e574","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.986497002Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b678a771-e195-4ee9-b089-6beecafa83f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b678a771-e195-4ee9-b089-6beecafa83f7
Content-Type: application/json

--- request body ---
{"handle":"qa-2210b34f37df","password":"****"}

--- response: 200 in 20 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-b678a771-e195-4ee9-b089-6beecafa83f7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 412
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ad2e4d63-a837-4a19-bc8f-4ce43dbec04e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-35199f45-a097-4c44-9fbb-fdd9376f5c55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35199f45-a097-4c44-9fbb-fdd9376f5c55
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c6d0ee52e574","subject":"Error contract","message":"Hi"}

--- response: 201 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-35199f45-a097-4c44-9fbb-fdd9376f5c55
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
Location: /v1/conversations/cnv_d39ac074-1ee5-4f42-963f-e5323012a273
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d39ac074-1ee5-4f42-963f-e5323012a273","subject":"Error contract","status":"open","region":"eu","participants":["qa-2210b34f37df","qa-c6d0ee52e574"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:00.054324059Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_d39ac074-1ee5-4f42-963f-e5323012a273
correlation: qa-7aaf3f7d-762d-4bda-876f-eb2931abec03

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 25dc0dec-0a52-4c3b-b641-42f6f768472c
X-Correlation-Id: qa-7aaf3f7d-762d-4bda-876f-eb2931abec03
Content-Type: application/json

--- response: 503 in 23 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7aaf3f7d-762d-4bda-876f-eb2931abec03
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 302

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_d39ac074-1ee5-4f42-963f-e5323012a273","correlationId":"qa-7aaf3f7d-762d-4bda-876f-eb2931abec03"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6fea6e72-041c-48f6-bdd2-67813010118d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6fea6e72-041c-48f6-bdd2-67813010118d
Content-Type: application/json

--- request body ---
{"handle":"qa-c6d0ee52e574","password":"****"}

--- response: 200 in 23 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-6fea6e72-041c-48f6-bdd2-67813010118d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 401
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_427aecf5-2593-4a72-b675-8f07d3045926"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-83f6ae75-4214-4b38-b115-c1c9d8467f84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83f6ae75-4214-4b38-b115-c1c9d8467f84
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-83f6ae75-4214-4b38-b115-c1c9d8467f84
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
correlation: qa-8a1eec33-33e3-4613-bf98-b40e842bdec7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a1eec33-33e3-4613-bf98-b40e842bdec7
Content-Type: application/json

--- request body ---
{"handle":"qa-c6d0ee52e574","password":"****"}

--- response: 401 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8a1eec33-33e3-4613-bf98-b40e842bdec7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 394
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8a1eec33-33e3-4613-bf98-b40e842bdec7"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7f6475b6-9f23-4c64-991f-c725c8e1b0db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f6475b6-9f23-4c64-991f-c725c8e1b0db
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7f6475b6-9f23-4c64-991f-c725c8e1b0db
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
correlation: qa-a70e3eb0-9d0c-446a-acac-b20701428350

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a70e3eb0-9d0c-446a-acac-b20701428350
Content-Type: application/json

--- request body ---
{"handle":"qa-2210b34f37df","password":"****"}

--- response: 401 in 13 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a70e3eb0-9d0c-446a-acac-b20701428350
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 385
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a70e3eb0-9d0c-446a-acac-b20701428350"}
```
