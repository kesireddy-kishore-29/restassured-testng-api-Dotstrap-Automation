# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 40 | `qa-ae6f54f3-8f22-4d8b-b293-5bf59e4ee7e4` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-80573632-d4d5-4ce4-aa15-5378d85ac1a6` |
| 3 | `POST /v1/auth/token` | 200 | 34 | `qa-1cc6e6c0-e888-4ee5-89a8-e255653e545c` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-995660cc-9de0-4357-a111-aa12514a331b` |
| 5 | `POST /v1/auth/token` | 400 | 19 | `qa-03fd5bcb-f54f-4f6f-9f40-576c1fb40667` |
| 6 | `POST /v1/auth/token` | 200 | 64 | `qa-ef4f90d4-867a-48bf-9f86-385936704d58` |
| 7 | `DELETE /v1/accounts/me` | 204 | 34 | `qa-89fb9c4d-903e-4573-8ba6-2876951b643e` |
| 8 | `POST /v1/auth/token` | 401 | 26 | `qa-828e3a81-a8ae-48a8-b7e8-a6695260708c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-755d8f50-27c0-428d-b838-ea4bc5ddfd0d` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-55b7660e-8b77-41c4-a6d3-807bd9f69905` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ae6f54f3-8f22-4d8b-b293-5bf59e4ee7e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae6f54f3-8f22-4d8b-b293-5bf59e4ee7e4
Content-Type: application/json

--- request body ---
{"handle":"qa-a23e868069f5","displayName":"QA a23e868069f5","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae6f54f3-8f22-4d8b-b293-5bf59e4ee7e4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 9
Location: /v1/accounts/qa-a23e868069f5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_de15cdfe-80cd-486b-a9b3-10b2428d8621","handle":"qa-a23e868069f5","displayName":"QA a23e868069f5","region":"eu","role":"user","createdAt":"2026-12-13T16:11:38.305221060Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-80573632-d4d5-4ce4-aa15-5378d85ac1a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80573632-d4d5-4ce4-aa15-5378d85ac1a6
Content-Type: application/json

--- request body ---
{"handle":"qa-b88b5a2c7d9f","displayName":"QA b88b5a2c7d9f","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-80573632-d4d5-4ce4-aa15-5378d85ac1a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 9
Location: /v1/accounts/qa-b88b5a2c7d9f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e5a3be56-97bf-4fbb-bab1-db898a245ea1","handle":"qa-b88b5a2c7d9f","displayName":"QA b88b5a2c7d9f","region":"eu","role":"user","createdAt":"2026-12-13T16:11:38.358325890Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1cc6e6c0-e888-4ee5-89a8-e255653e545c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1cc6e6c0-e888-4ee5-89a8-e255653e545c
Content-Type: application/json

--- request body ---
{"handle":"qa-a23e868069f5","password":"****"}

--- response: 200 in 34 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-1cc6e6c0-e888-4ee5-89a8-e255653e545c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_de15cdfe-80cd-486b-a9b3-10b2428d8621"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-995660cc-9de0-4357-a111-aa12514a331b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-995660cc-9de0-4357-a111-aa12514a331b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b88b5a2c7d9f","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-995660cc-9de0-4357-a111-aa12514a331b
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
Location: /v1/conversations/cnv_61fee86d-0857-4222-92f9-dc03af0e428a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_61fee86d-0857-4222-92f9-dc03af0e428a","subject":"Error contract","status":"open","region":"eu","participants":["qa-a23e868069f5","qa-b88b5a2c7d9f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:38.479531327Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-03fd5bcb-f54f-4f6f-9f40-576c1fb40667

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03fd5bcb-f54f-4f6f-9f40-576c1fb40667
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 19 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-03fd5bcb-f54f-4f6f-9f40-576c1fb40667
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 549
RateLimit-Reset: 9
Content-Length: 255

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/auth/token","correlationId":"qa-03fd5bcb-f54f-4f6f-9f40-576c1fb40667"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ef4f90d4-867a-48bf-9f86-385936704d58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef4f90d4-867a-48bf-9f86-385936704d58
Content-Type: application/json

--- request body ---
{"handle":"qa-b88b5a2c7d9f","password":"****"}

--- response: 200 in 64 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef4f90d4-867a-48bf-9f86-385936704d58
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 513
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e5a3be56-97bf-4fbb-bab1-db898a245ea1"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-89fb9c4d-903e-4573-8ba6-2876951b643e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89fb9c4d-903e-4573-8ba6-2876951b643e
Content-Type: application/json

--- response: 204 in 34 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-89fb9c4d-903e-4573-8ba6-2876951b643e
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
correlation: qa-828e3a81-a8ae-48a8-b7e8-a6695260708c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-828e3a81-a8ae-48a8-b7e8-a6695260708c
Content-Type: application/json

--- request body ---
{"handle":"qa-b88b5a2c7d9f","password":"****"}

--- response: 401 in 26 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-828e3a81-a8ae-48a8-b7e8-a6695260708c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 499
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-828e3a81-a8ae-48a8-b7e8-a6695260708c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-755d8f50-27c0-428d-b838-ea4bc5ddfd0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-755d8f50-27c0-428d-b838-ea4bc5ddfd0d
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-755d8f50-27c0-428d-b838-ea4bc5ddfd0d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-55b7660e-8b77-41c4-a6d3-807bd9f69905

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55b7660e-8b77-41c4-a6d3-807bd9f69905
Content-Type: application/json

--- request body ---
{"handle":"qa-a23e868069f5","password":"****"}

--- response: 401 in 19 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-55b7660e-8b77-41c4-a6d3-807bd9f69905
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 492
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-55b7660e-8b77-41c4-a6d3-807bd9f69905"}
```
