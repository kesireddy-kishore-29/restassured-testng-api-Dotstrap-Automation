# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[12]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 42 | `qa-808481d1-4d62-48f9-ae2e-93bd0bf006c8` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-3ea3f6d3-fbc2-43fa-981b-57a73581a099` |
| 3 | `POST /v1/auth/token` | 200 | 34 | `qa-59040d30-d412-4b61-a708-1e70b1d302c6` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-1e9e298e-6748-488f-b14c-80faf9b36400` |
| 5 | `POST /v1/conversations/{id}/close` | 503 | 24 | `qa-dbe901ef-bc66-434a-a358-1f79fa0c0b5f` |
| 6 | `POST /v1/auth/token` | 200 | 30 | `qa-ff7330f3-3a74-4033-9424-364563f94698` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-a5d37bd0-e2d7-4f3c-91cc-c530ac684f20` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-4fc483c9-5bbb-496f-9352-ccfd829bfdf8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 32 | `qa-d77a3c21-8f2c-4119-82e9-b3210e3027fa` |
| 10 | `POST /v1/auth/token` | 401 | 34 | `qa-cec55552-62b9-4665-b864-9ec8e040142d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-808481d1-4d62-48f9-ae2e-93bd0bf006c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-808481d1-4d62-48f9-ae2e-93bd0bf006c8
Content-Type: application/json

--- request body ---
{"handle":"qa-cb26cf2f7be1","displayName":"QA cb26cf2f7be1","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-808481d1-4d62-48f9-ae2e-93bd0bf006c8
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
Location: /v1/accounts/qa-cb26cf2f7be1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cf5ec627-e73c-4203-bac3-f284c21eae96","handle":"qa-cb26cf2f7be1","displayName":"QA cb26cf2f7be1","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.701800559Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3ea3f6d3-fbc2-43fa-981b-57a73581a099

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ea3f6d3-fbc2-43fa-981b-57a73581a099
Content-Type: application/json

--- request body ---
{"handle":"qa-21c4e6464351","displayName":"QA 21c4e6464351","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ea3f6d3-fbc2-43fa-981b-57a73581a099
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 379
RateLimit-Reset: 7
Location: /v1/accounts/qa-21c4e6464351
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5d4c9067-1032-4d05-8781-b939005508fc","handle":"qa-21c4e6464351","displayName":"QA 21c4e6464351","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.751820807Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-59040d30-d412-4b61-a708-1e70b1d302c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59040d30-d412-4b61-a708-1e70b1d302c6
Content-Type: application/json

--- request body ---
{"handle":"qa-cb26cf2f7be1","password":"****"}

--- response: 200 in 34 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-59040d30-d412-4b61-a708-1e70b1d302c6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 371
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cf5ec627-e73c-4203-bac3-f284c21eae96"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1e9e298e-6748-488f-b14c-80faf9b36400

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e9e298e-6748-488f-b14c-80faf9b36400
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-21c4e6464351","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e9e298e-6748-488f-b14c-80faf9b36400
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
Location: /v1/conversations/cnv_65410725-6a97-4149-8f4b-7d7c39e85fa9
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_65410725-6a97-4149-8f4b-7d7c39e85fa9","subject":"Error contract","status":"open","region":"eu","participants":["qa-cb26cf2f7be1","qa-21c4e6464351"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:20.829221876Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_65410725-6a97-4149-8f4b-7d7c39e85fa9/close
correlation: qa-dbe901ef-bc66-434a-a358-1f79fa0c0b5f

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 6180104f-6319-40ee-8316-2e5162fe5b01
X-Correlation-Id: qa-dbe901ef-bc66-434a-a358-1f79fa0c0b5f
Content-Type: application/json

--- response: 503 in 24 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dbe901ef-bc66-434a-a358-1f79fa0c0b5f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 308

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_65410725-6a97-4149-8f4b-7d7c39e85fa9/close","correlationId":"qa-dbe901ef-bc66-434a-a358-1f79fa0c0b5f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ff7330f3-3a74-4033-9424-364563f94698

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff7330f3-3a74-4033-9424-364563f94698
Content-Type: application/json

--- request body ---
{"handle":"qa-21c4e6464351","password":"****"}

--- response: 200 in 30 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff7330f3-3a74-4033-9424-364563f94698
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 357
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5d4c9067-1032-4d05-8781-b939005508fc"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a5d37bd0-e2d7-4f3c-91cc-c530ac684f20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5d37bd0-e2d7-4f3c-91cc-c530ac684f20
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a5d37bd0-e2d7-4f3c-91cc-c530ac684f20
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
correlation: qa-4fc483c9-5bbb-496f-9352-ccfd829bfdf8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fc483c9-5bbb-496f-9352-ccfd829bfdf8
Content-Type: application/json

--- request body ---
{"handle":"qa-21c4e6464351","password":"****"}

--- response: 401 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4fc483c9-5bbb-496f-9352-ccfd829bfdf8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 350
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4fc483c9-5bbb-496f-9352-ccfd829bfdf8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d77a3c21-8f2c-4119-82e9-b3210e3027fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d77a3c21-8f2c-4119-82e9-b3210e3027fa
Content-Type: application/json

--- response: 204 in 32 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d77a3c21-8f2c-4119-82e9-b3210e3027fa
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
correlation: qa-cec55552-62b9-4665-b864-9ec8e040142d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cec55552-62b9-4665-b864-9ec8e040142d
Content-Type: application/json

--- request body ---
{"handle":"qa-cb26cf2f7be1","password":"****"}

--- response: 401 in 34 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cec55552-62b9-4665-b864-9ec8e040142d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 342
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cec55552-62b9-4665-b864-9ec8e040142d"}
```
