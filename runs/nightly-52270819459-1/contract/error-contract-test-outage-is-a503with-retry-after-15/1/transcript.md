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
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-03f46a03-aabc-44cb-b01d-da28e6fdb30c` |
| 2 | `POST /v1/accounts` | 201 | 52 | `qa-632f3b5f-b84b-4893-a5dd-8cd98c2d9ba7` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-a4b911b5-be3d-4bbb-ba70-467a4b7fa74a` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-3451c137-9f55-4671-83eb-6e969a84fbb2` |
| 5 | `POST /v1/credits/purchases` | 503 | 14 | `qa-1c159d5e-63ff-47dc-8a54-266bd03167cf` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-c171a39a-8253-4167-8ca6-c41033eca442` |
| 7 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-33004ed2-fff4-486a-ad52-15a6a588cddf` |
| 8 | `POST /v1/auth/token` | 401 | 24 | `qa-a3788a91-3c20-47c8-ac46-1bef7f55e5a2` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-9b9997f1-d6bb-4154-b33b-6352ed1d5844` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-8707f91a-4835-4e36-b498-7f5e8ff3714e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-03f46a03-aabc-44cb-b01d-da28e6fdb30c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03f46a03-aabc-44cb-b01d-da28e6fdb30c
Content-Type: application/json

--- request body ---
{"handle":"qa-834c93151ea1","displayName":"QA 834c93151ea1","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-03f46a03-aabc-44cb-b01d-da28e6fdb30c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 375
RateLimit-Reset: 8
Location: /v1/accounts/qa-834c93151ea1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_99dc0609-9a07-495e-8768-2b5169bc3e95","handle":"qa-834c93151ea1","displayName":"QA 834c93151ea1","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.805304887Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-632f3b5f-b84b-4893-a5dd-8cd98c2d9ba7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-632f3b5f-b84b-4893-a5dd-8cd98c2d9ba7
Content-Type: application/json

--- request body ---
{"handle":"qa-0ca149afaeaa","displayName":"QA 0ca149afaeaa","password":"****","region":"eu"}

--- response: 201 in 52 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-632f3b5f-b84b-4893-a5dd-8cd98c2d9ba7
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
Location: /v1/accounts/qa-0ca149afaeaa
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b31a3eb2-37af-4750-824b-8a6fae18e5fb","handle":"qa-0ca149afaeaa","displayName":"QA 0ca149afaeaa","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.873457461Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a4b911b5-be3d-4bbb-ba70-467a4b7fa74a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4b911b5-be3d-4bbb-ba70-467a4b7fa74a
Content-Type: application/json

--- request body ---
{"handle":"qa-834c93151ea1","password":"****"}

--- response: 200 in 29 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4b911b5-be3d-4bbb-ba70-467a4b7fa74a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 363
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_99dc0609-9a07-495e-8768-2b5169bc3e95"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3451c137-9f55-4671-83eb-6e969a84fbb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3451c137-9f55-4671-83eb-6e969a84fbb2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0ca149afaeaa","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-3451c137-9f55-4671-83eb-6e969a84fbb2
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
Location: /v1/conversations/cnv_65430869-b3cc-42bf-9cdb-3270569b8363
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_65430869-b3cc-42bf-9cdb-3270569b8363","subject":"Error contract","status":"open","region":"eu","participants":["qa-834c93151ea1","qa-0ca149afaeaa"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:25.955155775Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1c159d5e-63ff-47dc-8a54-266bd03167cf

--- request headers ---
Accept: application/json
X-Fault-Key: 3ad53a06-34bd-4f54-960e-81a739ce4036
X-Fault: unavailable-once
Idempotency-Key: qa-ab3a9279b7ac4115b85608b1244bdd5b
X-Correlation-Id: qa-1c159d5e-63ff-47dc-8a54-266bd03167cf
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1c159d5e-63ff-47dc-8a54-266bd03167cf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 265

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/purchases","correlationId":"qa-1c159d5e-63ff-47dc-8a54-266bd03167cf"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c171a39a-8253-4167-8ca6-c41033eca442

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c171a39a-8253-4167-8ca6-c41033eca442
Content-Type: application/json

--- request body ---
{"handle":"qa-0ca149afaeaa","password":"****"}

--- response: 200 in 33 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-c171a39a-8253-4167-8ca6-c41033eca442
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 347
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b31a3eb2-37af-4750-824b-8a6fae18e5fb"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-33004ed2-fff4-486a-ad52-15a6a588cddf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33004ed2-fff4-486a-ad52-15a6a588cddf
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-33004ed2-fff4-486a-ad52-15a6a588cddf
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
correlation: qa-a3788a91-3c20-47c8-ac46-1bef7f55e5a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3788a91-3c20-47c8-ac46-1bef7f55e5a2
Content-Type: application/json

--- request body ---
{"handle":"qa-0ca149afaeaa","password":"****"}

--- response: 401 in 24 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a3788a91-3c20-47c8-ac46-1bef7f55e5a2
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a3788a91-3c20-47c8-ac46-1bef7f55e5a2"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9b9997f1-d6bb-4154-b33b-6352ed1d5844

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b9997f1-d6bb-4154-b33b-6352ed1d5844
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9b9997f1-d6bb-4154-b33b-6352ed1d5844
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
correlation: qa-8707f91a-4835-4e36-b498-7f5e8ff3714e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8707f91a-4835-4e36-b498-7f5e8ff3714e
Content-Type: application/json

--- request body ---
{"handle":"qa-834c93151ea1","password":"****"}

--- response: 401 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8707f91a-4835-4e36-b498-7f5e8ff3714e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 332
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8707f91a-4835-4e36-b498-7f5e8ff3714e"}
```
