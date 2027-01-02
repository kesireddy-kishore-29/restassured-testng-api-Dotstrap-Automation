# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/auth/token]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[0]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 492 | `qa-58772dec-f9d5-4e1b-9a90-60477ba10b0a` |
| 2 | `POST /v1/accounts` | 201 | 67 | `qa-ea79923f-5160-4c94-b71c-9fec60454e6e` |
| 3 | `POST /v1/auth/token` | 200 | 74 | `qa-4f1ca3ed-1fce-46a8-a7a8-376ebf7deffb` |
| 4 | `POST /v1/conversations` | 201 | 66 | `qa-98936b77-4379-482a-9cd8-da4b17802a43` |
| 5 | `POST /v1/auth/token` | 503 | 38 | `qa-00e1345a-9ac1-4907-905a-9c238daf499a` |
| 6 | `POST /v1/auth/token` | 200 | 65 | `qa-74f4599b-849f-489a-b984-46051b9ea42c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-8493779b-33e4-4e6c-b77b-9bbeb65153ca` |
| 8 | `POST /v1/auth/token` | 401 | 29 | `qa-da8ec37e-ea58-46d0-b5f8-b6243bb98551` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-057cce96-bcd0-4b1b-9a6e-4dca59435152` |
| 10 | `POST /v1/auth/token` | 401 | 34 | `qa-1232717c-959f-4809-bdb5-962eb9ce6775` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-58772dec-f9d5-4e1b-9a90-60477ba10b0a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58772dec-f9d5-4e1b-9a90-60477ba10b0a
Content-Type: application/json

--- request body ---
{"handle":"qa-aeaaf90bac31","displayName":"QA aeaaf90bac31","password":"****","region":"eu"}

--- response: 201 in 492 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-58772dec-f9d5-4e1b-9a90-60477ba10b0a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-aeaaf90bac31
X-Served-Region: eu
Content-Length: 181

{"id":"acc_69dfe3fc-8029-4ee0-ad9f-b2c6ed36c9d1","handle":"qa-aeaaf90bac31","displayName":"QA aeaaf90bac31","region":"eu","role":"user","createdAt":"2026-12-26T08:47:52.710654383Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ea79923f-5160-4c94-b71c-9fec60454e6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea79923f-5160-4c94-b71c-9fec60454e6e
Content-Type: application/json

--- request body ---
{"handle":"qa-03dc470946cb","displayName":"QA 03dc470946cb","password":"****","region":"eu"}

--- response: 201 in 67 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea79923f-5160-4c94-b71c-9fec60454e6e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Location: /v1/accounts/qa-03dc470946cb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cf66c810-14fc-41b7-8826-92fd4a1f6fee","handle":"qa-03dc470946cb","displayName":"QA 03dc470946cb","region":"eu","role":"user","createdAt":"2026-12-26T08:47:53.231982026Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4f1ca3ed-1fce-46a8-a7a8-376ebf7deffb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f1ca3ed-1fce-46a8-a7a8-376ebf7deffb
Content-Type: application/json

--- request body ---
{"handle":"qa-aeaaf90bac31","password":"****"}

--- response: 200 in 74 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f1ca3ed-1fce-46a8-a7a8-376ebf7deffb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_69dfe3fc-8029-4ee0-ad9f-b2c6ed36c9d1"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-98936b77-4379-482a-9cd8-da4b17802a43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98936b77-4379-482a-9cd8-da4b17802a43
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-03dc470946cb","subject":"Error contract","message":"Hi"}

--- response: 201 in 66 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-98936b77-4379-482a-9cd8-da4b17802a43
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
Location: /v1/conversations/cnv_c5b554bd-e1aa-4a84-9e4d-6012a9c2356a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c5b554bd-e1aa-4a84-9e4d-6012a9c2356a","subject":"Error contract","status":"open","region":"eu","participants":["qa-aeaaf90bac31","qa-03dc470946cb"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:53.471021615Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-00e1345a-9ac1-4907-905a-9c238daf499a

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 1af92954-5433-467e-9d2b-379b4671e4b7
X-Correlation-Id: qa-00e1345a-9ac1-4907-905a-9c238daf499a
Content-Type: application/json

--- request body ---
{"handle":"qa-aeaaf90bac31","password":"****"}

--- response: 503 in 38 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-00e1345a-9ac1-4907-905a-9c238daf499a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 258

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/auth/token","correlationId":"qa-00e1345a-9ac1-4907-905a-9c238daf499a"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-74f4599b-849f-489a-b984-46051b9ea42c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74f4599b-849f-489a-b984-46051b9ea42c
Content-Type: application/json

--- request body ---
{"handle":"qa-03dc470946cb","password":"****"}

--- response: 200 in 65 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-74f4599b-849f-489a-b984-46051b9ea42c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 540
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cf66c810-14fc-41b7-8826-92fd4a1f6fee"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8493779b-33e4-4e6c-b77b-9bbeb65153ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8493779b-33e4-4e6c-b77b-9bbeb65153ca
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8493779b-33e4-4e6c-b77b-9bbeb65153ca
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
correlation: qa-da8ec37e-ea58-46d0-b5f8-b6243bb98551

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da8ec37e-ea58-46d0-b5f8-b6243bb98551
Content-Type: application/json

--- request body ---
{"handle":"qa-03dc470946cb","password":"****"}

--- response: 401 in 29 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-da8ec37e-ea58-46d0-b5f8-b6243bb98551
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 522
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-da8ec37e-ea58-46d0-b5f8-b6243bb98551"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-057cce96-bcd0-4b1b-9a6e-4dca59435152

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-057cce96-bcd0-4b1b-9a6e-4dca59435152
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-057cce96-bcd0-4b1b-9a6e-4dca59435152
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
correlation: qa-1232717c-959f-4809-bdb5-962eb9ce6775

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1232717c-959f-4809-bdb5-962eb9ce6775
Content-Type: application/json

--- request body ---
{"handle":"qa-aeaaf90bac31","password":"****"}

--- response: 401 in 34 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1232717c-959f-4809-bdb5-962eb9ce6775
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 512
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1232717c-959f-4809-bdb5-962eb9ce6775"}
```
