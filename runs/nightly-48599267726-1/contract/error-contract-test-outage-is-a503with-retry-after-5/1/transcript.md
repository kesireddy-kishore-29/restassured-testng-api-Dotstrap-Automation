# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/{handle}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[5]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 40 | `qa-ae96b6e7-6ef0-413b-a7ce-c8f90c82fb39` |
| 2 | `POST /v1/accounts` | 201 | 23 | `qa-68761771-b36e-4b92-a38c-b3d14cbfa1cf` |
| 3 | `POST /v1/auth/token` | 200 | 48 | `qa-1ad8f1cc-276d-4357-ad4a-6da1b0474ed1` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-e6a0bc1e-7cfd-4880-af91-d807bc789110` |
| 5 | `GET /v1/accounts/{handle}` | 503 | 14 | `qa-b12f76bf-6f3e-4e5b-91ed-a77a3f860a20` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-fa206380-eff0-4171-8f0d-ede89183d467` |
| 7 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-d18717cd-8501-4a38-b781-2da8c8308e67` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-ef781fa6-6d5f-447e-bd10-0c5989048577` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-b63b9b9f-7b42-4c9c-ae11-3eee8b77d3c8` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-12dcb738-cd3b-40a1-b8c7-453c1d494e0a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ae96b6e7-6ef0-413b-a7ce-c8f90c82fb39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae96b6e7-6ef0-413b-a7ce-c8f90c82fb39
Content-Type: application/json

--- request body ---
{"handle":"qa-168a016899f2","displayName":"QA 168a016899f2","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae96b6e7-6ef0-413b-a7ce-c8f90c82fb39
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 482
RateLimit-Reset: 7
Location: /v1/accounts/qa-168a016899f2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a1a4597a-96ad-4390-8cf4-500ab99f97f7","handle":"qa-168a016899f2","displayName":"QA 168a016899f2","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.520175040Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-68761771-b36e-4b92-a38c-b3d14cbfa1cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68761771-b36e-4b92-a38c-b3d14cbfa1cf
Content-Type: application/json

--- request body ---
{"handle":"qa-f4c5d49dd0c7","displayName":"QA f4c5d49dd0c7","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-68761771-b36e-4b92-a38c-b3d14cbfa1cf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 477
RateLimit-Reset: 7
Location: /v1/accounts/qa-f4c5d49dd0c7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6fbd50b8-97bb-41cd-a47c-fd96f1f6bc5b","handle":"qa-f4c5d49dd0c7","displayName":"QA f4c5d49dd0c7","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.552276179Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1ad8f1cc-276d-4357-ad4a-6da1b0474ed1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ad8f1cc-276d-4357-ad4a-6da1b0474ed1
Content-Type: application/json

--- request body ---
{"handle":"qa-168a016899f2","password":"****"}

--- response: 200 in 48 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ad8f1cc-276d-4357-ad4a-6da1b0474ed1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 469
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a1a4597a-96ad-4390-8cf4-500ab99f97f7"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e6a0bc1e-7cfd-4880-af91-d807bc789110

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6a0bc1e-7cfd-4880-af91-d807bc789110
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f4c5d49dd0c7","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6a0bc1e-7cfd-4880-af91-d807bc789110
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
Location: /v1/conversations/cnv_5f3c44f4-bb38-45f1-87c8-f8f55708691f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5f3c44f4-bb38-45f1-87c8-f8f55708691f","subject":"Error contract","status":"open","region":"eu","participants":["qa-168a016899f2","qa-f4c5d49dd0c7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:21.636735974Z"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-168a016899f2
correlation: qa-b12f76bf-6f3e-4e5b-91ed-a77a3f860a20

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: a06c1e5b-7bb0-4c3a-8ea3-d916912b955d
X-Correlation-Id: qa-b12f76bf-6f3e-4e5b-91ed-a77a3f860a20
Content-Type: application/json

--- response: 503 in 14 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b12f76bf-6f3e-4e5b-91ed-a77a3f860a20
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 272

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/qa-168a016899f2","correlationId":"qa-b12f76bf-6f3e-4e5b-91ed-a77a3f860a20"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fa206380-eff0-4171-8f0d-ede89183d467

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa206380-eff0-4171-8f0d-ede89183d467
Content-Type: application/json

--- request body ---
{"handle":"qa-f4c5d49dd0c7","password":"****"}

--- response: 200 in 32 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa206380-eff0-4171-8f0d-ede89183d467
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 445
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6fbd50b8-97bb-41cd-a47c-fd96f1f6bc5b"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d18717cd-8501-4a38-b781-2da8c8308e67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d18717cd-8501-4a38-b781-2da8c8308e67
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d18717cd-8501-4a38-b781-2da8c8308e67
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
correlation: qa-ef781fa6-6d5f-447e-bd10-0c5989048577

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef781fa6-6d5f-447e-bd10-0c5989048577
Content-Type: application/json

--- request body ---
{"handle":"qa-f4c5d49dd0c7","password":"****"}

--- response: 401 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ef781fa6-6d5f-447e-bd10-0c5989048577
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 439
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ef781fa6-6d5f-447e-bd10-0c5989048577"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b63b9b9f-7b42-4c9c-ae11-3eee8b77d3c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b63b9b9f-7b42-4c9c-ae11-3eee8b77d3c8
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b63b9b9f-7b42-4c9c-ae11-3eee8b77d3c8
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
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-12dcb738-cd3b-40a1-b8c7-453c1d494e0a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12dcb738-cd3b-40a1-b8c7-453c1d494e0a
Content-Type: application/json

--- request body ---
{"handle":"qa-168a016899f2","password":"****"}

--- response: 401 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-12dcb738-cd3b-40a1-b8c7-453c1d494e0a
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-12dcb738-cd3b-40a1-b8c7-453c1d494e0a"}
```
