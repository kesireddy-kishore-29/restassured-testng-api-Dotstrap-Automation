# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[9]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 44 | `qa-c827fdf3-8491-4fa3-9df0-e51f11cf16e1` |
| 2 | `POST /v1/accounts` | 201 | 49 | `qa-07241be5-7857-4795-8631-6597c03b4fc8` |
| 3 | `POST /v1/auth/token` | 200 | 42 | `qa-10650bbe-bfb0-4e89-ad6b-5c67b4af139a` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-4944ac9a-61ca-4c06-813d-2b234885011c` |
| 5 | `POST /v1/conversations` | 400 | 21 | `qa-d009128b-c9c4-4d99-bcdd-a312a09fb448` |
| 6 | `POST /v1/auth/token` | 200 | 36 | `qa-fe554e16-f1d8-4168-846f-e85b4e256cef` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-569ddb4f-1a21-4eb1-a056-29fd9aeff844` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-4044fd3e-cd3c-4dfc-878e-de6912106083` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-403a8543-2f44-42f0-9891-e26d2d8f2f34` |
| 10 | `POST /v1/auth/token` | 401 | 28 | `qa-d10cca7a-e640-4cbe-a16c-08890cf02062` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c827fdf3-8491-4fa3-9df0-e51f11cf16e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c827fdf3-8491-4fa3-9df0-e51f11cf16e1
Content-Type: application/json

--- request body ---
{"handle":"qa-1e8d724bc3c2","displayName":"QA 1e8d724bc3c2","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-c827fdf3-8491-4fa3-9df0-e51f11cf16e1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 434
RateLimit-Reset: 8
Location: /v1/accounts/qa-1e8d724bc3c2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_578335ab-0c43-4995-be0e-eb22e04c3c0b","handle":"qa-1e8d724bc3c2","displayName":"QA 1e8d724bc3c2","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.466991322Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-07241be5-7857-4795-8631-6597c03b4fc8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07241be5-7857-4795-8631-6597c03b4fc8
Content-Type: application/json

--- request body ---
{"handle":"qa-5aaaff029db4","displayName":"QA 5aaaff029db4","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-07241be5-7857-4795-8631-6597c03b4fc8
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
Location: /v1/accounts/qa-5aaaff029db4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9614621b-e52e-43b2-8da1-7e8b93146420","handle":"qa-5aaaff029db4","displayName":"QA 5aaaff029db4","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.529146388Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-10650bbe-bfb0-4e89-ad6b-5c67b4af139a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10650bbe-bfb0-4e89-ad6b-5c67b4af139a
Content-Type: application/json

--- request body ---
{"handle":"qa-1e8d724bc3c2","password":"****"}

--- response: 200 in 42 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-10650bbe-bfb0-4e89-ad6b-5c67b4af139a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 418
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_578335ab-0c43-4995-be0e-eb22e04c3c0b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4944ac9a-61ca-4c06-813d-2b234885011c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4944ac9a-61ca-4c06-813d-2b234885011c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5aaaff029db4","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-4944ac9a-61ca-4c06-813d-2b234885011c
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
Location: /v1/conversations/cnv_cb59ff0e-0a6d-4381-b1b0-d6753c32422c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_cb59ff0e-0a6d-4381-b1b0-d6753c32422c","subject":"Error contract","status":"open","region":"eu","participants":["qa-1e8d724bc3c2","qa-5aaaff029db4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:55.616845378Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-d009128b-c9c4-4d99-bcdd-a312a09fb448

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d009128b-c9c4-4d99-bcdd-a312a09fb448
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d009128b-c9c4-4d99-bcdd-a312a09fb448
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
Content-Length: 258

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations","correlationId":"qa-d009128b-c9c4-4d99-bcdd-a312a09fb448"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fe554e16-f1d8-4168-846f-e85b4e256cef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe554e16-f1d8-4168-846f-e85b4e256cef
Content-Type: application/json

--- request body ---
{"handle":"qa-5aaaff029db4","password":"****"}

--- response: 200 in 36 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe554e16-f1d8-4168-846f-e85b4e256cef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 404
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9614621b-e52e-43b2-8da1-7e8b93146420"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-569ddb4f-1a21-4eb1-a056-29fd9aeff844

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-569ddb4f-1a21-4eb1-a056-29fd9aeff844
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-569ddb4f-1a21-4eb1-a056-29fd9aeff844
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
correlation: qa-4044fd3e-cd3c-4dfc-878e-de6912106083

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4044fd3e-cd3c-4dfc-878e-de6912106083
Content-Type: application/json

--- request body ---
{"handle":"qa-5aaaff029db4","password":"****"}

--- response: 401 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4044fd3e-cd3c-4dfc-878e-de6912106083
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4044fd3e-cd3c-4dfc-878e-de6912106083"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-403a8543-2f44-42f0-9891-e26d2d8f2f34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-403a8543-2f44-42f0-9891-e26d2d8f2f34
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-403a8543-2f44-42f0-9891-e26d2d8f2f34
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
correlation: qa-d10cca7a-e640-4cbe-a16c-08890cf02062

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d10cca7a-e640-4cbe-a16c-08890cf02062
Content-Type: application/json

--- request body ---
{"handle":"qa-1e8d724bc3c2","password":"****"}

--- response: 401 in 28 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d10cca7a-e640-4cbe-a16c-08890cf02062
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 385
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d10cca7a-e640-4cbe-a16c-08890cf02062"}
```
