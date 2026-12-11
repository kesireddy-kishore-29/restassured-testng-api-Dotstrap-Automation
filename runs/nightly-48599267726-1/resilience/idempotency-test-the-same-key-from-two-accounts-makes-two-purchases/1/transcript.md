# Transcript: Keys are scoped per account

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.IdempotencyTest#theSameKeyFromTwoAccountsMakesTwoPurchases` |
| Features | FEAT-IDEMP-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 472 | `qa-9324a99b-5071-4c13-a90b-cf195f7a2cc9` |
| 2 | `POST /v1/accounts` | 201 | 55 | `qa-0bf84914-0af4-4278-bcec-fd47fb0a967b` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-95d3bcd7-cca3-423d-baa4-8ac86e09e0e6` |
| 4 | `POST /v1/credits/purchases` | 201 | 97 | `qa-418d96e3-63a0-4c4f-8e23-015ef7b04d62` |
| 5 | `POST /v1/auth/token` | 200 | 43 | `qa-9aa59093-7f56-4d1e-a503-5d8daf5e5678` |
| 6 | `POST /v1/credits/purchases` | 201 | 14 | `qa-3ffc4230-b9e9-4977-bf00-46e8f271910d` |
| 7 | `DELETE /v1/accounts/me` | 204 | 44 | `qa-4192bfa0-1bef-447d-8275-b546cf3f4a83` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-24b260d2-43e0-4eb4-a803-f0409bacf49e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-428a0030-1ebe-4afe-a614-4145384fa15d` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-f035989e-9312-4505-977a-2af304276745` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9324a99b-5071-4c13-a90b-cf195f7a2cc9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9324a99b-5071-4c13-a90b-cf195f7a2cc9
Content-Type: application/json

--- request body ---
{"handle":"qa-166cf248f779","displayName":"QA 166cf248f779","password":"****","region":"eu"}

--- response: 201 in 472 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-9324a99b-5071-4c13-a90b-cf195f7a2cc9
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
Location: /v1/accounts/qa-166cf248f779
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9ed42fb7-254e-40d8-94a4-8b09260fc64b","handle":"qa-166cf248f779","displayName":"QA 166cf248f779","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.463489170Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0bf84914-0af4-4278-bcec-fd47fb0a967b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bf84914-0af4-4278-bcec-fd47fb0a967b
Content-Type: application/json

--- request body ---
{"handle":"qa-3c6f6d136169","displayName":"QA 3c6f6d136169","password":"****","region":"us"}

--- response: 201 in 55 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-0bf84914-0af4-4278-bcec-fd47fb0a967b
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
Location: /v1/accounts/qa-3c6f6d136169
X-Served-Region: us
Content-Length: 181

{"id":"acc_0a9c7a3c-1e85-40e0-8a80-454dab458763","handle":"qa-3c6f6d136169","displayName":"QA 3c6f6d136169","region":"us","role":"user","createdAt":"2026-12-10T16:58:22.921488743Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-95d3bcd7-cca3-423d-baa4-8ac86e09e0e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95d3bcd7-cca3-423d-baa4-8ac86e09e0e6
Content-Type: application/json

--- request body ---
{"handle":"qa-166cf248f779","password":"****"}

--- response: 200 in 25 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-95d3bcd7-cca3-423d-baa4-8ac86e09e0e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9ed42fb7-254e-40d8-94a4-8b09260fc64b"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-418d96e3-63a0-4c4f-8e23-015ef7b04d62

--- request headers ---
Accept: application/json
Idempotency-Key: qa-8d815b2b02c44e6786d42345d6d6c419
X-Correlation-Id: qa-418d96e3-63a0-4c4f-8e23-015ef7b04d62
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 97 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-418d96e3-63a0-4c4f-8e23-015ef7b04d62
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
Location: /v1/credits/purchases/pur_561a539c-f492-4c79-a121-d39f008ccb7f
Content-Length: 144

{"id":"pur_561a539c-f492-4c79-a121-d39f008ccb7f","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-10T16:58:23.101927804Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-9aa59093-7f56-4d1e-a503-5d8daf5e5678

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9aa59093-7f56-4d1e-a503-5d8daf5e5678
Content-Type: application/json

--- request body ---
{"handle":"qa-3c6f6d136169","password":"****"}

--- response: 200 in 43 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-9aa59093-7f56-4d1e-a503-5d8daf5e5678
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0a9c7a3c-1e85-40e0-8a80-454dab458763"}
```

## 6. POST /v1/credits/purchases

```text
#6 POST http://localhost:7070/v1/credits/purchases
correlation: qa-3ffc4230-b9e9-4977-bf00-46e8f271910d

--- request headers ---
Accept: application/json
Idempotency-Key: qa-8d815b2b02c44e6786d42345d6d6c419
X-Correlation-Id: qa-3ffc4230-b9e9-4977-bf00-46e8f271910d
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 14 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ffc4230-b9e9-4977-bf00-46e8f271910d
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
X-Served-Region: us
Location: /v1/credits/purchases/pur_d5749d0d-1438-431e-b5be-528c11e3bf11
Content-Length: 144

{"id":"pur_d5749d0d-1438-431e-b5be-528c11e3bf11","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-10T16:58:23.222577943Z"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4192bfa0-1bef-447d-8275-b546cf3f4a83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4192bfa0-1bef-447d-8275-b546cf3f4a83
Content-Type: application/json

--- response: 204 in 44 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4192bfa0-1bef-447d-8275-b546cf3f4a83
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
X-Served-Region: us
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-24b260d2-43e0-4eb4-a803-f0409bacf49e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24b260d2-43e0-4eb4-a803-f0409bacf49e
Content-Type: application/json

--- request body ---
{"handle":"qa-3c6f6d136169","password":"****"}

--- response: 401 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-24b260d2-43e0-4eb4-a803-f0409bacf49e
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-24b260d2-43e0-4eb4-a803-f0409bacf49e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-428a0030-1ebe-4afe-a614-4145384fa15d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-428a0030-1ebe-4afe-a614-4145384fa15d
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-428a0030-1ebe-4afe-a614-4145384fa15d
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-f035989e-9312-4505-977a-2af304276745

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f035989e-9312-4505-977a-2af304276745
Content-Type: application/json

--- request body ---
{"handle":"qa-166cf248f779","password":"****"}

--- response: 401 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f035989e-9312-4505-977a-2af304276745
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f035989e-9312-4505-977a-2af304276745"}
```
