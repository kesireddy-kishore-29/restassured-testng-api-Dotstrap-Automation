# Transcript: A handle that is already taken is a 409

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#takenHandleIsA409` |
| Features | FEAT-ACCT-01, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-f3aab02a-4e1a-47b9-92c9-f9ace651e6c2` |
| 2 | `POST /v1/accounts` | 409 | 7 | `qa-d807e4ae-6ac6-49d0-91dc-c57eceed6d2f` |
| 3 | `POST /v1/auth/token` | 200 | 19 | `qa-88c770d5-ef2a-4ad5-84a1-9cc30bfb7fe3` |
| 4 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-a0405d07-94f0-41c1-8669-bf44c9570d40` |
| 5 | `POST /v1/auth/token` | 401 | 16 | `qa-9d1fbb22-690a-48ea-9ed1-ebb4dcf05f69` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f3aab02a-4e1a-47b9-92c9-f9ace651e6c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3aab02a-4e1a-47b9-92c9-f9ace651e6c2
Content-Type: application/json

--- request body ---
{"handle":"qa-c53d6086c554","displayName":"QA c53d6086c554","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-f3aab02a-4e1a-47b9-92c9-f9ace651e6c2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Location: /v1/accounts/qa-c53d6086c554
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e8136402-899f-4d4a-9ae2-5f1f98b5b26d","handle":"qa-c53d6086c554","displayName":"QA c53d6086c554","region":"eu","role":"user","createdAt":"2026-12-18T08:28:00.690229783Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d807e4ae-6ac6-49d0-91dc-c57eceed6d2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d807e4ae-6ac6-49d0-91dc-c57eceed6d2f
Content-Type: application/json

--- request body ---
{"handle":"qa-c53d6086c554","displayName":"Copy","password":"****","region":"eu"}

--- response: 409 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d807e4ae-6ac6-49d0-91dc-c57eceed6d2f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Content-Length: 245

{"type":"https://reference-service.example/problems/handle-taken","title":"Handle already taken","status":409,"detail":"The handle 'qa-c53d6086c554' is in use.","instance":"/v1/accounts","correlationId":"qa-d807e4ae-6ac6-49d0-91dc-c57eceed6d2f"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-88c770d5-ef2a-4ad5-84a1-9cc30bfb7fe3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88c770d5-ef2a-4ad5-84a1-9cc30bfb7fe3
Content-Type: application/json

--- request body ---
{"handle":"qa-c53d6086c554","password":"****"}

--- response: 200 in 19 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-88c770d5-ef2a-4ad5-84a1-9cc30bfb7fe3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e8136402-899f-4d4a-9ae2-5f1f98b5b26d"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a0405d07-94f0-41c1-8669-bf44c9570d40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0405d07-94f0-41c1-8669-bf44c9570d40
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a0405d07-94f0-41c1-8669-bf44c9570d40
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

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-9d1fbb22-690a-48ea-9ed1-ebb4dcf05f69

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d1fbb22-690a-48ea-9ed1-ebb4dcf05f69
Content-Type: application/json

--- request body ---
{"handle":"qa-c53d6086c554","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9d1fbb22-690a-48ea-9ed1-ebb4dcf05f69
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9d1fbb22-690a-48ea-9ed1-ebb4dcf05f69"}
```
