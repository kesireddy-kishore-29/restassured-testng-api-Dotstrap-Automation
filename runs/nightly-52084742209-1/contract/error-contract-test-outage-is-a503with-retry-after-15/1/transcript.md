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
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-e5ee43cf-3610-4f4f-8167-587188085ae4` |
| 2 | `POST /v1/accounts` | 201 | 15 | `qa-8db71696-f70a-482c-9ad1-6b1e2ddeb862` |
| 3 | `POST /v1/auth/token` | 200 | 42 | `qa-a92f8ad7-d223-4c9c-9228-242e4011dd52` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-86632865-9638-49a5-9b28-669e4e717cd0` |
| 5 | `POST /v1/credits/purchases` | 503 | 18 | `qa-1dd23b3d-a5cc-40f5-bcec-32d18cbc518c` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-9057b2ea-e7ec-49cd-a436-c208684b4bb8` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-cfaadbb7-0b82-4021-a0e6-0799d9af0a63` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-eabdd8ab-e931-496e-b00d-c83f4348e693` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-2d1e6557-24e1-4557-a0ff-bc1e93329e7b` |
| 10 | `POST /v1/auth/token` | 401 | 4 | `qa-0be1ee9e-acf6-48f4-a1cf-ade35256f9e6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e5ee43cf-3610-4f4f-8167-587188085ae4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5ee43cf-3610-4f4f-8167-587188085ae4
Content-Type: application/json

--- request body ---
{"handle":"qa-fb8baf17b06f","displayName":"QA fb8baf17b06f","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5ee43cf-3610-4f4f-8167-587188085ae4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 376
RateLimit-Reset: 8
Location: /v1/accounts/qa-fb8baf17b06f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_84248d69-7b3c-46b1-9131-d7c3ab05be30","handle":"qa-fb8baf17b06f","displayName":"QA fb8baf17b06f","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.316073555Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8db71696-f70a-482c-9ad1-6b1e2ddeb862

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8db71696-f70a-482c-9ad1-6b1e2ddeb862
Content-Type: application/json

--- request body ---
{"handle":"qa-a9339b013396","displayName":"QA a9339b013396","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-8db71696-f70a-482c-9ad1-6b1e2ddeb862
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 368
RateLimit-Reset: 8
Location: /v1/accounts/qa-a9339b013396
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3d0b6b4d-0a46-4cb0-8a1f-d88c89cbfc25","handle":"qa-a9339b013396","displayName":"QA a9339b013396","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.347817162Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a92f8ad7-d223-4c9c-9228-242e4011dd52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a92f8ad7-d223-4c9c-9228-242e4011dd52
Content-Type: application/json

--- request body ---
{"handle":"qa-fb8baf17b06f","password":"****"}

--- response: 200 in 42 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-a92f8ad7-d223-4c9c-9228-242e4011dd52
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 362
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_84248d69-7b3c-46b1-9131-d7c3ab05be30"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-86632865-9638-49a5-9b28-669e4e717cd0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86632865-9638-49a5-9b28-669e4e717cd0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a9339b013396","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-86632865-9638-49a5-9b28-669e4e717cd0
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
Location: /v1/conversations/cnv_31c88cec-7700-43e8-b65c-0fbe1a7f868f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_31c88cec-7700-43e8-b65c-0fbe1a7f868f","subject":"Error contract","status":"open","region":"eu","participants":["qa-fb8baf17b06f","qa-a9339b013396"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:00.440261669Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1dd23b3d-a5cc-40f5-bcec-32d18cbc518c

--- request headers ---
Accept: application/json
X-Fault-Key: 75b9a927-57cf-435e-9940-eb850716a8f4
Idempotency-Key: qa-fcb1f5f294fc47f295ef3c9987311d59
X-Fault: unavailable-once
X-Correlation-Id: qa-1dd23b3d-a5cc-40f5-bcec-32d18cbc518c
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 18 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1dd23b3d-a5cc-40f5-bcec-32d18cbc518c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 265

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/purchases","correlationId":"qa-1dd23b3d-a5cc-40f5-bcec-32d18cbc518c"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9057b2ea-e7ec-49cd-a436-c208684b4bb8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9057b2ea-e7ec-49cd-a436-c208684b4bb8
Content-Type: application/json

--- request body ---
{"handle":"qa-a9339b013396","password":"****"}

--- response: 200 in 15 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-9057b2ea-e7ec-49cd-a436-c208684b4bb8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 349
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3d0b6b4d-0a46-4cb0-8a1f-d88c89cbfc25"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cfaadbb7-0b82-4021-a0e6-0799d9af0a63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfaadbb7-0b82-4021-a0e6-0799d9af0a63
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cfaadbb7-0b82-4021-a0e6-0799d9af0a63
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
correlation: qa-eabdd8ab-e931-496e-b00d-c83f4348e693

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eabdd8ab-e931-496e-b00d-c83f4348e693
Content-Type: application/json

--- request body ---
{"handle":"qa-a9339b013396","password":"****"}

--- response: 401 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eabdd8ab-e931-496e-b00d-c83f4348e693
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 341
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-eabdd8ab-e931-496e-b00d-c83f4348e693"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2d1e6557-24e1-4557-a0ff-bc1e93329e7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d1e6557-24e1-4557-a0ff-bc1e93329e7b
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2d1e6557-24e1-4557-a0ff-bc1e93329e7b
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
correlation: qa-0be1ee9e-acf6-48f4-a1cf-ade35256f9e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0be1ee9e-acf6-48f4-a1cf-ade35256f9e6
Content-Type: application/json

--- request body ---
{"handle":"qa-fb8baf17b06f","password":"****"}

--- response: 401 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0be1ee9e-acf6-48f4-a1cf-ade35256f9e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 335
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0be1ee9e-acf6-48f4-a1cf-ade35256f9e6"}
```
