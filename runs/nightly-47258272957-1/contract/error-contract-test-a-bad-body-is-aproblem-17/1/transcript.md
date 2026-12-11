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
| 1 | `POST /v1/accounts` | 201 | 39 | `qa-31095f17-ab6d-48b4-8ef9-0239eec596bf` |
| 2 | `POST /v1/accounts` | 201 | 36 | `qa-e5aea6cf-b456-4821-a93f-7ab169c0ec3e` |
| 3 | `POST /v1/auth/token` | 200 | 19 | `qa-eb6d9d5f-5e0d-4116-8b60-e9097ea23bec` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-03786270-41a5-46fb-8bc9-541460f4d14a` |
| 5 | `POST /v1/credits/purchases` | 422 | 9 | `qa-b20d3b4b-6270-4098-bc2f-7a7b7eddb256` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-b3444e9d-340a-4ae0-8844-0cd45d156c4e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-38d74db1-d403-4df9-97b3-cce8807f5ba4` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-47a335ab-5b83-4282-8c1c-ee305af40bea` |
| 9 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-5abf8646-9b57-4984-80ff-24862b2b2a9b` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-84df10ad-b527-4c14-bce2-7f25816e8493` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-31095f17-ab6d-48b4-8ef9-0239eec596bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31095f17-ab6d-48b4-8ef9-0239eec596bf
Content-Type: application/json

--- request body ---
{"handle":"qa-87b15de1658d","displayName":"QA 87b15de1658d","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-31095f17-ab6d-48b4-8ef9-0239eec596bf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 313
RateLimit-Reset: 5
Location: /v1/accounts/qa-87b15de1658d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e3895125-311e-4024-a2c5-2a2374991978","handle":"qa-87b15de1658d","displayName":"QA 87b15de1658d","region":"eu","role":"user","createdAt":"2026-12-04T03:19:56.436404716Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e5aea6cf-b456-4821-a93f-7ab169c0ec3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5aea6cf-b456-4821-a93f-7ab169c0ec3e
Content-Type: application/json

--- request body ---
{"handle":"qa-33292fa01b42","displayName":"QA 33292fa01b42","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5aea6cf-b456-4821-a93f-7ab169c0ec3e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 308
RateLimit-Reset: 5
Location: /v1/accounts/qa-33292fa01b42
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9e9616bc-fffb-4e3d-9c93-265edb8bb97c","handle":"qa-33292fa01b42","displayName":"QA 33292fa01b42","region":"eu","role":"user","createdAt":"2026-12-04T03:19:56.483754597Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-eb6d9d5f-5e0d-4116-8b60-e9097ea23bec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb6d9d5f-5e0d-4116-8b60-e9097ea23bec
Content-Type: application/json

--- request body ---
{"handle":"qa-87b15de1658d","password":"****"}

--- response: 200 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-eb6d9d5f-5e0d-4116-8b60-e9097ea23bec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 306
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e3895125-311e-4024-a2c5-2a2374991978"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-03786270-41a5-46fb-8bc9-541460f4d14a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03786270-41a5-46fb-8bc9-541460f4d14a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-33292fa01b42","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-03786270-41a5-46fb-8bc9-541460f4d14a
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
Location: /v1/conversations/cnv_74806f65-82c4-45d9-8bea-a8596fcbeb38
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_74806f65-82c4-45d9-8bea-a8596fcbeb38","subject":"Error contract","status":"open","region":"eu","participants":["qa-87b15de1658d","qa-33292fa01b42"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:56.542987407Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b20d3b4b-6270-4098-bc2f-7a7b7eddb256

--- request headers ---
Accept: application/json
Idempotency-Key: qa-62eec558bbe141d99e92c7b18187b342
X-Correlation-Id: qa-b20d3b4b-6270-4098-bc2f-7a7b7eddb256
Content-Type: application/json

--- request body ---
{"packId":"pack-0"}

--- response: 422 in 9 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b20d3b4b-6270-4098-bc2f-7a7b7eddb256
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-b20d3b4b-6270-4098-bc2f-7a7b7eddb256","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b3444e9d-340a-4ae0-8844-0cd45d156c4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3444e9d-340a-4ae0-8844-0cd45d156c4e
Content-Type: application/json

--- request body ---
{"handle":"qa-33292fa01b42","password":"****"}

--- response: 200 in 17 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3444e9d-340a-4ae0-8844-0cd45d156c4e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 300
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9e9616bc-fffb-4e3d-9c93-265edb8bb97c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-38d74db1-d403-4df9-97b3-cce8807f5ba4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38d74db1-d403-4df9-97b3-cce8807f5ba4
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-38d74db1-d403-4df9-97b3-cce8807f5ba4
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
correlation: qa-47a335ab-5b83-4282-8c1c-ee305af40bea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47a335ab-5b83-4282-8c1c-ee305af40bea
Content-Type: application/json

--- request body ---
{"handle":"qa-33292fa01b42","password":"****"}

--- response: 401 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-47a335ab-5b83-4282-8c1c-ee305af40bea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 297
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-47a335ab-5b83-4282-8c1c-ee305af40bea"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5abf8646-9b57-4984-80ff-24862b2b2a9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5abf8646-9b57-4984-80ff-24862b2b2a9b
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5abf8646-9b57-4984-80ff-24862b2b2a9b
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
correlation: qa-84df10ad-b527-4c14-bce2-7f25816e8493

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84df10ad-b527-4c14-bce2-7f25816e8493
Content-Type: application/json

--- request body ---
{"handle":"qa-87b15de1658d","password":"****"}

--- response: 401 in 15 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-84df10ad-b527-4c14-bce2-7f25816e8493
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 296
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-84df10ad-b527-4c14-bce2-7f25816e8493"}
```
