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
| 1 | `POST /v1/accounts` | 201 | 8 | `qa-506c57a7-7de8-4191-86ae-41c2c6d4c117` |
| 2 | `POST /v1/auth/token` | 200 | 17 | `qa-4668272e-69ba-441b-966f-31652f366d0d` |
| 3 | `POST /v1/credits/purchases` | 422 | 17 | `qa-ca209d0d-badb-4c9c-b29c-bbd64cf06c5f` |
| 4 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-ce10aab8-2290-4cfa-8f5b-94d59b1c53c8` |
| 5 | `POST /v1/auth/token` | 401 | 5 | `qa-0bfc93e7-10c6-4797-8664-9da533dda97a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-506c57a7-7de8-4191-86ae-41c2c6d4c117

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-506c57a7-7de8-4191-86ae-41c2c6d4c117
Content-Type: application/json

--- request body ---
{"handle":"qa-52cf79bd252c","displayName":"QA 52cf79bd252c","password":"****","region":"eu"}

--- response: 201 in 8 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-506c57a7-7de8-4191-86ae-41c2c6d4c117
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Location: /v1/accounts/qa-52cf79bd252c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ff331f49-026b-49e0-a833-aaf49d8babfc","handle":"qa-52cf79bd252c","displayName":"QA 52cf79bd252c","region":"eu","role":"user","createdAt":"2027-01-01T09:55:07.986413162Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-4668272e-69ba-441b-966f-31652f366d0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4668272e-69ba-441b-966f-31652f366d0d
Content-Type: application/json

--- request body ---
{"handle":"qa-52cf79bd252c","password":"****"}

--- response: 200 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-4668272e-69ba-441b-966f-31652f366d0d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ff331f49-026b-49e0-a833-aaf49d8babfc"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ca209d0d-badb-4c9c-b29c-bbd64cf06c5f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-baf136ded95b48f58da3d47cd529f0fa
X-Correlation-Id: qa-ca209d0d-badb-4c9c-b29c-bbd64cf06c5f
Content-Type: application/json

--- request body ---
{"packId":"pack-9000"}

--- response: 422 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ca209d0d-badb-4c9c-b29c-bbd64cf06c5f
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-ca209d0d-badb-4c9c-b29c-bbd64cf06c5f","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ce10aab8-2290-4cfa-8f5b-94d59b1c53c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce10aab8-2290-4cfa-8f5b-94d59b1c53c8
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ce10aab8-2290-4cfa-8f5b-94d59b1c53c8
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
correlation: qa-0bfc93e7-10c6-4797-8664-9da533dda97a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bfc93e7-10c6-4797-8664-9da533dda97a
Content-Type: application/json

--- request body ---
{"handle":"qa-52cf79bd252c","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0bfc93e7-10c6-4797-8664-9da533dda97a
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0bfc93e7-10c6-4797-8664-9da533dda97a"}
```
