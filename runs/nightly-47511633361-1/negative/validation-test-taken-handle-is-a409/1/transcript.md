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
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-c10795cb-0197-4fce-8142-bb042648d129` |
| 2 | `POST /v1/accounts` | 409 | 36 | `qa-5d512773-d1f6-4a10-9332-e3089e84487f` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-907839c9-9903-4bd4-9467-2435659f1ee2` |
| 4 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-1952be0e-7e75-48d2-a0df-90698756bc19` |
| 5 | `POST /v1/auth/token` | 401 | 11 | `qa-7c03614f-0eb0-4eb5-b705-6e86ebaf2137` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c10795cb-0197-4fce-8142-bb042648d129

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c10795cb-0197-4fce-8142-bb042648d129
Content-Type: application/json

--- request body ---
{"handle":"qa-2826ca2fce6b","displayName":"QA 2826ca2fce6b","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-c10795cb-0197-4fce-8142-bb042648d129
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
Location: /v1/accounts/qa-2826ca2fce6b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5dee386a-97cb-45ee-b0c6-41f249786917","handle":"qa-2826ca2fce6b","displayName":"QA 2826ca2fce6b","region":"eu","role":"user","createdAt":"2026-12-05T10:53:53.376819823Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5d512773-d1f6-4a10-9332-e3089e84487f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d512773-d1f6-4a10-9332-e3089e84487f
Content-Type: application/json

--- request body ---
{"handle":"qa-2826ca2fce6b","displayName":"Copy","password":"****","region":"eu"}

--- response: 409 in 36 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5d512773-d1f6-4a10-9332-e3089e84487f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 9
Content-Length: 245

{"type":"https://reference-service.example/problems/handle-taken","title":"Handle already taken","status":409,"detail":"The handle 'qa-2826ca2fce6b' is in use.","instance":"/v1/accounts","correlationId":"qa-5d512773-d1f6-4a10-9332-e3089e84487f"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-907839c9-9903-4bd4-9467-2435659f1ee2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-907839c9-9903-4bd4-9467-2435659f1ee2
Content-Type: application/json

--- request body ---
{"handle":"qa-2826ca2fce6b","password":"****"}

--- response: 200 in 25 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-907839c9-9903-4bd4-9467-2435659f1ee2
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5dee386a-97cb-45ee-b0c6-41f249786917"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1952be0e-7e75-48d2-a0df-90698756bc19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1952be0e-7e75-48d2-a0df-90698756bc19
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1952be0e-7e75-48d2-a0df-90698756bc19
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
correlation: qa-7c03614f-0eb0-4eb5-b705-6e86ebaf2137

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c03614f-0eb0-4eb5-b705-6e86ebaf2137
Content-Type: application/json

--- request body ---
{"handle":"qa-2826ca2fce6b","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7c03614f-0eb0-4eb5-b705-6e86ebaf2137
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7c03614f-0eb0-4eb5-b705-6e86ebaf2137"}
```
