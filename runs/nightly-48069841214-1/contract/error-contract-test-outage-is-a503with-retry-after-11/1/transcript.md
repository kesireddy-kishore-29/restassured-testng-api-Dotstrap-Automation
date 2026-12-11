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
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-fe2b3eb1-9d66-4bad-aeca-deecce7670a7` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-6dba64d7-7541-491b-b0cd-194e418e8a07` |
| 3 | `POST /v1/auth/token` | 200 | 47 | `qa-592501b2-9b99-48db-b5ef-4134a93a2e5e` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-9477c3ec-0db3-4879-bd3e-267e595a5fc4` |
| 5 | `POST /v1/conversations/{id}/read` | 503 | 15 | `qa-ee4ab146-c602-4efd-8782-3e4a01eacb13` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-c0f2909e-f979-48be-a26f-89eafae12ebe` |
| 7 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-f0f32db2-1931-4e0a-8624-38535786d1c0` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-d2f1f31d-b93b-4530-aba8-cb509ed99985` |
| 9 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-7b171514-9dcd-4d61-975c-bc8ffaae0556` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-5789f17a-4948-43d3-a90f-08ea1faa7099` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fe2b3eb1-9d66-4bad-aeca-deecce7670a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe2b3eb1-9d66-4bad-aeca-deecce7670a7
Content-Type: application/json

--- request body ---
{"handle":"qa-10a02db866e8","displayName":"QA 10a02db866e8","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe2b3eb1-9d66-4bad-aeca-deecce7670a7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 398
RateLimit-Reset: 7
Location: /v1/accounts/qa-10a02db866e8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fd60a336-2c86-4a10-a06f-7422e4ea5fb5","handle":"qa-10a02db866e8","displayName":"QA 10a02db866e8","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.978423356Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6dba64d7-7541-491b-b0cd-194e418e8a07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6dba64d7-7541-491b-b0cd-194e418e8a07
Content-Type: application/json

--- request body ---
{"handle":"qa-a860451cc74d","displayName":"QA a860451cc74d","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-6dba64d7-7541-491b-b0cd-194e418e8a07
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 393
RateLimit-Reset: 7
Location: /v1/accounts/qa-a860451cc74d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_19b5b525-ab17-4f73-adb8-dc9647799abb","handle":"qa-a860451cc74d","displayName":"QA a860451cc74d","region":"eu","role":"user","createdAt":"2026-12-08T13:25:20.019941896Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-592501b2-9b99-48db-b5ef-4134a93a2e5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-592501b2-9b99-48db-b5ef-4134a93a2e5e
Content-Type: application/json

--- request body ---
{"handle":"qa-10a02db866e8","password":"****"}

--- response: 200 in 47 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-592501b2-9b99-48db-b5ef-4134a93a2e5e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 386
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fd60a336-2c86-4a10-a06f-7422e4ea5fb5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9477c3ec-0db3-4879-bd3e-267e595a5fc4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9477c3ec-0db3-4879-bd3e-267e595a5fc4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a860451cc74d","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-9477c3ec-0db3-4879-bd3e-267e595a5fc4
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
Location: /v1/conversations/cnv_67cce71c-a0b5-4252-9ad2-51ff9806e82f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_67cce71c-a0b5-4252-9ad2-51ff9806e82f","subject":"Error contract","status":"open","region":"eu","participants":["qa-10a02db866e8","qa-a860451cc74d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:20.117296018Z"}
```

## 5. POST /v1/conversations/{id}/read

```text
#5 POST http://localhost:7070/v1/conversations/cnv_67cce71c-a0b5-4252-9ad2-51ff9806e82f/read
correlation: qa-ee4ab146-c602-4efd-8782-3e4a01eacb13

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 11abb8fb-7ac1-49d9-a898-cf813577c307
X-Correlation-Id: qa-ee4ab146-c602-4efd-8782-3e4a01eacb13
Content-Type: application/json

--- response: 503 in 15 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ee4ab146-c602-4efd-8782-3e4a01eacb13
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 307

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_67cce71c-a0b5-4252-9ad2-51ff9806e82f/read","correlationId":"qa-ee4ab146-c602-4efd-8782-3e4a01eacb13"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c0f2909e-f979-48be-a26f-89eafae12ebe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0f2909e-f979-48be-a26f-89eafae12ebe
Content-Type: application/json

--- request body ---
{"handle":"qa-a860451cc74d","password":"****"}

--- response: 200 in 28 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0f2909e-f979-48be-a26f-89eafae12ebe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 373
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_19b5b525-ab17-4f73-adb8-dc9647799abb"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f0f32db2-1931-4e0a-8624-38535786d1c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0f32db2-1931-4e0a-8624-38535786d1c0
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f0f32db2-1931-4e0a-8624-38535786d1c0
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
correlation: qa-d2f1f31d-b93b-4530-aba8-cb509ed99985

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2f1f31d-b93b-4530-aba8-cb509ed99985
Content-Type: application/json

--- request body ---
{"handle":"qa-a860451cc74d","password":"****"}

--- response: 401 in 21 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d2f1f31d-b93b-4530-aba8-cb509ed99985
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 364
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d2f1f31d-b93b-4530-aba8-cb509ed99985"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7b171514-9dcd-4d61-975c-bc8ffaae0556

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b171514-9dcd-4d61-975c-bc8ffaae0556
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7b171514-9dcd-4d61-975c-bc8ffaae0556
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
correlation: qa-5789f17a-4948-43d3-a90f-08ea1faa7099

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5789f17a-4948-43d3-a90f-08ea1faa7099
Content-Type: application/json

--- request body ---
{"handle":"qa-10a02db866e8","password":"****"}

--- response: 401 in 15 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5789f17a-4948-43d3-a90f-08ea1faa7099
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 354
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5789f17a-4948-43d3-a90f-08ea1faa7099"}
```
