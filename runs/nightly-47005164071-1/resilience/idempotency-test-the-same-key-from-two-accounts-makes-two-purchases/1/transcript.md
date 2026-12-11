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
| 1 | `POST /v1/accounts` | 201 | 324 | `qa-d88aa303-9e29-4829-ad39-86071d823869` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-5d55e797-defe-47e5-bbc7-d61a02c9cf70` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-e1e7885b-9433-4cb9-8674-f2e595ffae98` |
| 4 | `POST /v1/credits/purchases` | 201 | 37 | `qa-149a3c60-ee50-4366-96bf-fd79a2a257f3` |
| 5 | `POST /v1/auth/token` | 200 | 15 | `qa-202d87a4-b85d-4ae6-b456-1117d090ef4d` |
| 6 | `POST /v1/credits/purchases` | 201 | 16 | `qa-1c6708f2-8e17-4107-a3fd-503df3f6a03f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 43 | `qa-9fdd8cb9-f705-4de2-8d79-fe95f0fe7e19` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-a87960f5-8e09-45c7-9441-da62f2318a4d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-0f3b18ab-eeb1-455d-9a45-4dd495bb3016` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-af898655-1fa8-44e1-9772-5d68db750b82` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d88aa303-9e29-4829-ad39-86071d823869

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d88aa303-9e29-4829-ad39-86071d823869
Content-Type: application/json

--- request body ---
{"handle":"qa-efba2822467e","displayName":"QA efba2822467e","password":"****","region":"eu"}

--- response: 201 in 324 ms ---
Date: Thu, 03 Dec 2026 00:40:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-d88aa303-9e29-4829-ad39-86071d823869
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
Location: /v1/accounts/qa-efba2822467e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f0971ea6-cb5e-4af7-b75f-9cd6b960dcf3","handle":"qa-efba2822467e","displayName":"QA efba2822467e","region":"eu","role":"user","createdAt":"2026-12-03T00:40:46.946818716Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5d55e797-defe-47e5-bbc7-d61a02c9cf70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d55e797-defe-47e5-bbc7-d61a02c9cf70
Content-Type: application/json

--- request body ---
{"handle":"qa-3fc2d191fb0f","displayName":"QA 3fc2d191fb0f","password":"****","region":"us"}

--- response: 201 in 31 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d55e797-defe-47e5-bbc7-d61a02c9cf70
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
Location: /v1/accounts/qa-3fc2d191fb0f
X-Served-Region: us
Content-Length: 181

{"id":"acc_aeb9fa28-2a6a-4cb2-a204-9e054d44f24d","handle":"qa-3fc2d191fb0f","displayName":"QA 3fc2d191fb0f","region":"us","role":"user","createdAt":"2026-12-03T00:40:47.280017321Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e1e7885b-9433-4cb9-8674-f2e595ffae98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1e7885b-9433-4cb9-8674-f2e595ffae98
Content-Type: application/json

--- request body ---
{"handle":"qa-efba2822467e","password":"****"}

--- response: 200 in 27 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-e1e7885b-9433-4cb9-8674-f2e595ffae98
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f0971ea6-cb5e-4af7-b75f-9cd6b960dcf3"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-149a3c60-ee50-4366-96bf-fd79a2a257f3

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b14a6ad290064dfabc04d952e4134768
X-Correlation-Id: qa-149a3c60-ee50-4366-96bf-fd79a2a257f3
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 37 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-149a3c60-ee50-4366-96bf-fd79a2a257f3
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
Location: /v1/credits/purchases/pur_781af514-1c87-4332-ad56-fe8805280ee6
Content-Length: 144

{"id":"pur_781af514-1c87-4332-ad56-fe8805280ee6","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-03T00:40:47.361444825Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-202d87a4-b85d-4ae6-b456-1117d090ef4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-202d87a4-b85d-4ae6-b456-1117d090ef4d
Content-Type: application/json

--- request body ---
{"handle":"qa-3fc2d191fb0f","password":"****"}

--- response: 200 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-202d87a4-b85d-4ae6-b456-1117d090ef4d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_aeb9fa28-2a6a-4cb2-a204-9e054d44f24d"}
```

## 6. POST /v1/credits/purchases

```text
#6 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1c6708f2-8e17-4107-a3fd-503df3f6a03f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b14a6ad290064dfabc04d952e4134768
X-Correlation-Id: qa-1c6708f2-8e17-4107-a3fd-503df3f6a03f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 16 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c6708f2-8e17-4107-a3fd-503df3f6a03f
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
Location: /v1/credits/purchases/pur_ba5e5da3-3cd1-4d89-8cb4-a89255cba043
Content-Length: 144

{"id":"pur_ba5e5da3-3cd1-4d89-8cb4-a89255cba043","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-03T00:40:47.447837051Z"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9fdd8cb9-f705-4de2-8d79-fe95f0fe7e19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9fdd8cb9-f705-4de2-8d79-fe95f0fe7e19
Content-Type: application/json

--- response: 204 in 43 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9fdd8cb9-f705-4de2-8d79-fe95f0fe7e19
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
correlation: qa-a87960f5-8e09-45c7-9441-da62f2318a4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a87960f5-8e09-45c7-9441-da62f2318a4d
Content-Type: application/json

--- request body ---
{"handle":"qa-3fc2d191fb0f","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a87960f5-8e09-45c7-9441-da62f2318a4d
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a87960f5-8e09-45c7-9441-da62f2318a4d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0f3b18ab-eeb1-455d-9a45-4dd495bb3016

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f3b18ab-eeb1-455d-9a45-4dd495bb3016
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0f3b18ab-eeb1-455d-9a45-4dd495bb3016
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
correlation: qa-af898655-1fa8-44e1-9772-5d68db750b82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af898655-1fa8-44e1-9772-5d68db750b82
Content-Type: application/json

--- request body ---
{"handle":"qa-efba2822467e","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-af898655-1fa8-44e1-9772-5d68db750b82
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-af898655-1fa8-44e1-9772-5d68db750b82"}
```
