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
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-81b6521d-7aac-4942-b197-1c2477a9e75c` |
| 2 | `POST /v1/auth/token` | 200 | 16 | `qa-1ad64a8c-44c8-4687-b7d0-bfaa463b9193` |
| 3 | `POST /v1/credits/purchases` | 422 | 11 | `qa-fa28c517-03f4-483e-ba9e-6ed3a72f47bf` |
| 4 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-b68e1fc4-d57d-4d6e-80ff-02cf230d4bed` |
| 5 | `POST /v1/auth/token` | 401 | 7 | `qa-0f100176-da6f-47d7-a902-cfcd092f109a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-81b6521d-7aac-4942-b197-1c2477a9e75c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81b6521d-7aac-4942-b197-1c2477a9e75c
Content-Type: application/json

--- request body ---
{"handle":"qa-101b8a3b3876","displayName":"QA 101b8a3b3876","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-81b6521d-7aac-4942-b197-1c2477a9e75c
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
Location: /v1/accounts/qa-101b8a3b3876
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0a0510ce-e9f0-46f3-a17f-06653741523f","handle":"qa-101b8a3b3876","displayName":"QA 101b8a3b3876","region":"eu","role":"user","createdAt":"2026-12-07T11:44:43.804112067Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-1ad64a8c-44c8-4687-b7d0-bfaa463b9193

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ad64a8c-44c8-4687-b7d0-bfaa463b9193
Content-Type: application/json

--- request body ---
{"handle":"qa-101b8a3b3876","password":"****"}

--- response: 200 in 16 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ad64a8c-44c8-4687-b7d0-bfaa463b9193
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0a0510ce-e9f0-46f3-a17f-06653741523f"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-fa28c517-03f4-483e-ba9e-6ed3a72f47bf

--- request headers ---
Accept: application/json
Idempotency-Key: qa-3e52c68c1c8a48dbb35b8a1ed9ba5955
X-Correlation-Id: qa-fa28c517-03f4-483e-ba9e-6ed3a72f47bf
Content-Type: application/json

--- request body ---
{"packId":"pack-9000"}

--- response: 422 in 11 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fa28c517-03f4-483e-ba9e-6ed3a72f47bf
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-fa28c517-03f4-483e-ba9e-6ed3a72f47bf","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b68e1fc4-d57d-4d6e-80ff-02cf230d4bed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b68e1fc4-d57d-4d6e-80ff-02cf230d4bed
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b68e1fc4-d57d-4d6e-80ff-02cf230d4bed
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
correlation: qa-0f100176-da6f-47d7-a902-cfcd092f109a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f100176-da6f-47d7-a902-cfcd092f109a
Content-Type: application/json

--- request body ---
{"handle":"qa-101b8a3b3876","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0f100176-da6f-47d7-a902-cfcd092f109a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0f100176-da6f-47d7-a902-cfcd092f109a"}
```
