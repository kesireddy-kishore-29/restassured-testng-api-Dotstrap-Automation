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
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-24803b8b-516a-4d78-9d5f-94f96774f3ae` |
| 2 | `POST /v1/accounts` | 409 | 12 | `qa-ac1ddbbb-fa55-483c-a3c4-2fb980312275` |
| 3 | `POST /v1/auth/token` | 200 | 19 | `qa-4e3b1cec-6e77-4535-ad29-5c18501a8653` |
| 4 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-c079843b-2044-476e-b334-2de5d8cdf08d` |
| 5 | `POST /v1/auth/token` | 401 | 16 | `qa-71e05c6b-a9ad-4ee4-a3ee-90547a58aac0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-24803b8b-516a-4d78-9d5f-94f96774f3ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24803b8b-516a-4d78-9d5f-94f96774f3ae
Content-Type: application/json

--- request body ---
{"handle":"qa-44f0dd00cb02","displayName":"QA 44f0dd00cb02","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-24803b8b-516a-4d78-9d5f-94f96774f3ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 9
Location: /v1/accounts/qa-44f0dd00cb02
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d2e8b858-5e44-4fd7-b7bb-2f77b8e059bc","handle":"qa-44f0dd00cb02","displayName":"QA 44f0dd00cb02","region":"eu","role":"user","createdAt":"2026-12-12T17:00:13.148316077Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ac1ddbbb-fa55-483c-a3c4-2fb980312275

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac1ddbbb-fa55-483c-a3c4-2fb980312275
Content-Type: application/json

--- request body ---
{"handle":"qa-44f0dd00cb02","displayName":"Copy","password":"****","region":"eu"}

--- response: 409 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ac1ddbbb-fa55-483c-a3c4-2fb980312275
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

{"type":"https://reference-service.example/problems/handle-taken","title":"Handle already taken","status":409,"detail":"The handle 'qa-44f0dd00cb02' is in use.","instance":"/v1/accounts","correlationId":"qa-ac1ddbbb-fa55-483c-a3c4-2fb980312275"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4e3b1cec-6e77-4535-ad29-5c18501a8653

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e3b1cec-6e77-4535-ad29-5c18501a8653
Content-Type: application/json

--- request body ---
{"handle":"qa-44f0dd00cb02","password":"****"}

--- response: 200 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e3b1cec-6e77-4535-ad29-5c18501a8653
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d2e8b858-5e44-4fd7-b7bb-2f77b8e059bc"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c079843b-2044-476e-b334-2de5d8cdf08d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c079843b-2044-476e-b334-2de5d8cdf08d
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c079843b-2044-476e-b334-2de5d8cdf08d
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
correlation: qa-71e05c6b-a9ad-4ee4-a3ee-90547a58aac0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71e05c6b-a9ad-4ee4-a3ee-90547a58aac0
Content-Type: application/json

--- request body ---
{"handle":"qa-44f0dd00cb02","password":"****"}

--- response: 401 in 16 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-71e05c6b-a9ad-4ee4-a3ee-90547a58aac0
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-71e05c6b-a9ad-4ee4-a3ee-90547a58aac0"}
```
