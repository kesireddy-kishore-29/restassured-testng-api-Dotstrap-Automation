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
| 1 | `POST /v1/accounts` | 201 | 59 | `qa-2f1e0269-a9fd-40c0-88cc-9d39e3662f55` |
| 2 | `POST /v1/accounts` | 201 | 49 | `qa-8248be6d-be98-4874-a79c-1f8000f3ee4c` |
| 3 | `POST /v1/auth/token` | 200 | 84 | `qa-c8cf9406-f252-4d45-9d44-b7165d54e80c` |
| 4 | `POST /v1/conversations` | 201 | 36 | `qa-7842a525-3e41-4643-901d-d6e56ea5e5f4` |
| 5 | `PATCH /v1/accounts/me` | 400 | 44 | `qa-6b8dc408-59c8-404e-8b7e-708ed8d7800a` |
| 6 | `POST /v1/auth/token` | 200 | 42 | `qa-42a17963-1150-41fa-b0d5-0cf95dda8b7e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-38cf0b8b-749b-4d1e-8ca3-ad696057eccb` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-992cf245-6e4c-4fae-9fd9-89e672c231a3` |
| 9 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-499181eb-c943-4e0c-b6df-ac877f19bbc7` |
| 10 | `POST /v1/auth/token` | 401 | 38 | `qa-2d7643a9-e4e4-4ea9-a26d-49aed0af4d55` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2f1e0269-a9fd-40c0-88cc-9d39e3662f55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f1e0269-a9fd-40c0-88cc-9d39e3662f55
Content-Type: application/json

--- request body ---
{"handle":"qa-6242b1fdbf34","displayName":"QA 6242b1fdbf34","password":"****","region":"eu"}

--- response: 201 in 59 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f1e0269-a9fd-40c0-88cc-9d39e3662f55
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 498
RateLimit-Reset: 8
Location: /v1/accounts/qa-6242b1fdbf34
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2b220b7a-376f-45a3-8f3c-f05d3c6abfbf","handle":"qa-6242b1fdbf34","displayName":"QA 6242b1fdbf34","region":"eu","role":"user","createdAt":"2026-12-31T09:35:25.818198549Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8248be6d-be98-4874-a79c-1f8000f3ee4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8248be6d-be98-4874-a79c-1f8000f3ee4c
Content-Type: application/json

--- request body ---
{"handle":"qa-94cee440b05f","displayName":"QA 94cee440b05f","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-8248be6d-be98-4874-a79c-1f8000f3ee4c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 486
RateLimit-Reset: 8
Location: /v1/accounts/qa-94cee440b05f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_451bd076-142c-42d0-a3f0-5c4b951018d8","handle":"qa-94cee440b05f","displayName":"QA 94cee440b05f","region":"eu","role":"user","createdAt":"2026-12-31T09:35:25.913248933Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c8cf9406-f252-4d45-9d44-b7165d54e80c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8cf9406-f252-4d45-9d44-b7165d54e80c
Content-Type: application/json

--- request body ---
{"handle":"qa-6242b1fdbf34","password":"****"}

--- response: 200 in 84 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8cf9406-f252-4d45-9d44-b7165d54e80c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 473
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2b220b7a-376f-45a3-8f3c-f05d3c6abfbf"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7842a525-3e41-4643-901d-d6e56ea5e5f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7842a525-3e41-4643-901d-d6e56ea5e5f4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-94cee440b05f","subject":"Error contract","message":"Hi"}

--- response: 201 in 36 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-7842a525-3e41-4643-901d-d6e56ea5e5f4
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
Location: /v1/conversations/cnv_f2fcc8c7-17f9-4410-bbbd-ba51458c966c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f2fcc8c7-17f9-4410-bbbd-ba51458c966c","subject":"Error contract","status":"open","region":"eu","participants":["qa-6242b1fdbf34","qa-94cee440b05f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:26.104297511Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-6b8dc408-59c8-404e-8b7e-708ed8d7800a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b8dc408-59c8-404e-8b7e-708ed8d7800a
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 44 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6b8dc408-59c8-404e-8b7e-708ed8d7800a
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts/me","correlationId":"qa-6b8dc408-59c8-404e-8b7e-708ed8d7800a"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-42a17963-1150-41fa-b0d5-0cf95dda8b7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42a17963-1150-41fa-b0d5-0cf95dda8b7e
Content-Type: application/json

--- request body ---
{"handle":"qa-94cee440b05f","password":"****"}

--- response: 200 in 42 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-42a17963-1150-41fa-b0d5-0cf95dda8b7e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 457
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_451bd076-142c-42d0-a3f0-5c4b951018d8"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-38cf0b8b-749b-4d1e-8ca3-ad696057eccb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38cf0b8b-749b-4d1e-8ca3-ad696057eccb
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-38cf0b8b-749b-4d1e-8ca3-ad696057eccb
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
correlation: qa-992cf245-6e4c-4fae-9fd9-89e672c231a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-992cf245-6e4c-4fae-9fd9-89e672c231a3
Content-Type: application/json

--- request body ---
{"handle":"qa-94cee440b05f","password":"****"}

--- response: 401 in 17 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-992cf245-6e4c-4fae-9fd9-89e672c231a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 450
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-992cf245-6e4c-4fae-9fd9-89e672c231a3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-499181eb-c943-4e0c-b6df-ac877f19bbc7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-499181eb-c943-4e0c-b6df-ac877f19bbc7
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-499181eb-c943-4e0c-b6df-ac877f19bbc7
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
correlation: qa-2d7643a9-e4e4-4ea9-a26d-49aed0af4d55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d7643a9-e4e4-4ea9-a26d-49aed0af4d55
Content-Type: application/json

--- request body ---
{"handle":"qa-6242b1fdbf34","password":"****"}

--- response: 401 in 38 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2d7643a9-e4e4-4ea9-a26d-49aed0af4d55
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 437
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2d7643a9-e4e4-4ea9-a26d-49aed0af4d55"}
```
