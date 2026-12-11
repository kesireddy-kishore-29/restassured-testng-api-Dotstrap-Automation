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
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-1d9439d5-412a-4771-acc9-c0f7e89c5baa` |
| 2 | `POST /v1/accounts` | 201 | 36 | `qa-27910dc7-37a9-450d-a0da-8ba11345fa7b` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-e252c60c-b014-400e-b773-2451df2cc9e1` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-162fad21-6d4f-425c-ad47-f7ff84322ba3` |
| 5 | `PATCH /v1/accounts/me` | 415 | 15 | `qa-ac8641a0-49b1-4480-b3b2-2bdb4a7c5290` |
| 6 | `POST /v1/auth/token` | 200 | 20 | `qa-3bf01b28-493c-44f9-a852-fa16090566d8` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-6b753977-c244-4b60-b4f5-69dd8219a447` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-a4bb4168-6006-4dae-8f7a-5f1dd982fff4` |
| 9 | `DELETE /v1/accounts/me` | 204 | 34 | `qa-ba0948e1-ad4a-4718-9cd5-e2ef8a7f3c95` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-67d9bc85-0ec4-4d60-90f8-65b61304597f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1d9439d5-412a-4771-acc9-c0f7e89c5baa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d9439d5-412a-4771-acc9-c0f7e89c5baa
Content-Type: application/json

--- request body ---
{"handle":"qa-71c87b667f65","displayName":"QA 71c87b667f65","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d9439d5-412a-4771-acc9-c0f7e89c5baa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 470
RateLimit-Reset: 8
Location: /v1/accounts/qa-71c87b667f65
X-Served-Region: eu
Content-Length: 181

{"id":"acc_04e75300-a81b-48af-a352-cd741266c21b","handle":"qa-71c87b667f65","displayName":"QA 71c87b667f65","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.280553255Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-27910dc7-37a9-450d-a0da-8ba11345fa7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27910dc7-37a9-450d-a0da-8ba11345fa7b
Content-Type: application/json

--- request body ---
{"handle":"qa-c8520dd01789","displayName":"QA c8520dd01789","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-27910dc7-37a9-450d-a0da-8ba11345fa7b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 459
RateLimit-Reset: 8
Location: /v1/accounts/qa-c8520dd01789
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c2e9344e-c611-4c45-a5fc-d0ee14ad91c2","handle":"qa-c8520dd01789","displayName":"QA c8520dd01789","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.334228928Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e252c60c-b014-400e-b773-2451df2cc9e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e252c60c-b014-400e-b773-2451df2cc9e1
Content-Type: application/json

--- request body ---
{"handle":"qa-71c87b667f65","password":"****"}

--- response: 200 in 26 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-e252c60c-b014-400e-b773-2451df2cc9e1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 452
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_04e75300-a81b-48af-a352-cd741266c21b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-162fad21-6d4f-425c-ad47-f7ff84322ba3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-162fad21-6d4f-425c-ad47-f7ff84322ba3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c8520dd01789","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-162fad21-6d4f-425c-ad47-f7ff84322ba3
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
Location: /v1/conversations/cnv_b94b4bb2-0bdf-4e24-ac93-42cfb6f478c9
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b94b4bb2-0bdf-4e24-ac93-42cfb6f478c9","subject":"Error contract","status":"open","region":"eu","participants":["qa-71c87b667f65","qa-c8520dd01789"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:20.401423536Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-ac8641a0-49b1-4480-b3b2-2bdb4a7c5290

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac8641a0-49b1-4480-b3b2-2bdb4a7c5290
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 15 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ac8641a0-49b1-4480-b3b2-2bdb4a7c5290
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts/me","correlationId":"qa-ac8641a0-49b1-4480-b3b2-2bdb4a7c5290"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3bf01b28-493c-44f9-a852-fa16090566d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3bf01b28-493c-44f9-a852-fa16090566d8
Content-Type: application/json

--- request body ---
{"handle":"qa-c8520dd01789","password":"****"}

--- response: 200 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-3bf01b28-493c-44f9-a852-fa16090566d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 435
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c2e9344e-c611-4c45-a5fc-d0ee14ad91c2"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6b753977-c244-4b60-b4f5-69dd8219a447

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b753977-c244-4b60-b4f5-69dd8219a447
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6b753977-c244-4b60-b4f5-69dd8219a447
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
correlation: qa-a4bb4168-6006-4dae-8f7a-5f1dd982fff4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4bb4168-6006-4dae-8f7a-5f1dd982fff4
Content-Type: application/json

--- request body ---
{"handle":"qa-c8520dd01789","password":"****"}

--- response: 401 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a4bb4168-6006-4dae-8f7a-5f1dd982fff4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 425
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a4bb4168-6006-4dae-8f7a-5f1dd982fff4"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ba0948e1-ad4a-4718-9cd5-e2ef8a7f3c95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba0948e1-ad4a-4718-9cd5-e2ef8a7f3c95
Content-Type: application/json

--- response: 204 in 34 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ba0948e1-ad4a-4718-9cd5-e2ef8a7f3c95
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
correlation: qa-67d9bc85-0ec4-4d60-90f8-65b61304597f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67d9bc85-0ec4-4d60-90f8-65b61304597f
Content-Type: application/json

--- request body ---
{"handle":"qa-71c87b667f65","password":"****"}

--- response: 401 in 18 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-67d9bc85-0ec4-4d60-90f8-65b61304597f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 417
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-67d9bc85-0ec4-4d60-90f8-65b61304597f"}
```
