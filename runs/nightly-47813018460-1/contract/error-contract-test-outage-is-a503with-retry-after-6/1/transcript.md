# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[6]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 46 | `qa-de87a47f-6e63-4d5b-95b9-908d957e3b40` |
| 2 | `POST /v1/accounts` | 201 | 42 | `qa-1966b842-b187-4837-8884-cfc7a0f3d6df` |
| 3 | `POST /v1/auth/token` | 200 | 42 | `qa-30ae3ead-9771-4e92-80d7-b31b61e616b4` |
| 4 | `POST /v1/conversations` | 201 | 58 | `qa-529310b3-b2cb-4158-bc45-9b5607710e5e` |
| 5 | `POST /v1/conversations` | 503 | 20 | `qa-d18c8701-0314-4637-bf87-d2182f7210e6` |
| 6 | `POST /v1/auth/token` | 200 | 57 | `qa-bb792b53-6720-4798-992c-5edea4f82ed7` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-89dd2322-0b32-442d-95f3-bcb0c4a4666a` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-afcf2146-d7e3-4d5d-9b9b-9ac4b42faf7a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 53 | `qa-09a63ff0-7c6d-4dbc-a950-6fcf4e189664` |
| 10 | `POST /v1/auth/token` | 401 | 37 | `qa-f3348cc3-2e7b-42f3-b21a-f87a72e3ac4d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-de87a47f-6e63-4d5b-95b9-908d957e3b40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de87a47f-6e63-4d5b-95b9-908d957e3b40
Content-Type: application/json

--- request body ---
{"handle":"qa-2c3c7049ca60","displayName":"QA 2c3c7049ca60","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-de87a47f-6e63-4d5b-95b9-908d957e3b40
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 468
RateLimit-Reset: 7
Location: /v1/accounts/qa-2c3c7049ca60
X-Served-Region: eu
Content-Length: 181

{"id":"acc_62d4d19e-e7f2-405b-8c21-b1712bbe738f","handle":"qa-2c3c7049ca60","displayName":"QA 2c3c7049ca60","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.093702017Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1966b842-b187-4837-8884-cfc7a0f3d6df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1966b842-b187-4837-8884-cfc7a0f3d6df
Content-Type: application/json

--- request body ---
{"handle":"qa-bf9099b33052","displayName":"QA bf9099b33052","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-1966b842-b187-4837-8884-cfc7a0f3d6df
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 460
RateLimit-Reset: 7
Location: /v1/accounts/qa-bf9099b33052
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a6abdbf8-3a0b-43b9-a978-64ad6554a1b7","handle":"qa-bf9099b33052","displayName":"QA bf9099b33052","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.154315164Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-30ae3ead-9771-4e92-80d7-b31b61e616b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30ae3ead-9771-4e92-80d7-b31b61e616b4
Content-Type: application/json

--- request body ---
{"handle":"qa-2c3c7049ca60","password":"****"}

--- response: 200 in 42 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-30ae3ead-9771-4e92-80d7-b31b61e616b4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 450
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_62d4d19e-e7f2-405b-8c21-b1712bbe738f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-529310b3-b2cb-4158-bc45-9b5607710e5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-529310b3-b2cb-4158-bc45-9b5607710e5e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bf9099b33052","subject":"Error contract","message":"Hi"}

--- response: 201 in 58 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-529310b3-b2cb-4158-bc45-9b5607710e5e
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
Location: /v1/conversations/cnv_1acc2443-4b1b-46d8-8b7f-4fba4985e093
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1acc2443-4b1b-46d8-8b7f-4fba4985e093","subject":"Error contract","status":"open","region":"eu","participants":["qa-2c3c7049ca60","qa-bf9099b33052"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:51.304633170Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-d18c8701-0314-4637-bf87-d2182f7210e6

--- request headers ---
Accept: application/json
X-Fault-Key: b2bf8bc9-f080-4d9c-9a7b-85dc33801efc
X-Fault: unavailable-once
X-Correlation-Id: qa-d18c8701-0314-4637-bf87-d2182f7210e6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2c3c7049ca60","subject":"Probe","message":"Hi"}

--- response: 503 in 20 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d18c8701-0314-4637-bf87-d2182f7210e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-d18c8701-0314-4637-bf87-d2182f7210e6"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-bb792b53-6720-4798-992c-5edea4f82ed7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb792b53-6720-4798-992c-5edea4f82ed7
Content-Type: application/json

--- request body ---
{"handle":"qa-bf9099b33052","password":"****"}

--- response: 200 in 57 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb792b53-6720-4798-992c-5edea4f82ed7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 426
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a6abdbf8-3a0b-43b9-a978-64ad6554a1b7"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-89dd2322-0b32-442d-95f3-bcb0c4a4666a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89dd2322-0b32-442d-95f3-bcb0c4a4666a
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-89dd2322-0b32-442d-95f3-bcb0c4a4666a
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
correlation: qa-afcf2146-d7e3-4d5d-9b9b-9ac4b42faf7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afcf2146-d7e3-4d5d-9b9b-9ac4b42faf7a
Content-Type: application/json

--- request body ---
{"handle":"qa-bf9099b33052","password":"****"}

--- response: 401 in 16 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-afcf2146-d7e3-4d5d-9b9b-9ac4b42faf7a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 415
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-afcf2146-d7e3-4d5d-9b9b-9ac4b42faf7a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-09a63ff0-7c6d-4dbc-a950-6fcf4e189664

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09a63ff0-7c6d-4dbc-a950-6fcf4e189664
Content-Type: application/json

--- response: 204 in 53 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-09a63ff0-7c6d-4dbc-a950-6fcf4e189664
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
correlation: qa-f3348cc3-2e7b-42f3-b21a-f87a72e3ac4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3348cc3-2e7b-42f3-b21a-f87a72e3ac4d
Content-Type: application/json

--- request body ---
{"handle":"qa-2c3c7049ca60","password":"****"}

--- response: 401 in 37 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f3348cc3-2e7b-42f3-b21a-f87a72e3ac4d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 403
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f3348cc3-2e7b-42f3-b21a-f87a72e3ac4d"}
```
