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
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-aa3b4c97-5afc-42fe-858c-ee79025864d3` |
| 2 | `POST /v1/auth/token` | 200 | 19 | `qa-a1c076f8-ee48-4863-b31d-a12576f8a94b` |
| 3 | `GET /v1/admin/stats` | 403 | 7 | `qa-c8ffa4ef-ac0c-46bc-8537-c07ca51d6efb` |
| 4 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-a911bfe6-e1fe-4908-bcb3-ad1b24f7d33d` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-f779c3aa-2948-4eab-b2e6-f392d8033324` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-aa3b4c97-5afc-42fe-858c-ee79025864d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa3b4c97-5afc-42fe-858c-ee79025864d3
Content-Type: application/json

--- request body ---
{"handle":"qa-93d714a67029","displayName":"QA 93d714a67029","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa3b4c97-5afc-42fe-858c-ee79025864d3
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
Location: /v1/accounts/qa-93d714a67029
X-Served-Region: eu
Content-Length: 181

{"id":"acc_12345cc8-a03b-4623-8545-3f605e49e67c","handle":"qa-93d714a67029","displayName":"QA 93d714a67029","region":"eu","role":"user","createdAt":"2026-12-16T13:34:43.816783871Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-a1c076f8-ee48-4863-b31d-a12576f8a94b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1c076f8-ee48-4863-b31d-a12576f8a94b
Content-Type: application/json

--- request body ---
{"handle":"qa-93d714a67029","password":"****"}

--- response: 200 in 19 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1c076f8-ee48-4863-b31d-a12576f8a94b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_12345cc8-a03b-4623-8545-3f605e49e67c"}
```

## 3. GET /v1/admin/stats

```text
#3 GET http://localhost:7070/v1/admin/stats
correlation: qa-c8ffa4ef-ac0c-46bc-8537-c07ca51d6efb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8ffa4ef-ac0c-46bc-8537-c07ca51d6efb
Content-Type: application/json

--- response: 403 in 7 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c8ffa4ef-ac0c-46bc-8537-c07ca51d6efb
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-c8ffa4ef-ac0c-46bc-8537-c07ca51d6efb"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a911bfe6-e1fe-4908-bcb3-ad1b24f7d33d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a911bfe6-e1fe-4908-bcb3-ad1b24f7d33d
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a911bfe6-e1fe-4908-bcb3-ad1b24f7d33d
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
correlation: qa-f779c3aa-2948-4eab-b2e6-f392d8033324

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f779c3aa-2948-4eab-b2e6-f392d8033324
Content-Type: application/json

--- request body ---
{"handle":"qa-93d714a67029","password":"****"}

--- response: 401 in 6 ms ---
Date: Wed, 16 Dec 2026 13:34:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f779c3aa-2948-4eab-b2e6-f392d8033324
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f779c3aa-2948-4eab-b2e6-f392d8033324"}
```
