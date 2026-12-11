# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[2]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-fba026b5-6443-442e-8d57-da89e210fc3d` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-bed8e8bb-4556-4d7c-895e-a6016c0259e2` |
| 3 | `POST /v1/auth/token` | 200 | 40 | `qa-2da9347e-054f-4bf2-b234-e1fa17bd7716` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-d75c30a1-6781-4054-8616-8aa7f3d0bdc3` |
| 5 | `GET /v1/accounts/me` | 503 | 14 | `qa-bbfbe865-000a-4ce2-bd1a-02a0f93949ad` |
| 6 | `POST /v1/auth/token` | 200 | 55 | `qa-e8e2034f-339c-4042-8652-e5608f5fbed2` |
| 7 | `DELETE /v1/accounts/me` | 204 | 56 | `qa-21017592-9479-49b7-980a-06a2d998e408` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-b2f03858-728c-41bb-8b97-f7151e7d36ad` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-21fda49b-1a36-4ad5-b2ed-971d27b6ab7d` |
| 10 | `POST /v1/auth/token` | 401 | 7 | `qa-ed56e6cc-74d7-419c-acac-c4c97a674fdc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fba026b5-6443-442e-8d57-da89e210fc3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fba026b5-6443-442e-8d57-da89e210fc3d
Content-Type: application/json

--- request body ---
{"handle":"qa-3b946c5c78db","displayName":"QA 3b946c5c78db","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-fba026b5-6443-442e-8d57-da89e210fc3d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Location: /v1/accounts/qa-3b946c5c78db
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b9af9305-4140-4c47-82fc-da878673e86b","handle":"qa-3b946c5c78db","displayName":"QA 3b946c5c78db","region":"eu","role":"user","createdAt":"2026-12-05T10:53:48.224446785Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bed8e8bb-4556-4d7c-895e-a6016c0259e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bed8e8bb-4556-4d7c-895e-a6016c0259e2
Content-Type: application/json

--- request body ---
{"handle":"qa-6f25bf8dba14","displayName":"QA 6f25bf8dba14","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-bed8e8bb-4556-4d7c-895e-a6016c0259e2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 10
Location: /v1/accounts/qa-6f25bf8dba14
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2039384d-0ae1-4c35-a6de-bf23a16a68c6","handle":"qa-6f25bf8dba14","displayName":"QA 6f25bf8dba14","region":"eu","role":"user","createdAt":"2026-12-05T10:53:48.256222680Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2da9347e-054f-4bf2-b234-e1fa17bd7716

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2da9347e-054f-4bf2-b234-e1fa17bd7716
Content-Type: application/json

--- request body ---
{"handle":"qa-3b946c5c78db","password":"****"}

--- response: 200 in 40 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-2da9347e-054f-4bf2-b234-e1fa17bd7716
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b9af9305-4140-4c47-82fc-da878673e86b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d75c30a1-6781-4054-8616-8aa7f3d0bdc3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d75c30a1-6781-4054-8616-8aa7f3d0bdc3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6f25bf8dba14","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-d75c30a1-6781-4054-8616-8aa7f3d0bdc3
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
Location: /v1/conversations/cnv_578f12fb-261c-4f19-9b5f-f2a4a794453e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_578f12fb-261c-4f19-9b5f-f2a4a794453e","subject":"Error contract","status":"open","region":"eu","participants":["qa-3b946c5c78db","qa-6f25bf8dba14"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:48.367349277Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-bbfbe865-000a-4ce2-bd1a-02a0f93949ad

--- request headers ---
Accept: application/json
X-Fault-Key: 3fb9f79b-8e7c-4ce1-8af8-1b138741f04f
X-Fault: unavailable-once
X-Correlation-Id: qa-bbfbe865-000a-4ce2-bd1a-02a0f93949ad
Content-Type: application/json

--- response: 503 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bbfbe865-000a-4ce2-bd1a-02a0f93949ad
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-bbfbe865-000a-4ce2-bd1a-02a0f93949ad"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e8e2034f-339c-4042-8652-e5608f5fbed2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8e2034f-339c-4042-8652-e5608f5fbed2
Content-Type: application/json

--- request body ---
{"handle":"qa-6f25bf8dba14","password":"****"}

--- response: 200 in 55 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-e8e2034f-339c-4042-8652-e5608f5fbed2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 524
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2039384d-0ae1-4c35-a6de-bf23a16a68c6"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-21017592-9479-49b7-980a-06a2d998e408

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21017592-9479-49b7-980a-06a2d998e408
Content-Type: application/json

--- response: 204 in 56 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-21017592-9479-49b7-980a-06a2d998e408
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
correlation: qa-b2f03858-728c-41bb-8b97-f7151e7d36ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2f03858-728c-41bb-8b97-f7151e7d36ad
Content-Type: application/json

--- request body ---
{"handle":"qa-6f25bf8dba14","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b2f03858-728c-41bb-8b97-f7151e7d36ad
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 510
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b2f03858-728c-41bb-8b97-f7151e7d36ad"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-21fda49b-1a36-4ad5-b2ed-971d27b6ab7d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21fda49b-1a36-4ad5-b2ed-971d27b6ab7d
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-21fda49b-1a36-4ad5-b2ed-971d27b6ab7d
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
correlation: qa-ed56e6cc-74d7-419c-acac-c4c97a674fdc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed56e6cc-74d7-419c-acac-c4c97a674fdc
Content-Type: application/json

--- request body ---
{"handle":"qa-3b946c5c78db","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ed56e6cc-74d7-419c-acac-c4c97a674fdc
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ed56e6cc-74d7-419c-acac-c4c97a674fdc"}
```
