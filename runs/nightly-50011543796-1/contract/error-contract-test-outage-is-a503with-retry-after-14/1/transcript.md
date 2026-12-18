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
| 1 | `POST /v1/accounts` | 201 | 48 | `qa-f9a0f467-8a2e-4f1f-8a9f-fdd80393d03d` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-4e00c467-5a5a-433e-9b7e-7ab4dd948d31` |
| 3 | `POST /v1/auth/token` | 200 | 50 | `qa-35acb000-9e97-4dea-bb8d-79fc4ce1e9f3` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-a19b0c3d-7623-4f25-a62e-45dc00e4d0c0` |
| 5 | `GET /v1/credits/ledger` | 503 | 17 | `qa-e609da93-9385-4477-bf5e-47724d0053c6` |
| 6 | `POST /v1/auth/token` | 200 | 40 | `qa-436579f9-27d0-411d-9fa8-ed7d353aaff9` |
| 7 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-ac9ff6a7-cf41-4371-a41d-07c6e2e15c54` |
| 8 | `POST /v1/auth/token` | 401 | 33 | `qa-88db2be4-94a0-446e-b027-2964beb532cd` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-a2022d57-08ab-422a-9aa4-9ce951479b81` |
| 10 | `POST /v1/auth/token` | 401 | 27 | `qa-5e5985ed-f801-4608-b9f8-9cfa61a4ca49` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f9a0f467-8a2e-4f1f-8a9f-fdd80393d03d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9a0f467-8a2e-4f1f-8a9f-fdd80393d03d
Content-Type: application/json

--- request body ---
{"handle":"qa-0dabc2a0df9d","displayName":"QA 0dabc2a0df9d","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9a0f467-8a2e-4f1f-8a9f-fdd80393d03d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 374
RateLimit-Reset: 6
Location: /v1/accounts/qa-0dabc2a0df9d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bd3330bb-2743-4e51-b04b-e934e786a213","handle":"qa-0dabc2a0df9d","displayName":"QA 0dabc2a0df9d","region":"eu","role":"user","createdAt":"2026-12-17T08:36:00.026558539Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4e00c467-5a5a-433e-9b7e-7ab4dd948d31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e00c467-5a5a-433e-9b7e-7ab4dd948d31
Content-Type: application/json

--- request body ---
{"handle":"qa-38eb68d23adf","displayName":"QA 38eb68d23adf","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e00c467-5a5a-433e-9b7e-7ab4dd948d31
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 366
RateLimit-Reset: 6
Location: /v1/accounts/qa-38eb68d23adf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6f46306f-687f-46cb-bb8a-6c51f42d8d8d","handle":"qa-38eb68d23adf","displayName":"QA 38eb68d23adf","region":"eu","role":"user","createdAt":"2026-12-17T08:36:00.070849795Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-35acb000-9e97-4dea-bb8d-79fc4ce1e9f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35acb000-9e97-4dea-bb8d-79fc4ce1e9f3
Content-Type: application/json

--- request body ---
{"handle":"qa-0dabc2a0df9d","password":"****"}

--- response: 200 in 50 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-35acb000-9e97-4dea-bb8d-79fc4ce1e9f3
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bd3330bb-2743-4e51-b04b-e934e786a213"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a19b0c3d-7623-4f25-a62e-45dc00e4d0c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a19b0c3d-7623-4f25-a62e-45dc00e4d0c0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-38eb68d23adf","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-a19b0c3d-7623-4f25-a62e-45dc00e4d0c0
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
Location: /v1/conversations/cnv_911973a1-ba72-4e39-8660-9ea3f329f126
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_911973a1-ba72-4e39-8660-9ea3f329f126","subject":"Error contract","status":"open","region":"eu","participants":["qa-0dabc2a0df9d","qa-38eb68d23adf"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:36:00.177941344Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-e609da93-9385-4477-bf5e-47724d0053c6

--- request headers ---
Accept: application/json
X-Fault-Key: b3cc2e46-4507-467d-b501-11c6cbc3fa2f
X-Fault: unavailable-once
X-Correlation-Id: qa-e609da93-9385-4477-bf5e-47724d0053c6
Content-Type: application/json

--- response: 503 in 17 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e609da93-9385-4477-bf5e-47724d0053c6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 262

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/ledger","correlationId":"qa-e609da93-9385-4477-bf5e-47724d0053c6"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-436579f9-27d0-411d-9fa8-ed7d353aaff9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-436579f9-27d0-411d-9fa8-ed7d353aaff9
Content-Type: application/json

--- request body ---
{"handle":"qa-38eb68d23adf","password":"****"}

--- response: 200 in 40 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-436579f9-27d0-411d-9fa8-ed7d353aaff9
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6f46306f-687f-46cb-bb8a-6c51f42d8d8d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ac9ff6a7-cf41-4371-a41d-07c6e2e15c54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac9ff6a7-cf41-4371-a41d-07c6e2e15c54
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ac9ff6a7-cf41-4371-a41d-07c6e2e15c54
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
correlation: qa-88db2be4-94a0-446e-b027-2964beb532cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88db2be4-94a0-446e-b027-2964beb532cd
Content-Type: application/json

--- request body ---
{"handle":"qa-38eb68d23adf","password":"****"}

--- response: 401 in 33 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-88db2be4-94a0-446e-b027-2964beb532cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 341
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-88db2be4-94a0-446e-b027-2964beb532cd"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a2022d57-08ab-422a-9aa4-9ce951479b81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2022d57-08ab-422a-9aa4-9ce951479b81
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a2022d57-08ab-422a-9aa4-9ce951479b81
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
correlation: qa-5e5985ed-f801-4608-b9f8-9cfa61a4ca49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e5985ed-f801-4608-b9f8-9cfa61a4ca49
Content-Type: application/json

--- request body ---
{"handle":"qa-0dabc2a0df9d","password":"****"}

--- response: 401 in 27 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5e5985ed-f801-4608-b9f8-9cfa61a4ca49
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 334
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5e5985ed-f801-4608-b9f8-9cfa61a4ca49"}
```
