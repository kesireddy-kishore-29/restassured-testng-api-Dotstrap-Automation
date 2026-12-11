# Transcript: Requests are served by the home region, whichever edge they arrive at [EU, us]

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#servedByTheHomeRegionFromAnyEdge[1]` |
| Features | FEAT-REGION-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 340 | `qa-609c6399-6aa3-4af2-8989-acd73decbe2d` |
| 2 | `POST /v1/auth/token` | 200 | 64 | `qa-92ba0451-acfa-4909-9398-7e2bbe826dc6` |
| 3 | `GET /v1/accounts/me` | 200 | 76 | `qa-41d43f9c-9535-4e22-92d1-e5016611f475` |
| 4 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-d4c9c4eb-2581-4de3-ab84-542f6443d50b` |
| 5 | `POST /v1/auth/token` | 401 | 21 | `qa-8caa1aef-311b-47ad-977e-d76942553cba` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-609c6399-6aa3-4af2-8989-acd73decbe2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-609c6399-6aa3-4af2-8989-acd73decbe2d
Content-Type: application/json

--- request body ---
{"handle":"qa-1b2c89b09f8a","displayName":"QA 1b2c89b09f8a","password":"****","region":"eu"}

--- response: 201 in 340 ms ---
Date: Tue, 01 Dec 2026 19:31:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-609c6399-6aa3-4af2-8989-acd73decbe2d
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
Location: /v1/accounts/qa-1b2c89b09f8a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1d999b47-fdf1-40be-a3ce-68d64a28dcdf","handle":"qa-1b2c89b09f8a","displayName":"QA 1b2c89b09f8a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:32.570933840Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-92ba0451-acfa-4909-9398-7e2bbe826dc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92ba0451-acfa-4909-9398-7e2bbe826dc6
Content-Type: application/json

--- request body ---
{"handle":"qa-1b2c89b09f8a","password":"****"}

--- response: 200 in 64 ms ---
Date: Tue, 01 Dec 2026 19:31:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-92ba0451-acfa-4909-9398-7e2bbe826dc6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1d999b47-fdf1-40be-a3ce-68d64a28dcdf"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-41d43f9c-9535-4e22-92d1-e5016611f475

--- request headers ---
Accept: application/json
X-Edge-Region: us
X-Correlation-Id: qa-41d43f9c-9535-4e22-92d1-e5016611f475
Content-Type: application/json

--- response: 200 in 76 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-41d43f9c-9535-4e22-92d1-e5016611f475
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
X-Edge-Region: us
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1d999b47-fdf1-40be-a3ce-68d64a28dcdf","handle":"qa-1b2c89b09f8a","displayName":"QA 1b2c89b09f8a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:32.570933840Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d4c9c4eb-2581-4de3-ab84-542f6443d50b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4c9c4eb-2581-4de3-ab84-542f6443d50b
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d4c9c4eb-2581-4de3-ab84-542f6443d50b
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
correlation: qa-8caa1aef-311b-47ad-977e-d76942553cba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8caa1aef-311b-47ad-977e-d76942553cba
Content-Type: application/json

--- request body ---
{"handle":"qa-1b2c89b09f8a","password":"****"}

--- response: 401 in 21 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8caa1aef-311b-47ad-977e-d76942553cba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8caa1aef-311b-47ad-977e-d76942553cba"}
```
