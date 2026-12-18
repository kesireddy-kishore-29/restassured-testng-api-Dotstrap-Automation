# Transcript: Every conversation operation answers an unknown id with a 404 problem [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-86ad06a8-40af-4788-b72e-99f1ad8fc59f` |
| 2 | `POST /v1/auth/token` | 200 | 5 | `qa-f952caad-9c23-49fb-81f7-44896bf6845a` |
| 3 | `GET /v1/conversations/{id}` | 404 | 3 | `qa-321aef1a-c975-4db8-9ab8-8fcbe734c531` |
| 4 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-a75d4253-ebb2-4e88-8fdd-1f60b3b0b341` |
| 5 | `POST /v1/auth/token` | 401 | 9 | `qa-d6f6e61b-2292-414c-a97e-2a41a9347eaf` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-86ad06a8-40af-4788-b72e-99f1ad8fc59f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86ad06a8-40af-4788-b72e-99f1ad8fc59f
Content-Type: application/json

--- request body ---
{"handle":"qa-7db22e2d76d8","displayName":"QA 7db22e2d76d8","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-86ad06a8-40af-4788-b72e-99f1ad8fc59f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 287
RateLimit-Reset: 7
Location: /v1/accounts/qa-7db22e2d76d8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7677c6ed-42f2-42e2-b100-9c1e01d67847","handle":"qa-7db22e2d76d8","displayName":"QA 7db22e2d76d8","region":"eu","role":"user","createdAt":"2026-12-12T17:00:11.429596755Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-f952caad-9c23-49fb-81f7-44896bf6845a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f952caad-9c23-49fb-81f7-44896bf6845a
Content-Type: application/json

--- request body ---
{"handle":"qa-7db22e2d76d8","password":"****"}

--- response: 200 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-f952caad-9c23-49fb-81f7-44896bf6845a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 284
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7677c6ed-42f2-42e2-b100-9c1e01d67847"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-321aef1a-c975-4db8-9ab8-8fcbe734c531

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-321aef1a-c975-4db8-9ab8-8fcbe734c531
Content-Type: application/json

--- response: 404 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-321aef1a-c975-4db8-9ab8-8fcbe734c531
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
Content-Length: 253

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-321aef1a-c975-4db8-9ab8-8fcbe734c531"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a75d4253-ebb2-4e88-8fdd-1f60b3b0b341

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a75d4253-ebb2-4e88-8fdd-1f60b3b0b341
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a75d4253-ebb2-4e88-8fdd-1f60b3b0b341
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

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-d6f6e61b-2292-414c-a97e-2a41a9347eaf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6f6e61b-2292-414c-a97e-2a41a9347eaf
Content-Type: application/json

--- request body ---
{"handle":"qa-7db22e2d76d8","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d6f6e61b-2292-414c-a97e-2a41a9347eaf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 280
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d6f6e61b-2292-414c-a97e-2a41a9347eaf"}
```
