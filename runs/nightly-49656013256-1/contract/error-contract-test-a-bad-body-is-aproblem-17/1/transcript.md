# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[17]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 59 | `qa-9d07553b-885f-49b4-b33b-e5aeacaf7cfd` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-b2e6a387-c8f4-44c4-a086-037564fa0fc8` |
| 3 | `POST /v1/auth/token` | 200 | 18 | `qa-de48e0cf-39c1-4929-97f1-c2a00255162c` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-d728dcf3-4935-4488-a091-af534e8e1bdb` |
| 5 | `POST /v1/credits/purchases` | 422 | 14 | `qa-8023aabe-ced0-4ee3-9cea-d8cc65d4a483` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-c3e24169-e188-460e-9401-11bc99f349a8` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-79be8507-44c6-48c6-ab64-6224a434da84` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-d5a37a04-1f1f-4e0f-a090-afe709b66986` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-c2fc5bd6-f2cf-4057-ab04-93371aa8b102` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-9ea17ee1-023f-4b24-bdea-a14604d7c09a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9d07553b-885f-49b4-b33b-e5aeacaf7cfd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d07553b-885f-49b4-b33b-e5aeacaf7cfd
Content-Type: application/json

--- request body ---
{"handle":"qa-9b15b25bd01f","displayName":"QA 9b15b25bd01f","password":"****","region":"eu"}

--- response: 201 in 59 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d07553b-885f-49b4-b33b-e5aeacaf7cfd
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
Location: /v1/accounts/qa-9b15b25bd01f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c227823e-206c-4c91-9af8-525ac70d46b8","handle":"qa-9b15b25bd01f","displayName":"QA 9b15b25bd01f","region":"eu","role":"user","createdAt":"2026-12-15T21:50:33.117417451Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b2e6a387-c8f4-44c4-a086-037564fa0fc8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2e6a387-c8f4-44c4-a086-037564fa0fc8
Content-Type: application/json

--- request body ---
{"handle":"qa-32baf3f051a3","displayName":"QA 32baf3f051a3","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2e6a387-c8f4-44c4-a086-037564fa0fc8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 311
RateLimit-Reset: 6
Location: /v1/accounts/qa-32baf3f051a3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_da994871-b584-401f-9c15-31ec4d4b92d1","handle":"qa-32baf3f051a3","displayName":"QA 32baf3f051a3","region":"eu","role":"user","createdAt":"2026-12-15T21:50:33.180796647Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-de48e0cf-39c1-4929-97f1-c2a00255162c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de48e0cf-39c1-4929-97f1-c2a00255162c
Content-Type: application/json

--- request body ---
{"handle":"qa-9b15b25bd01f","password":"****"}

--- response: 200 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-de48e0cf-39c1-4929-97f1-c2a00255162c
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c227823e-206c-4c91-9af8-525ac70d46b8"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d728dcf3-4935-4488-a091-af534e8e1bdb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d728dcf3-4935-4488-a091-af534e8e1bdb
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-32baf3f051a3","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-d728dcf3-4935-4488-a091-af534e8e1bdb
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
Location: /v1/conversations/cnv_17c5bb63-4b6f-482d-8768-c13e132167bf
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_17c5bb63-4b6f-482d-8768-c13e132167bf","subject":"Error contract","status":"open","region":"eu","participants":["qa-9b15b25bd01f","qa-32baf3f051a3"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:33.230957353Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-8023aabe-ced0-4ee3-9cea-d8cc65d4a483

--- request headers ---
Accept: application/json
Idempotency-Key: qa-82fe3af13d5e43f99e463f993ca937b3
X-Correlation-Id: qa-8023aabe-ced0-4ee3-9cea-d8cc65d4a483
Content-Type: application/json

--- request body ---
{"packId":"pack-0"}

--- response: 422 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8023aabe-ced0-4ee3-9cea-d8cc65d4a483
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-8023aabe-ced0-4ee3-9cea-d8cc65d4a483","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c3e24169-e188-460e-9401-11bc99f349a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3e24169-e188-460e-9401-11bc99f349a8
Content-Type: application/json

--- request body ---
{"handle":"qa-32baf3f051a3","password":"****"}

--- response: 200 in 21 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3e24169-e188-460e-9401-11bc99f349a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 300
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_da994871-b584-401f-9c15-31ec4d4b92d1"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-79be8507-44c6-48c6-ab64-6224a434da84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79be8507-44c6-48c6-ab64-6224a434da84
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-79be8507-44c6-48c6-ab64-6224a434da84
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
correlation: qa-d5a37a04-1f1f-4e0f-a090-afe709b66986

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5a37a04-1f1f-4e0f-a090-afe709b66986
Content-Type: application/json

--- request body ---
{"handle":"qa-32baf3f051a3","password":"****"}

--- response: 401 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d5a37a04-1f1f-4e0f-a090-afe709b66986
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 295
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d5a37a04-1f1f-4e0f-a090-afe709b66986"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c2fc5bd6-f2cf-4057-ab04-93371aa8b102

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2fc5bd6-f2cf-4057-ab04-93371aa8b102
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c2fc5bd6-f2cf-4057-ab04-93371aa8b102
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
correlation: qa-9ea17ee1-023f-4b24-bdea-a14604d7c09a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ea17ee1-023f-4b24-bdea-a14604d7c09a
Content-Type: application/json

--- request body ---
{"handle":"qa-9b15b25bd01f","password":"****"}

--- response: 401 in 13 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9ea17ee1-023f-4b24-bdea-a14604d7c09a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 291
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9ea17ee1-023f-4b24-bdea-a14604d7c09a"}
```
