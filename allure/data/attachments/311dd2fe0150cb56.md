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
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-53f3711e-1f46-426c-afa9-f6b59d0bf18c` |
| 2 | `POST /v1/accounts` | 201 | 21 | `qa-79b68c44-1f4d-4d22-bdb1-ae426681457a` |
| 3 | `POST /v1/auth/token` | 200 | 17 | `qa-fa57643b-ed4d-4b2f-b710-56aec42c8ae0` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-f88b9853-6d8f-49ab-b45d-0c27c24cecac` |
| 5 | `POST /v1/credits/purchases` | 415 | 16 | `qa-b603d00b-9173-4536-9f2b-fb417f4f1b58` |
| 6 | `POST /v1/auth/token` | 200 | 8 | `qa-1aceed94-d72b-4274-9eda-2e23e77f66e5` |
| 7 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-3e6b9e6b-2268-45b2-9175-8f557b072ae1` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-1c340a42-e509-4875-aaff-e09261c412f0` |
| 9 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-f7416963-2e6f-443c-a9c6-a800119c3ae9` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-c053a7df-0657-4e3e-9cf9-ffa9ee7df8b8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-53f3711e-1f46-426c-afa9-f6b59d0bf18c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53f3711e-1f46-426c-afa9-f6b59d0bf18c
Content-Type: application/json

--- request body ---
{"handle":"qa-435387ce79a9","displayName":"QA 435387ce79a9","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-53f3711e-1f46-426c-afa9-f6b59d0bf18c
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
Location: /v1/accounts/qa-435387ce79a9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e989e9fb-7028-44dd-8393-57803f3fef51","handle":"qa-435387ce79a9","displayName":"QA 435387ce79a9","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.947736792Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-79b68c44-1f4d-4d22-bdb1-ae426681457a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79b68c44-1f4d-4d22-bdb1-ae426681457a
Content-Type: application/json

--- request body ---
{"handle":"qa-fdb960331e90","displayName":"QA fdb960331e90","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-79b68c44-1f4d-4d22-bdb1-ae426681457a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 331
RateLimit-Reset: 7
Location: /v1/accounts/qa-fdb960331e90
X-Served-Region: eu
Content-Length: 181

{"id":"acc_526f14a9-e85a-4f0d-ad24-9d9bfafba2e4","handle":"qa-fdb960331e90","displayName":"QA fdb960331e90","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.967361593Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-fa57643b-ed4d-4b2f-b710-56aec42c8ae0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa57643b-ed4d-4b2f-b710-56aec42c8ae0
Content-Type: application/json

--- request body ---
{"handle":"qa-435387ce79a9","password":"****"}

--- response: 200 in 17 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa57643b-ed4d-4b2f-b710-56aec42c8ae0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 327
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e989e9fb-7028-44dd-8393-57803f3fef51"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f88b9853-6d8f-49ab-b45d-0c27c24cecac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f88b9853-6d8f-49ab-b45d-0c27c24cecac
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fdb960331e90","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f88b9853-6d8f-49ab-b45d-0c27c24cecac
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
Location: /v1/conversations/cnv_e415432b-1020-44ae-bf1f-24527f87e5ca
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e415432b-1020-44ae-bf1f-24527f87e5ca","subject":"Error contract","status":"open","region":"eu","participants":["qa-435387ce79a9","qa-fdb960331e90"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:20.021900034Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b603d00b-9173-4536-9f2b-fb417f4f1b58

--- request headers ---
Accept: application/json
Idempotency-Key: qa-0e3549ae5fd14a159d472df2ab1f919d
X-Correlation-Id: qa-b603d00b-9173-4536-9f2b-fb417f4f1b58
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 16 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b603d00b-9173-4536-9f2b-fb417f4f1b58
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/credits/purchases","correlationId":"qa-b603d00b-9173-4536-9f2b-fb417f4f1b58"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1aceed94-d72b-4274-9eda-2e23e77f66e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1aceed94-d72b-4274-9eda-2e23e77f66e5
Content-Type: application/json

--- request body ---
{"handle":"qa-fdb960331e90","password":"****"}

--- response: 200 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1aceed94-d72b-4274-9eda-2e23e77f66e5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 320
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_526f14a9-e85a-4f0d-ad24-9d9bfafba2e4"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3e6b9e6b-2268-45b2-9175-8f557b072ae1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e6b9e6b-2268-45b2-9175-8f557b072ae1
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3e6b9e6b-2268-45b2-9175-8f557b072ae1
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
correlation: qa-1c340a42-e509-4875-aaff-e09261c412f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c340a42-e509-4875-aaff-e09261c412f0
Content-Type: application/json

--- request body ---
{"handle":"qa-fdb960331e90","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1c340a42-e509-4875-aaff-e09261c412f0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 318
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1c340a42-e509-4875-aaff-e09261c412f0"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f7416963-2e6f-443c-a9c6-a800119c3ae9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7416963-2e6f-443c-a9c6-a800119c3ae9
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f7416963-2e6f-443c-a9c6-a800119c3ae9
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
correlation: qa-c053a7df-0657-4e3e-9cf9-ffa9ee7df8b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c053a7df-0657-4e3e-9cf9-ffa9ee7df8b8
Content-Type: application/json

--- request body ---
{"handle":"qa-435387ce79a9","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c053a7df-0657-4e3e-9cf9-ffa9ee7df8b8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 314
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c053a7df-0657-4e3e-9cf9-ffa9ee7df8b8"}
```
