# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/ledger]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[14]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 42 | `qa-828d13b5-4dd2-4327-889a-ab9d1abc4e86` |
| 2 | `POST /v1/accounts` | 201 | 63 | `qa-29737499-34ee-4574-9008-7be0582d21de` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-23d7eb43-a5be-4940-8830-6641da759447` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-2668537c-a156-4e46-8e75-072282877d1c` |
| 5 | `GET /v1/credits/ledger` | 503 | 12 | `qa-c6db695f-c701-4356-ad5b-70a7bf73ff60` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-3d70dab5-e7f4-4e79-a716-cc2d7fb66a6b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-44aebb03-3cbb-4066-8088-c99fa87e91db` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-81ec7c7f-25df-4ade-8d78-02f77a547ad3` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-be49c8ab-67e4-42ff-92d7-dfb3eb3c3f8d` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-f0715856-fce1-49cf-9165-2efdf01d44b8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-828d13b5-4dd2-4327-889a-ab9d1abc4e86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-828d13b5-4dd2-4327-889a-ab9d1abc4e86
Content-Type: application/json

--- request body ---
{"handle":"qa-a4d314a69417","displayName":"QA a4d314a69417","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-828d13b5-4dd2-4327-889a-ab9d1abc4e86
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 361
RateLimit-Reset: 6
Location: /v1/accounts/qa-a4d314a69417
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0fd5d7cc-368a-4b04-aa36-fb3cf81573db","handle":"qa-a4d314a69417","displayName":"QA a4d314a69417","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.659188999Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-29737499-34ee-4574-9008-7be0582d21de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29737499-34ee-4574-9008-7be0582d21de
Content-Type: application/json

--- request body ---
{"handle":"qa-3bdd125b4a07","displayName":"QA 3bdd125b4a07","password":"****","region":"eu"}

--- response: 201 in 63 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-29737499-34ee-4574-9008-7be0582d21de
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 351
RateLimit-Reset: 6
Location: /v1/accounts/qa-3bdd125b4a07
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3329838a-61fb-4480-9cc8-7709dff999b8","handle":"qa-3bdd125b4a07","displayName":"QA 3bdd125b4a07","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.745113603Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-23d7eb43-a5be-4940-8830-6641da759447

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23d7eb43-a5be-4940-8830-6641da759447
Content-Type: application/json

--- request body ---
{"handle":"qa-a4d314a69417","password":"****"}

--- response: 200 in 33 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-23d7eb43-a5be-4940-8830-6641da759447
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 339
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0fd5d7cc-368a-4b04-aa36-fb3cf81573db"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2668537c-a156-4e46-8e75-072282877d1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2668537c-a156-4e46-8e75-072282877d1c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3bdd125b4a07","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-2668537c-a156-4e46-8e75-072282877d1c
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
Location: /v1/conversations/cnv_593c8333-ff20-478d-947a-1d893d848ef4
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_593c8333-ff20-478d-947a-1d893d848ef4","subject":"Error contract","status":"open","region":"eu","participants":["qa-a4d314a69417","qa-3bdd125b4a07"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:32.854827959Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-c6db695f-c701-4356-ad5b-70a7bf73ff60

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 16dcc515-d5f0-441d-aad7-860dcb0ba79b
X-Correlation-Id: qa-c6db695f-c701-4356-ad5b-70a7bf73ff60
Content-Type: application/json

--- response: 503 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c6db695f-c701-4356-ad5b-70a7bf73ff60
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 262

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/ledger","correlationId":"qa-c6db695f-c701-4356-ad5b-70a7bf73ff60"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3d70dab5-e7f4-4e79-a716-cc2d7fb66a6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d70dab5-e7f4-4e79-a716-cc2d7fb66a6b
Content-Type: application/json

--- request body ---
{"handle":"qa-3bdd125b4a07","password":"****"}

--- response: 200 in 19 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d70dab5-e7f4-4e79-a716-cc2d7fb66a6b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 333
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3329838a-61fb-4480-9cc8-7709dff999b8"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-44aebb03-3cbb-4066-8088-c99fa87e91db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44aebb03-3cbb-4066-8088-c99fa87e91db
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-44aebb03-3cbb-4066-8088-c99fa87e91db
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
correlation: qa-81ec7c7f-25df-4ade-8d78-02f77a547ad3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81ec7c7f-25df-4ade-8d78-02f77a547ad3
Content-Type: application/json

--- request body ---
{"handle":"qa-3bdd125b4a07","password":"****"}

--- response: 401 in 16 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-81ec7c7f-25df-4ade-8d78-02f77a547ad3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 325
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-81ec7c7f-25df-4ade-8d78-02f77a547ad3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-be49c8ab-67e4-42ff-92d7-dfb3eb3c3f8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be49c8ab-67e4-42ff-92d7-dfb3eb3c3f8d
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-be49c8ab-67e4-42ff-92d7-dfb3eb3c3f8d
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
correlation: qa-f0715856-fce1-49cf-9165-2efdf01d44b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0715856-fce1-49cf-9165-2efdf01d44b8
Content-Type: application/json

--- request body ---
{"handle":"qa-a4d314a69417","password":"****"}

--- response: 401 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f0715856-fce1-49cf-9165-2efdf01d44b8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 317
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f0715856-fce1-49cf-9165-2efdf01d44b8"}
```
