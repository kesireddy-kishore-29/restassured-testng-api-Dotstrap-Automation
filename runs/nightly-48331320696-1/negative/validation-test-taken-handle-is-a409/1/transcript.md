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
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-70c18db7-1229-484c-8ff8-661ed518ad55` |
| 2 | `POST /v1/accounts` | 409 | 18 | `qa-0ea4428f-9007-4cef-b9e8-1fcdf73dde08` |
| 3 | `POST /v1/auth/token` | 200 | 11 | `qa-65086447-058a-454e-b2db-62a0318f749b` |
| 4 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-f871baee-681b-4f54-987d-54e009eb2b76` |
| 5 | `POST /v1/auth/token` | 401 | 17 | `qa-b4435aad-372b-4ffd-b883-81883588792f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-70c18db7-1229-484c-8ff8-661ed518ad55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70c18db7-1229-484c-8ff8-661ed518ad55
Content-Type: application/json

--- request body ---
{"handle":"qa-167b498c6f3f","displayName":"QA 167b498c6f3f","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-70c18db7-1229-484c-8ff8-661ed518ad55
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 9
Location: /v1/accounts/qa-167b498c6f3f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_88a710a8-3c5c-4e97-b434-b3f190d44255","handle":"qa-167b498c6f3f","displayName":"QA 167b498c6f3f","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.566817323Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0ea4428f-9007-4cef-b9e8-1fcdf73dde08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ea4428f-9007-4cef-b9e8-1fcdf73dde08
Content-Type: application/json

--- request body ---
{"handle":"qa-167b498c6f3f","displayName":"Copy","password":"****","region":"eu"}

--- response: 409 in 18 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0ea4428f-9007-4cef-b9e8-1fcdf73dde08
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 9
Content-Length: 245

{"type":"https://reference-service.example/problems/handle-taken","title":"Handle already taken","status":409,"detail":"The handle 'qa-167b498c6f3f' is in use.","instance":"/v1/accounts","correlationId":"qa-0ea4428f-9007-4cef-b9e8-1fcdf73dde08"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-65086447-058a-454e-b2db-62a0318f749b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65086447-058a-454e-b2db-62a0318f749b
Content-Type: application/json

--- request body ---
{"handle":"qa-167b498c6f3f","password":"****"}

--- response: 200 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-65086447-058a-454e-b2db-62a0318f749b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_88a710a8-3c5c-4e97-b434-b3f190d44255"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f871baee-681b-4f54-987d-54e009eb2b76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f871baee-681b-4f54-987d-54e009eb2b76
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f871baee-681b-4f54-987d-54e009eb2b76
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
correlation: qa-b4435aad-372b-4ffd-b883-81883588792f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4435aad-372b-4ffd-b883-81883588792f
Content-Type: application/json

--- request body ---
{"handle":"qa-167b498c6f3f","password":"****"}

--- response: 401 in 17 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b4435aad-372b-4ffd-b883-81883588792f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b4435aad-372b-4ffd-b883-81883588792f"}
```
