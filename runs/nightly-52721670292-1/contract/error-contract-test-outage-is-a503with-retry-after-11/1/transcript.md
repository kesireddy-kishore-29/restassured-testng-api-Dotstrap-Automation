# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[11]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-7131a875-086b-42cc-acc4-57d1ccfa40ce` |
| 2 | `POST /v1/accounts` | 201 | 34 | `qa-9758f79f-aa8f-4eb0-90d6-b55bf5d84977` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-3a22db4b-db1e-4fa1-abf6-108f8ccd29d3` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-55fde48f-2dbc-4405-8162-2ed2cd235f64` |
| 5 | `POST /v1/conversations/{id}/read` | 503 | 17 | `qa-ff9fd55f-be0c-46f9-b323-0eb8737b0db8` |
| 6 | `POST /v1/auth/token` | 200 | 47 | `qa-ac493f6b-ea13-4c51-9d4f-365b1a707ed5` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-142b96a9-d4f0-41c9-a82f-86b2ab84daa3` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-40f5c76b-97ce-4a32-9300-f0630bfb08de` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-c18fb17f-91ef-4ced-8cd3-4549282eb61b` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-bc323619-2021-43e3-a5f1-b70f751b746f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7131a875-086b-42cc-acc4-57d1ccfa40ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7131a875-086b-42cc-acc4-57d1ccfa40ce
Content-Type: application/json

--- request body ---
{"handle":"qa-e7764664bdaa","displayName":"QA e7764664bdaa","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-7131a875-086b-42cc-acc4-57d1ccfa40ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 428
RateLimit-Reset: 8
Location: /v1/accounts/qa-e7764664bdaa
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b2ac8288-127a-477d-aba7-8df2e0b8264e","handle":"qa-e7764664bdaa","displayName":"QA e7764664bdaa","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.604266730Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9758f79f-aa8f-4eb0-90d6-b55bf5d84977

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9758f79f-aa8f-4eb0-90d6-b55bf5d84977
Content-Type: application/json

--- request body ---
{"handle":"qa-a7358275fb12","displayName":"QA a7358275fb12","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-9758f79f-aa8f-4eb0-90d6-b55bf5d84977
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 419
RateLimit-Reset: 8
Location: /v1/accounts/qa-a7358275fb12
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0d2551c6-0aaf-49dc-9320-4b4e0933782a","handle":"qa-a7358275fb12","displayName":"QA a7358275fb12","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.663746607Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3a22db4b-db1e-4fa1-abf6-108f8ccd29d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a22db4b-db1e-4fa1-abf6-108f8ccd29d3
Content-Type: application/json

--- request body ---
{"handle":"qa-e7764664bdaa","password":"****"}

--- response: 200 in 28 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a22db4b-db1e-4fa1-abf6-108f8ccd29d3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 413
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b2ac8288-127a-477d-aba7-8df2e0b8264e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-55fde48f-2dbc-4405-8162-2ed2cd235f64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55fde48f-2dbc-4405-8162-2ed2cd235f64
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a7358275fb12","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-55fde48f-2dbc-4405-8162-2ed2cd235f64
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
Location: /v1/conversations/cnv_df4294e6-aa8c-4333-9285-5e804aef44e9
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_df4294e6-aa8c-4333-9285-5e804aef44e9","subject":"Error contract","status":"open","region":"eu","participants":["qa-e7764664bdaa","qa-a7358275fb12"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:18.723786970Z"}
```

## 5. POST /v1/conversations/{id}/read

```text
#5 POST http://localhost:7070/v1/conversations/cnv_df4294e6-aa8c-4333-9285-5e804aef44e9/read
correlation: qa-ff9fd55f-be0c-46f9-b323-0eb8737b0db8

--- request headers ---
Accept: application/json
X-Fault-Key: fcef65e3-94d1-4c92-bf7f-6d4e767492f7
X-Fault: unavailable-once
X-Correlation-Id: qa-ff9fd55f-be0c-46f9-b323-0eb8737b0db8
Content-Type: application/json

--- response: 503 in 17 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ff9fd55f-be0c-46f9-b323-0eb8737b0db8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 307

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_df4294e6-aa8c-4333-9285-5e804aef44e9/read","correlationId":"qa-ff9fd55f-be0c-46f9-b323-0eb8737b0db8"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ac493f6b-ea13-4c51-9d4f-365b1a707ed5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac493f6b-ea13-4c51-9d4f-365b1a707ed5
Content-Type: application/json

--- request body ---
{"handle":"qa-a7358275fb12","password":"****"}

--- response: 200 in 47 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac493f6b-ea13-4c51-9d4f-365b1a707ed5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 396
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0d2551c6-0aaf-49dc-9320-4b4e0933782a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-142b96a9-d4f0-41c9-a82f-86b2ab84daa3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-142b96a9-d4f0-41c9-a82f-86b2ab84daa3
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-142b96a9-d4f0-41c9-a82f-86b2ab84daa3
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
correlation: qa-40f5c76b-97ce-4a32-9300-f0630bfb08de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40f5c76b-97ce-4a32-9300-f0630bfb08de
Content-Type: application/json

--- request body ---
{"handle":"qa-a7358275fb12","password":"****"}

--- response: 401 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-40f5c76b-97ce-4a32-9300-f0630bfb08de
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 380
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-40f5c76b-97ce-4a32-9300-f0630bfb08de"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c18fb17f-91ef-4ced-8cd3-4549282eb61b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c18fb17f-91ef-4ced-8cd3-4549282eb61b
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c18fb17f-91ef-4ced-8cd3-4549282eb61b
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
correlation: qa-bc323619-2021-43e3-a5f1-b70f751b746f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc323619-2021-43e3-a5f1-b70f751b746f
Content-Type: application/json

--- request body ---
{"handle":"qa-e7764664bdaa","password":"****"}

--- response: 401 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bc323619-2021-43e3-a5f1-b70f751b746f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 372
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bc323619-2021-43e3-a5f1-b70f751b746f"}
```
