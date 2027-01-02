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
| 1 | `POST /v1/accounts` | 201 | 10 | `qa-ff5fc618-d6e9-414a-a4bb-eb6eaeab0e47` |
| 2 | `POST /v1/accounts` | 201 | 17 | `qa-0c9f6de3-81ac-4a73-a8dd-4cc7376fc01c` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-dd1c58e3-9b06-457f-9d6c-afec47a34556` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-cfc9ae1c-c6fa-413c-ae98-06eb01bbf072` |
| 5 | `POST /v1/credits/purchases` | 422 | 27 | `qa-cbb2454c-73fd-405c-b1b4-afbc5763f113` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-22d18290-2ebb-4d72-a813-9feec33eaf46` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-93cb302b-90e3-438d-8577-96fa0d2d728f` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-a7beec09-d911-4866-8c51-22729db94cb9` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-c8c4942c-13cf-4bdf-b818-ac51d5325d50` |
| 10 | `POST /v1/auth/token` | 401 | 7 | `qa-cef25c48-f5cb-4df1-9ffe-5f66b9149b80` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ff5fc618-d6e9-414a-a4bb-eb6eaeab0e47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff5fc618-d6e9-414a-a4bb-eb6eaeab0e47
Content-Type: application/json

--- request body ---
{"handle":"qa-eea1e35228b7","displayName":"QA eea1e35228b7","password":"****","region":"eu"}

--- response: 201 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff5fc618-d6e9-414a-a4bb-eb6eaeab0e47
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 351
RateLimit-Reset: 7
Location: /v1/accounts/qa-eea1e35228b7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_357b3fa5-eef4-4fc7-abb4-3a2376a03269","handle":"qa-eea1e35228b7","displayName":"QA eea1e35228b7","region":"eu","role":"user","createdAt":"2026-12-28T09:57:26.077282318Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0c9f6de3-81ac-4a73-a8dd-4cc7376fc01c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c9f6de3-81ac-4a73-a8dd-4cc7376fc01c
Content-Type: application/json

--- request body ---
{"handle":"qa-9a1a993fc208","displayName":"QA 9a1a993fc208","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c9f6de3-81ac-4a73-a8dd-4cc7376fc01c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 348
RateLimit-Reset: 7
Location: /v1/accounts/qa-9a1a993fc208
X-Served-Region: eu
Content-Length: 181

{"id":"acc_437b2a14-1cac-4cb9-bac1-8fc6393c6bc4","handle":"qa-9a1a993fc208","displayName":"QA 9a1a993fc208","region":"eu","role":"user","createdAt":"2026-12-28T09:57:26.111592068Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-dd1c58e3-9b06-457f-9d6c-afec47a34556

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd1c58e3-9b06-457f-9d6c-afec47a34556
Content-Type: application/json

--- request body ---
{"handle":"qa-eea1e35228b7","password":"****"}

--- response: 200 in 24 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd1c58e3-9b06-457f-9d6c-afec47a34556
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_357b3fa5-eef4-4fc7-abb4-3a2376a03269"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-cfc9ae1c-c6fa-413c-ae98-06eb01bbf072

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfc9ae1c-c6fa-413c-ae98-06eb01bbf072
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9a1a993fc208","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-cfc9ae1c-c6fa-413c-ae98-06eb01bbf072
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
Location: /v1/conversations/cnv_42746ccd-3ba4-452d-b4f6-46251d5f527c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_42746ccd-3ba4-452d-b4f6-46251d5f527c","subject":"Error contract","status":"open","region":"eu","participants":["qa-eea1e35228b7","qa-9a1a993fc208"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:26.173691453Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-cbb2454c-73fd-405c-b1b4-afbc5763f113

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ed8a05154f01459db590e0eea4b71f7b
X-Correlation-Id: qa-cbb2454c-73fd-405c-b1b4-afbc5763f113
Content-Type: application/json

--- request body ---
{"packId":"pack-0"}

--- response: 422 in 27 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cbb2454c-73fd-405c-b1b4-afbc5763f113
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-cbb2454c-73fd-405c-b1b4-afbc5763f113","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-22d18290-2ebb-4d72-a813-9feec33eaf46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22d18290-2ebb-4d72-a813-9feec33eaf46
Content-Type: application/json

--- request body ---
{"handle":"qa-9a1a993fc208","password":"****"}

--- response: 200 in 28 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-22d18290-2ebb-4d72-a813-9feec33eaf46
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 328
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_437b2a14-1cac-4cb9-bac1-8fc6393c6bc4"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-93cb302b-90e3-438d-8577-96fa0d2d728f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93cb302b-90e3-438d-8577-96fa0d2d728f
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-93cb302b-90e3-438d-8577-96fa0d2d728f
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
correlation: qa-a7beec09-d911-4866-8c51-22729db94cb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7beec09-d911-4866-8c51-22729db94cb9
Content-Type: application/json

--- request body ---
{"handle":"qa-9a1a993fc208","password":"****"}

--- response: 401 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a7beec09-d911-4866-8c51-22729db94cb9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 321
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a7beec09-d911-4866-8c51-22729db94cb9"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c8c4942c-13cf-4bdf-b818-ac51d5325d50

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8c4942c-13cf-4bdf-b818-ac51d5325d50
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c8c4942c-13cf-4bdf-b818-ac51d5325d50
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
correlation: qa-cef25c48-f5cb-4df1-9ffe-5f66b9149b80

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cef25c48-f5cb-4df1-9ffe-5f66b9149b80
Content-Type: application/json

--- request body ---
{"handle":"qa-eea1e35228b7","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cef25c48-f5cb-4df1-9ffe-5f66b9149b80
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cef25c48-f5cb-4df1-9ffe-5f66b9149b80"}
```
