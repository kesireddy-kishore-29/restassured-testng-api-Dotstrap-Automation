# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[16]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-dfe7fe22-100f-47fa-8015-0eabb661627b` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-f42836a4-7b25-42bf-ac89-bd6cf25e2592` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-7d9e5036-6b09-4343-bd8b-e49ae4008188` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-a173d903-5c58-4ce4-a0fe-fbb9a53405d1` |
| 5 | `POST /v1/credits/purchases` | 415 | 22 | `qa-9ebb3cbb-31ed-40cb-bf29-cc25e43acfd5` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-c17d1649-c4ce-45e6-85fd-aa11ad227733` |
| 7 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-37e14cd5-4808-4e06-9846-6715a10e6690` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-4be18fda-225e-4791-ae08-a7d1a136a9d3` |
| 9 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-708b8918-24fb-4dbc-8c9e-fa4ac4648e6d` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-73dc7a62-b065-4087-bc70-5252f6884cd4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-dfe7fe22-100f-47fa-8015-0eabb661627b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dfe7fe22-100f-47fa-8015-0eabb661627b
Content-Type: application/json

--- request body ---
{"handle":"qa-4325e3ad8943","displayName":"QA 4325e3ad8943","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-dfe7fe22-100f-47fa-8015-0eabb661627b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 322
RateLimit-Reset: 6
Location: /v1/accounts/qa-4325e3ad8943
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cd24dee1-9e86-4d9f-81dd-68a9822bd5f4","handle":"qa-4325e3ad8943","displayName":"QA 4325e3ad8943","region":"eu","role":"user","createdAt":"2026-12-04T03:19:56.373954925Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f42836a4-7b25-42bf-ac89-bd6cf25e2592

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f42836a4-7b25-42bf-ac89-bd6cf25e2592
Content-Type: application/json

--- request body ---
{"handle":"qa-9cb9807aa200","displayName":"QA 9cb9807aa200","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-f42836a4-7b25-42bf-ac89-bd6cf25e2592
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 316
RateLimit-Reset: 5
Location: /v1/accounts/qa-9cb9807aa200
X-Served-Region: eu
Content-Length: 181

{"id":"acc_00ff4094-4411-4b05-bf64-56eb38ce8fb6","handle":"qa-9cb9807aa200","displayName":"QA 9cb9807aa200","region":"eu","role":"user","createdAt":"2026-12-04T03:19:56.419506424Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7d9e5036-6b09-4343-bd8b-e49ae4008188

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d9e5036-6b09-4343-bd8b-e49ae4008188
Content-Type: application/json

--- request body ---
{"handle":"qa-4325e3ad8943","password":"****"}

--- response: 200 in 30 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d9e5036-6b09-4343-bd8b-e49ae4008188
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 309
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cd24dee1-9e86-4d9f-81dd-68a9822bd5f4"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a173d903-5c58-4ce4-a0fe-fbb9a53405d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a173d903-5c58-4ce4-a0fe-fbb9a53405d1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9cb9807aa200","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-a173d903-5c58-4ce4-a0fe-fbb9a53405d1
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
Location: /v1/conversations/cnv_747a6c5b-c920-40b8-ab36-08ea22325ac3
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_747a6c5b-c920-40b8-ab36-08ea22325ac3","subject":"Error contract","status":"open","region":"eu","participants":["qa-4325e3ad8943","qa-9cb9807aa200"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:56.489713236Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9ebb3cbb-31ed-40cb-bf29-cc25e43acfd5

--- request headers ---
Accept: application/json
Idempotency-Key: qa-567aae33942143ecbe9016300a897c29
X-Correlation-Id: qa-9ebb3cbb-31ed-40cb-bf29-cc25e43acfd5
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 22 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9ebb3cbb-31ed-40cb-bf29-cc25e43acfd5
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
Content-Length: 261

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/credits/purchases","correlationId":"qa-9ebb3cbb-31ed-40cb-bf29-cc25e43acfd5"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c17d1649-c4ce-45e6-85fd-aa11ad227733

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c17d1649-c4ce-45e6-85fd-aa11ad227733
Content-Type: application/json

--- request body ---
{"handle":"qa-9cb9807aa200","password":"****"}

--- response: 200 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-c17d1649-c4ce-45e6-85fd-aa11ad227733
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 304
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_00ff4094-4411-4b05-bf64-56eb38ce8fb6"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-37e14cd5-4808-4e06-9846-6715a10e6690

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37e14cd5-4808-4e06-9846-6715a10e6690
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-37e14cd5-4808-4e06-9846-6715a10e6690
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
correlation: qa-4be18fda-225e-4791-ae08-a7d1a136a9d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4be18fda-225e-4791-ae08-a7d1a136a9d3
Content-Type: application/json

--- request body ---
{"handle":"qa-9cb9807aa200","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4be18fda-225e-4791-ae08-a7d1a136a9d3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 302
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4be18fda-225e-4791-ae08-a7d1a136a9d3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-708b8918-24fb-4dbc-8c9e-fa4ac4648e6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-708b8918-24fb-4dbc-8c9e-fa4ac4648e6d
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-708b8918-24fb-4dbc-8c9e-fa4ac4648e6d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-73dc7a62-b065-4087-bc70-5252f6884cd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73dc7a62-b065-4087-bc70-5252f6884cd4
Content-Type: application/json

--- request body ---
{"handle":"qa-4325e3ad8943","password":"****"}

--- response: 401 in 15 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-73dc7a62-b065-4087-bc70-5252f6884cd4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 298
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-73dc7a62-b065-4087-bc70-5252f6884cd4"}
```
