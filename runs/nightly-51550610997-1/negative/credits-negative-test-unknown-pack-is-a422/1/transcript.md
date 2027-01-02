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
| 1 | `POST /v1/accounts` | 201 | 358 | `qa-1e736a41-a16d-4bf1-b5e1-fd545e154da0` |
| 2 | `POST /v1/auth/token` | 200 | 47 | `qa-0748a05b-b13e-484f-81ba-a9b28f561f63` |
| 3 | `POST /v1/credits/purchases` | 422 | 68 | `qa-000ad042-535d-4574-a32e-5ee81d393129` |
| 4 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-45f9fb45-905c-491b-a8e1-fd9e54a86f19` |
| 5 | `POST /v1/auth/token` | 401 | 11 | `qa-648bfd10-e882-4918-8a4f-0e4364d82372` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1e736a41-a16d-4bf1-b5e1-fd545e154da0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e736a41-a16d-4bf1-b5e1-fd545e154da0
Content-Type: application/json

--- request body ---
{"handle":"qa-b24a922fc17b","displayName":"QA b24a922fc17b","password":"****","region":"eu"}

--- response: 201 in 358 ms ---
Date: Thu, 24 Dec 2026 08:59:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e736a41-a16d-4bf1-b5e1-fd545e154da0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-b24a922fc17b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2e51afad-d36e-4200-bf68-337c8f7b05e7","handle":"qa-b24a922fc17b","displayName":"QA b24a922fc17b","region":"eu","role":"user","createdAt":"2026-12-24T08:59:12.127107241Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-0748a05b-b13e-484f-81ba-a9b28f561f63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0748a05b-b13e-484f-81ba-a9b28f561f63
Content-Type: application/json

--- request body ---
{"handle":"qa-b24a922fc17b","password":"****"}

--- response: 200 in 47 ms ---
Date: Thu, 24 Dec 2026 08:59:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-0748a05b-b13e-484f-81ba-a9b28f561f63
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2e51afad-d36e-4200-bf68-337c8f7b05e7"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-000ad042-535d-4574-a32e-5ee81d393129

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e829bed3f5a04a95bc0821a96ad5c11d
X-Correlation-Id: qa-000ad042-535d-4574-a32e-5ee81d393129
Content-Type: application/json

--- request body ---
{"packId":"pack-9000"}

--- response: 422 in 68 ms ---
Date: Thu, 24 Dec 2026 08:59:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-000ad042-535d-4574-a32e-5ee81d393129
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-000ad042-535d-4574-a32e-5ee81d393129","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-45f9fb45-905c-491b-a8e1-fd9e54a86f19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45f9fb45-905c-491b-a8e1-fd9e54a86f19
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-45f9fb45-905c-491b-a8e1-fd9e54a86f19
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
correlation: qa-648bfd10-e882-4918-8a4f-0e4364d82372

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-648bfd10-e882-4918-8a4f-0e4364d82372
Content-Type: application/json

--- request body ---
{"handle":"qa-b24a922fc17b","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-648bfd10-e882-4918-8a4f-0e4364d82372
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-648bfd10-e882-4918-8a4f-0e4364d82372"}
```
