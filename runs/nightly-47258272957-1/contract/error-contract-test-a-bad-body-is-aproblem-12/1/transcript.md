# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[12]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-a33f4846-f22a-4c4a-ad23-6fe0f9549a80` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-286683e8-0b45-44c2-b01f-0bf799d8a2e4` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-c0ab4498-e651-4e4f-a9b7-610fffd45a75` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-5627c486-d671-4ce7-adef-0b3a2a549164` |
| 5 | `POST /v1/conversations/{id}/messages` | 400 | 23 | `qa-0e826cc9-bd30-42cc-b566-9467208fc20e` |
| 6 | `POST /v1/auth/token` | 200 | 30 | `qa-3d749c10-e956-42cf-8f1a-2d46362708c0` |
| 7 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-faecf88c-27ec-47e3-a45c-ee3d44624a5c` |
| 8 | `POST /v1/auth/token` | 401 | 38 | `qa-cdd71bbf-287b-4a3e-bd90-67339ae95342` |
| 9 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-1a8cc267-dffb-4bcb-b23a-2c15faa9574a` |
| 10 | `POST /v1/auth/token` | 401 | 35 | `qa-1b185b62-cd75-4071-90f9-400edb9c64ee` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a33f4846-f22a-4c4a-ad23-6fe0f9549a80

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a33f4846-f22a-4c4a-ad23-6fe0f9549a80
Content-Type: application/json

--- request body ---
{"handle":"qa-715ae92bca9c","displayName":"QA 715ae92bca9c","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-a33f4846-f22a-4c4a-ad23-6fe0f9549a80
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 367
RateLimit-Reset: 6
Location: /v1/accounts/qa-715ae92bca9c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cff81ba1-1951-406c-afd2-7ed583a8a207","handle":"qa-715ae92bca9c","displayName":"QA 715ae92bca9c","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.845720184Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-286683e8-0b45-44c2-b01f-0bf799d8a2e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-286683e8-0b45-44c2-b01f-0bf799d8a2e4
Content-Type: application/json

--- request body ---
{"handle":"qa-f7d9b6796496","displayName":"QA f7d9b6796496","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-286683e8-0b45-44c2-b01f-0bf799d8a2e4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 362
RateLimit-Reset: 6
Location: /v1/accounts/qa-f7d9b6796496
X-Served-Region: eu
Content-Length: 181

{"id":"acc_970ace1a-b280-4ecd-8eea-8d14774bc993","handle":"qa-f7d9b6796496","displayName":"QA f7d9b6796496","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.885219906Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c0ab4498-e651-4e4f-a9b7-610fffd45a75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0ab4498-e651-4e4f-a9b7-610fffd45a75
Content-Type: application/json

--- request body ---
{"handle":"qa-715ae92bca9c","password":"****"}

--- response: 200 in 28 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0ab4498-e651-4e4f-a9b7-610fffd45a75
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 355
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cff81ba1-1951-406c-afd2-7ed583a8a207"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5627c486-d671-4ce7-adef-0b3a2a549164

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5627c486-d671-4ce7-adef-0b3a2a549164
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f7d9b6796496","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-5627c486-d671-4ce7-adef-0b3a2a549164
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
Location: /v1/conversations/cnv_48ba84b8-878b-4ff0-9663-6ca622e051fa
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_48ba84b8-878b-4ff0-9663-6ca622e051fa","subject":"Error contract","status":"open","region":"eu","participants":["qa-715ae92bca9c","qa-f7d9b6796496"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:55.955510076Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_48ba84b8-878b-4ff0-9663-6ca622e051fa/messages
correlation: qa-0e826cc9-bd30-42cc-b566-9467208fc20e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e826cc9-bd30-42cc-b566-9467208fc20e
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 23 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0e826cc9-bd30-42cc-b566-9467208fc20e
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
Content-Length: 308

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations/cnv_48ba84b8-878b-4ff0-9663-6ca622e051fa/messages","correlationId":"qa-0e826cc9-bd30-42cc-b566-9467208fc20e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3d749c10-e956-42cf-8f1a-2d46362708c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d749c10-e956-42cf-8f1a-2d46362708c0
Content-Type: application/json

--- request body ---
{"handle":"qa-f7d9b6796496","password":"****"}

--- response: 200 in 30 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d749c10-e956-42cf-8f1a-2d46362708c0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 337
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_970ace1a-b280-4ecd-8eea-8d14774bc993"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-faecf88c-27ec-47e3-a45c-ee3d44624a5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-faecf88c-27ec-47e3-a45c-ee3d44624a5c
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-faecf88c-27ec-47e3-a45c-ee3d44624a5c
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
correlation: qa-cdd71bbf-287b-4a3e-bd90-67339ae95342

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cdd71bbf-287b-4a3e-bd90-67339ae95342
Content-Type: application/json

--- request body ---
{"handle":"qa-f7d9b6796496","password":"****"}

--- response: 401 in 38 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cdd71bbf-287b-4a3e-bd90-67339ae95342
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 334
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cdd71bbf-287b-4a3e-bd90-67339ae95342"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1a8cc267-dffb-4bcb-b23a-2c15faa9574a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a8cc267-dffb-4bcb-b23a-2c15faa9574a
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1a8cc267-dffb-4bcb-b23a-2c15faa9574a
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
correlation: qa-1b185b62-cd75-4071-90f9-400edb9c64ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b185b62-cd75-4071-90f9-400edb9c64ee
Content-Type: application/json

--- request body ---
{"handle":"qa-715ae92bca9c","password":"****"}

--- response: 401 in 35 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1b185b62-cd75-4071-90f9-400edb9c64ee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 324
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1b185b62-cd75-4071-90f9-400edb9c64ee"}
```
