# Transcript: Every operation answers an outage with a 503 problem and Retry-After [PATCH /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[3]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 532 | `qa-d82040d9-d2eb-4dbe-b6df-84dc6629fa21` |
| 2 | `POST /v1/accounts` | 201 | 109 | `qa-2c4c8866-8463-403b-8de8-f8cfe62751fb` |
| 3 | `POST /v1/auth/token` | 200 | 68 | `qa-1a2bff73-35ce-423b-ac99-2e7ea29d00b6` |
| 4 | `POST /v1/conversations` | 201 | 36 | `qa-26020e56-6e6b-4b1d-98c1-1dbc09429e90` |
| 5 | `PATCH /v1/accounts/me` | 503 | 19 | `qa-81aee49f-ad09-4203-a719-7c7bb9b9dda0` |
| 6 | `POST /v1/auth/token` | 200 | 62 | `qa-c1ba67b7-9b9b-4531-8abd-e4113a9b91dc` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-d876a1f5-6968-4fce-8e49-0318d41c5a5c` |
| 8 | `POST /v1/auth/token` | 401 | 49 | `qa-2d06ab58-c6cc-4f69-9c91-152840424b2b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 35 | `qa-b61eb3e5-dc62-4762-b8cc-6cc69a1d45a5` |
| 10 | `POST /v1/auth/token` | 401 | 38 | `qa-e48581ef-3341-471f-8693-9b01d6379185` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d82040d9-d2eb-4dbe-b6df-84dc6629fa21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d82040d9-d2eb-4dbe-b6df-84dc6629fa21
Content-Type: application/json

--- request body ---
{"handle":"qa-bd9dd956a69e","displayName":"QA bd9dd956a69e","password":"****","region":"eu"}

--- response: 201 in 532 ms ---
Date: Thu, 17 Dec 2026 08:35:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-d82040d9-d2eb-4dbe-b6df-84dc6629fa21
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Location: /v1/accounts/qa-bd9dd956a69e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_974578c2-a338-4414-9ed4-aab6fba31ea4","handle":"qa-bd9dd956a69e","displayName":"QA bd9dd956a69e","region":"eu","role":"user","createdAt":"2026-12-17T08:35:56.084362586Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2c4c8866-8463-403b-8de8-f8cfe62751fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c4c8866-8463-403b-8de8-f8cfe62751fb
Content-Type: application/json

--- request body ---
{"handle":"qa-e14e65de5c8f","displayName":"QA e14e65de5c8f","password":"****","region":"eu"}

--- response: 201 in 109 ms ---
Date: Thu, 17 Dec 2026 08:35:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c4c8866-8463-403b-8de8-f8cfe62751fb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 10
Location: /v1/accounts/qa-e14e65de5c8f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dd944f56-1566-407a-add4-66aafd792cc7","handle":"qa-e14e65de5c8f","displayName":"QA e14e65de5c8f","region":"eu","role":"user","createdAt":"2026-12-17T08:35:56.837110664Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1a2bff73-35ce-423b-ac99-2e7ea29d00b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a2bff73-35ce-423b-ac99-2e7ea29d00b6
Content-Type: application/json

--- request body ---
{"handle":"qa-bd9dd956a69e","password":"****"}

--- response: 200 in 68 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-1a2bff73-35ce-423b-ac99-2e7ea29d00b6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_974578c2-a338-4414-9ed4-aab6fba31ea4"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-26020e56-6e6b-4b1d-98c1-1dbc09429e90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26020e56-6e6b-4b1d-98c1-1dbc09429e90
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e14e65de5c8f","subject":"Error contract","message":"Hi"}

--- response: 201 in 36 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-26020e56-6e6b-4b1d-98c1-1dbc09429e90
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
Location: /v1/conversations/cnv_4a14f1db-1206-46c6-922c-193e6e77df5a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4a14f1db-1206-46c6-922c-193e6e77df5a","subject":"Error contract","status":"open","region":"eu","participants":["qa-bd9dd956a69e","qa-e14e65de5c8f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:57.100417402Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-81aee49f-ad09-4203-a719-7c7bb9b9dda0

--- request headers ---
Accept: application/json
X-Fault-Key: ba3fea53-27c9-4043-b88e-c69367c75c67
X-Fault: unavailable-once
X-Correlation-Id: qa-81aee49f-ad09-4203-a719-7c7bb9b9dda0
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 503 in 19 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-81aee49f-ad09-4203-a719-7c7bb9b9dda0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-81aee49f-ad09-4203-a719-7c7bb9b9dda0"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c1ba67b7-9b9b-4531-8abd-e4113a9b91dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1ba67b7-9b9b-4531-8abd-e4113a9b91dc
Content-Type: application/json

--- request body ---
{"handle":"qa-e14e65de5c8f","password":"****"}

--- response: 200 in 62 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-c1ba67b7-9b9b-4531-8abd-e4113a9b91dc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 544
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dd944f56-1566-407a-add4-66aafd792cc7"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d876a1f5-6968-4fce-8e49-0318d41c5a5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d876a1f5-6968-4fce-8e49-0318d41c5a5c
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d876a1f5-6968-4fce-8e49-0318d41c5a5c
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
correlation: qa-2d06ab58-c6cc-4f69-9c91-152840424b2b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d06ab58-c6cc-4f69-9c91-152840424b2b
Content-Type: application/json

--- request body ---
{"handle":"qa-e14e65de5c8f","password":"****"}

--- response: 401 in 49 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2d06ab58-c6cc-4f69-9c91-152840424b2b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 526
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2d06ab58-c6cc-4f69-9c91-152840424b2b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b61eb3e5-dc62-4762-b8cc-6cc69a1d45a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b61eb3e5-dc62-4762-b8cc-6cc69a1d45a5
Content-Type: application/json

--- response: 204 in 35 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b61eb3e5-dc62-4762-b8cc-6cc69a1d45a5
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
correlation: qa-e48581ef-3341-471f-8693-9b01d6379185

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e48581ef-3341-471f-8693-9b01d6379185
Content-Type: application/json

--- request body ---
{"handle":"qa-bd9dd956a69e","password":"****"}

--- response: 401 in 38 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e48581ef-3341-471f-8693-9b01d6379185
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 513
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e48581ef-3341-471f-8693-9b01d6379185"}
```
