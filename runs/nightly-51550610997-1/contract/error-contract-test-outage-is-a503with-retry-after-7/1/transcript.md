# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[7]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 57 | `qa-675729ec-c8ce-4343-90d4-d9b72d4dc2ff` |
| 2 | `POST /v1/accounts` | 201 | 34 | `qa-a54df5ac-1d44-4c34-a67e-8bae644ecd97` |
| 3 | `POST /v1/auth/token` | 200 | 38 | `qa-266e6866-63a2-435b-92c6-60e852af4fb2` |
| 4 | `POST /v1/conversations` | 201 | 22 | `qa-f43b4150-8eab-4a67-b2c8-0a9256b14f75` |
| 5 | `GET /v1/conversations` | 503 | 18 | `qa-d5eae320-96c3-4605-9f4d-7d02a98f07cc` |
| 6 | `POST /v1/auth/token` | 200 | 54 | `qa-0f7e7e25-f27f-45df-ab9b-db89d4b8b9ed` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-33378fdd-5995-4680-8d90-0026c0cd3e6b` |
| 8 | `POST /v1/auth/token` | 401 | 5 | `qa-186172dc-8dd4-42c9-91ad-67e230a968f8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-9be06002-bc95-45a9-822d-77abc1fcb59d` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-f8b4b2fa-985f-4e15-9848-5703690a660c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-675729ec-c8ce-4343-90d4-d9b72d4dc2ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-675729ec-c8ce-4343-90d4-d9b72d4dc2ff
Content-Type: application/json

--- request body ---
{"handle":"qa-de89ae75543a","displayName":"QA de89ae75543a","password":"****","region":"eu"}

--- response: 201 in 57 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-675729ec-c8ce-4343-90d4-d9b72d4dc2ff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 496
RateLimit-Reset: 8
Location: /v1/accounts/qa-de89ae75543a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6254d236-facf-426e-a636-22e292328d6a","handle":"qa-de89ae75543a","displayName":"QA de89ae75543a","region":"eu","role":"user","createdAt":"2026-12-24T08:59:19.638923806Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a54df5ac-1d44-4c34-a67e-8bae644ecd97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a54df5ac-1d44-4c34-a67e-8bae644ecd97
Content-Type: application/json

--- request body ---
{"handle":"qa-34eec507317e","displayName":"QA 34eec507317e","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a54df5ac-1d44-4c34-a67e-8bae644ecd97
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 487
RateLimit-Reset: 8
Location: /v1/accounts/qa-34eec507317e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3e520a59-481d-4cf7-b2ab-041691c24f93","handle":"qa-34eec507317e","displayName":"QA 34eec507317e","region":"eu","role":"user","createdAt":"2026-12-24T08:59:19.698974298Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-266e6866-63a2-435b-92c6-60e852af4fb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-266e6866-63a2-435b-92c6-60e852af4fb2
Content-Type: application/json

--- request body ---
{"handle":"qa-de89ae75543a","password":"****"}

--- response: 200 in 38 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-266e6866-63a2-435b-92c6-60e852af4fb2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 476
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6254d236-facf-426e-a636-22e292328d6a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f43b4150-8eab-4a67-b2c8-0a9256b14f75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f43b4150-8eab-4a67-b2c8-0a9256b14f75
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-34eec507317e","subject":"Error contract","message":"Hi"}

--- response: 201 in 22 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f43b4150-8eab-4a67-b2c8-0a9256b14f75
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
Location: /v1/conversations/cnv_22e3eabd-81f8-4b7f-ad46-4c419962ed64
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_22e3eabd-81f8-4b7f-ad46-4c419962ed64","subject":"Error contract","status":"open","region":"eu","participants":["qa-de89ae75543a","qa-34eec507317e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:19.812151753Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-d5eae320-96c3-4605-9f4d-7d02a98f07cc

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 8dcc6ab5-18ae-4d21-9f86-e7e13fd29af0
X-Correlation-Id: qa-d5eae320-96c3-4605-9f4d-7d02a98f07cc
Content-Type: application/json

--- response: 503 in 18 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d5eae320-96c3-4605-9f4d-7d02a98f07cc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-d5eae320-96c3-4605-9f4d-7d02a98f07cc"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0f7e7e25-f27f-45df-ab9b-db89d4b8b9ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f7e7e25-f27f-45df-ab9b-db89d4b8b9ed
Content-Type: application/json

--- request body ---
{"handle":"qa-34eec507317e","password":"****"}

--- response: 200 in 54 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f7e7e25-f27f-45df-ab9b-db89d4b8b9ed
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3e520a59-481d-4cf7-b2ab-041691c24f93"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-33378fdd-5995-4680-8d90-0026c0cd3e6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33378fdd-5995-4680-8d90-0026c0cd3e6b
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-33378fdd-5995-4680-8d90-0026c0cd3e6b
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
correlation: qa-186172dc-8dd4-42c9-91ad-67e230a968f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-186172dc-8dd4-42c9-91ad-67e230a968f8
Content-Type: application/json

--- request body ---
{"handle":"qa-34eec507317e","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-186172dc-8dd4-42c9-91ad-67e230a968f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 454
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-186172dc-8dd4-42c9-91ad-67e230a968f8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9be06002-bc95-45a9-822d-77abc1fcb59d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9be06002-bc95-45a9-822d-77abc1fcb59d
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9be06002-bc95-45a9-822d-77abc1fcb59d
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
correlation: qa-f8b4b2fa-985f-4e15-9848-5703690a660c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8b4b2fa-985f-4e15-9848-5703690a660c
Content-Type: application/json

--- request body ---
{"handle":"qa-de89ae75543a","password":"****"}

--- response: 401 in 21 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f8b4b2fa-985f-4e15-9848-5703690a660c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 447
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f8b4b2fa-985f-4e15-9848-5703690a660c"}
```
