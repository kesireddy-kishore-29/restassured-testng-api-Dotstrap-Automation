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
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-316445c3-5dec-4e03-8f36-bb8c2428c291` |
| 2 | `POST /v1/accounts` | 409 | 19 | `qa-16471f30-ccce-43c4-b820-f165d09099fd` |
| 3 | `POST /v1/auth/token` | 200 | 49 | `qa-61dd6a44-60b7-4d88-a22f-e52140881f94` |
| 4 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-6e90e632-59d9-40de-92bb-592b38a67abb` |
| 5 | `POST /v1/auth/token` | 401 | 9 | `qa-26f5207e-e75e-47f4-a036-6950edbbcfa6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-316445c3-5dec-4e03-8f36-bb8c2428c291

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-316445c3-5dec-4e03-8f36-bb8c2428c291
Content-Type: application/json

--- request body ---
{"handle":"qa-b9f39a17f116","displayName":"QA b9f39a17f116","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-316445c3-5dec-4e03-8f36-bb8c2428c291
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
Location: /v1/accounts/qa-b9f39a17f116
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d77f7f03-b7a4-4f56-b8c5-cf3d31f5a4b9","handle":"qa-b9f39a17f116","displayName":"QA b9f39a17f116","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.674717272Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-16471f30-ccce-43c4-b820-f165d09099fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16471f30-ccce-43c4-b820-f165d09099fd
Content-Type: application/json

--- request body ---
{"handle":"qa-b9f39a17f116","displayName":"Copy","password":"****","region":"eu"}

--- response: 409 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-16471f30-ccce-43c4-b820-f165d09099fd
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

{"type":"https://reference-service.example/problems/handle-taken","title":"Handle already taken","status":409,"detail":"The handle 'qa-b9f39a17f116' is in use.","instance":"/v1/accounts","correlationId":"qa-16471f30-ccce-43c4-b820-f165d09099fd"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-61dd6a44-60b7-4d88-a22f-e52140881f94

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61dd6a44-60b7-4d88-a22f-e52140881f94
Content-Type: application/json

--- request body ---
{"handle":"qa-b9f39a17f116","password":"****"}

--- response: 200 in 49 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-61dd6a44-60b7-4d88-a22f-e52140881f94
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d77f7f03-b7a4-4f56-b8c5-cf3d31f5a4b9"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6e90e632-59d9-40de-92bb-592b38a67abb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e90e632-59d9-40de-92bb-592b38a67abb
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6e90e632-59d9-40de-92bb-592b38a67abb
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
correlation: qa-26f5207e-e75e-47f4-a036-6950edbbcfa6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26f5207e-e75e-47f4-a036-6950edbbcfa6
Content-Type: application/json

--- request body ---
{"handle":"qa-b9f39a17f116","password":"****"}

--- response: 401 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-26f5207e-e75e-47f4-a036-6950edbbcfa6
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-26f5207e-e75e-47f4-a036-6950edbbcfa6"}
```
