# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[10]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 9 | `qa-4399ea4f-761d-4a1b-8192-6efad629db23` |
| 2 | `POST /v1/accounts` | 201 | 17 | `qa-a69e692b-12fd-41a2-8220-6fcfe4ba465f` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-36b9d770-2cee-4f47-bfb4-1617bcebdcf4` |
| 4 | `POST /v1/conversations` | 201 | 22 | `qa-497748f1-6458-4bb9-89c7-f1c5c9081ac2` |
| 5 | `POST /v1/conversations` | 415 | 27 | `qa-8b3ec64f-3b0b-434e-87a7-ac37cf7b2ed5` |
| 6 | `POST /v1/auth/token` | 200 | 25 | `qa-76422883-968c-4f99-854a-40b16fe23e32` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-aa7ec62e-c2da-4a72-a836-ee431d28ccb8` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-4bc1f9af-356c-404a-8e79-572e1c9123a7` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-078657d3-5175-4efd-8593-487469e80684` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-48a26265-8162-4252-9e40-649ed48cf1c0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4399ea4f-761d-4a1b-8192-6efad629db23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4399ea4f-761d-4a1b-8192-6efad629db23
Content-Type: application/json

--- request body ---
{"handle":"qa-61ce0ef7c871","displayName":"QA 61ce0ef7c871","password":"****","region":"eu"}

--- response: 201 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-4399ea4f-761d-4a1b-8192-6efad629db23
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 405
RateLimit-Reset: 8
Location: /v1/accounts/qa-61ce0ef7c871
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a2ecce45-992a-493d-be4e-5c2a77ad32d9","handle":"qa-61ce0ef7c871","displayName":"QA 61ce0ef7c871","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.512586787Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a69e692b-12fd-41a2-8220-6fcfe4ba465f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a69e692b-12fd-41a2-8220-6fcfe4ba465f
Content-Type: application/json

--- request body ---
{"handle":"qa-f6ebf561c2c6","displayName":"QA f6ebf561c2c6","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-a69e692b-12fd-41a2-8220-6fcfe4ba465f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 399
RateLimit-Reset: 8
Location: /v1/accounts/qa-f6ebf561c2c6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_605ae48b-07f5-42f7-ab2f-b1f4e20832e4","handle":"qa-f6ebf561c2c6","displayName":"QA f6ebf561c2c6","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.550963313Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-36b9d770-2cee-4f47-bfb4-1617bcebdcf4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36b9d770-2cee-4f47-bfb4-1617bcebdcf4
Content-Type: application/json

--- request body ---
{"handle":"qa-61ce0ef7c871","password":"****"}

--- response: 200 in 28 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-36b9d770-2cee-4f47-bfb4-1617bcebdcf4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 395
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a2ecce45-992a-493d-be4e-5c2a77ad32d9"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-497748f1-6458-4bb9-89c7-f1c5c9081ac2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-497748f1-6458-4bb9-89c7-f1c5c9081ac2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f6ebf561c2c6","subject":"Error contract","message":"Hi"}

--- response: 201 in 22 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-497748f1-6458-4bb9-89c7-f1c5c9081ac2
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
Location: /v1/conversations/cnv_027525f6-805a-4fca-840b-b4f9f671f62e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_027525f6-805a-4fca-840b-b4f9f671f62e","subject":"Error contract","status":"open","region":"eu","participants":["qa-61ce0ef7c871","qa-f6ebf561c2c6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:41.620176023Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-8b3ec64f-3b0b-434e-87a7-ac37cf7b2ed5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b3ec64f-3b0b-434e-87a7-ac37cf7b2ed5
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 27 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8b3ec64f-3b0b-434e-87a7-ac37cf7b2ed5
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
Content-Length: 257

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations","correlationId":"qa-8b3ec64f-3b0b-434e-87a7-ac37cf7b2ed5"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-76422883-968c-4f99-854a-40b16fe23e32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76422883-968c-4f99-854a-40b16fe23e32
Content-Type: application/json

--- request body ---
{"handle":"qa-f6ebf561c2c6","password":"****"}

--- response: 200 in 25 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-76422883-968c-4f99-854a-40b16fe23e32
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 378
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_605ae48b-07f5-42f7-ab2f-b1f4e20832e4"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-aa7ec62e-c2da-4a72-a836-ee431d28ccb8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa7ec62e-c2da-4a72-a836-ee431d28ccb8
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-aa7ec62e-c2da-4a72-a836-ee431d28ccb8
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
correlation: qa-4bc1f9af-356c-404a-8e79-572e1c9123a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4bc1f9af-356c-404a-8e79-572e1c9123a7
Content-Type: application/json

--- request body ---
{"handle":"qa-f6ebf561c2c6","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4bc1f9af-356c-404a-8e79-572e1c9123a7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 372
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4bc1f9af-356c-404a-8e79-572e1c9123a7"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-078657d3-5175-4efd-8593-487469e80684

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-078657d3-5175-4efd-8593-487469e80684
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-078657d3-5175-4efd-8593-487469e80684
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
correlation: qa-48a26265-8162-4252-9e40-649ed48cf1c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48a26265-8162-4252-9e40-649ed48cf1c0
Content-Type: application/json

--- request body ---
{"handle":"qa-61ce0ef7c871","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-48a26265-8162-4252-9e40-649ed48cf1c0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 365
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-48a26265-8162-4252-9e40-649ed48cf1c0"}
```
