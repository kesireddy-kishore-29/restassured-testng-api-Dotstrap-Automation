# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/credits/purchases]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[15]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-5fd755d7-cf1a-4d85-8f43-0f721bcfb316` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-392d32db-25ae-4295-99e8-6314f64fd281` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-4714d506-8acd-4dc8-99c2-fa3d9e8d0999` |
| 4 | `POST /v1/conversations` | 201 | 4 | `qa-2c9fd9da-8a70-4316-a710-5c0d9919642f` |
| 5 | `POST /v1/credits/purchases` | 503 | 42 | `qa-11da486d-14c4-4d83-860b-c6656ac6b855` |
| 6 | `POST /v1/auth/token` | 200 | 38 | `qa-e2707b71-eb1f-4436-9265-69794d2c1806` |
| 7 | `DELETE /v1/accounts/me` | 204 | 34 | `qa-a07a40d6-3b91-4953-8884-32ce7455a9a2` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-77daccb8-2b1a-4ff2-92f5-3bfbafbb66a7` |
| 9 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-bd8b4ad3-87fd-4a99-a219-c036cab8b514` |
| 10 | `POST /v1/auth/token` | 401 | 32 | `qa-d0cd5451-5cc6-4974-8408-b8e3996eb393` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5fd755d7-cf1a-4d85-8f43-0f721bcfb316

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fd755d7-cf1a-4d85-8f43-0f721bcfb316
Content-Type: application/json

--- request body ---
{"handle":"qa-1584dcbe89f3","displayName":"QA 1584dcbe89f3","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-5fd755d7-cf1a-4d85-8f43-0f721bcfb316
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 374
RateLimit-Reset: 7
Location: /v1/accounts/qa-1584dcbe89f3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_291a5aa9-1462-43b4-8030-60c62c5d00d0","handle":"qa-1584dcbe89f3","displayName":"QA 1584dcbe89f3","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.979589250Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-392d32db-25ae-4295-99e8-6314f64fd281

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-392d32db-25ae-4295-99e8-6314f64fd281
Content-Type: application/json

--- request body ---
{"handle":"qa-2693c95618a6","displayName":"QA 2693c95618a6","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-392d32db-25ae-4295-99e8-6314f64fd281
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 371
RateLimit-Reset: 7
Location: /v1/accounts/qa-2693c95618a6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_be16c9e9-0916-48f3-b3dc-b2e2f5a30851","handle":"qa-2693c95618a6","displayName":"QA 2693c95618a6","region":"eu","role":"user","createdAt":"2026-12-25T09:11:15.010873854Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4714d506-8acd-4dc8-99c2-fa3d9e8d0999

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4714d506-8acd-4dc8-99c2-fa3d9e8d0999
Content-Type: application/json

--- request body ---
{"handle":"qa-1584dcbe89f3","password":"****"}

--- response: 200 in 24 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-4714d506-8acd-4dc8-99c2-fa3d9e8d0999
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 364
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_291a5aa9-1462-43b4-8030-60c62c5d00d0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2c9fd9da-8a70-4316-a710-5c0d9919642f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c9fd9da-8a70-4316-a710-5c0d9919642f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2693c95618a6","subject":"Error contract","message":"Hi"}

--- response: 201 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c9fd9da-8a70-4316-a710-5c0d9919642f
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
Location: /v1/conversations/cnv_e1657492-bcc4-4b24-b58d-f0ee094bb826
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e1657492-bcc4-4b24-b58d-f0ee094bb826","subject":"Error contract","status":"open","region":"eu","participants":["qa-1584dcbe89f3","qa-2693c95618a6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:15.055566698Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-11da486d-14c4-4d83-860b-c6656ac6b855

--- request headers ---
Accept: application/json
Idempotency-Key: qa-731f60373b3545b48ee50a77601b5a19
X-Fault: unavailable-once
X-Fault-Key: 60cf0163-826f-4e0c-b60a-373066622f35
X-Correlation-Id: qa-11da486d-14c4-4d83-860b-c6656ac6b855
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 42 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-11da486d-14c4-4d83-860b-c6656ac6b855
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 265

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/purchases","correlationId":"qa-11da486d-14c4-4d83-860b-c6656ac6b855"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e2707b71-eb1f-4436-9265-69794d2c1806

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2707b71-eb1f-4436-9265-69794d2c1806
Content-Type: application/json

--- request body ---
{"handle":"qa-2693c95618a6","password":"****"}

--- response: 200 in 38 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-e2707b71-eb1f-4436-9265-69794d2c1806
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 355
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_be16c9e9-0916-48f3-b3dc-b2e2f5a30851"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a07a40d6-3b91-4953-8884-32ce7455a9a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a07a40d6-3b91-4953-8884-32ce7455a9a2
Content-Type: application/json

--- response: 204 in 34 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a07a40d6-3b91-4953-8884-32ce7455a9a2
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
correlation: qa-77daccb8-2b1a-4ff2-92f5-3bfbafbb66a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77daccb8-2b1a-4ff2-92f5-3bfbafbb66a7
Content-Type: application/json

--- request body ---
{"handle":"qa-2693c95618a6","password":"****"}

--- response: 401 in 19 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-77daccb8-2b1a-4ff2-92f5-3bfbafbb66a7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 348
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-77daccb8-2b1a-4ff2-92f5-3bfbafbb66a7"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bd8b4ad3-87fd-4a99-a219-c036cab8b514

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd8b4ad3-87fd-4a99-a219-c036cab8b514
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bd8b4ad3-87fd-4a99-a219-c036cab8b514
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
correlation: qa-d0cd5451-5cc6-4974-8408-b8e3996eb393

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0cd5451-5cc6-4974-8408-b8e3996eb393
Content-Type: application/json

--- request body ---
{"handle":"qa-1584dcbe89f3","password":"****"}

--- response: 401 in 32 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d0cd5451-5cc6-4974-8408-b8e3996eb393
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 340
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d0cd5451-5cc6-4974-8408-b8e3996eb393"}
```
