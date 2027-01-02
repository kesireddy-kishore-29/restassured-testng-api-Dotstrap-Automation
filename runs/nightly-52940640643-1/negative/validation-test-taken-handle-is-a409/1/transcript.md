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
| 1 | `POST /v1/accounts` | 201 | 13 | `qa-c48edd91-c29d-4c55-b3fa-ea824a5f9917` |
| 2 | `POST /v1/accounts` | 409 | 9 | `qa-a9bb4e1e-9611-4677-beae-5809ae5476b5` |
| 3 | `POST /v1/auth/token` | 200 | 14 | `qa-adc74508-04a3-48f5-b476-8c5787c4eaa9` |
| 4 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-2446da22-923b-4f01-a32d-150e9f5ab4bf` |
| 5 | `POST /v1/auth/token` | 401 | 14 | `qa-77021ebb-ae06-486c-949b-c72db013d778` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c48edd91-c29d-4c55-b3fa-ea824a5f9917

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c48edd91-c29d-4c55-b3fa-ea824a5f9917
Content-Type: application/json

--- request body ---
{"handle":"qa-12739f0d5eec","displayName":"QA 12739f0d5eec","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-c48edd91-c29d-4c55-b3fa-ea824a5f9917
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 9
Location: /v1/accounts/qa-12739f0d5eec
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b0bf34b0-dd89-49c7-ab13-315d52292863","handle":"qa-12739f0d5eec","displayName":"QA 12739f0d5eec","region":"eu","role":"user","createdAt":"2026-12-31T09:35:35.950760463Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a9bb4e1e-9611-4677-beae-5809ae5476b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9bb4e1e-9611-4677-beae-5809ae5476b5
Content-Type: application/json

--- request body ---
{"handle":"qa-12739f0d5eec","displayName":"Copy","password":"****","region":"eu"}

--- response: 409 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a9bb4e1e-9611-4677-beae-5809ae5476b5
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
Content-Length: 245

{"type":"https://reference-service.example/problems/handle-taken","title":"Handle already taken","status":409,"detail":"The handle 'qa-12739f0d5eec' is in use.","instance":"/v1/accounts","correlationId":"qa-a9bb4e1e-9611-4677-beae-5809ae5476b5"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-adc74508-04a3-48f5-b476-8c5787c4eaa9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-adc74508-04a3-48f5-b476-8c5787c4eaa9
Content-Type: application/json

--- request body ---
{"handle":"qa-12739f0d5eec","password":"****"}

--- response: 200 in 14 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-adc74508-04a3-48f5-b476-8c5787c4eaa9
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b0bf34b0-dd89-49c7-ab13-315d52292863"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2446da22-923b-4f01-a32d-150e9f5ab4bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2446da22-923b-4f01-a32d-150e9f5ab4bf
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2446da22-923b-4f01-a32d-150e9f5ab4bf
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
correlation: qa-77021ebb-ae06-486c-949b-c72db013d778

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77021ebb-ae06-486c-949b-c72db013d778
Content-Type: application/json

--- request body ---
{"handle":"qa-12739f0d5eec","password":"****"}

--- response: 401 in 14 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-77021ebb-ae06-486c-949b-c72db013d778
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-77021ebb-ae06-486c-949b-c72db013d778"}
```
