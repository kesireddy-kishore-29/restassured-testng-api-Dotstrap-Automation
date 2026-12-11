# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[6]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-7d9890bf-dd51-4ed3-a891-2de489d812b5` |
| 2 | `POST /v1/accounts` | 201 | 59 | `qa-73f3f28f-fb05-4782-80f1-a316ab81795f` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-d757f863-1267-4360-9c1a-25bb80996283` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-81b351be-604b-42a1-b15f-c36f80c8b4fd` |
| 5 | `PATCH /v1/accounts/me` | 400 | 20 | `qa-b78e2852-d8fd-4fbc-9b15-b2a16c3def7e` |
| 6 | `POST /v1/auth/token` | 200 | 25 | `qa-bd5215ea-1e0e-4023-ace4-3675e417651e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-da1cc3c1-e981-465d-9846-976fdcc0fc7e` |
| 8 | `POST /v1/auth/token` | 401 | 25 | `qa-34c85e0e-d7c1-4269-9189-9486e6d96052` |
| 9 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-67e11dbd-0828-49cc-841f-503ad71b9974` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-3c286c4c-98bb-4b91-81ee-f37c6baa2200` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7d9890bf-dd51-4ed3-a891-2de489d812b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d9890bf-dd51-4ed3-a891-2de489d812b5
Content-Type: application/json

--- request body ---
{"handle":"qa-72e48fc62553","displayName":"QA 72e48fc62553","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d9890bf-dd51-4ed3-a891-2de489d812b5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 478
RateLimit-Reset: 8
Location: /v1/accounts/qa-72e48fc62553
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d864faa5-f140-495a-9d0a-5b7e0d6df17a","handle":"qa-72e48fc62553","displayName":"QA 72e48fc62553","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.024529883Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-73f3f28f-fb05-4782-80f1-a316ab81795f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73f3f28f-fb05-4782-80f1-a316ab81795f
Content-Type: application/json

--- request body ---
{"handle":"qa-add31a4ce7c4","displayName":"QA add31a4ce7c4","password":"****","region":"eu"}

--- response: 201 in 59 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-73f3f28f-fb05-4782-80f1-a316ab81795f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 470
RateLimit-Reset: 8
Location: /v1/accounts/qa-add31a4ce7c4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_655d2d9c-92e2-470f-b84e-d1cc94666d87","handle":"qa-add31a4ce7c4","displayName":"QA add31a4ce7c4","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.075805159Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d757f863-1267-4360-9c1a-25bb80996283

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d757f863-1267-4360-9c1a-25bb80996283
Content-Type: application/json

--- request body ---
{"handle":"qa-72e48fc62553","password":"****"}

--- response: 200 in 27 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-d757f863-1267-4360-9c1a-25bb80996283
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 456
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d864faa5-f140-495a-9d0a-5b7e0d6df17a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-81b351be-604b-42a1-b15f-c36f80c8b4fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81b351be-604b-42a1-b15f-c36f80c8b4fd
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-add31a4ce7c4","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-81b351be-604b-42a1-b15f-c36f80c8b4fd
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
Location: /v1/conversations/cnv_3a533e5f-f0c6-4947-8571-11565c58b855
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3a533e5f-f0c6-4947-8571-11565c58b855","subject":"Error contract","status":"open","region":"eu","participants":["qa-72e48fc62553","qa-add31a4ce7c4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:51.200582670Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-b78e2852-d8fd-4fbc-9b15-b2a16c3def7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b78e2852-d8fd-4fbc-9b15-b2a16c3def7e
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 20 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b78e2852-d8fd-4fbc-9b15-b2a16c3def7e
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
Content-Length: 256

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts/me","correlationId":"qa-b78e2852-d8fd-4fbc-9b15-b2a16c3def7e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-bd5215ea-1e0e-4023-ace4-3675e417651e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd5215ea-1e0e-4023-ace4-3675e417651e
Content-Type: application/json

--- request body ---
{"handle":"qa-add31a4ce7c4","password":"****"}

--- response: 200 in 25 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd5215ea-1e0e-4023-ace4-3675e417651e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 438
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_655d2d9c-92e2-470f-b84e-d1cc94666d87"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-da1cc3c1-e981-465d-9846-976fdcc0fc7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da1cc3c1-e981-465d-9846-976fdcc0fc7e
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-da1cc3c1-e981-465d-9846-976fdcc0fc7e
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
correlation: qa-34c85e0e-d7c1-4269-9189-9486e6d96052

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34c85e0e-d7c1-4269-9189-9486e6d96052
Content-Type: application/json

--- request body ---
{"handle":"qa-add31a4ce7c4","password":"****"}

--- response: 401 in 25 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-34c85e0e-d7c1-4269-9189-9486e6d96052
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 431
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-34c85e0e-d7c1-4269-9189-9486e6d96052"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-67e11dbd-0828-49cc-841f-503ad71b9974

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67e11dbd-0828-49cc-841f-503ad71b9974
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-67e11dbd-0828-49cc-841f-503ad71b9974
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
correlation: qa-3c286c4c-98bb-4b91-81ee-f37c6baa2200

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c286c4c-98bb-4b91-81ee-f37c6baa2200
Content-Type: application/json

--- request body ---
{"handle":"qa-72e48fc62553","password":"****"}

--- response: 401 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3c286c4c-98bb-4b91-81ee-f37c6baa2200
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 425
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3c286c4c-98bb-4b91-81ee-f37c6baa2200"}
```
