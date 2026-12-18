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
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-1d050edd-855c-44a6-b984-d21e0a1c38fa` |
| 2 | `POST /v1/accounts` | 409 | 8 | `qa-4f492b6f-c256-4e5c-a20d-d64482cc2109` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-0dcd0369-2ad8-448e-9e01-7c67cadae618` |
| 4 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-dc159a0f-f686-4d10-8987-883148458303` |
| 5 | `POST /v1/auth/token` | 401 | 15 | `qa-1e9f029a-73d4-46db-ab56-e97e7cec3fd5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1d050edd-855c-44a6-b984-d21e0a1c38fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d050edd-855c-44a6-b984-d21e0a1c38fa
Content-Type: application/json

--- request body ---
{"handle":"qa-27d72f29fb51","displayName":"QA 27d72f29fb51","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d050edd-855c-44a6-b984-d21e0a1c38fa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Location: /v1/accounts/qa-27d72f29fb51
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3e4d6cb8-b550-40cb-9d34-12d2a4e82f41","handle":"qa-27d72f29fb51","displayName":"QA 27d72f29fb51","region":"eu","role":"user","createdAt":"2026-12-14T17:40:20.588836330Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4f492b6f-c256-4e5c-a20d-d64482cc2109

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f492b6f-c256-4e5c-a20d-d64482cc2109
Content-Type: application/json

--- request body ---
{"handle":"qa-27d72f29fb51","displayName":"Copy","password":"****","region":"eu"}

--- response: 409 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4f492b6f-c256-4e5c-a20d-d64482cc2109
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
Content-Length: 245

{"type":"https://reference-service.example/problems/handle-taken","title":"Handle already taken","status":409,"detail":"The handle 'qa-27d72f29fb51' is in use.","instance":"/v1/accounts","correlationId":"qa-4f492b6f-c256-4e5c-a20d-d64482cc2109"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0dcd0369-2ad8-448e-9e01-7c67cadae618

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0dcd0369-2ad8-448e-9e01-7c67cadae618
Content-Type: application/json

--- request body ---
{"handle":"qa-27d72f29fb51","password":"****"}

--- response: 200 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-0dcd0369-2ad8-448e-9e01-7c67cadae618
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3e4d6cb8-b550-40cb-9d34-12d2a4e82f41"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dc159a0f-f686-4d10-8987-883148458303

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc159a0f-f686-4d10-8987-883148458303
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dc159a0f-f686-4d10-8987-883148458303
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
correlation: qa-1e9f029a-73d4-46db-ab56-e97e7cec3fd5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e9f029a-73d4-46db-ab56-e97e7cec3fd5
Content-Type: application/json

--- request body ---
{"handle":"qa-27d72f29fb51","password":"****"}

--- response: 401 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1e9f029a-73d4-46db-ab56-e97e7cec3fd5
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1e9f029a-73d4-46db-ab56-e97e7cec3fd5"}
```
