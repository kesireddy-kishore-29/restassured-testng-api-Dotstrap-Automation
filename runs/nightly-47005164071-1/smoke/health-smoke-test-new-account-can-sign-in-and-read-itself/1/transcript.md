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
| 1 | `POST /v1/accounts` | 201 | 269 | `qa-cb50c0e2-b3a9-4b38-a38f-b0e99297fc7a` |
| 2 | `POST /v1/auth/token` | 200 | 60 | `qa-97ce1ec5-fd9b-4875-aa52-d914b258a412` |
| 3 | `GET /v1/accounts/me` | 200 | 29 | `qa-b3c8cfbc-42df-4219-9abd-f69b88ccf7d4` |
| 4 | `GET /v1/accounts/me` | 200 | 13 | `qa-4f8dad63-eccd-46ed-8948-b63ebb8376b8` |
| 5 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-23f4ebed-9d20-4651-a77d-e70e3e388caf` |
| 6 | `POST /v1/auth/token` | 401 | 7 | `qa-e1ab6308-6a3e-49a1-b4f4-5a65a9b325a5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cb50c0e2-b3a9-4b38-a38f-b0e99297fc7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb50c0e2-b3a9-4b38-a38f-b0e99297fc7a
Content-Type: application/json

--- request body ---
{"handle":"qa-e987b25d13f7","displayName":"QA e987b25d13f7","password":"****","region":"eu"}

--- response: 201 in 269 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb50c0e2-b3a9-4b38-a38f-b0e99297fc7a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-e987b25d13f7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_486bbe89-376f-4877-86ae-0f2aa1e62152","handle":"qa-e987b25d13f7","displayName":"QA e987b25d13f7","region":"eu","role":"user","createdAt":"2026-12-03T00:40:33.377511296Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-97ce1ec5-fd9b-4875-aa52-d914b258a412

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97ce1ec5-fd9b-4875-aa52-d914b258a412
Content-Type: application/json

--- request body ---
{"handle":"qa-e987b25d13f7","password":"****"}

--- response: 200 in 60 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-97ce1ec5-fd9b-4875-aa52-d914b258a412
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_486bbe89-376f-4877-86ae-0f2aa1e62152"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-b3c8cfbc-42df-4219-9abd-f69b88ccf7d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3c8cfbc-42df-4219-9abd-f69b88ccf7d4
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3c8cfbc-42df-4219-9abd-f69b88ccf7d4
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

{"id":"acc_486bbe89-376f-4877-86ae-0f2aa1e62152","handle":"qa-e987b25d13f7","displayName":"QA e987b25d13f7","region":"eu","role":"user","createdAt":"2026-12-03T00:40:33.377511296Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-4f8dad63-eccd-46ed-8948-b63ebb8376b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f8dad63-eccd-46ed-8948-b63ebb8376b8
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f8dad63-eccd-46ed-8948-b63ebb8376b8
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

{"id":"acc_486bbe89-376f-4877-86ae-0f2aa1e62152","handle":"qa-e987b25d13f7","displayName":"QA e987b25d13f7","region":"eu","role":"user","createdAt":"2026-12-03T00:40:33.377511296Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-23f4ebed-9d20-4651-a77d-e70e3e388caf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23f4ebed-9d20-4651-a77d-e70e3e388caf
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-23f4ebed-9d20-4651-a77d-e70e3e388caf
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
correlation: qa-e1ab6308-6a3e-49a1-b4f4-5a65a9b325a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1ab6308-6a3e-49a1-b4f4-5a65a9b325a5
Content-Type: application/json

--- request body ---
{"handle":"qa-e987b25d13f7","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e1ab6308-6a3e-49a1-b4f4-5a65a9b325a5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e1ab6308-6a3e-49a1-b4f4-5a65a9b325a5"}
```
