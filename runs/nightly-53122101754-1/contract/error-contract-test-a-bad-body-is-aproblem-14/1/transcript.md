# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[14]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-0c5d2295-bfc1-4a8f-a349-22d4417e2e28` |
| 2 | `POST /v1/accounts` | 201 | 61 | `qa-cd54955a-7500-4809-9170-c00bc14f034c` |
| 3 | `POST /v1/auth/token` | 200 | 45 | `qa-d9c0d94c-a93a-4686-848c-480381c7657f` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-fae25791-ff7f-4489-8cc6-53b4f5bc5120` |
| 5 | `POST /v1/conversations/{id}/messages` | 422 | 15 | `qa-336d2c0f-8ad6-40fd-8b8e-80204edc471c` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-237758b3-4daf-4b81-83bf-604f975048b0` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-039be5d6-9937-42a5-950c-49d9cb5281f0` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-038f4dcb-3e3b-42ae-aaaa-e7baacb98d58` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-aa821357-0b5f-4960-8807-c82eac266f27` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-513b2408-9097-4f58-b167-22ad39dd5662` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0c5d2295-bfc1-4a8f-a349-22d4417e2e28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c5d2295-bfc1-4a8f-a349-22d4417e2e28
Content-Type: application/json

--- request body ---
{"handle":"qa-f29328d62a71","displayName":"QA f29328d62a71","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c5d2295-bfc1-4a8f-a349-22d4417e2e28
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 352
RateLimit-Reset: 6
Location: /v1/accounts/qa-f29328d62a71
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ca659765-3d91-4bb2-9190-74dbecbb43cb","handle":"qa-f29328d62a71","displayName":"QA f29328d62a71","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.220820868Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-cd54955a-7500-4809-9170-c00bc14f034c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd54955a-7500-4809-9170-c00bc14f034c
Content-Type: application/json

--- request body ---
{"handle":"qa-d0a910b8f7af","displayName":"QA d0a910b8f7af","password":"****","region":"eu"}

--- response: 201 in 61 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd54955a-7500-4809-9170-c00bc14f034c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 345
RateLimit-Reset: 6
Location: /v1/accounts/qa-d0a910b8f7af
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3c94e86e-832e-42d3-8caa-87a7a7466bda","handle":"qa-d0a910b8f7af","displayName":"QA d0a910b8f7af","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.267491887Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d9c0d94c-a93a-4686-848c-480381c7657f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9c0d94c-a93a-4686-848c-480381c7657f
Content-Type: application/json

--- request body ---
{"handle":"qa-f29328d62a71","password":"****"}

--- response: 200 in 45 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9c0d94c-a93a-4686-848c-480381c7657f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 339
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ca659765-3d91-4bb2-9190-74dbecbb43cb"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-fae25791-ff7f-4489-8cc6-53b4f5bc5120

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fae25791-ff7f-4489-8cc6-53b4f5bc5120
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d0a910b8f7af","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-fae25791-ff7f-4489-8cc6-53b4f5bc5120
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
Location: /v1/conversations/cnv_b1f866ef-7ed2-4b92-a181-360e6c572f31
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b1f866ef-7ed2-4b92-a181-360e6c572f31","subject":"Error contract","status":"open","region":"eu","participants":["qa-f29328d62a71","qa-d0a910b8f7af"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:12.413584364Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_b1f866ef-7ed2-4b92-a181-360e6c572f31/messages
correlation: qa-336d2c0f-8ad6-40fd-8b8e-80204edc471c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-336d2c0f-8ad6-40fd-8b8e-80204edc471c
Content-Type: application/json

--- request body ---
{"body":" "}

--- response: 422 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-336d2c0f-8ad6-40fd-8b8e-80204edc471c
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
Content-Length: 363

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations/cnv_b1f866ef-7ed2-4b92-a181-360e6c572f31/messages","correlationId":"qa-336d2c0f-8ad6-40fd-8b8e-80204edc471c","errors":[{"field":"body","message":"1-2000 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-237758b3-4daf-4b81-83bf-604f975048b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-237758b3-4daf-4b81-83bf-604f975048b0
Content-Type: application/json

--- request body ---
{"handle":"qa-d0a910b8f7af","password":"****"}

--- response: 200 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-237758b3-4daf-4b81-83bf-604f975048b0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 319
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3c94e86e-832e-42d3-8caa-87a7a7466bda"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-039be5d6-9937-42a5-950c-49d9cb5281f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-039be5d6-9937-42a5-950c-49d9cb5281f0
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-039be5d6-9937-42a5-950c-49d9cb5281f0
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
correlation: qa-038f4dcb-3e3b-42ae-aaaa-e7baacb98d58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-038f4dcb-3e3b-42ae-aaaa-e7baacb98d58
Content-Type: application/json

--- request body ---
{"handle":"qa-d0a910b8f7af","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-038f4dcb-3e3b-42ae-aaaa-e7baacb98d58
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-038f4dcb-3e3b-42ae-aaaa-e7baacb98d58"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-aa821357-0b5f-4960-8807-c82eac266f27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa821357-0b5f-4960-8807-c82eac266f27
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-aa821357-0b5f-4960-8807-c82eac266f27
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
correlation: qa-513b2408-9097-4f58-b167-22ad39dd5662

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-513b2408-9097-4f58-b167-22ad39dd5662
Content-Type: application/json

--- request body ---
{"handle":"qa-f29328d62a71","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-513b2408-9097-4f58-b167-22ad39dd5662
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-513b2408-9097-4f58-b167-22ad39dd5662"}
```
