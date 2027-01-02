# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[8]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-a73f2449-626c-48e0-afce-e074f0dbcf18` |
| 2 | `POST /v1/accounts` | 201 | 47 | `qa-f691237a-ea10-4817-af3d-de5b89a60092` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-71a80ce5-7c85-4346-94b2-084a89aa596a` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-49afed0a-3e9b-4ffd-b910-ecc3ff1bd969` |
| 5 | `PATCH /v1/accounts/me` | 422 | 10 | `qa-f863a4b4-7db8-4c33-af36-bffa7e4c6f29` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-37f50945-3df8-4128-b380-b0b844739501` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-010d6aaf-cb1d-4fab-a676-e17f3996ea91` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-cb854774-a945-4a17-9eb0-290908388b1a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-fd308a17-d236-4729-8a7b-12eed9594a88` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-4f3a7eb0-f30b-4b2a-a671-d86a7296f9b2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a73f2449-626c-48e0-afce-e074f0dbcf18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a73f2449-626c-48e0-afce-e074f0dbcf18
Content-Type: application/json

--- request body ---
{"handle":"qa-3dce06271f02","displayName":"QA 3dce06271f02","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a73f2449-626c-48e0-afce-e074f0dbcf18
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 437
RateLimit-Reset: 8
Location: /v1/accounts/qa-3dce06271f02
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ba3e430e-c009-4e6f-a24b-935bc585af96","handle":"qa-3dce06271f02","displayName":"QA 3dce06271f02","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.191809354Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f691237a-ea10-4817-af3d-de5b89a60092

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f691237a-ea10-4817-af3d-de5b89a60092
Content-Type: application/json

--- request body ---
{"handle":"qa-121ea76faca7","displayName":"QA 121ea76faca7","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f691237a-ea10-4817-af3d-de5b89a60092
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
Location: /v1/accounts/qa-121ea76faca7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1832d308-ed2e-49a4-a356-cd895ae2e7c0","handle":"qa-121ea76faca7","displayName":"QA 121ea76faca7","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.262218975Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-71a80ce5-7c85-4346-94b2-084a89aa596a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71a80ce5-7c85-4346-94b2-084a89aa596a
Content-Type: application/json

--- request body ---
{"handle":"qa-3dce06271f02","password":"****"}

--- response: 200 in 33 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-71a80ce5-7c85-4346-94b2-084a89aa596a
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ba3e430e-c009-4e6f-a24b-935bc585af96"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-49afed0a-3e9b-4ffd-b910-ecc3ff1bd969

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49afed0a-3e9b-4ffd-b910-ecc3ff1bd969
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-121ea76faca7","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-49afed0a-3e9b-4ffd-b910-ecc3ff1bd969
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
Location: /v1/conversations/cnv_fb999dbb-8c6f-4c73-8347-2dc94e8199bd
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_fb999dbb-8c6f-4c73-8347-2dc94e8199bd","subject":"Error contract","status":"open","region":"eu","participants":["qa-3dce06271f02","qa-121ea76faca7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:20.346827027Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-f863a4b4-7db8-4c33-af36-bffa7e4c6f29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f863a4b4-7db8-4c33-af36-bffa7e4c6f29
Content-Type: application/json

--- request body ---
{"displayName":"   "}

--- response: 422 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f863a4b4-7db8-4c33-af36-bffa7e4c6f29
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
Content-Length: 316

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts/me","correlationId":"qa-f863a4b4-7db8-4c33-af36-bffa7e4c6f29","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-37f50945-3df8-4128-b380-b0b844739501

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37f50945-3df8-4128-b380-b0b844739501
Content-Type: application/json

--- request body ---
{"handle":"qa-121ea76faca7","password":"****"}

--- response: 200 in 27 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-37f50945-3df8-4128-b380-b0b844739501
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 405
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1832d308-ed2e-49a4-a356-cd895ae2e7c0"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-010d6aaf-cb1d-4fab-a676-e17f3996ea91

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-010d6aaf-cb1d-4fab-a676-e17f3996ea91
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-010d6aaf-cb1d-4fab-a676-e17f3996ea91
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
correlation: qa-cb854774-a945-4a17-9eb0-290908388b1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb854774-a945-4a17-9eb0-290908388b1a
Content-Type: application/json

--- request body ---
{"handle":"qa-121ea76faca7","password":"****"}

--- response: 401 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cb854774-a945-4a17-9eb0-290908388b1a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 398
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cb854774-a945-4a17-9eb0-290908388b1a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fd308a17-d236-4729-8a7b-12eed9594a88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd308a17-d236-4729-8a7b-12eed9594a88
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fd308a17-d236-4729-8a7b-12eed9594a88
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
correlation: qa-4f3a7eb0-f30b-4b2a-a671-d86a7296f9b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f3a7eb0-f30b-4b2a-a671-d86a7296f9b2
Content-Type: application/json

--- request body ---
{"handle":"qa-3dce06271f02","password":"****"}

--- response: 401 in 17 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4f3a7eb0-f30b-4b2a-a671-d86a7296f9b2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 395
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4f3a7eb0-f30b-4b2a-a671-d86a7296f9b2"}
```
