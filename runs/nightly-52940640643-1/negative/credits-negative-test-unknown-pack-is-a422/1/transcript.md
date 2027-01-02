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
| 1 | `POST /v1/accounts` | 201 | 393 | `qa-3fe12a9b-8b9f-41fe-93a2-bf44405c113d` |
| 2 | `POST /v1/auth/token` | 200 | 51 | `qa-719c30e5-07b3-46d5-8cba-2a13bc42ba58` |
| 3 | `POST /v1/credits/purchases` | 422 | 39 | `qa-9d4742ec-ea0e-47f6-877b-b947e9e63f1a` |
| 4 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-5974bb9f-8ac3-49f5-88e9-545c1db91a49` |
| 5 | `POST /v1/auth/token` | 401 | 10 | `qa-4e03d0c8-000e-4640-a915-eb088ff605e6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3fe12a9b-8b9f-41fe-93a2-bf44405c113d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3fe12a9b-8b9f-41fe-93a2-bf44405c113d
Content-Type: application/json

--- request body ---
{"handle":"qa-e1179e68a134","displayName":"QA e1179e68a134","password":"****","region":"eu"}

--- response: 201 in 393 ms ---
Date: Thu, 31 Dec 2026 09:35:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-3fe12a9b-8b9f-41fe-93a2-bf44405c113d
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
Location: /v1/accounts/qa-e1179e68a134
X-Served-Region: eu
Content-Length: 181

{"id":"acc_14de40eb-edc6-4deb-b5b2-50e81aff8388","handle":"qa-e1179e68a134","displayName":"QA e1179e68a134","region":"eu","role":"user","createdAt":"2026-12-31T09:35:34.557646758Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-719c30e5-07b3-46d5-8cba-2a13bc42ba58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-719c30e5-07b3-46d5-8cba-2a13bc42ba58
Content-Type: application/json

--- request body ---
{"handle":"qa-e1179e68a134","password":"****"}

--- response: 200 in 51 ms ---
Date: Thu, 31 Dec 2026 09:35:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-719c30e5-07b3-46d5-8cba-2a13bc42ba58
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_14de40eb-edc6-4deb-b5b2-50e81aff8388"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9d4742ec-ea0e-47f6-877b-b947e9e63f1a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-5eec8be067534b3992e6725f4736b9c6
X-Correlation-Id: qa-9d4742ec-ea0e-47f6-877b-b947e9e63f1a
Content-Type: application/json

--- request body ---
{"packId":"pack-9000"}

--- response: 422 in 39 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9d4742ec-ea0e-47f6-877b-b947e9e63f1a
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-9d4742ec-ea0e-47f6-877b-b947e9e63f1a","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5974bb9f-8ac3-49f5-88e9-545c1db91a49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5974bb9f-8ac3-49f5-88e9-545c1db91a49
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5974bb9f-8ac3-49f5-88e9-545c1db91a49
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
correlation: qa-4e03d0c8-000e-4640-a915-eb088ff605e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e03d0c8-000e-4640-a915-eb088ff605e6
Content-Type: application/json

--- request body ---
{"handle":"qa-e1179e68a134","password":"****"}

--- response: 401 in 10 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4e03d0c8-000e-4640-a915-eb088ff605e6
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4e03d0c8-000e-4640-a915-eb088ff605e6"}
```
