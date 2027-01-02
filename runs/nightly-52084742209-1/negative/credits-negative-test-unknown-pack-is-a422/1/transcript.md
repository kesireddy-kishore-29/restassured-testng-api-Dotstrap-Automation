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
| 1 | `POST /v1/accounts` | 201 | 465 | `qa-1ad02a53-b594-4573-9a1c-59ecc712bbea` |
| 2 | `POST /v1/auth/token` | 200 | 34 | `qa-245e4ebf-1a49-4a57-841c-494039350ccb` |
| 3 | `POST /v1/credits/purchases` | 422 | 88 | `qa-2dc4dcc2-c02b-4428-9a07-39dce696928b` |
| 4 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-30fab893-d5b8-47b2-b9a7-f15adea28857` |
| 5 | `POST /v1/auth/token` | 401 | 13 | `qa-67f6acc2-9211-49fe-b14a-29a639fa9954` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1ad02a53-b594-4573-9a1c-59ecc712bbea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ad02a53-b594-4573-9a1c-59ecc712bbea
Content-Type: application/json

--- request body ---
{"handle":"qa-26fc1af018a7","displayName":"QA 26fc1af018a7","password":"****","region":"eu"}

--- response: 201 in 465 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ad02a53-b594-4573-9a1c-59ecc712bbea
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
Location: /v1/accounts/qa-26fc1af018a7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_caa6e03d-981b-4f25-8dbe-ad459efd189d","handle":"qa-26fc1af018a7","displayName":"QA 26fc1af018a7","region":"eu","role":"user","createdAt":"2026-12-27T08:59:09.198799257Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-245e4ebf-1a49-4a57-841c-494039350ccb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-245e4ebf-1a49-4a57-841c-494039350ccb
Content-Type: application/json

--- request body ---
{"handle":"qa-26fc1af018a7","password":"****"}

--- response: 200 in 34 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-245e4ebf-1a49-4a57-841c-494039350ccb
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_caa6e03d-981b-4f25-8dbe-ad459efd189d"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-2dc4dcc2-c02b-4428-9a07-39dce696928b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-3d711084eb8d4d16aa48f31aaaf666f1
X-Correlation-Id: qa-2dc4dcc2-c02b-4428-9a07-39dce696928b
Content-Type: application/json

--- request body ---
{"packId":"pack-9000"}

--- response: 422 in 88 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2dc4dcc2-c02b-4428-9a07-39dce696928b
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-2dc4dcc2-c02b-4428-9a07-39dce696928b","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-30fab893-d5b8-47b2-b9a7-f15adea28857

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30fab893-d5b8-47b2-b9a7-f15adea28857
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-30fab893-d5b8-47b2-b9a7-f15adea28857
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-67f6acc2-9211-49fe-b14a-29a639fa9954

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67f6acc2-9211-49fe-b14a-29a639fa9954
Content-Type: application/json

--- request body ---
{"handle":"qa-26fc1af018a7","password":"****"}

--- response: 401 in 13 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-67f6acc2-9211-49fe-b14a-29a639fa9954
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-67f6acc2-9211-49fe-b14a-29a639fa9954"}
```
