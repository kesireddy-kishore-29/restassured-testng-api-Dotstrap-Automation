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
| 1 | `POST /v1/accounts` | 201 | 52 | `qa-9bbf6953-76ba-44bd-8e28-aa534b31a652` |
| 2 | `POST /v1/accounts` | 201 | 81 | `qa-ccc1b65c-a029-421e-b5d0-4f1ecbeec0bd` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-eda09f9c-e90e-4622-925a-908dc665cf72` |
| 4 | `POST /v1/conversations` | 201 | 23 | `qa-b026aefd-5d11-421a-aa27-8a0583588131` |
| 5 | `PATCH /v1/accounts/me` | 400 | 22 | `qa-920fcf73-3ee2-4d8f-b44d-7a1ac0ac624e` |
| 6 | `POST /v1/auth/token` | 200 | 44 | `qa-f69c6fdd-e485-4e9b-a9fe-d25c721a3d09` |
| 7 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-c86a6ce2-73b1-48fe-b4c6-390653448ed1` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-3c034c25-a639-4ef3-b2e7-4915b1b95bb6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 44 | `qa-11c62c19-8047-4f3f-9626-8e4c6befc489` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-e537aa67-9bce-4fa9-99e0-2b2aa1f65713` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9bbf6953-76ba-44bd-8e28-aa534b31a652

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9bbf6953-76ba-44bd-8e28-aa534b31a652
Content-Type: application/json

--- request body ---
{"handle":"qa-60a58b8d181a","displayName":"QA 60a58b8d181a","password":"****","region":"eu"}

--- response: 201 in 52 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-9bbf6953-76ba-44bd-8e28-aa534b31a652
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 471
RateLimit-Reset: 7
Location: /v1/accounts/qa-60a58b8d181a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2a557fc8-533d-4f3a-8a47-52317270fc7c","handle":"qa-60a58b8d181a","displayName":"QA 60a58b8d181a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:41.853685248Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ccc1b65c-a029-421e-b5d0-4f1ecbeec0bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccc1b65c-a029-421e-b5d0-4f1ecbeec0bd
Content-Type: application/json

--- request body ---
{"handle":"qa-17194036c046","displayName":"QA 17194036c046","password":"****","region":"eu"}

--- response: 201 in 81 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-ccc1b65c-a029-421e-b5d0-4f1ecbeec0bd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 458
RateLimit-Reset: 7
Location: /v1/accounts/qa-17194036c046
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1722afd0-0e53-4c12-9762-3b7cb27fb08f","handle":"qa-17194036c046","displayName":"QA 17194036c046","region":"eu","role":"user","createdAt":"2026-12-01T19:31:41.949399583Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-eda09f9c-e90e-4622-925a-908dc665cf72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eda09f9c-e90e-4622-925a-908dc665cf72
Content-Type: application/json

--- request body ---
{"handle":"qa-60a58b8d181a","password":"****"}

--- response: 200 in 31 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-eda09f9c-e90e-4622-925a-908dc665cf72
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 450
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2a557fc8-533d-4f3a-8a47-52317270fc7c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b026aefd-5d11-421a-aa27-8a0583588131

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b026aefd-5d11-421a-aa27-8a0583588131
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-17194036c046","subject":"Error contract","message":"Hi"}

--- response: 201 in 23 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-b026aefd-5d11-421a-aa27-8a0583588131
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
Location: /v1/conversations/cnv_a3ff4339-5a4e-4911-b813-19f53b97967a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a3ff4339-5a4e-4911-b813-19f53b97967a","subject":"Error contract","status":"open","region":"eu","participants":["qa-60a58b8d181a","qa-17194036c046"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:42.036850576Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-920fcf73-3ee2-4d8f-b44d-7a1ac0ac624e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-920fcf73-3ee2-4d8f-b44d-7a1ac0ac624e
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 22 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-920fcf73-3ee2-4d8f-b44d-7a1ac0ac624e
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts/me","correlationId":"qa-920fcf73-3ee2-4d8f-b44d-7a1ac0ac624e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f69c6fdd-e485-4e9b-a9fe-d25c721a3d09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f69c6fdd-e485-4e9b-a9fe-d25c721a3d09
Content-Type: application/json

--- request body ---
{"handle":"qa-17194036c046","password":"****"}

--- response: 200 in 44 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-f69c6fdd-e485-4e9b-a9fe-d25c721a3d09
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 435
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1722afd0-0e53-4c12-9762-3b7cb27fb08f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c86a6ce2-73b1-48fe-b4c6-390653448ed1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c86a6ce2-73b1-48fe-b4c6-390653448ed1
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c86a6ce2-73b1-48fe-b4c6-390653448ed1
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
correlation: qa-3c034c25-a639-4ef3-b2e7-4915b1b95bb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c034c25-a639-4ef3-b2e7-4915b1b95bb6
Content-Type: application/json

--- request body ---
{"handle":"qa-17194036c046","password":"****"}

--- response: 401 in 17 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3c034c25-a639-4ef3-b2e7-4915b1b95bb6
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3c034c25-a639-4ef3-b2e7-4915b1b95bb6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-11c62c19-8047-4f3f-9626-8e4c6befc489

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11c62c19-8047-4f3f-9626-8e4c6befc489
Content-Type: application/json

--- response: 204 in 44 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-11c62c19-8047-4f3f-9626-8e4c6befc489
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
correlation: qa-e537aa67-9bce-4fa9-99e0-2b2aa1f65713

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e537aa67-9bce-4fa9-99e0-2b2aa1f65713
Content-Type: application/json

--- request body ---
{"handle":"qa-60a58b8d181a","password":"****"}

--- response: 401 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e537aa67-9bce-4fa9-99e0-2b2aa1f65713
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 415
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e537aa67-9bce-4fa9-99e0-2b2aa1f65713"}
```
