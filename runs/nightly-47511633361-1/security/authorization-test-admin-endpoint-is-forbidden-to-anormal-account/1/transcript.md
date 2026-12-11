# Transcript: A normal account cannot use the admin endpoint

| | |
|---|---|
| Test | `com.qaautomation.tests.security.AuthorizationTest#adminEndpointIsForbiddenToANormalAccount` |
| Features | FEAT-SEC-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 54 | `qa-76abd045-f015-445e-9845-9f7d39991622` |
| 2 | `POST /v1/auth/token` | 200 | 38 | `qa-9ee2a1f3-aaba-4d81-ab52-e45acb9906e8` |
| 3 | `GET /v1/admin/stats` | 403 | 51 | `qa-3986bf4c-e9f9-459f-9fdf-d2e7d6a8f165` |
| 4 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-7288a641-0c55-4b5f-9d8b-09be13edcaab` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-08315767-3d43-4595-96d8-476b6745adb6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-76abd045-f015-445e-9845-9f7d39991622

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76abd045-f015-445e-9845-9f7d39991622
Content-Type: application/json

--- request body ---
{"handle":"qa-b3784f1d013b","displayName":"QA b3784f1d013b","password":"****","region":"eu"}

--- response: 201 in 54 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-76abd045-f015-445e-9845-9f7d39991622
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-b3784f1d013b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cf095251-9488-4cf1-ba65-5512a5efe86a","handle":"qa-b3784f1d013b","displayName":"QA b3784f1d013b","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.780110008Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-9ee2a1f3-aaba-4d81-ab52-e45acb9906e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ee2a1f3-aaba-4d81-ab52-e45acb9906e8
Content-Type: application/json

--- request body ---
{"handle":"qa-b3784f1d013b","password":"****"}

--- response: 200 in 38 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ee2a1f3-aaba-4d81-ab52-e45acb9906e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cf095251-9488-4cf1-ba65-5512a5efe86a"}
```

## 3. GET /v1/admin/stats

```text
#3 GET http://localhost:7070/v1/admin/stats
correlation: qa-3986bf4c-e9f9-459f-9fdf-d2e7d6a8f165

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3986bf4c-e9f9-459f-9fdf-d2e7d6a8f165
Content-Type: application/json

--- response: 403 in 51 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3986bf4c-e9f9-459f-9fdf-d2e7d6a8f165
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
Content-Length: 215

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-3986bf4c-e9f9-459f-9fdf-d2e7d6a8f165"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7288a641-0c55-4b5f-9d8b-09be13edcaab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7288a641-0c55-4b5f-9d8b-09be13edcaab
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7288a641-0c55-4b5f-9d8b-09be13edcaab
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
correlation: qa-08315767-3d43-4595-96d8-476b6745adb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08315767-3d43-4595-96d8-476b6745adb6
Content-Type: application/json

--- request body ---
{"handle":"qa-b3784f1d013b","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-08315767-3d43-4595-96d8-476b6745adb6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-08315767-3d43-4595-96d8-476b6745adb6"}
```
