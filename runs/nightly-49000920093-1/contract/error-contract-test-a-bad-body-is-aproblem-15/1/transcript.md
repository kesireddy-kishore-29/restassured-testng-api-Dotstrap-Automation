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
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-41bef705-eaa7-47c4-a270-af8f766d8a9f` |
| 2 | `POST /v1/accounts` | 201 | 98 | `qa-01658ce7-01ad-4b7f-a574-4bc9a2100643` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-6c84148f-01da-403b-9c05-bafcfb534a8a` |
| 4 | `POST /v1/conversations` | 201 | 29 | `qa-124191c6-1f59-4ea4-8ac3-d9dead210978` |
| 5 | `POST /v1/credits/purchases` | 400 | 26 | `qa-92b72b97-7c15-43cb-a679-9c10a745da6b` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-e9556143-93d5-41be-8e05-d8b0a365905e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-0bdd1538-635f-4850-8f0c-47fc5fd5467a` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-c68fb5f8-c90b-46f8-8d8d-e4222f397e25` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-6d86444e-4221-41bd-b0e8-e4ad302fcbe0` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-1879f1d2-dd01-480a-8b3b-f5cf40ae786b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-41bef705-eaa7-47c4-a270-af8f766d8a9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41bef705-eaa7-47c4-a270-af8f766d8a9f
Content-Type: application/json

--- request body ---
{"handle":"qa-98c2b44c5de9","displayName":"QA 98c2b44c5de9","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-41bef705-eaa7-47c4-a270-af8f766d8a9f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 350
RateLimit-Reset: 7
Location: /v1/accounts/qa-98c2b44c5de9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fa59b98c-fdb0-4a80-9410-e3a3012d877d","handle":"qa-98c2b44c5de9","displayName":"QA 98c2b44c5de9","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.853886383Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-01658ce7-01ad-4b7f-a574-4bc9a2100643

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01658ce7-01ad-4b7f-a574-4bc9a2100643
Content-Type: application/json

--- request body ---
{"handle":"qa-371539f721d2","displayName":"QA 371539f721d2","password":"****","region":"eu"}

--- response: 201 in 98 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-01658ce7-01ad-4b7f-a574-4bc9a2100643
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
Location: /v1/accounts/qa-371539f721d2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b59097e7-8d83-4520-b1b6-6f2c56ff1557","handle":"qa-371539f721d2","displayName":"QA 371539f721d2","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.961708424Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6c84148f-01da-403b-9c05-bafcfb534a8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c84148f-01da-403b-9c05-bafcfb534a8a
Content-Type: application/json

--- request body ---
{"handle":"qa-98c2b44c5de9","password":"****"}

--- response: 200 in 27 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c84148f-01da-403b-9c05-bafcfb534a8a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 338
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fa59b98c-fdb0-4a80-9410-e3a3012d877d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-124191c6-1f59-4ea4-8ac3-d9dead210978

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-124191c6-1f59-4ea4-8ac3-d9dead210978
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-371539f721d2","subject":"Error contract","message":"Hi"}

--- response: 201 in 29 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-124191c6-1f59-4ea4-8ac3-d9dead210978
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
Location: /v1/conversations/cnv_65714e34-dd08-4dfd-a3dc-0c1ccaa89d29
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_65714e34-dd08-4dfd-a3dc-0c1ccaa89d29","subject":"Error contract","status":"open","region":"eu","participants":["qa-98c2b44c5de9","qa-371539f721d2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:11.031652223Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-92b72b97-7c15-43cb-a679-9c10a745da6b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b5edd56b597f43b09ea73437a34eb057
X-Correlation-Id: qa-92b72b97-7c15-43cb-a679-9c10a745da6b
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 26 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-92b72b97-7c15-43cb-a679-9c10a745da6b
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/credits/purchases","correlationId":"qa-92b72b97-7c15-43cb-a679-9c10a745da6b"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e9556143-93d5-41be-8e05-d8b0a365905e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9556143-93d5-41be-8e05-d8b0a365905e
Content-Type: application/json

--- request body ---
{"handle":"qa-371539f721d2","password":"****"}

--- response: 200 in 29 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9556143-93d5-41be-8e05-d8b0a365905e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 310
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b59097e7-8d83-4520-b1b6-6f2c56ff1557"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0bdd1538-635f-4850-8f0c-47fc5fd5467a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bdd1538-635f-4850-8f0c-47fc5fd5467a
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0bdd1538-635f-4850-8f0c-47fc5fd5467a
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
correlation: qa-c68fb5f8-c90b-46f8-8d8d-e4222f397e25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c68fb5f8-c90b-46f8-8d8d-e4222f397e25
Content-Type: application/json

--- request body ---
{"handle":"qa-371539f721d2","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c68fb5f8-c90b-46f8-8d8d-e4222f397e25
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 305
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c68fb5f8-c90b-46f8-8d8d-e4222f397e25"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6d86444e-4221-41bd-b0e8-e4ad302fcbe0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d86444e-4221-41bd-b0e8-e4ad302fcbe0
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6d86444e-4221-41bd-b0e8-e4ad302fcbe0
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
correlation: qa-1879f1d2-dd01-480a-8b3b-f5cf40ae786b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1879f1d2-dd01-480a-8b3b-f5cf40ae786b
Content-Type: application/json

--- request body ---
{"handle":"qa-98c2b44c5de9","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1879f1d2-dd01-480a-8b3b-f5cf40ae786b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 302
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1879f1d2-dd01-480a-8b3b-f5cf40ae786b"}
```
