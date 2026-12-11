# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[7]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-ef5768bd-19dc-4834-9d28-6019a4cd72fb` |
| 2 | `POST /v1/accounts` | 201 | 43 | `qa-8925afa0-ae8d-4ecc-bf00-f849a7ed1dce` |
| 3 | `POST /v1/auth/token` | 200 | 51 | `qa-af10dc4a-6510-4b62-8311-87593c57e7b7` |
| 4 | `POST /v1/conversations` | 201 | 38 | `qa-6685094c-4d15-4396-873c-1d67e144e7ac` |
| 5 | `PATCH /v1/accounts/me` | 415 | 15 | `qa-fc66adc6-91b0-4d4f-9cc1-ebdb259a56d0` |
| 6 | `POST /v1/auth/token` | 200 | 30 | `qa-572cfa47-c154-4c81-885a-f2f8f51195d3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-5787db2e-c973-47cd-8554-3b2c0396aa36` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-3ac42f17-efe1-471d-a3ba-0cbab902960b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-73bfc98c-c17f-48ee-b3bb-d147823f31dc` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-9ea225c7-afe0-4e7b-a00e-9c08fe910076` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ef5768bd-19dc-4834-9d28-6019a4cd72fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef5768bd-19dc-4834-9d28-6019a4cd72fb
Content-Type: application/json

--- request body ---
{"handle":"qa-5048bd2bf43a","displayName":"QA 5048bd2bf43a","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef5768bd-19dc-4834-9d28-6019a4cd72fb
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
Location: /v1/accounts/qa-5048bd2bf43a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b8d30415-d038-4e40-bdd5-4dcfaa9f947b","handle":"qa-5048bd2bf43a","displayName":"QA 5048bd2bf43a","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.612206286Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8925afa0-ae8d-4ecc-bf00-f849a7ed1dce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8925afa0-ae8d-4ecc-bf00-f849a7ed1dce
Content-Type: application/json

--- request body ---
{"handle":"qa-b35bb0eee409","displayName":"QA b35bb0eee409","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-8925afa0-ae8d-4ecc-bf00-f849a7ed1dce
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
Location: /v1/accounts/qa-b35bb0eee409
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0a413b14-0c62-4204-9da8-36ecbdea7e5d","handle":"qa-b35bb0eee409","displayName":"QA b35bb0eee409","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.690746289Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-af10dc4a-6510-4b62-8311-87593c57e7b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af10dc4a-6510-4b62-8311-87593c57e7b7
Content-Type: application/json

--- request body ---
{"handle":"qa-5048bd2bf43a","password":"****"}

--- response: 200 in 51 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-af10dc4a-6510-4b62-8311-87593c57e7b7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 443
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b8d30415-d038-4e40-bdd5-4dcfaa9f947b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6685094c-4d15-4396-873c-1d67e144e7ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6685094c-4d15-4396-873c-1d67e144e7ac
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b35bb0eee409","subject":"Error contract","message":"Hi"}

--- response: 201 in 38 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-6685094c-4d15-4396-873c-1d67e144e7ac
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
Location: /v1/conversations/cnv_47059748-0534-4fa5-8efa-bfbd9b2837d2
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_47059748-0534-4fa5-8efa-bfbd9b2837d2","subject":"Error contract","status":"open","region":"eu","participants":["qa-5048bd2bf43a","qa-b35bb0eee409"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:49.842435707Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-fc66adc6-91b0-4d4f-9cc1-ebdb259a56d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc66adc6-91b0-4d4f-9cc1-ebdb259a56d0
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fc66adc6-91b0-4d4f-9cc1-ebdb259a56d0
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
Content-Length: 255

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts/me","correlationId":"qa-fc66adc6-91b0-4d4f-9cc1-ebdb259a56d0"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-572cfa47-c154-4c81-885a-f2f8f51195d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-572cfa47-c154-4c81-885a-f2f8f51195d3
Content-Type: application/json

--- request body ---
{"handle":"qa-b35bb0eee409","password":"****"}

--- response: 200 in 30 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-572cfa47-c154-4c81-885a-f2f8f51195d3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 419
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0a413b14-0c62-4204-9da8-36ecbdea7e5d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5787db2e-c973-47cd-8554-3b2c0396aa36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5787db2e-c973-47cd-8554-3b2c0396aa36
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5787db2e-c973-47cd-8554-3b2c0396aa36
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
correlation: qa-3ac42f17-efe1-471d-a3ba-0cbab902960b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ac42f17-efe1-471d-a3ba-0cbab902960b
Content-Type: application/json

--- request body ---
{"handle":"qa-b35bb0eee409","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3ac42f17-efe1-471d-a3ba-0cbab902960b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 409
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3ac42f17-efe1-471d-a3ba-0cbab902960b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-73bfc98c-c17f-48ee-b3bb-d147823f31dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73bfc98c-c17f-48ee-b3bb-d147823f31dc
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-73bfc98c-c17f-48ee-b3bb-d147823f31dc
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
correlation: qa-9ea225c7-afe0-4e7b-a00e-9c08fe910076

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ea225c7-afe0-4e7b-a00e-9c08fe910076
Content-Type: application/json

--- request body ---
{"handle":"qa-5048bd2bf43a","password":"****"}

--- response: 401 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9ea225c7-afe0-4e7b-a00e-9c08fe910076
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 398
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9ea225c7-afe0-4e7b-a00e-9c08fe910076"}
```
