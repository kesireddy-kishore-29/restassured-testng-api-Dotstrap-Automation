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
| 1 | `POST /v1/accounts` | 201 | 382 | `qa-37a1b06f-00d4-4c5c-9b3a-9469b38fe12e` |
| 2 | `POST /v1/auth/token` | 200 | 30 | `qa-08711779-d703-406b-81ad-7ceee21b68f6` |
| 3 | `POST /v1/credits/purchases` | 422 | 59 | `qa-b5866379-685a-48d9-a118-291264522ff7` |
| 4 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-45d12e88-7eef-46c0-96d9-3d019af7c48a` |
| 5 | `POST /v1/auth/token` | 401 | 13 | `qa-4c5db7bb-b8bf-4d4f-a878-dfba127fd48f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-37a1b06f-00d4-4c5c-9b3a-9469b38fe12e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37a1b06f-00d4-4c5c-9b3a-9469b38fe12e
Content-Type: application/json

--- request body ---
{"handle":"qa-c25eeabbc281","displayName":"QA c25eeabbc281","password":"****","region":"eu"}

--- response: 201 in 382 ms ---
Date: Sat, 26 Dec 2026 08:47:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-37a1b06f-00d4-4c5c-9b3a-9469b38fe12e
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
Location: /v1/accounts/qa-c25eeabbc281
X-Served-Region: eu
Content-Length: 181

{"id":"acc_29374fa8-09f5-4d4c-a950-4772d8257fd1","handle":"qa-c25eeabbc281","displayName":"QA c25eeabbc281","region":"eu","role":"user","createdAt":"2026-12-26T08:47:58.677294272Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-08711779-d703-406b-81ad-7ceee21b68f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08711779-d703-406b-81ad-7ceee21b68f6
Content-Type: application/json

--- request body ---
{"handle":"qa-c25eeabbc281","password":"****"}

--- response: 200 in 30 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-08711779-d703-406b-81ad-7ceee21b68f6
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_29374fa8-09f5-4d4c-a950-4772d8257fd1"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b5866379-685a-48d9-a118-291264522ff7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-467fb602a4a74356aac62ac6a5704ab4
X-Correlation-Id: qa-b5866379-685a-48d9-a118-291264522ff7
Content-Type: application/json

--- request body ---
{"packId":"pack-9000"}

--- response: 422 in 59 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b5866379-685a-48d9-a118-291264522ff7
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-b5866379-685a-48d9-a118-291264522ff7","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-45d12e88-7eef-46c0-96d9-3d019af7c48a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45d12e88-7eef-46c0-96d9-3d019af7c48a
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-45d12e88-7eef-46c0-96d9-3d019af7c48a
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
correlation: qa-4c5db7bb-b8bf-4d4f-a878-dfba127fd48f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c5db7bb-b8bf-4d4f-a878-dfba127fd48f
Content-Type: application/json

--- request body ---
{"handle":"qa-c25eeabbc281","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4c5db7bb-b8bf-4d4f-a878-dfba127fd48f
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4c5db7bb-b8bf-4d4f-a878-dfba127fd48f"}
```
