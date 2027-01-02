# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[15]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-cab60df6-1881-4367-8e88-bcfe6e1e5795` |
| 2 | `POST /v1/accounts` | 201 | 18 | `qa-2a6ce51b-81fe-402e-9438-0f3aa8387844` |
| 3 | `POST /v1/auth/token` | 200 | 42 | `qa-6ee67597-07e5-4601-af5a-923d6f6d74f9` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-27a39fcf-3b78-4852-b598-b6e6f508e769` |
| 5 | `POST /v1/credits/purchases` | 400 | 35 | `qa-1d3003c8-6840-4e69-9233-7492db9d4439` |
| 6 | `POST /v1/auth/token` | 200 | 30 | `qa-1fbef85e-eb60-4c82-b551-ea4fceabc7cd` |
| 7 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-85a01c7f-de02-4d7b-ad04-52550cdbaf8f` |
| 8 | `POST /v1/auth/token` | 401 | 46 | `qa-b9261763-a5f1-4888-b1ea-7910db384664` |
| 9 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-61ace61e-3af0-4ac2-9a9a-fbb25db0a724` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-ceaebac0-367d-43e9-b5a4-a38d165df3b1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cab60df6-1881-4367-8e88-bcfe6e1e5795

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cab60df6-1881-4367-8e88-bcfe6e1e5795
Content-Type: application/json

--- request body ---
{"handle":"qa-e7f360baaed7","displayName":"QA e7f360baaed7","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-cab60df6-1881-4367-8e88-bcfe6e1e5795
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 359
RateLimit-Reset: 7
Location: /v1/accounts/qa-e7f360baaed7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_832d9fe0-c348-4722-bdf0-66a5f4d22bb6","handle":"qa-e7f360baaed7","displayName":"QA e7f360baaed7","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.958701060Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2a6ce51b-81fe-402e-9438-0f3aa8387844

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a6ce51b-81fe-402e-9438-0f3aa8387844
Content-Type: application/json

--- request body ---
{"handle":"qa-fe60805742fb","displayName":"QA fe60805742fb","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a6ce51b-81fe-402e-9438-0f3aa8387844
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 357
RateLimit-Reset: 7
Location: /v1/accounts/qa-fe60805742fb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_201c662d-a521-41e6-b0eb-cd5aa71a06ba","handle":"qa-fe60805742fb","displayName":"QA fe60805742fb","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.988882553Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6ee67597-07e5-4601-af5a-923d6f6d74f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ee67597-07e5-4601-af5a-923d6f6d74f9
Content-Type: application/json

--- request body ---
{"handle":"qa-e7f360baaed7","password":"****"}

--- response: 200 in 42 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ee67597-07e5-4601-af5a-923d6f6d74f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 354
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_832d9fe0-c348-4722-bdf0-66a5f4d22bb6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-27a39fcf-3b78-4852-b598-b6e6f508e769

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27a39fcf-3b78-4852-b598-b6e6f508e769
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fe60805742fb","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-27a39fcf-3b78-4852-b598-b6e6f508e769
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
Location: /v1/conversations/cnv_7b6ec043-acc1-4058-8641-a64c997d660d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7b6ec043-acc1-4058-8641-a64c997d660d","subject":"Error contract","status":"open","region":"eu","participants":["qa-e7f360baaed7","qa-fe60805742fb"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:26.064922819Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1d3003c8-6840-4e69-9233-7492db9d4439

--- request headers ---
Accept: application/json
Idempotency-Key: qa-fd430cc49b994b99a31199c5a71db0ff
X-Correlation-Id: qa-1d3003c8-6840-4e69-9233-7492db9d4439
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 35 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1d3003c8-6840-4e69-9233-7492db9d4439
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
Content-Length: 262

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/credits/purchases","correlationId":"qa-1d3003c8-6840-4e69-9233-7492db9d4439"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1fbef85e-eb60-4c82-b551-ea4fceabc7cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1fbef85e-eb60-4c82-b551-ea4fceabc7cd
Content-Type: application/json

--- request body ---
{"handle":"qa-fe60805742fb","password":"****"}

--- response: 200 in 30 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-1fbef85e-eb60-4c82-b551-ea4fceabc7cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 333
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_201c662d-a521-41e6-b0eb-cd5aa71a06ba"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-85a01c7f-de02-4d7b-ad04-52550cdbaf8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85a01c7f-de02-4d7b-ad04-52550cdbaf8f
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-85a01c7f-de02-4d7b-ad04-52550cdbaf8f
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
correlation: qa-b9261763-a5f1-4888-b1ea-7910db384664

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9261763-a5f1-4888-b1ea-7910db384664
Content-Type: application/json

--- request body ---
{"handle":"qa-fe60805742fb","password":"****"}

--- response: 401 in 46 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b9261763-a5f1-4888-b1ea-7910db384664
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 327
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b9261763-a5f1-4888-b1ea-7910db384664"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-61ace61e-3af0-4ac2-9a9a-fbb25db0a724

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61ace61e-3af0-4ac2-9a9a-fbb25db0a724
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-61ace61e-3af0-4ac2-9a9a-fbb25db0a724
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
correlation: qa-ceaebac0-367d-43e9-b5a4-a38d165df3b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ceaebac0-367d-43e9-b5a4-a38d165df3b1
Content-Type: application/json

--- request body ---
{"handle":"qa-e7f360baaed7","password":"****"}

--- response: 401 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ceaebac0-367d-43e9-b5a4-a38d165df3b1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 325
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ceaebac0-367d-43e9-b5a4-a38d165df3b1"}
```
