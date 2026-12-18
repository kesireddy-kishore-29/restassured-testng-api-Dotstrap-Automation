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
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-93dc40ea-8e3b-463f-9233-ba4c1e0a3a78` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-cb2a91cd-7c1d-4dec-ae55-0b2b40a9d51d` |
| 3 | `POST /v1/auth/token` | 200 | 56 | `qa-5c9f471d-8177-4ad8-9317-10fd141f1cee` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-1d6e3f49-c60e-4cd4-9d37-c1b32f050317` |
| 5 | `GET /v1/credits/balance` | 503 | 21 | `qa-cb1aa250-eba9-4ae9-b47f-fd1b0a2a8444` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-00e85a9b-2671-410d-9f61-f2e6eaff6970` |
| 7 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-73a7ca5b-3b0b-44b5-97a7-c0069e2575af` |
| 8 | `POST /v1/auth/token` | 401 | 7 | `qa-c288a3cc-1295-4068-98c2-2a71a7b5d77b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-3b461724-55e2-4fd0-9100-a85cbcbaec3e` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-4e574f31-ff76-4b85-be12-d7f0e909ff22` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-93dc40ea-8e3b-463f-9233-ba4c1e0a3a78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93dc40ea-8e3b-463f-9233-ba4c1e0a3a78
Content-Type: application/json

--- request body ---
{"handle":"qa-14d828c34b2d","displayName":"QA 14d828c34b2d","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-93dc40ea-8e3b-463f-9233-ba4c1e0a3a78
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 360
RateLimit-Reset: 8
Location: /v1/accounts/qa-14d828c34b2d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_025ed3f0-08bc-4ab1-ad24-7e235be4b9ee","handle":"qa-14d828c34b2d","displayName":"QA 14d828c34b2d","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.708545750Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-cb2a91cd-7c1d-4dec-ae55-0b2b40a9d51d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb2a91cd-7c1d-4dec-ae55-0b2b40a9d51d
Content-Type: application/json

--- request body ---
{"handle":"qa-ac9b4a68f2a4","displayName":"QA ac9b4a68f2a4","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb2a91cd-7c1d-4dec-ae55-0b2b40a9d51d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 352
RateLimit-Reset: 8
Location: /v1/accounts/qa-ac9b4a68f2a4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_84e468f2-d082-4a2f-82ab-53b347871c49","handle":"qa-ac9b4a68f2a4","displayName":"QA ac9b4a68f2a4","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.749210623Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5c9f471d-8177-4ad8-9317-10fd141f1cee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c9f471d-8177-4ad8-9317-10fd141f1cee
Content-Type: application/json

--- request body ---
{"handle":"qa-14d828c34b2d","password":"****"}

--- response: 200 in 56 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c9f471d-8177-4ad8-9317-10fd141f1cee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 344
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_025ed3f0-08bc-4ab1-ad24-7e235be4b9ee"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1d6e3f49-c60e-4cd4-9d37-c1b32f050317

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d6e3f49-c60e-4cd4-9d37-c1b32f050317
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ac9b4a68f2a4","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d6e3f49-c60e-4cd4-9d37-c1b32f050317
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
Location: /v1/conversations/cnv_6e240636-3496-4488-a3be-5694f7ddb826
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_6e240636-3496-4488-a3be-5694f7ddb826","subject":"Error contract","status":"open","region":"eu","participants":["qa-14d828c34b2d","qa-ac9b4a68f2a4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:24.857338084Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-cb1aa250-eba9-4ae9-b47f-fd1b0a2a8444

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 37159d3a-57b6-42bb-9774-58f66b94a4dd
X-Correlation-Id: qa-cb1aa250-eba9-4ae9-b47f-fd1b0a2a8444
Content-Type: application/json

--- response: 503 in 21 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cb1aa250-eba9-4ae9-b47f-fd1b0a2a8444
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 263

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/balance","correlationId":"qa-cb1aa250-eba9-4ae9-b47f-fd1b0a2a8444"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-00e85a9b-2671-410d-9f61-f2e6eaff6970

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00e85a9b-2671-410d-9f61-f2e6eaff6970
Content-Type: application/json

--- request body ---
{"handle":"qa-ac9b4a68f2a4","password":"****"}

--- response: 200 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-00e85a9b-2671-410d-9f61-f2e6eaff6970
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 331
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_84e468f2-d082-4a2f-82ab-53b347871c49"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-73a7ca5b-3b0b-44b5-97a7-c0069e2575af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73a7ca5b-3b0b-44b5-97a7-c0069e2575af
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-73a7ca5b-3b0b-44b5-97a7-c0069e2575af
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
correlation: qa-c288a3cc-1295-4068-98c2-2a71a7b5d77b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c288a3cc-1295-4068-98c2-2a71a7b5d77b
Content-Type: application/json

--- request body ---
{"handle":"qa-ac9b4a68f2a4","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c288a3cc-1295-4068-98c2-2a71a7b5d77b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 328
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c288a3cc-1295-4068-98c2-2a71a7b5d77b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3b461724-55e2-4fd0-9100-a85cbcbaec3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b461724-55e2-4fd0-9100-a85cbcbaec3e
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3b461724-55e2-4fd0-9100-a85cbcbaec3e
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
correlation: qa-4e574f31-ff76-4b85-be12-d7f0e909ff22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e574f31-ff76-4b85-be12-d7f0e909ff22
Content-Type: application/json

--- request body ---
{"handle":"qa-14d828c34b2d","password":"****"}

--- response: 401 in 18 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4e574f31-ff76-4b85-be12-d7f0e909ff22
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 323
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4e574f31-ff76-4b85-be12-d7f0e909ff22"}
```
