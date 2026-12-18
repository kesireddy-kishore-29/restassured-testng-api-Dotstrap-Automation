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
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-63cb2b3b-ad52-46be-93c0-fc7ade0061e0` |
| 2 | `POST /v1/accounts` | 409 | 6 | `qa-6d2a842d-4b2f-4f4c-840c-6533e72aab9e` |
| 3 | `POST /v1/auth/token` | 200 | 23 | `qa-4bcc5473-aa6d-4ddd-a388-a93a50dfda0e` |
| 4 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-9b58b944-772c-4930-bf88-635c2ac20e83` |
| 5 | `POST /v1/auth/token` | 401 | 8 | `qa-2d9dbe35-a982-414b-8528-28f5e79a2fad` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-63cb2b3b-ad52-46be-93c0-fc7ade0061e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63cb2b3b-ad52-46be-93c0-fc7ade0061e0
Content-Type: application/json

--- request body ---
{"handle":"qa-83dbe134d741","displayName":"QA 83dbe134d741","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-63cb2b3b-ad52-46be-93c0-fc7ade0061e0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 9
Location: /v1/accounts/qa-83dbe134d741
X-Served-Region: eu
Content-Length: 181

{"id":"acc_68fbe738-0921-46f1-80d1-0bdeeed0fd8d","handle":"qa-83dbe134d741","displayName":"QA 83dbe134d741","region":"eu","role":"user","createdAt":"2026-12-10T16:58:14.499887338Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6d2a842d-4b2f-4f4c-840c-6533e72aab9e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d2a842d-4b2f-4f4c-840c-6533e72aab9e
Content-Type: application/json

--- request body ---
{"handle":"qa-83dbe134d741","displayName":"Copy","password":"****","region":"eu"}

--- response: 409 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6d2a842d-4b2f-4f4c-840c-6533e72aab9e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 9
Content-Length: 245

{"type":"https://reference-service.example/problems/handle-taken","title":"Handle already taken","status":409,"detail":"The handle 'qa-83dbe134d741' is in use.","instance":"/v1/accounts","correlationId":"qa-6d2a842d-4b2f-4f4c-840c-6533e72aab9e"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4bcc5473-aa6d-4ddd-a388-a93a50dfda0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4bcc5473-aa6d-4ddd-a388-a93a50dfda0e
Content-Type: application/json

--- request body ---
{"handle":"qa-83dbe134d741","password":"****"}

--- response: 200 in 23 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-4bcc5473-aa6d-4ddd-a388-a93a50dfda0e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_68fbe738-0921-46f1-80d1-0bdeeed0fd8d"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9b58b944-772c-4930-bf88-635c2ac20e83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b58b944-772c-4930-bf88-635c2ac20e83
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9b58b944-772c-4930-bf88-635c2ac20e83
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
correlation: qa-2d9dbe35-a982-414b-8528-28f5e79a2fad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d9dbe35-a982-414b-8528-28f5e79a2fad
Content-Type: application/json

--- request body ---
{"handle":"qa-83dbe134d741","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2d9dbe35-a982-414b-8528-28f5e79a2fad
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2d9dbe35-a982-414b-8528-28f5e79a2fad"}
```
