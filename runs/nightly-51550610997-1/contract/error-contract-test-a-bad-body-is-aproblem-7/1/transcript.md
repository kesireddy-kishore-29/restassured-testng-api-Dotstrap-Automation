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
| 1 | `POST /v1/accounts` | 201 | 42 | `qa-633bac67-b126-4e78-ab52-fefcd9dcdf67` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-a87330f8-710f-47d3-82e7-309ed6297ac4` |
| 3 | `POST /v1/auth/token` | 200 | 46 | `qa-1f68155f-2447-4be0-ad41-976d00a0ee04` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-6ae1a2c5-55af-4cce-be40-86fb7020babe` |
| 5 | `PATCH /v1/accounts/me` | 415 | 27 | `qa-1176478c-6123-43dc-b34b-840ee60090be` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-136cc19e-943e-4847-a286-c3b5ce110d60` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-56a515fa-1bcd-4d40-9c15-605da362069e` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-f747b2ca-154f-4a16-ab0a-bb36340a7425` |
| 9 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-72c895e5-2aaa-4cfe-a162-a981fa84fd26` |
| 10 | `POST /v1/auth/token` | 401 | 20 | `qa-078657da-39d3-430a-914b-f47a70de7f75` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-633bac67-b126-4e78-ab52-fefcd9dcdf67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-633bac67-b126-4e78-ab52-fefcd9dcdf67
Content-Type: application/json

--- request body ---
{"handle":"qa-54e94c01f0e1","displayName":"QA 54e94c01f0e1","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-633bac67-b126-4e78-ab52-fefcd9dcdf67
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 495
RateLimit-Reset: 8
Location: /v1/accounts/qa-54e94c01f0e1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_48fec338-886f-4fc2-94af-875461d3e231","handle":"qa-54e94c01f0e1","displayName":"QA 54e94c01f0e1","region":"eu","role":"user","createdAt":"2026-12-24T08:59:19.649011304Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a87330f8-710f-47d3-82e7-309ed6297ac4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a87330f8-710f-47d3-82e7-309ed6297ac4
Content-Type: application/json

--- request body ---
{"handle":"qa-5e8856008e40","displayName":"QA 5e8856008e40","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a87330f8-710f-47d3-82e7-309ed6297ac4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 488
RateLimit-Reset: 8
Location: /v1/accounts/qa-5e8856008e40
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e1ef48c1-79fd-49f2-b9f1-9030905a6ac3","handle":"qa-5e8856008e40","displayName":"QA 5e8856008e40","region":"eu","role":"user","createdAt":"2026-12-24T08:59:19.689964422Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1f68155f-2447-4be0-ad41-976d00a0ee04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f68155f-2447-4be0-ad41-976d00a0ee04
Content-Type: application/json

--- request body ---
{"handle":"qa-54e94c01f0e1","password":"****"}

--- response: 200 in 46 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f68155f-2447-4be0-ad41-976d00a0ee04
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 479
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_48fec338-886f-4fc2-94af-875461d3e231"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6ae1a2c5-55af-4cce-be40-86fb7020babe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ae1a2c5-55af-4cce-be40-86fb7020babe
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5e8856008e40","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ae1a2c5-55af-4cce-be40-86fb7020babe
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
Location: /v1/conversations/cnv_c6d76ce7-327d-4b29-995c-89c7e9bc912d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c6d76ce7-327d-4b29-995c-89c7e9bc912d","subject":"Error contract","status":"open","region":"eu","participants":["qa-54e94c01f0e1","qa-5e8856008e40"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:19.805305493Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-1176478c-6123-43dc-b34b-840ee60090be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1176478c-6123-43dc-b34b-840ee60090be
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 27 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1176478c-6123-43dc-b34b-840ee60090be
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts/me","correlationId":"qa-1176478c-6123-43dc-b34b-840ee60090be"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-136cc19e-943e-4847-a286-c3b5ce110d60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-136cc19e-943e-4847-a286-c3b5ce110d60
Content-Type: application/json

--- request body ---
{"handle":"qa-5e8856008e40","password":"****"}

--- response: 200 in 31 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-136cc19e-943e-4847-a286-c3b5ce110d60
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 458
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e1ef48c1-79fd-49f2-b9f1-9030905a6ac3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-56a515fa-1bcd-4d40-9c15-605da362069e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56a515fa-1bcd-4d40-9c15-605da362069e
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-56a515fa-1bcd-4d40-9c15-605da362069e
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
correlation: qa-f747b2ca-154f-4a16-ab0a-bb36340a7425

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f747b2ca-154f-4a16-ab0a-bb36340a7425
Content-Type: application/json

--- request body ---
{"handle":"qa-5e8856008e40","password":"****"}

--- response: 401 in 17 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f747b2ca-154f-4a16-ab0a-bb36340a7425
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 449
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f747b2ca-154f-4a16-ab0a-bb36340a7425"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-72c895e5-2aaa-4cfe-a162-a981fa84fd26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72c895e5-2aaa-4cfe-a162-a981fa84fd26
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-72c895e5-2aaa-4cfe-a162-a981fa84fd26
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
correlation: qa-078657da-39d3-430a-914b-f47a70de7f75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-078657da-39d3-430a-914b-f47a70de7f75
Content-Type: application/json

--- request body ---
{"handle":"qa-54e94c01f0e1","password":"****"}

--- response: 401 in 20 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-078657da-39d3-430a-914b-f47a70de7f75
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 439
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-078657da-39d3-430a-914b-f47a70de7f75"}
```
