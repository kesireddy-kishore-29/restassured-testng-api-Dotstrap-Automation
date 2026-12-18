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
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-005b1021-531f-4201-95d5-6529e8953ad1` |
| 2 | `POST /v1/auth/token` | 200 | 17 | `qa-85ffa18c-171a-48e3-9b90-8763ec13cee3` |
| 3 | `POST /v1/credits/purchases` | 422 | 17 | `qa-6d80401d-f984-4edd-9b90-13d93e52c9c4` |
| 4 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-98d54c06-0fb3-416e-ba47-daa7a1d0d64b` |
| 5 | `POST /v1/auth/token` | 401 | 15 | `qa-25a6080b-a39f-4ba9-b3bb-9e6a556db49d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-005b1021-531f-4201-95d5-6529e8953ad1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-005b1021-531f-4201-95d5-6529e8953ad1
Content-Type: application/json

--- request body ---
{"handle":"qa-c412aa74526e","displayName":"QA c412aa74526e","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-005b1021-531f-4201-95d5-6529e8953ad1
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
Location: /v1/accounts/qa-c412aa74526e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_643dfa44-7172-4ea3-853a-b9286402b2df","handle":"qa-c412aa74526e","displayName":"QA c412aa74526e","region":"eu","role":"user","createdAt":"2026-12-15T21:50:26.899448893Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-85ffa18c-171a-48e3-9b90-8763ec13cee3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85ffa18c-171a-48e3-9b90-8763ec13cee3
Content-Type: application/json

--- request body ---
{"handle":"qa-c412aa74526e","password":"****"}

--- response: 200 in 17 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-85ffa18c-171a-48e3-9b90-8763ec13cee3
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_643dfa44-7172-4ea3-853a-b9286402b2df"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6d80401d-f984-4edd-9b90-13d93e52c9c4

--- request headers ---
Accept: application/json
Idempotency-Key: qa-6048a71a31544ed493e075736cfb7f4d
X-Correlation-Id: qa-6d80401d-f984-4edd-9b90-13d93e52c9c4
Content-Type: application/json

--- request body ---
{"packId":"pack-9000"}

--- response: 422 in 17 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6d80401d-f984-4edd-9b90-13d93e52c9c4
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-6d80401d-f984-4edd-9b90-13d93e52c9c4","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-98d54c06-0fb3-416e-ba47-daa7a1d0d64b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98d54c06-0fb3-416e-ba47-daa7a1d0d64b
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Tue, 15 Dec 2026 21:50:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-98d54c06-0fb3-416e-ba47-daa7a1d0d64b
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
correlation: qa-25a6080b-a39f-4ba9-b3bb-9e6a556db49d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25a6080b-a39f-4ba9-b3bb-9e6a556db49d
Content-Type: application/json

--- request body ---
{"handle":"qa-c412aa74526e","password":"****"}

--- response: 401 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-25a6080b-a39f-4ba9-b3bb-9e6a556db49d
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-25a6080b-a39f-4ba9-b3bb-9e6a556db49d"}
```
