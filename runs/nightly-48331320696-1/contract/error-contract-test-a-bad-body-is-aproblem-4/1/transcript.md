# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[4]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-7d6c2a5d-f5c2-4109-8280-66024517296a` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-adaa41d8-f24e-4c34-a5b3-e760905d37af` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-a8862671-b76d-44fc-8fee-258ba4fb69cf` |
| 4 | `POST /v1/conversations` | 201 | 23 | `qa-57e5037c-c26b-498e-bafe-1dc6c9d15e01` |
| 5 | `POST /v1/accounts` | 415 | 16 | `qa-2f45f203-0642-4236-8ab7-08ff32e99768` |
| 6 | `POST /v1/auth/token` | 200 | 18 | `qa-b8209417-5495-4e91-992e-44b9590ef7d6` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-56f2e8f8-0430-4c28-a587-a2ea99de04d6` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-f6799469-83ed-4e02-a715-1d4409af18bb` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-5744c209-bdb4-423b-8be9-d1e262a38383` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-d44e958d-faee-4070-98aa-6821f011a170` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7d6c2a5d-f5c2-4109-8280-66024517296a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d6c2a5d-f5c2-4109-8280-66024517296a
Content-Type: application/json

--- request body ---
{"handle":"qa-cb233459c2f5","displayName":"QA cb233459c2f5","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d6c2a5d-f5c2-4109-8280-66024517296a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 493
RateLimit-Reset: 8
Location: /v1/accounts/qa-cb233459c2f5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d073a49a-8baa-4aaa-b535-da0a00bdecf2","handle":"qa-cb233459c2f5","displayName":"QA cb233459c2f5","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.141093356Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-adaa41d8-f24e-4c34-a5b3-e760905d37af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-adaa41d8-f24e-4c34-a5b3-e760905d37af
Content-Type: application/json

--- request body ---
{"handle":"qa-48269bb7b2d1","displayName":"QA 48269bb7b2d1","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-adaa41d8-f24e-4c34-a5b3-e760905d37af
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
Location: /v1/accounts/qa-48269bb7b2d1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a75f7a48-93a9-4b9a-ac27-060e9d76c611","handle":"qa-48269bb7b2d1","displayName":"QA 48269bb7b2d1","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.193548213Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a8862671-b76d-44fc-8fee-258ba4fb69cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8862671-b76d-44fc-8fee-258ba4fb69cf
Content-Type: application/json

--- request body ---
{"handle":"qa-cb233459c2f5","password":"****"}

--- response: 200 in 22 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8862671-b76d-44fc-8fee-258ba4fb69cf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 476
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d073a49a-8baa-4aaa-b535-da0a00bdecf2"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-57e5037c-c26b-498e-bafe-1dc6c9d15e01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57e5037c-c26b-498e-bafe-1dc6c9d15e01
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-48269bb7b2d1","subject":"Error contract","message":"Hi"}

--- response: 201 in 23 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-57e5037c-c26b-498e-bafe-1dc6c9d15e01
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
Location: /v1/conversations/cnv_c677a28f-5859-46d3-b5ac-049b36779fa1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c677a28f-5859-46d3-b5ac-049b36779fa1","subject":"Error contract","status":"open","region":"eu","participants":["qa-cb233459c2f5","qa-48269bb7b2d1"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:20.287300781Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-2f45f203-0642-4236-8ab7-08ff32e99768

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f45f203-0642-4236-8ab7-08ff32e99768
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2f45f203-0642-4236-8ab7-08ff32e99768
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
Content-Length: 252

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts","correlationId":"qa-2f45f203-0642-4236-8ab7-08ff32e99768"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b8209417-5495-4e91-992e-44b9590ef7d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8209417-5495-4e91-992e-44b9590ef7d6
Content-Type: application/json

--- request body ---
{"handle":"qa-48269bb7b2d1","password":"****"}

--- response: 200 in 18 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b8209417-5495-4e91-992e-44b9590ef7d6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 444
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a75f7a48-93a9-4b9a-ac27-060e9d76c611"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-56f2e8f8-0430-4c28-a587-a2ea99de04d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56f2e8f8-0430-4c28-a587-a2ea99de04d6
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-56f2e8f8-0430-4c28-a587-a2ea99de04d6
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
correlation: qa-f6799469-83ed-4e02-a715-1d4409af18bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6799469-83ed-4e02-a715-1d4409af18bb
Content-Type: application/json

--- request body ---
{"handle":"qa-48269bb7b2d1","password":"****"}

--- response: 401 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f6799469-83ed-4e02-a715-1d4409af18bb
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f6799469-83ed-4e02-a715-1d4409af18bb"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5744c209-bdb4-423b-8be9-d1e262a38383

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5744c209-bdb4-423b-8be9-d1e262a38383
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5744c209-bdb4-423b-8be9-d1e262a38383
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
correlation: qa-d44e958d-faee-4070-98aa-6821f011a170

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d44e958d-faee-4070-98aa-6821f011a170
Content-Type: application/json

--- request body ---
{"handle":"qa-cb233459c2f5","password":"****"}

--- response: 401 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d44e958d-faee-4070-98aa-6821f011a170
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 436
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d44e958d-faee-4070-98aa-6821f011a170"}
```
