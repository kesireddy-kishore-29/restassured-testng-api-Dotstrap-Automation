# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[13]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-d30caf6c-d7c7-4e4b-a7c1-bdf619acca52` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-33e8c862-5800-42f2-bace-efbb58059269` |
| 3 | `POST /v1/auth/token` | 200 | 18 | `qa-6b9be47e-03a1-4a35-bba4-faf3d6e62467` |
| 4 | `POST /v1/conversations` | 201 | 4 | `qa-0c4ac316-0c75-4a78-a73a-ca001a2c6392` |
| 5 | `POST /v1/conversations/{id}/messages` | 415 | 24 | `qa-303fb296-af20-430d-8d24-1d189a884304` |
| 6 | `POST /v1/auth/token` | 200 | 34 | `qa-fa15ee5a-8dd1-41da-9e46-c798a9d6fbc3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 38 | `qa-f5be44f9-1e65-4a7d-824e-f7d24b6e993f` |
| 8 | `POST /v1/auth/token` | 401 | 7 | `qa-6e6bbf56-48be-4648-ba28-72c33249127e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-59714ee5-8743-4e4c-acb7-6b6d0b8a2de6` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-f305fad2-ced4-48fd-9445-58126f054e17` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d30caf6c-d7c7-4e4b-a7c1-bdf619acca52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d30caf6c-d7c7-4e4b-a7c1-bdf619acca52
Content-Type: application/json

--- request body ---
{"handle":"qa-7c2703cd5c22","displayName":"QA 7c2703cd5c22","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-d30caf6c-d7c7-4e4b-a7c1-bdf619acca52
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 372
RateLimit-Reset: 7
Location: /v1/accounts/qa-7c2703cd5c22
X-Served-Region: eu
Content-Length: 181

{"id":"acc_caeb1a00-56ee-4228-baee-4ee8afd019f8","handle":"qa-7c2703cd5c22","displayName":"QA 7c2703cd5c22","region":"eu","role":"user","createdAt":"2026-12-29T09:44:23.319258307Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-33e8c862-5800-42f2-bace-efbb58059269

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33e8c862-5800-42f2-bace-efbb58059269
Content-Type: application/json

--- request body ---
{"handle":"qa-7abcb5bdf233","displayName":"QA 7abcb5bdf233","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-33e8c862-5800-42f2-bace-efbb58059269
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 365
RateLimit-Reset: 7
Location: /v1/accounts/qa-7abcb5bdf233
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e89baba8-5642-4b85-a6c5-fafff198d515","handle":"qa-7abcb5bdf233","displayName":"QA 7abcb5bdf233","region":"eu","role":"user","createdAt":"2026-12-29T09:44:23.357933431Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6b9be47e-03a1-4a35-bba4-faf3d6e62467

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b9be47e-03a1-4a35-bba4-faf3d6e62467
Content-Type: application/json

--- request body ---
{"handle":"qa-7c2703cd5c22","password":"****"}

--- response: 200 in 18 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b9be47e-03a1-4a35-bba4-faf3d6e62467
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 362
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_caeb1a00-56ee-4228-baee-4ee8afd019f8"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0c4ac316-0c75-4a78-a73a-ca001a2c6392

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c4ac316-0c75-4a78-a73a-ca001a2c6392
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7abcb5bdf233","subject":"Error contract","message":"Hi"}

--- response: 201 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c4ac316-0c75-4a78-a73a-ca001a2c6392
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
Location: /v1/conversations/cnv_6d862396-60a8-498d-ba4b-42f459c7602c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_6d862396-60a8-498d-ba4b-42f459c7602c","subject":"Error contract","status":"open","region":"eu","participants":["qa-7c2703cd5c22","qa-7abcb5bdf233"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:23.412427938Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_6d862396-60a8-498d-ba4b-42f459c7602c/messages
correlation: qa-303fb296-af20-430d-8d24-1d189a884304

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-303fb296-af20-430d-8d24-1d189a884304
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 24 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-303fb296-af20-430d-8d24-1d189a884304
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
Content-Length: 307

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations/cnv_6d862396-60a8-498d-ba4b-42f459c7602c/messages","correlationId":"qa-303fb296-af20-430d-8d24-1d189a884304"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fa15ee5a-8dd1-41da-9e46-c798a9d6fbc3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa15ee5a-8dd1-41da-9e46-c798a9d6fbc3
Content-Type: application/json

--- request body ---
{"handle":"qa-7abcb5bdf233","password":"****"}

--- response: 200 in 34 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa15ee5a-8dd1-41da-9e46-c798a9d6fbc3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 346
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e89baba8-5642-4b85-a6c5-fafff198d515"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f5be44f9-1e65-4a7d-824e-f7d24b6e993f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5be44f9-1e65-4a7d-824e-f7d24b6e993f
Content-Type: application/json

--- response: 204 in 38 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f5be44f9-1e65-4a7d-824e-f7d24b6e993f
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
correlation: qa-6e6bbf56-48be-4648-ba28-72c33249127e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e6bbf56-48be-4648-ba28-72c33249127e
Content-Type: application/json

--- request body ---
{"handle":"qa-7abcb5bdf233","password":"****"}

--- response: 401 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6e6bbf56-48be-4648-ba28-72c33249127e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 336
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6e6bbf56-48be-4648-ba28-72c33249127e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-59714ee5-8743-4e4c-acb7-6b6d0b8a2de6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59714ee5-8743-4e4c-acb7-6b6d0b8a2de6
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-59714ee5-8743-4e4c-acb7-6b6d0b8a2de6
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
correlation: qa-f305fad2-ced4-48fd-9445-58126f054e17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f305fad2-ced4-48fd-9445-58126f054e17
Content-Type: application/json

--- request body ---
{"handle":"qa-7c2703cd5c22","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f305fad2-ced4-48fd-9445-58126f054e17
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 333
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f305fad2-ced4-48fd-9445-58126f054e17"}
```
