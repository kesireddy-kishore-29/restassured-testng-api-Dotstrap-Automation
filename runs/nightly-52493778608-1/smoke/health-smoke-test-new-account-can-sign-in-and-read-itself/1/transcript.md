# Transcript: A new account can sign in and read itself back

| | |
|---|---|
| Test | `com.qaautomation.tests.smoke.HealthSmokeTest#newAccountCanSignInAndReadItself` |
| Features | FEAT-ACCT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 383 | `qa-b89e0ea7-06df-4c64-b713-720dadfdd3eb` |
| 2 | `POST /v1/auth/token` | 200 | 59 | `qa-2519194d-5c4c-4410-ad0b-989fe7c4371c` |
| 3 | `GET /v1/accounts/me` | 200 | 53 | `qa-f254432e-7089-497e-b883-f150ea05ab4a` |
| 4 | `GET /v1/accounts/me` | 200 | 15 | `qa-98206bc2-5f77-4ac0-a068-3fb49a0a24f5` |
| 5 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-763ebb08-b87d-4b87-bfde-eb2be973930a` |
| 6 | `POST /v1/auth/token` | 401 | 11 | `qa-a6574cc7-7516-4716-9fa8-c6ef365288df` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b89e0ea7-06df-4c64-b713-720dadfdd3eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b89e0ea7-06df-4c64-b713-720dadfdd3eb
Content-Type: application/json

--- request body ---
{"handle":"qa-f6274fb47df6","displayName":"QA f6274fb47df6","password":"****","region":"eu"}

--- response: 201 in 383 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b89e0ea7-06df-4c64-b713-720dadfdd3eb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 11
Location: /v1/accounts/qa-f6274fb47df6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d9a249a7-2a0d-4d48-adfe-958f15db9430","handle":"qa-f6274fb47df6","displayName":"QA f6274fb47df6","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.457362081Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-2519194d-5c4c-4410-ad0b-989fe7c4371c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2519194d-5c4c-4410-ad0b-989fe7c4371c
Content-Type: application/json

--- request body ---
{"handle":"qa-f6274fb47df6","password":"****"}

--- response: 200 in 59 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-2519194d-5c4c-4410-ad0b-989fe7c4371c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d9a249a7-2a0d-4d48-adfe-958f15db9430"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-f254432e-7089-497e-b883-f150ea05ab4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f254432e-7089-497e-b883-f150ea05ab4a
Content-Type: application/json

--- response: 200 in 53 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-f254432e-7089-497e-b883-f150ea05ab4a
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
Content-Length: 181

{"id":"acc_d9a249a7-2a0d-4d48-adfe-958f15db9430","handle":"qa-f6274fb47df6","displayName":"QA f6274fb47df6","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.457362081Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-98206bc2-5f77-4ac0-a068-3fb49a0a24f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98206bc2-5f77-4ac0-a068-3fb49a0a24f5
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-98206bc2-5f77-4ac0-a068-3fb49a0a24f5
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
Content-Length: 181

{"id":"acc_d9a249a7-2a0d-4d48-adfe-958f15db9430","handle":"qa-f6274fb47df6","displayName":"QA f6274fb47df6","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.457362081Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-763ebb08-b87d-4b87-bfde-eb2be973930a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-763ebb08-b87d-4b87-bfde-eb2be973930a
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-763ebb08-b87d-4b87-bfde-eb2be973930a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a6574cc7-7516-4716-9fa8-c6ef365288df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6574cc7-7516-4716-9fa8-c6ef365288df
Content-Type: application/json

--- request body ---
{"handle":"qa-f6274fb47df6","password":"****"}

--- response: 401 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a6574cc7-7516-4716-9fa8-c6ef365288df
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a6574cc7-7516-4716-9fa8-c6ef365288df"}
```
