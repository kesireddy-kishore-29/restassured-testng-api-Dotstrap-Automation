# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[17]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 14 | `qa-885ecaed-d0b1-4069-881e-8d69f7237abd` |
| 2 | `POST /v1/accounts` | 201 | 13 | `qa-55b5eae8-db5a-47d4-9310-060f3f86d558` |
| 3 | `POST /v1/auth/token` | 200 | 6 | `qa-625fb1da-e0fa-48db-893a-b69817d44b37` |
| 4 | `POST /v1/conversations` | 201 | 6 | `qa-afbc0f12-d652-412e-b9b7-eef54cab183e` |
| 5 | `POST /v1/credits/purchases` | 422 | 3 | `qa-7fd99226-fc73-4099-b2ea-5dd354dd81a9` |
| 6 | `POST /v1/auth/token` | 200 | 6 | `qa-7872bb8f-4c5b-45fd-ab71-b3e03f6357e9` |
| 7 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-acbd9744-2530-4ab4-bf7f-c1efc0b85923` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-5b34a2ed-3d16-4fad-b840-9d511bcd4f4d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-c59821e9-abd7-48a8-a73d-f494b4db8cc9` |
| 10 | `POST /v1/auth/token` | 401 | 3 | `qa-7bd5c53a-f4f7-440f-b964-7c4d7b2098af` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-885ecaed-d0b1-4069-881e-8d69f7237abd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-885ecaed-d0b1-4069-881e-8d69f7237abd
Content-Type: application/json

--- request body ---
{"handle":"qa-c9f9faffff86","displayName":"QA c9f9faffff86","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-885ecaed-d0b1-4069-881e-8d69f7237abd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 313
RateLimit-Reset: 8
Location: /v1/accounts/qa-c9f9faffff86
X-Served-Region: eu
Content-Length: 181

{"id":"acc_deb3d2eb-d810-466c-8049-021834b7ea2c","handle":"qa-c9f9faffff86","displayName":"QA c9f9faffff86","region":"eu","role":"user","createdAt":"2026-12-14T17:40:25.074565836Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-55b5eae8-db5a-47d4-9310-060f3f86d558

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55b5eae8-db5a-47d4-9310-060f3f86d558
Content-Type: application/json

--- request body ---
{"handle":"qa-2f27e0a1fe37","displayName":"QA 2f27e0a1fe37","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-55b5eae8-db5a-47d4-9310-060f3f86d558
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 308
RateLimit-Reset: 8
Location: /v1/accounts/qa-2f27e0a1fe37
X-Served-Region: eu
Content-Length: 181

{"id":"acc_29c2eb63-1c5e-4ca5-a726-6d2bfe9159c2","handle":"qa-2f27e0a1fe37","displayName":"QA 2f27e0a1fe37","region":"eu","role":"user","createdAt":"2026-12-14T17:40:25.106478612Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-625fb1da-e0fa-48db-893a-b69817d44b37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-625fb1da-e0fa-48db-893a-b69817d44b37
Content-Type: application/json

--- request body ---
{"handle":"qa-c9f9faffff86","password":"****"}

--- response: 200 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-625fb1da-e0fa-48db-893a-b69817d44b37
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 305
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_deb3d2eb-d810-466c-8049-021834b7ea2c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-afbc0f12-d652-412e-b9b7-eef54cab183e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afbc0f12-d652-412e-b9b7-eef54cab183e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2f27e0a1fe37","subject":"Error contract","message":"Hi"}

--- response: 201 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-afbc0f12-d652-412e-b9b7-eef54cab183e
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
Location: /v1/conversations/cnv_06691967-16f4-44cc-b401-e17f73c542a5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_06691967-16f4-44cc-b401-e17f73c542a5","subject":"Error contract","status":"open","region":"eu","participants":["qa-c9f9faffff86","qa-2f27e0a1fe37"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:25.142961941Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-7fd99226-fc73-4099-b2ea-5dd354dd81a9

--- request headers ---
Accept: application/json
Idempotency-Key: qa-7ff446e88615448d98a49a8b92ebf4fe
X-Correlation-Id: qa-7fd99226-fc73-4099-b2ea-5dd354dd81a9
Content-Type: application/json

--- request body ---
{"packId":"pack-0"}

--- response: 422 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7fd99226-fc73-4099-b2ea-5dd354dd81a9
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-7fd99226-fc73-4099-b2ea-5dd354dd81a9","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7872bb8f-4c5b-45fd-ab71-b3e03f6357e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7872bb8f-4c5b-45fd-ab71-b3e03f6357e9
Content-Type: application/json

--- request body ---
{"handle":"qa-2f27e0a1fe37","password":"****"}

--- response: 200 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-7872bb8f-4c5b-45fd-ab71-b3e03f6357e9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 298
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_29c2eb63-1c5e-4ca5-a726-6d2bfe9159c2"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-acbd9744-2530-4ab4-bf7f-c1efc0b85923

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acbd9744-2530-4ab4-bf7f-c1efc0b85923
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-acbd9744-2530-4ab4-bf7f-c1efc0b85923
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
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-5b34a2ed-3d16-4fad-b840-9d511bcd4f4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b34a2ed-3d16-4fad-b840-9d511bcd4f4d
Content-Type: application/json

--- request body ---
{"handle":"qa-2f27e0a1fe37","password":"****"}

--- response: 401 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5b34a2ed-3d16-4fad-b840-9d511bcd4f4d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 295
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5b34a2ed-3d16-4fad-b840-9d511bcd4f4d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c59821e9-abd7-48a8-a73d-f494b4db8cc9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c59821e9-abd7-48a8-a73d-f494b4db8cc9
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c59821e9-abd7-48a8-a73d-f494b4db8cc9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-7bd5c53a-f4f7-440f-b964-7c4d7b2098af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7bd5c53a-f4f7-440f-b964-7c4d7b2098af
Content-Type: application/json

--- request body ---
{"handle":"qa-c9f9faffff86","password":"****"}

--- response: 401 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7bd5c53a-f4f7-440f-b964-7c4d7b2098af
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 293
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7bd5c53a-f4f7-440f-b964-7c4d7b2098af"}
```
