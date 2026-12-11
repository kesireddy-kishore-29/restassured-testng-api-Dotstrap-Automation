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
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-0100f61b-0f30-44d3-8e25-06667a7c3fdf` |
| 2 | `POST /v1/accounts` | 201 | 65 | `qa-32452401-3d7f-4a57-a87a-383d0376cad7` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-7d9e9218-d77e-437a-9d4f-db2ec2980987` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-6d7d675d-c07b-44ec-9648-41bc4a403ef9` |
| 5 | `POST /v1/credits/purchases` | 503 | 21 | `qa-760a1603-2fb9-44a7-8c20-fc6ab7bf4f18` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-b32e782f-a5b7-4e4b-985b-47d82f2d0ada` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-8866abc8-722a-4d51-911b-87f0f5f1756e` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-b2c6cae6-2238-42ee-9cc6-fbfdfccd4bc3` |
| 9 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-dcc5e623-9e7a-4d5b-ad4f-a1d2a1957c02` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-2efa695d-31ab-4e7a-a052-a46e9dfad923` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0100f61b-0f30-44d3-8e25-06667a7c3fdf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0100f61b-0f30-44d3-8e25-06667a7c3fdf
Content-Type: application/json

--- request body ---
{"handle":"qa-ecf9b793adff","displayName":"QA ecf9b793adff","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-0100f61b-0f30-44d3-8e25-06667a7c3fdf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 347
RateLimit-Reset: 6
Location: /v1/accounts/qa-ecf9b793adff
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a7c3909f-0729-4aa0-a7e7-0ad29745bf4c","handle":"qa-ecf9b793adff","displayName":"QA ecf9b793adff","region":"eu","role":"user","createdAt":"2026-12-07T11:44:52.380309049Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-32452401-3d7f-4a57-a87a-383d0376cad7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32452401-3d7f-4a57-a87a-383d0376cad7
Content-Type: application/json

--- request body ---
{"handle":"qa-48bab47eb0b6","displayName":"QA 48bab47eb0b6","password":"****","region":"eu"}

--- response: 201 in 65 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-32452401-3d7f-4a57-a87a-383d0376cad7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 343
RateLimit-Reset: 6
Location: /v1/accounts/qa-48bab47eb0b6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_19d59c28-19c3-4b57-a516-406ec9faafc7","handle":"qa-48bab47eb0b6","displayName":"QA 48bab47eb0b6","region":"eu","role":"user","createdAt":"2026-12-07T11:44:52.485535415Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7d9e9218-d77e-437a-9d4f-db2ec2980987

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d9e9218-d77e-437a-9d4f-db2ec2980987
Content-Type: application/json

--- request body ---
{"handle":"qa-ecf9b793adff","password":"****"}

--- response: 200 in 31 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d9e9218-d77e-437a-9d4f-db2ec2980987
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 339
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a7c3909f-0729-4aa0-a7e7-0ad29745bf4c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6d7d675d-c07b-44ec-9648-41bc4a403ef9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d7d675d-c07b-44ec-9648-41bc4a403ef9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-48bab47eb0b6","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d7d675d-c07b-44ec-9648-41bc4a403ef9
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
Location: /v1/conversations/cnv_ff0e357e-329c-4245-bcc7-a14971a6413c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ff0e357e-329c-4245-bcc7-a14971a6413c","subject":"Error contract","status":"open","region":"eu","participants":["qa-ecf9b793adff","qa-48bab47eb0b6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:52.568480566Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-760a1603-2fb9-44a7-8c20-fc6ab7bf4f18

--- request headers ---
Accept: application/json
X-Fault-Key: 469bdf3f-e9fe-4a11-b4e9-2057ad96f5ba
X-Fault: unavailable-once
Idempotency-Key: qa-d9027357c551404a834c0dff7704d629
X-Correlation-Id: qa-760a1603-2fb9-44a7-8c20-fc6ab7bf4f18
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-760a1603-2fb9-44a7-8c20-fc6ab7bf4f18
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 265

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/purchases","correlationId":"qa-760a1603-2fb9-44a7-8c20-fc6ab7bf4f18"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b32e782f-a5b7-4e4b-985b-47d82f2d0ada

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b32e782f-a5b7-4e4b-985b-47d82f2d0ada
Content-Type: application/json

--- request body ---
{"handle":"qa-48bab47eb0b6","password":"****"}

--- response: 200 in 28 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-b32e782f-a5b7-4e4b-985b-47d82f2d0ada
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 321
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_19d59c28-19c3-4b57-a516-406ec9faafc7"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8866abc8-722a-4d51-911b-87f0f5f1756e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8866abc8-722a-4d51-911b-87f0f5f1756e
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8866abc8-722a-4d51-911b-87f0f5f1756e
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
correlation: qa-b2c6cae6-2238-42ee-9cc6-fbfdfccd4bc3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2c6cae6-2238-42ee-9cc6-fbfdfccd4bc3
Content-Type: application/json

--- request body ---
{"handle":"qa-48bab47eb0b6","password":"****"}

--- response: 401 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b2c6cae6-2238-42ee-9cc6-fbfdfccd4bc3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 315
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b2c6cae6-2238-42ee-9cc6-fbfdfccd4bc3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dcc5e623-9e7a-4d5b-ad4f-a1d2a1957c02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcc5e623-9e7a-4d5b-ad4f-a1d2a1957c02
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dcc5e623-9e7a-4d5b-ad4f-a1d2a1957c02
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
correlation: qa-2efa695d-31ab-4e7a-a052-a46e9dfad923

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2efa695d-31ab-4e7a-a052-a46e9dfad923
Content-Type: application/json

--- request body ---
{"handle":"qa-ecf9b793adff","password":"****"}

--- response: 401 in 15 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2efa695d-31ab-4e7a-a052-a46e9dfad923
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 307
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2efa695d-31ab-4e7a-a052-a46e9dfad923"}
```
