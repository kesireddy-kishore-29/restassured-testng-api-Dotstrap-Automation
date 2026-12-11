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
| 1 | `POST /v1/accounts` | 201 | 385 | `qa-dc35965e-5922-4aec-819e-60db5a8f5da5` |
| 2 | `POST /v1/auth/token` | 200 | 61 | `qa-d3364285-9b6d-4fae-8169-e5a329bc321c` |
| 3 | `GET /v1/accounts/me` | 200 | 56 | `qa-60a58449-5490-4b2a-ae94-34f87126fbd4` |
| 4 | `GET /v1/accounts/me` | 200 | 19 | `qa-e09442d8-2094-4513-9887-b97b0967758a` |
| 5 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-9de82bc9-b795-4500-bfc0-6070d26630aa` |
| 6 | `POST /v1/auth/token` | 401 | 7 | `qa-6530903b-cb17-4327-9cba-bd2a1876cbda` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-dc35965e-5922-4aec-819e-60db5a8f5da5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc35965e-5922-4aec-819e-60db5a8f5da5
Content-Type: application/json

--- request body ---
{"handle":"qa-02ed4bc1a75f","displayName":"QA 02ed4bc1a75f","password":"****","region":"eu"}

--- response: 201 in 385 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc35965e-5922-4aec-819e-60db5a8f5da5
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
Location: /v1/accounts/qa-02ed4bc1a75f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_69f741b6-734e-453f-b7d6-727139069d43","handle":"qa-02ed4bc1a75f","displayName":"QA 02ed4bc1a75f","region":"eu","role":"user","createdAt":"2026-12-07T11:44:45.618187721Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-d3364285-9b6d-4fae-8169-e5a329bc321c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3364285-9b6d-4fae-8169-e5a329bc321c
Content-Type: application/json

--- request body ---
{"handle":"qa-02ed4bc1a75f","password":"****"}

--- response: 200 in 61 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3364285-9b6d-4fae-8169-e5a329bc321c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_69f741b6-734e-453f-b7d6-727139069d43"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-60a58449-5490-4b2a-ae94-34f87126fbd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60a58449-5490-4b2a-ae94-34f87126fbd4
Content-Type: application/json

--- response: 200 in 56 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-60a58449-5490-4b2a-ae94-34f87126fbd4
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

{"id":"acc_69f741b6-734e-453f-b7d6-727139069d43","handle":"qa-02ed4bc1a75f","displayName":"QA 02ed4bc1a75f","region":"eu","role":"user","createdAt":"2026-12-07T11:44:45.618187721Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-e09442d8-2094-4513-9887-b97b0967758a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e09442d8-2094-4513-9887-b97b0967758a
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-e09442d8-2094-4513-9887-b97b0967758a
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

{"id":"acc_69f741b6-734e-453f-b7d6-727139069d43","handle":"qa-02ed4bc1a75f","displayName":"QA 02ed4bc1a75f","region":"eu","role":"user","createdAt":"2026-12-07T11:44:45.618187721Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9de82bc9-b795-4500-bfc0-6070d26630aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9de82bc9-b795-4500-bfc0-6070d26630aa
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9de82bc9-b795-4500-bfc0-6070d26630aa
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
correlation: qa-6530903b-cb17-4327-9cba-bd2a1876cbda

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6530903b-cb17-4327-9cba-bd2a1876cbda
Content-Type: application/json

--- request body ---
{"handle":"qa-02ed4bc1a75f","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6530903b-cb17-4327-9cba-bd2a1876cbda
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6530903b-cb17-4327-9cba-bd2a1876cbda"}
```
