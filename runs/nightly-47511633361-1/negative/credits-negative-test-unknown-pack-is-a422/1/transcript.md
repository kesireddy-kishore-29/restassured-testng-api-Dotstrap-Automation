# Transcript: An unknown credit pack is a 422 on packId

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.CreditsNegativeTest#unknownPackIsA422` |
| Features | FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-194eb538-b39b-48ac-a7c1-e588b1c68b46` |
| 2 | `POST /v1/auth/token` | 200 | 24 | `qa-6efe9616-4544-4530-a11f-3ee38196e11b` |
| 3 | `POST /v1/credits/purchases` | 422 | 13 | `qa-effc4ef6-434b-47d2-b4bb-80d16d8edeac` |
| 4 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-ae5841ac-85db-4e4d-adff-d4beff7425e8` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-37f3d59a-4a50-448b-a759-f264bb928979` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-194eb538-b39b-48ac-a7c1-e588b1c68b46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-194eb538-b39b-48ac-a7c1-e588b1c68b46
Content-Type: application/json

--- request body ---
{"handle":"qa-1a53c673cb13","displayName":"QA 1a53c673cb13","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-194eb538-b39b-48ac-a7c1-e588b1c68b46
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Location: /v1/accounts/qa-1a53c673cb13
X-Served-Region: eu
Content-Length: 181

{"id":"acc_aa035555-e06f-41b3-a7ba-cc810c5b14d7","handle":"qa-1a53c673cb13","displayName":"QA 1a53c673cb13","region":"eu","role":"user","createdAt":"2026-12-05T10:53:53.628556750Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6efe9616-4544-4530-a11f-3ee38196e11b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6efe9616-4544-4530-a11f-3ee38196e11b
Content-Type: application/json

--- request body ---
{"handle":"qa-1a53c673cb13","password":"****"}

--- response: 200 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-6efe9616-4544-4530-a11f-3ee38196e11b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_aa035555-e06f-41b3-a7ba-cc810c5b14d7"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-effc4ef6-434b-47d2-b4bb-80d16d8edeac

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4a7a55e6301e41ee80fa110b20d04f75
X-Correlation-Id: qa-effc4ef6-434b-47d2-b4bb-80d16d8edeac
Content-Type: application/json

--- request body ---
{"packId":"pack-9000"}

--- response: 422 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-effc4ef6-434b-47d2-b4bb-80d16d8edeac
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-effc4ef6-434b-47d2-b4bb-80d16d8edeac","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ae5841ac-85db-4e4d-adff-d4beff7425e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae5841ac-85db-4e4d-adff-d4beff7425e8
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ae5841ac-85db-4e4d-adff-d4beff7425e8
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
correlation: qa-37f3d59a-4a50-448b-a759-f264bb928979

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37f3d59a-4a50-448b-a759-f264bb928979
Content-Type: application/json

--- request body ---
{"handle":"qa-1a53c673cb13","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-37f3d59a-4a50-448b-a759-f264bb928979
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-37f3d59a-4a50-448b-a759-f264bb928979"}
```
