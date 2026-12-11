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
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-e6da95b0-d8ae-4fb2-b6d0-a40aa0525e49` |
| 2 | `POST /v1/auth/token` | 200 | 22 | `qa-289ba478-a700-448c-bab3-f3cae7e23809` |
| 3 | `POST /v1/credits/purchases` | 422 | 16 | `qa-c0a140b2-084d-42f5-bcba-d2a6d9ac7069` |
| 4 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-ecb5c751-5180-449b-af45-ce18504c38de` |
| 5 | `POST /v1/auth/token` | 401 | 12 | `qa-bde2d4ee-b157-40ae-835d-df902b0a0f03` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e6da95b0-d8ae-4fb2-b6d0-a40aa0525e49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6da95b0-d8ae-4fb2-b6d0-a40aa0525e49
Content-Type: application/json

--- request body ---
{"handle":"qa-23d69583776f","displayName":"QA 23d69583776f","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6da95b0-d8ae-4fb2-b6d0-a40aa0525e49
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
Location: /v1/accounts/qa-23d69583776f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_22a6c8d3-15c2-486e-a491-70cbbf0539df","handle":"qa-23d69583776f","displayName":"QA 23d69583776f","region":"eu","role":"user","createdAt":"2026-12-04T03:19:52.035580582Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-289ba478-a700-448c-bab3-f3cae7e23809

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-289ba478-a700-448c-bab3-f3cae7e23809
Content-Type: application/json

--- request body ---
{"handle":"qa-23d69583776f","password":"****"}

--- response: 200 in 22 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-289ba478-a700-448c-bab3-f3cae7e23809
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_22a6c8d3-15c2-486e-a491-70cbbf0539df"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c0a140b2-084d-42f5-bcba-d2a6d9ac7069

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ff7d338ffde640dab625ce083f632500
X-Correlation-Id: qa-c0a140b2-084d-42f5-bcba-d2a6d9ac7069
Content-Type: application/json

--- request body ---
{"packId":"pack-9000"}

--- response: 422 in 16 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c0a140b2-084d-42f5-bcba-d2a6d9ac7069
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-c0a140b2-084d-42f5-bcba-d2a6d9ac7069","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ecb5c751-5180-449b-af45-ce18504c38de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecb5c751-5180-449b-af45-ce18504c38de
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ecb5c751-5180-449b-af45-ce18504c38de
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
correlation: qa-bde2d4ee-b157-40ae-835d-df902b0a0f03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bde2d4ee-b157-40ae-835d-df902b0a0f03
Content-Type: application/json

--- request body ---
{"handle":"qa-23d69583776f","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bde2d4ee-b157-40ae-835d-df902b0a0f03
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bde2d4ee-b157-40ae-835d-df902b0a0f03"}
```
