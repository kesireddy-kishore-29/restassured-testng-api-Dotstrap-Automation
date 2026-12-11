# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[7]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 56 | `qa-e519fed3-aa66-4996-97ff-becd48540ab9` |
| 2 | `POST /v1/accounts` | 201 | 41 | `qa-48fe34b7-6063-4250-93f6-fa785b6e2321` |
| 3 | `POST /v1/auth/token` | 200 | 47 | `qa-92f34d8f-b6da-4088-b730-102f456cd19d` |
| 4 | `POST /v1/conversations` | 201 | 38 | `qa-0ff7f552-6628-41a8-b567-00eef01aab47` |
| 5 | `GET /v1/conversations` | 503 | 34 | `qa-f13191db-f3da-435d-a3c7-ece27efd8318` |
| 6 | `POST /v1/auth/token` | 200 | 25 | `qa-8f338db5-e3b7-4e61-b09e-cb61e85ddf25` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-9c971abc-93a1-4296-b1df-8633f9af06f7` |
| 8 | `POST /v1/auth/token` | 401 | 7 | `qa-c88a521d-d36f-45b9-a967-e13b16122560` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-b4c58431-23c5-4f49-a525-e64f7240e130` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-19fd3f29-d63b-4e7d-a0a8-a96cd39b687c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e519fed3-aa66-4996-97ff-becd48540ab9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e519fed3-aa66-4996-97ff-becd48540ab9
Content-Type: application/json

--- request body ---
{"handle":"qa-c80b3dda9fe6","displayName":"QA c80b3dda9fe6","password":"****","region":"eu"}

--- response: 201 in 56 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-e519fed3-aa66-4996-97ff-becd48540ab9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 464
RateLimit-Reset: 7
Location: /v1/accounts/qa-c80b3dda9fe6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f5da1627-3a2f-4daa-b4e1-a6ebb7006bee","handle":"qa-c80b3dda9fe6","displayName":"QA c80b3dda9fe6","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.125941412Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-48fe34b7-6063-4250-93f6-fa785b6e2321

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48fe34b7-6063-4250-93f6-fa785b6e2321
Content-Type: application/json

--- request body ---
{"handle":"qa-ac9654d5a9fa","displayName":"QA ac9654d5a9fa","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-48fe34b7-6063-4250-93f6-fa785b6e2321
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 452
RateLimit-Reset: 7
Location: /v1/accounts/qa-ac9654d5a9fa
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3a0e3a18-4d6a-4e51-bafa-0cd615f8c89e","handle":"qa-ac9654d5a9fa","displayName":"QA ac9654d5a9fa","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.188262731Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-92f34d8f-b6da-4088-b730-102f456cd19d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92f34d8f-b6da-4088-b730-102f456cd19d
Content-Type: application/json

--- request body ---
{"handle":"qa-c80b3dda9fe6","password":"****"}

--- response: 200 in 47 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-92f34d8f-b6da-4088-b730-102f456cd19d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 446
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f5da1627-3a2f-4daa-b4e1-a6ebb7006bee"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0ff7f552-6628-41a8-b567-00eef01aab47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ff7f552-6628-41a8-b567-00eef01aab47
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ac9654d5a9fa","subject":"Error contract","message":"Hi"}

--- response: 201 in 38 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ff7f552-6628-41a8-b567-00eef01aab47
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
Location: /v1/conversations/cnv_6323db07-80f6-4ee6-9e94-ea58a6146b2a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_6323db07-80f6-4ee6-9e94-ea58a6146b2a","subject":"Error contract","status":"open","region":"eu","participants":["qa-c80b3dda9fe6","qa-ac9654d5a9fa"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:51.305788512Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-f13191db-f3da-435d-a3c7-ece27efd8318

--- request headers ---
Accept: application/json
X-Fault-Key: 26776998-5a6f-4a00-b523-bcbbf925bac1
X-Fault: unavailable-once
X-Correlation-Id: qa-f13191db-f3da-435d-a3c7-ece27efd8318
Content-Type: application/json

--- response: 503 in 34 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f13191db-f3da-435d-a3c7-ece27efd8318
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-f13191db-f3da-435d-a3c7-ece27efd8318"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8f338db5-e3b7-4e61-b09e-cb61e85ddf25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f338db5-e3b7-4e61-b09e-cb61e85ddf25
Content-Type: application/json

--- request body ---
{"handle":"qa-ac9654d5a9fa","password":"****"}

--- response: 200 in 25 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f338db5-e3b7-4e61-b09e-cb61e85ddf25
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 430
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3a0e3a18-4d6a-4e51-bafa-0cd615f8c89e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9c971abc-93a1-4296-b1df-8633f9af06f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c971abc-93a1-4296-b1df-8633f9af06f7
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9c971abc-93a1-4296-b1df-8633f9af06f7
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
correlation: qa-c88a521d-d36f-45b9-a967-e13b16122560

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c88a521d-d36f-45b9-a967-e13b16122560
Content-Type: application/json

--- request body ---
{"handle":"qa-ac9654d5a9fa","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c88a521d-d36f-45b9-a967-e13b16122560
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 427
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c88a521d-d36f-45b9-a967-e13b16122560"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b4c58431-23c5-4f49-a525-e64f7240e130

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4c58431-23c5-4f49-a525-e64f7240e130
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b4c58431-23c5-4f49-a525-e64f7240e130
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
correlation: qa-19fd3f29-d63b-4e7d-a0a8-a96cd39b687c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19fd3f29-d63b-4e7d-a0a8-a96cd39b687c
Content-Type: application/json

--- request body ---
{"handle":"qa-c80b3dda9fe6","password":"****"}

--- response: 401 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-19fd3f29-d63b-4e7d-a0a8-a96cd39b687c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 419
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-19fd3f29-d63b-4e7d-a0a8-a96cd39b687c"}
```
