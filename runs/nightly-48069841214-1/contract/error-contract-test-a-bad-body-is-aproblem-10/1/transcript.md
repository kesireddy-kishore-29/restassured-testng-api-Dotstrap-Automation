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
| 1 | `POST /v1/accounts` | 201 | 39 | `qa-d6815963-7709-4d21-90da-23b4fd747c68` |
| 2 | `POST /v1/accounts` | 201 | 59 | `qa-30fa451f-35ce-42a7-b28b-de0f463c6c8b` |
| 3 | `POST /v1/auth/token` | 200 | 45 | `qa-66675fef-ae7f-43c6-ae3e-0338f99be01f` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-8d7c9ffe-5066-49a0-b620-b83626cac7c3` |
| 5 | `POST /v1/conversations` | 415 | 5 | `qa-97173261-2063-4d31-b42c-006930d7b11f` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-65daf5ae-5922-4e96-a982-a30d039f0cc3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-55309002-b92e-4f9e-8c2f-43e6916c9cea` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-925fea84-1d0f-4b6d-8b3e-9d2e00643d97` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-fcad853d-82b7-47b0-b1dc-289d80776d5e` |
| 10 | `POST /v1/auth/token` | 401 | 8 | `qa-f0f78a6e-be24-458b-97f7-564c1f80491d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d6815963-7709-4d21-90da-23b4fd747c68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6815963-7709-4d21-90da-23b4fd747c68
Content-Type: application/json

--- request body ---
{"handle":"qa-cad6e4cf817d","displayName":"QA cad6e4cf817d","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6815963-7709-4d21-90da-23b4fd747c68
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
Location: /v1/accounts/qa-cad6e4cf817d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5f918a9b-ffc6-4094-89e3-314965dc43e8","handle":"qa-cad6e4cf817d","displayName":"QA cad6e4cf817d","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.938612798Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-30fa451f-35ce-42a7-b28b-de0f463c6c8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30fa451f-35ce-42a7-b28b-de0f463c6c8b
Content-Type: application/json

--- request body ---
{"handle":"qa-057755b789cc","displayName":"QA 057755b789cc","password":"****","region":"eu"}

--- response: 201 in 59 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-30fa451f-35ce-42a7-b28b-de0f463c6c8b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 396
RateLimit-Reset: 7
Location: /v1/accounts/qa-057755b789cc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c7f805ea-c4ae-4591-95f6-643549880d99","handle":"qa-057755b789cc","displayName":"QA 057755b789cc","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.991882664Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-66675fef-ae7f-43c6-ae3e-0338f99be01f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66675fef-ae7f-43c6-ae3e-0338f99be01f
Content-Type: application/json

--- request body ---
{"handle":"qa-cad6e4cf817d","password":"****"}

--- response: 200 in 45 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-66675fef-ae7f-43c6-ae3e-0338f99be01f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 387
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5f918a9b-ffc6-4094-89e3-314965dc43e8"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8d7c9ffe-5066-49a0-b620-b83626cac7c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d7c9ffe-5066-49a0-b620-b83626cac7c3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-057755b789cc","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d7c9ffe-5066-49a0-b620-b83626cac7c3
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
Location: /v1/conversations/cnv_50e67123-c6b8-4079-ab29-07553ce12e52
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_50e67123-c6b8-4079-ab29-07553ce12e52","subject":"Error contract","status":"open","region":"eu","participants":["qa-cad6e4cf817d","qa-057755b789cc"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:20.095178607Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-97173261-2063-4d31-b42c-006930d7b11f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97173261-2063-4d31-b42c-006930d7b11f
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 5 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-97173261-2063-4d31-b42c-006930d7b11f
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations","correlationId":"qa-97173261-2063-4d31-b42c-006930d7b11f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-65daf5ae-5922-4e96-a982-a30d039f0cc3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65daf5ae-5922-4e96-a982-a30d039f0cc3
Content-Type: application/json

--- request body ---
{"handle":"qa-057755b789cc","password":"****"}

--- response: 200 in 22 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-65daf5ae-5922-4e96-a982-a30d039f0cc3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 377
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c7f805ea-c4ae-4591-95f6-643549880d99"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-55309002-b92e-4f9e-8c2f-43e6916c9cea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55309002-b92e-4f9e-8c2f-43e6916c9cea
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-55309002-b92e-4f9e-8c2f-43e6916c9cea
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
correlation: qa-925fea84-1d0f-4b6d-8b3e-9d2e00643d97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-925fea84-1d0f-4b6d-8b3e-9d2e00643d97
Content-Type: application/json

--- request body ---
{"handle":"qa-057755b789cc","password":"****"}

--- response: 401 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-925fea84-1d0f-4b6d-8b3e-9d2e00643d97
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 369
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-925fea84-1d0f-4b6d-8b3e-9d2e00643d97"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fcad853d-82b7-47b0-b1dc-289d80776d5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcad853d-82b7-47b0-b1dc-289d80776d5e
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fcad853d-82b7-47b0-b1dc-289d80776d5e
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
correlation: qa-f0f78a6e-be24-458b-97f7-564c1f80491d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0f78a6e-be24-458b-97f7-564c1f80491d
Content-Type: application/json

--- request body ---
{"handle":"qa-cad6e4cf817d","password":"****"}

--- response: 401 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f0f78a6e-be24-458b-97f7-564c1f80491d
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f0f78a6e-be24-458b-97f7-564c1f80491d"}
```
