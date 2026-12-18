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
| 1 | `POST /v1/accounts` | 201 | 48 | `qa-2485dba1-d4c0-473d-9ebe-c6d0d21d6b2b` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-09b1ac88-9296-4568-8084-9fb2b5f9dd90` |
| 3 | `POST /v1/auth/token` | 200 | 34 | `qa-50c3d4bd-dae5-4585-8624-5aaa9907a126` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-7425fbab-cdc2-4640-9585-e3adb8ea3117` |
| 5 | `POST /v1/credits/purchases` | 400 | 18 | `qa-95677a18-bc67-4ef9-b80f-f7dcc8a34a61` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-83a4deae-386c-4276-8519-e0f55b7c9058` |
| 7 | `DELETE /v1/accounts/me` | 204 | 39 | `qa-310efffd-44bb-4b77-aedf-a14960d6c069` |
| 8 | `POST /v1/auth/token` | 401 | 8 | `qa-dfab4baa-c315-48f4-ac0e-0a5782c19ec5` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-42bd8ae4-259e-404d-bc8b-6c5855cf11e2` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-d46cecee-ba91-4d13-9a6c-f78cf41cd4d1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2485dba1-d4c0-473d-9ebe-c6d0d21d6b2b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2485dba1-d4c0-473d-9ebe-c6d0d21d6b2b
Content-Type: application/json

--- request body ---
{"handle":"qa-000aca8c735b","displayName":"QA 000aca8c735b","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-2485dba1-d4c0-473d-9ebe-c6d0d21d6b2b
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
Location: /v1/accounts/qa-000aca8c735b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1968f3f9-cf90-4950-a9a5-62431bd4df5a","handle":"qa-000aca8c735b","displayName":"QA 000aca8c735b","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.756922642Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-09b1ac88-9296-4568-8084-9fb2b5f9dd90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09b1ac88-9296-4568-8084-9fb2b5f9dd90
Content-Type: application/json

--- request body ---
{"handle":"qa-5c26715ce827","displayName":"QA 5c26715ce827","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-09b1ac88-9296-4568-8084-9fb2b5f9dd90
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
Location: /v1/accounts/qa-5c26715ce827
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9077f714-d9d9-489f-9737-e3b42b04fe4e","handle":"qa-5c26715ce827","displayName":"QA 5c26715ce827","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.822132575Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-50c3d4bd-dae5-4585-8624-5aaa9907a126

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50c3d4bd-dae5-4585-8624-5aaa9907a126
Content-Type: application/json

--- request body ---
{"handle":"qa-000aca8c735b","password":"****"}

--- response: 200 in 34 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-50c3d4bd-dae5-4585-8624-5aaa9907a126
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 338
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1968f3f9-cf90-4950-a9a5-62431bd4df5a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7425fbab-cdc2-4640-9585-e3adb8ea3117

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7425fbab-cdc2-4640-9585-e3adb8ea3117
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5c26715ce827","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-7425fbab-cdc2-4640-9585-e3adb8ea3117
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
Location: /v1/conversations/cnv_ec04104c-98c3-49f8-b555-37c180f6bb2b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ec04104c-98c3-49f8-b555-37c180f6bb2b","subject":"Error contract","status":"open","region":"eu","participants":["qa-000aca8c735b","qa-5c26715ce827"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:32.898426844Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-95677a18-bc67-4ef9-b80f-f7dcc8a34a61

--- request headers ---
Accept: application/json
Idempotency-Key: qa-03113e0c565a4eb280222833a32c11ed
X-Correlation-Id: qa-95677a18-bc67-4ef9-b80f-f7dcc8a34a61
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-95677a18-bc67-4ef9-b80f-f7dcc8a34a61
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/credits/purchases","correlationId":"qa-95677a18-bc67-4ef9-b80f-f7dcc8a34a61"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-83a4deae-386c-4276-8519-e0f55b7c9058

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83a4deae-386c-4276-8519-e0f55b7c9058
Content-Type: application/json

--- request body ---
{"handle":"qa-5c26715ce827","password":"****"}

--- response: 200 in 31 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-83a4deae-386c-4276-8519-e0f55b7c9058
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 323
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9077f714-d9d9-489f-9737-e3b42b04fe4e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-310efffd-44bb-4b77-aedf-a14960d6c069

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-310efffd-44bb-4b77-aedf-a14960d6c069
Content-Type: application/json

--- response: 204 in 39 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-310efffd-44bb-4b77-aedf-a14960d6c069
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
correlation: qa-dfab4baa-c315-48f4-ac0e-0a5782c19ec5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dfab4baa-c315-48f4-ac0e-0a5782c19ec5
Content-Type: application/json

--- request body ---
{"handle":"qa-5c26715ce827","password":"****"}

--- response: 401 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dfab4baa-c315-48f4-ac0e-0a5782c19ec5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 313
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dfab4baa-c315-48f4-ac0e-0a5782c19ec5"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-42bd8ae4-259e-404d-bc8b-6c5855cf11e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42bd8ae4-259e-404d-bc8b-6c5855cf11e2
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-42bd8ae4-259e-404d-bc8b-6c5855cf11e2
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
correlation: qa-d46cecee-ba91-4d13-9a6c-f78cf41cd4d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d46cecee-ba91-4d13-9a6c-f78cf41cd4d1
Content-Type: application/json

--- request body ---
{"handle":"qa-000aca8c735b","password":"****"}

--- response: 401 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d46cecee-ba91-4d13-9a6c-f78cf41cd4d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 308
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d46cecee-ba91-4d13-9a6c-f78cf41cd4d1"}
```
