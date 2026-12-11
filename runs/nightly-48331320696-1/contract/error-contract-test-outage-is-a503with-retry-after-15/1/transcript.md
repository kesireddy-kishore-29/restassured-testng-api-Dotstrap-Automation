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
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-2b8a4cdb-7ab4-4cbf-aac4-b8d1fdc9b318` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-34c90eb9-5a69-4379-a84c-4b4f5f17211a` |
| 3 | `POST /v1/auth/token` | 200 | 18 | `qa-6df3e885-aeab-4ee1-a5ea-30a0801a3de7` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-db83f7c6-a252-42a0-b50f-f8291c4ede7f` |
| 5 | `POST /v1/credits/purchases` | 503 | 16 | `qa-f98f087c-44ba-40a3-ba80-46fa80bb27b9` |
| 6 | `POST /v1/auth/token` | 200 | 14 | `qa-072bbe05-9f1f-4d6f-8cec-7339ebf07d16` |
| 7 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-626be82f-c09b-4612-8449-3593ff7e2833` |
| 8 | `POST /v1/auth/token` | 401 | 8 | `qa-8a1189b5-947a-4a04-b9a5-692c075f8d3d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-e835ad09-cc55-4c61-af17-6eb129d8389c` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-0be4c2c3-30af-4ce4-ab26-c048703bf271` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2b8a4cdb-7ab4-4cbf-aac4-b8d1fdc9b318

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b8a4cdb-7ab4-4cbf-aac4-b8d1fdc9b318
Content-Type: application/json

--- request body ---
{"handle":"qa-df76cb625e54","displayName":"QA df76cb625e54","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b8a4cdb-7ab4-4cbf-aac4-b8d1fdc9b318
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 344
RateLimit-Reset: 7
Location: /v1/accounts/qa-df76cb625e54
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b514f58f-6626-4639-a8b2-de4688e0333b","handle":"qa-df76cb625e54","displayName":"QA df76cb625e54","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.206889669Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-34c90eb9-5a69-4379-a84c-4b4f5f17211a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34c90eb9-5a69-4379-a84c-4b4f5f17211a
Content-Type: application/json

--- request body ---
{"handle":"qa-58041e151585","displayName":"QA 58041e151585","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-34c90eb9-5a69-4379-a84c-4b4f5f17211a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 339
RateLimit-Reset: 7
Location: /v1/accounts/qa-58041e151585
X-Served-Region: eu
Content-Length: 181

{"id":"acc_23b1943e-ad98-44ea-8a9c-2980706fdc20","handle":"qa-58041e151585","displayName":"QA 58041e151585","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.246677710Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6df3e885-aeab-4ee1-a5ea-30a0801a3de7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6df3e885-aeab-4ee1-a5ea-30a0801a3de7
Content-Type: application/json

--- request body ---
{"handle":"qa-df76cb625e54","password":"****"}

--- response: 200 in 18 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-6df3e885-aeab-4ee1-a5ea-30a0801a3de7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 335
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b514f58f-6626-4639-a8b2-de4688e0333b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-db83f7c6-a252-42a0-b50f-f8291c4ede7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db83f7c6-a252-42a0-b50f-f8291c4ede7f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-58041e151585","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-db83f7c6-a252-42a0-b50f-f8291c4ede7f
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
Location: /v1/conversations/cnv_bd8bcc21-38a7-4691-a93a-7f04e2a3d0cf
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_bd8bcc21-38a7-4691-a93a-7f04e2a3d0cf","subject":"Error contract","status":"open","region":"eu","participants":["qa-df76cb625e54","qa-58041e151585"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:21.309263992Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-f98f087c-44ba-40a3-ba80-46fa80bb27b9

--- request headers ---
Accept: application/json
X-Fault-Key: e9022376-03f5-4194-9f3e-9d9f76cba8fb
X-Fault: unavailable-once
Idempotency-Key: qa-a6de773d09a348848a2b233696e7e8cf
X-Correlation-Id: qa-f98f087c-44ba-40a3-ba80-46fa80bb27b9
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f98f087c-44ba-40a3-ba80-46fa80bb27b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 265

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/purchases","correlationId":"qa-f98f087c-44ba-40a3-ba80-46fa80bb27b9"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-072bbe05-9f1f-4d6f-8cec-7339ebf07d16

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-072bbe05-9f1f-4d6f-8cec-7339ebf07d16
Content-Type: application/json

--- request body ---
{"handle":"qa-58041e151585","password":"****"}

--- response: 200 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-072bbe05-9f1f-4d6f-8cec-7339ebf07d16
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 319
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_23b1943e-ad98-44ea-8a9c-2980706fdc20"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-626be82f-c09b-4612-8449-3593ff7e2833

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-626be82f-c09b-4612-8449-3593ff7e2833
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-626be82f-c09b-4612-8449-3593ff7e2833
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
correlation: qa-8a1189b5-947a-4a04-b9a5-692c075f8d3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a1189b5-947a-4a04-b9a5-692c075f8d3d
Content-Type: application/json

--- request body ---
{"handle":"qa-58041e151585","password":"****"}

--- response: 401 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8a1189b5-947a-4a04-b9a5-692c075f8d3d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 313
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8a1189b5-947a-4a04-b9a5-692c075f8d3d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e835ad09-cc55-4c61-af17-6eb129d8389c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e835ad09-cc55-4c61-af17-6eb129d8389c
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e835ad09-cc55-4c61-af17-6eb129d8389c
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
correlation: qa-0be4c2c3-30af-4ce4-ab26-c048703bf271

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0be4c2c3-30af-4ce4-ab26-c048703bf271
Content-Type: application/json

--- request body ---
{"handle":"qa-df76cb625e54","password":"****"}

--- response: 401 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0be4c2c3-30af-4ce4-ab26-c048703bf271
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 309
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0be4c2c3-30af-4ce4-ab26-c048703bf271"}
```
