# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/credits/purchases]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[15]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-09cb01d0-ed1b-481e-94d8-b5631a79eee3` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-41dbad9a-3d19-43b5-8653-dff390b2435d` |
| 3 | `POST /v1/auth/token` | 200 | 67 | `qa-ae5d60ba-012a-406a-bcee-37599d9e2584` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-dda6260d-ef66-44ef-af60-9d03ffb567c0` |
| 5 | `POST /v1/credits/purchases` | 503 | 20 | `qa-0a63177a-474a-4e04-b616-270592ed83c2` |
| 6 | `POST /v1/auth/token` | 200 | 36 | `qa-8143a688-6291-4918-ba36-c2a2e647f446` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-2e89e43e-60ba-4c46-9523-7621a9069e83` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-0ecf486a-1450-4b6f-9f35-0b653d67bbcf` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-bf74ae80-e0e9-410e-926e-5ec0869c8f9a` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-1002d6c1-a5fe-4363-be03-4cd43cc2f42f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-09cb01d0-ed1b-481e-94d8-b5631a79eee3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09cb01d0-ed1b-481e-94d8-b5631a79eee3
Content-Type: application/json

--- request body ---
{"handle":"qa-7c69a879b1ea","displayName":"QA 7c69a879b1ea","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-09cb01d0-ed1b-481e-94d8-b5631a79eee3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 350
RateLimit-Reset: 6
Location: /v1/accounts/qa-7c69a879b1ea
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c73440fa-8bf7-4e3a-96c3-43fe17d1c312","handle":"qa-7c69a879b1ea","displayName":"QA 7c69a879b1ea","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.224418505Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-41dbad9a-3d19-43b5-8653-dff390b2435d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41dbad9a-3d19-43b5-8653-dff390b2435d
Content-Type: application/json

--- request body ---
{"handle":"qa-879e46ff5553","displayName":"QA 879e46ff5553","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-41dbad9a-3d19-43b5-8653-dff390b2435d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 346
RateLimit-Reset: 6
Location: /v1/accounts/qa-879e46ff5553
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7611e071-f1cc-490f-9e3d-7eea44d849d5","handle":"qa-879e46ff5553","displayName":"QA 879e46ff5553","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.259639665Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ae5d60ba-012a-406a-bcee-37599d9e2584

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae5d60ba-012a-406a-bcee-37599d9e2584
Content-Type: application/json

--- request body ---
{"handle":"qa-7c69a879b1ea","password":"****"}

--- response: 200 in 67 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae5d60ba-012a-406a-bcee-37599d9e2584
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 342
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c73440fa-8bf7-4e3a-96c3-43fe17d1c312"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-dda6260d-ef66-44ef-af60-9d03ffb567c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dda6260d-ef66-44ef-af60-9d03ffb567c0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-879e46ff5553","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-dda6260d-ef66-44ef-af60-9d03ffb567c0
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
Location: /v1/conversations/cnv_3ffd757d-3890-4630-836d-085de44bdc14
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3ffd757d-3890-4630-836d-085de44bdc14","subject":"Error contract","status":"open","region":"eu","participants":["qa-7c69a879b1ea","qa-879e46ff5553"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:12.403566232Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-0a63177a-474a-4e04-b616-270592ed83c2

--- request headers ---
Accept: application/json
Idempotency-Key: qa-34f47bda292a44c2ba2f2180deda94d8
X-Fault-Key: e340276a-868b-45fb-a67b-1356a0201068
X-Fault: unavailable-once
X-Correlation-Id: qa-0a63177a-474a-4e04-b616-270592ed83c2
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 20 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0a63177a-474a-4e04-b616-270592ed83c2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 265

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/purchases","correlationId":"qa-0a63177a-474a-4e04-b616-270592ed83c2"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8143a688-6291-4918-ba36-c2a2e647f446

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8143a688-6291-4918-ba36-c2a2e647f446
Content-Type: application/json

--- request body ---
{"handle":"qa-879e46ff5553","password":"****"}

--- response: 200 in 36 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-8143a688-6291-4918-ba36-c2a2e647f446
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 326
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7611e071-f1cc-490f-9e3d-7eea44d849d5"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2e89e43e-60ba-4c46-9523-7621a9069e83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e89e43e-60ba-4c46-9523-7621a9069e83
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2e89e43e-60ba-4c46-9523-7621a9069e83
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
correlation: qa-0ecf486a-1450-4b6f-9f35-0b653d67bbcf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ecf486a-1450-4b6f-9f35-0b653d67bbcf
Content-Type: application/json

--- request body ---
{"handle":"qa-879e46ff5553","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0ecf486a-1450-4b6f-9f35-0b653d67bbcf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 316
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0ecf486a-1450-4b6f-9f35-0b653d67bbcf"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bf74ae80-e0e9-410e-926e-5ec0869c8f9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf74ae80-e0e9-410e-926e-5ec0869c8f9a
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bf74ae80-e0e9-410e-926e-5ec0869c8f9a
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
correlation: qa-1002d6c1-a5fe-4363-be03-4cd43cc2f42f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1002d6c1-a5fe-4363-be03-4cd43cc2f42f
Content-Type: application/json

--- request body ---
{"handle":"qa-7c69a879b1ea","password":"****"}

--- response: 401 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1002d6c1-a5fe-4363-be03-4cd43cc2f42f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 312
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1002d6c1-a5fe-4363-be03-4cd43cc2f42f"}
```
