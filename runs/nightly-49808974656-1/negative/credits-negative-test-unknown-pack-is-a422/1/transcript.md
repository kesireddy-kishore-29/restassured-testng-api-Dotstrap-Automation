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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-7cfdf9e5-a040-49e6-8c2b-3c52a21f3f71` |
| 2 | `POST /v1/auth/token` | 200 | 15 | `qa-47022702-f73f-424b-8a96-0c1ae530ce95` |
| 3 | `POST /v1/credits/purchases` | 422 | 13 | `qa-672d60d1-1abf-4241-ab72-780a5ba6a1b2` |
| 4 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-98fd9ec9-7ef7-4c34-96b4-22f7a193595f` |
| 5 | `POST /v1/auth/token` | 401 | 13 | `qa-aaa073d4-c7ee-4d77-bca7-a36768c83614` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7cfdf9e5-a040-49e6-8c2b-3c52a21f3f71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7cfdf9e5-a040-49e6-8c2b-3c52a21f3f71
Content-Type: application/json

--- request body ---
{"handle":"qa-c7518c79cea1","displayName":"QA c7518c79cea1","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Wed, 16 Dec 2026 13:34:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-7cfdf9e5-a040-49e6-8c2b-3c52a21f3f71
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
Location: /v1/accounts/qa-c7518c79cea1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_134af2c6-6b42-4103-927c-11b22ab424e9","handle":"qa-c7518c79cea1","displayName":"QA c7518c79cea1","region":"eu","role":"user","createdAt":"2026-12-16T13:34:38.032768076Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-47022702-f73f-424b-8a96-0c1ae530ce95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47022702-f73f-424b-8a96-0c1ae530ce95
Content-Type: application/json

--- request body ---
{"handle":"qa-c7518c79cea1","password":"****"}

--- response: 200 in 15 ms ---
Date: Wed, 16 Dec 2026 13:34:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-47022702-f73f-424b-8a96-0c1ae530ce95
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_134af2c6-6b42-4103-927c-11b22ab424e9"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-672d60d1-1abf-4241-ab72-780a5ba6a1b2

--- request headers ---
Accept: application/json
Idempotency-Key: qa-43e97019d7ce402f908dbf9f68008d98
X-Correlation-Id: qa-672d60d1-1abf-4241-ab72-780a5ba6a1b2
Content-Type: application/json

--- request body ---
{"packId":"pack-9000"}

--- response: 422 in 13 ms ---
Date: Wed, 16 Dec 2026 13:34:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-672d60d1-1abf-4241-ab72-780a5ba6a1b2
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-672d60d1-1abf-4241-ab72-780a5ba6a1b2","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-98fd9ec9-7ef7-4c34-96b4-22f7a193595f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98fd9ec9-7ef7-4c34-96b4-22f7a193595f
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Wed, 16 Dec 2026 13:34:38 GMT
Content-Type: text/plain
X-Correlation-Id: qa-98fd9ec9-7ef7-4c34-96b4-22f7a193595f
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
correlation: qa-aaa073d4-c7ee-4d77-bca7-a36768c83614

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aaa073d4-c7ee-4d77-bca7-a36768c83614
Content-Type: application/json

--- request body ---
{"handle":"qa-c7518c79cea1","password":"****"}

--- response: 401 in 13 ms ---
Date: Wed, 16 Dec 2026 13:34:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aaa073d4-c7ee-4d77-bca7-a36768c83614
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-aaa073d4-c7ee-4d77-bca7-a36768c83614"}
```
