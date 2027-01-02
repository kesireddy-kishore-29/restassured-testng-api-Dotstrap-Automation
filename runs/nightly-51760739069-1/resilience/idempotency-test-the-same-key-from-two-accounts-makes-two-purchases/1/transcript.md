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
| 1 | `POST /v1/accounts` | 201 | 10 | `qa-bd9fd0c0-28d5-4f92-b9b8-b2034548d554` |
| 2 | `POST /v1/accounts` | 201 | 12 | `qa-6d334c68-28a7-464f-8d51-d4f4e8a56f97` |
| 3 | `POST /v1/auth/token` | 200 | 7 | `qa-ab344cf8-5abf-4756-8464-de4ff1ca9368` |
| 4 | `POST /v1/credits/purchases` | 201 | 4 | `qa-493cafda-6587-4484-ac51-1e054032593f` |
| 5 | `POST /v1/auth/token` | 200 | 8 | `qa-4698bf7d-deac-49c4-98f2-28ba33e601a0` |
| 6 | `POST /v1/credits/purchases` | 201 | 4 | `qa-25d77079-1ae4-48c1-8116-4b8418608c43` |
| 7 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-f23217e0-aaa8-4e96-8d18-8452d85e84f4` |
| 8 | `POST /v1/auth/token` | 401 | 6 | `qa-fc84150c-24be-4f72-b4ad-e7c9f87b4006` |
| 9 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-ed7da4e7-cd4f-4214-93e8-86673c0948bf` |
| 10 | `POST /v1/auth/token` | 401 | 5 | `qa-89b70aca-ed43-4ece-aec8-0cd7fde14725` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bd9fd0c0-28d5-4f92-b9b8-b2034548d554

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd9fd0c0-28d5-4f92-b9b8-b2034548d554
Content-Type: application/json

--- request body ---
{"handle":"qa-4cc63624d3d2","displayName":"QA 4cc63624d3d2","password":"****","region":"eu"}

--- response: 201 in 10 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd9fd0c0-28d5-4f92-b9b8-b2034548d554
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Location: /v1/accounts/qa-4cc63624d3d2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fa7285a4-22c1-41fc-a1e6-b13a451891f6","handle":"qa-4cc63624d3d2","displayName":"QA 4cc63624d3d2","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.633085620Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6d334c68-28a7-464f-8d51-d4f4e8a56f97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d334c68-28a7-464f-8d51-d4f4e8a56f97
Content-Type: application/json

--- request body ---
{"handle":"qa-32deca1a2b44","displayName":"QA 32deca1a2b44","password":"****","region":"us"}

--- response: 201 in 12 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d334c68-28a7-464f-8d51-d4f4e8a56f97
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
Location: /v1/accounts/qa-32deca1a2b44
X-Served-Region: us
Content-Length: 181

{"id":"acc_6c59396b-1504-4f4c-9c0b-9738bd0a8997","handle":"qa-32deca1a2b44","displayName":"QA 32deca1a2b44","region":"us","role":"user","createdAt":"2026-12-25T09:11:14.649417505Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ab344cf8-5abf-4756-8464-de4ff1ca9368

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab344cf8-5abf-4756-8464-de4ff1ca9368
Content-Type: application/json

--- request body ---
{"handle":"qa-4cc63624d3d2","password":"****"}

--- response: 200 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab344cf8-5abf-4756-8464-de4ff1ca9368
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fa7285a4-22c1-41fc-a1e6-b13a451891f6"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-493cafda-6587-4484-ac51-1e054032593f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-591bf2e56e0340bfb6e41ce0f4623a45
X-Correlation-Id: qa-493cafda-6587-4484-ac51-1e054032593f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-493cafda-6587-4484-ac51-1e054032593f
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
Location: /v1/credits/purchases/pur_fe13b46e-a287-4f0d-8220-64270a55f995
Content-Length: 144

{"id":"pur_fe13b46e-a287-4f0d-8220-64270a55f995","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-25T09:11:14.672146581Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-4698bf7d-deac-49c4-98f2-28ba33e601a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4698bf7d-deac-49c4-98f2-28ba33e601a0
Content-Type: application/json

--- request body ---
{"handle":"qa-32deca1a2b44","password":"****"}

--- response: 200 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-4698bf7d-deac-49c4-98f2-28ba33e601a0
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6c59396b-1504-4f4c-9c0b-9738bd0a8997"}
```

## 6. POST /v1/credits/purchases

```text
#6 POST http://localhost:7070/v1/credits/purchases
correlation: qa-25d77079-1ae4-48c1-8116-4b8418608c43

--- request headers ---
Accept: application/json
Idempotency-Key: qa-591bf2e56e0340bfb6e41ce0f4623a45
X-Correlation-Id: qa-25d77079-1ae4-48c1-8116-4b8418608c43
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-25d77079-1ae4-48c1-8116-4b8418608c43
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
Location: /v1/credits/purchases/pur_4ebe1a6d-9146-4e2a-a2ae-97c23ce867fc
Content-Length: 144

{"id":"pur_4ebe1a6d-9146-4e2a-a2ae-97c23ce867fc","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-25T09:11:14.693260083Z"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f23217e0-aaa8-4e96-8d18-8452d85e84f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f23217e0-aaa8-4e96-8d18-8452d85e84f4
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f23217e0-aaa8-4e96-8d18-8452d85e84f4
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
correlation: qa-fc84150c-24be-4f72-b4ad-e7c9f87b4006

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc84150c-24be-4f72-b4ad-e7c9f87b4006
Content-Type: application/json

--- request body ---
{"handle":"qa-32deca1a2b44","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fc84150c-24be-4f72-b4ad-e7c9f87b4006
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fc84150c-24be-4f72-b4ad-e7c9f87b4006"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ed7da4e7-cd4f-4214-93e8-86673c0948bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed7da4e7-cd4f-4214-93e8-86673c0948bf
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ed7da4e7-cd4f-4214-93e8-86673c0948bf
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
correlation: qa-89b70aca-ed43-4ece-aec8-0cd7fde14725

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89b70aca-ed43-4ece-aec8-0cd7fde14725
Content-Type: application/json

--- request body ---
{"handle":"qa-4cc63624d3d2","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-89b70aca-ed43-4ece-aec8-0cd7fde14725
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-89b70aca-ed43-4ece-aec8-0cd7fde14725"}
```
