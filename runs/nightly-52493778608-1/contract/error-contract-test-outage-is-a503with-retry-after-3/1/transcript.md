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
| 1 | `POST /v1/accounts` | 201 | 574 | `qa-8bde8b61-ad98-4c34-8fd6-d159236020a8` |
| 2 | `POST /v1/accounts` | 201 | 92 | `qa-f955c6b3-fcc0-4cab-b13e-2a3af02a69f0` |
| 3 | `POST /v1/auth/token` | 200 | 69 | `qa-efc7c196-3c28-4808-9dc4-026d8cd7c576` |
| 4 | `POST /v1/conversations` | 201 | 42 | `qa-6738293f-6110-4a76-8381-e9807be24ed3` |
| 5 | `PATCH /v1/accounts/me` | 503 | 43 | `qa-3d99067f-f5a5-4bdd-b80f-776d0f08648e` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-7b3f80ed-6dac-4204-977c-33c1dc7198bd` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-97d38506-ad6f-4aaf-be6b-9df92e2d4ba7` |
| 8 | `POST /v1/auth/token` | 401 | 23 | `qa-0b3dee96-833a-4c3e-9840-da3fac898730` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-17ae7cd9-25b7-4f57-8825-be1795e98246` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-a2230536-f404-4193-8319-d884391e5b34` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8bde8b61-ad98-4c34-8fd6-d159236020a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bde8b61-ad98-4c34-8fd6-d159236020a8
Content-Type: application/json

--- request body ---
{"handle":"qa-76c4302ac84b","displayName":"QA 76c4302ac84b","password":"****","region":"eu"}

--- response: 201 in 574 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-8bde8b61-ad98-4c34-8fd6-d159236020a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Location: /v1/accounts/qa-76c4302ac84b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0f463d6c-fb04-4859-af96-02a5121eb541","handle":"qa-76c4302ac84b","displayName":"QA 76c4302ac84b","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.211487882Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f955c6b3-fcc0-4cab-b13e-2a3af02a69f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f955c6b3-fcc0-4cab-b13e-2a3af02a69f0
Content-Type: application/json

--- request body ---
{"handle":"qa-50211b5fb0e7","displayName":"QA 50211b5fb0e7","password":"****","region":"eu"}

--- response: 201 in 92 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f955c6b3-fcc0-4cab-b13e-2a3af02a69f0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Location: /v1/accounts/qa-50211b5fb0e7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_84794d3d-3013-425c-b446-734ed926eeaf","handle":"qa-50211b5fb0e7","displayName":"QA 50211b5fb0e7","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.669970716Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-efc7c196-3c28-4808-9dc4-026d8cd7c576

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-efc7c196-3c28-4808-9dc4-026d8cd7c576
Content-Type: application/json

--- request body ---
{"handle":"qa-76c4302ac84b","password":"****"}

--- response: 200 in 69 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-efc7c196-3c28-4808-9dc4-026d8cd7c576
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0f463d6c-fb04-4859-af96-02a5121eb541"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6738293f-6110-4a76-8381-e9807be24ed3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6738293f-6110-4a76-8381-e9807be24ed3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-50211b5fb0e7","subject":"Error contract","message":"Hi"}

--- response: 201 in 42 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-6738293f-6110-4a76-8381-e9807be24ed3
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
Location: /v1/conversations/cnv_ab987a54-fb53-4d6b-9b2f-ffaf5caa570a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ab987a54-fb53-4d6b-9b2f-ffaf5caa570a","subject":"Error contract","status":"open","region":"eu","participants":["qa-76c4302ac84b","qa-50211b5fb0e7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:20.874576068Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-3d99067f-f5a5-4bdd-b80f-776d0f08648e

--- request headers ---
Accept: application/json
X-Fault-Key: f42e1e75-e943-4d50-9c84-3cf084d0bdc7
X-Fault: unavailable-once
X-Correlation-Id: qa-3d99067f-f5a5-4bdd-b80f-776d0f08648e
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 503 in 43 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3d99067f-f5a5-4bdd-b80f-776d0f08648e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-3d99067f-f5a5-4bdd-b80f-776d0f08648e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7b3f80ed-6dac-4204-977c-33c1dc7198bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b3f80ed-6dac-4204-977c-33c1dc7198bd
Content-Type: application/json

--- request body ---
{"handle":"qa-50211b5fb0e7","password":"****"}

--- response: 200 in 22 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b3f80ed-6dac-4204-977c-33c1dc7198bd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 545
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_84794d3d-3013-425c-b446-734ed926eeaf"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-97d38506-ad6f-4aaf-be6b-9df92e2d4ba7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97d38506-ad6f-4aaf-be6b-9df92e2d4ba7
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-97d38506-ad6f-4aaf-be6b-9df92e2d4ba7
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
correlation: qa-0b3dee96-833a-4c3e-9840-da3fac898730

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b3dee96-833a-4c3e-9840-da3fac898730
Content-Type: application/json

--- request body ---
{"handle":"qa-50211b5fb0e7","password":"****"}

--- response: 401 in 23 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0b3dee96-833a-4c3e-9840-da3fac898730
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 535
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0b3dee96-833a-4c3e-9840-da3fac898730"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-17ae7cd9-25b7-4f57-8825-be1795e98246

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17ae7cd9-25b7-4f57-8825-be1795e98246
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-17ae7cd9-25b7-4f57-8825-be1795e98246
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
correlation: qa-a2230536-f404-4193-8319-d884391e5b34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2230536-f404-4193-8319-d884391e5b34
Content-Type: application/json

--- request body ---
{"handle":"qa-76c4302ac84b","password":"****"}

--- response: 401 in 23 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a2230536-f404-4193-8319-d884391e5b34
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 526
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a2230536-f404-4193-8319-d884391e5b34"}
```
