# Transcript: The administrator gets the service statistics

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#theAdministratorGetsTheStatistics` |
| Features | FEAT-AUTHZ-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-b78751c9-6e59-45d0-843f-6e7dadaa01d2` |
| 2 | `POST /v1/accounts` | 201 | 8 | `qa-53add0f0-f342-4363-8423-65b89379b9b2` |
| 3 | `POST /v1/auth/token` | 200 | 7 | `qa-50b5a275-f5ee-49a0-ad40-9b44a7c5e15c` |
| 4 | `POST /v1/conversations` | 201 | 5 | `qa-34845b3e-db7e-4507-984b-1511f07070bf` |
| 5 | `POST /v1/auth/token` | 200 | 11 | `qa-b33aef64-6ff5-4034-9718-326bce8cbf84` |
| 6 | `GET /v1/admin/stats` | 200 | 14 | `qa-f5f35116-f0bf-4142-b83e-2ff46735f003` |
| 7 | `POST /v1/auth/token` | 200 | 9 | `qa-3866b748-a6ee-4553-992d-fcd70a34c935` |
| 8 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-8fa3c4b3-bd33-47e0-9bbf-5af4c9e7822a` |
| 9 | `POST /v1/auth/token` | 401 | 10 | `qa-1f06ea14-317b-487b-8c13-c0569cd224e1` |
| 10 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-9fe317ab-825d-401d-ae26-f89dfea77ceb` |
| 11 | `POST /v1/auth/token` | 401 | 4 | `qa-2fd8ff65-01eb-4d01-b09b-c1ecedb2e154` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b78751c9-6e59-45d0-843f-6e7dadaa01d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b78751c9-6e59-45d0-843f-6e7dadaa01d2
Content-Type: application/json

--- request body ---
{"handle":"qa-8a4f053bb37a","displayName":"QA 8a4f053bb37a","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-b78751c9-6e59-45d0-843f-6e7dadaa01d2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 320
RateLimit-Reset: 7
Location: /v1/accounts/qa-8a4f053bb37a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9d0f6eb8-82f6-4487-a643-aeef8636daa0","handle":"qa-8a4f053bb37a","displayName":"QA 8a4f053bb37a","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.901899983Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-53add0f0-f342-4363-8423-65b89379b9b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53add0f0-f342-4363-8423-65b89379b9b2
Content-Type: application/json

--- request body ---
{"handle":"qa-2e5a43ccf6b7","displayName":"QA 2e5a43ccf6b7","password":"****","region":"eu"}

--- response: 201 in 8 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-53add0f0-f342-4363-8423-65b89379b9b2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 318
RateLimit-Reset: 7
Location: /v1/accounts/qa-2e5a43ccf6b7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b01e5cd0-dcfb-4350-92cc-c96c75355b21","handle":"qa-2e5a43ccf6b7","displayName":"QA 2e5a43ccf6b7","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.915662475Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-50b5a275-f5ee-49a0-ad40-9b44a7c5e15c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50b5a275-f5ee-49a0-ad40-9b44a7c5e15c
Content-Type: application/json

--- request body ---
{"handle":"qa-8a4f053bb37a","password":"****"}

--- response: 200 in 7 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-50b5a275-f5ee-49a0-ad40-9b44a7c5e15c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 316
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9d0f6eb8-82f6-4487-a643-aeef8636daa0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-34845b3e-db7e-4507-984b-1511f07070bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34845b3e-db7e-4507-984b-1511f07070bf
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2e5a43ccf6b7","subject":"Error contract","message":"Hi"}

--- response: 201 in 5 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-34845b3e-db7e-4507-984b-1511f07070bf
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
Location: /v1/conversations/cnv_af0107fc-96a8-4865-a454-34792cea525a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_af0107fc-96a8-4865-a454-34792cea525a","subject":"Error contract","status":"open","region":"eu","participants":["qa-8a4f053bb37a","qa-2e5a43ccf6b7"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:01.943168407Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-b33aef64-6ff5-4034-9718-326bce8cbf84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b33aef64-6ff5-4034-9718-326bce8cbf84
Content-Type: application/json

--- request body ---
{"handle":"admin","password":"****"}

--- response: 200 in 11 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-b33aef64-6ff5-4034-9718-326bce8cbf84
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 312
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_57d35d56-d666-44ba-81be-1c0daff93add"}
```

## 6. GET /v1/admin/stats

```text
#6 GET http://localhost:7070/v1/admin/stats
correlation: qa-f5f35116-f0bf-4142-b83e-2ff46735f003

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5f35116-f0bf-4142-b83e-2ff46735f003
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-f5f35116-f0bf-4142-b83e-2ff46735f003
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
Content-Length: 46

{"accounts":5,"conversations":2,"purchases":0}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-3866b748-a6ee-4553-992d-fcd70a34c935

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3866b748-a6ee-4553-992d-fcd70a34c935
Content-Type: application/json

--- request body ---
{"handle":"qa-2e5a43ccf6b7","password":"****"}

--- response: 200 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-3866b748-a6ee-4553-992d-fcd70a34c935
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 301
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b01e5cd0-dcfb-4350-92cc-c96c75355b21"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8fa3c4b3-bd33-47e0-9bbf-5af4c9e7822a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fa3c4b3-bd33-47e0-9bbf-5af4c9e7822a
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8fa3c4b3-bd33-47e0-9bbf-5af4c9e7822a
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-1f06ea14-317b-487b-8c13-c0569cd224e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f06ea14-317b-487b-8c13-c0569cd224e1
Content-Type: application/json

--- request body ---
{"handle":"qa-2e5a43ccf6b7","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1f06ea14-317b-487b-8c13-c0569cd224e1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 296
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1f06ea14-317b-487b-8c13-c0569cd224e1"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9fe317ab-825d-401d-ae26-f89dfea77ceb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9fe317ab-825d-401d-ae26-f89dfea77ceb
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9fe317ab-825d-401d-ae26-f89dfea77ceb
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-2fd8ff65-01eb-4d01-b09b-c1ecedb2e154

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fd8ff65-01eb-4d01-b09b-c1ecedb2e154
Content-Type: application/json

--- request body ---
{"handle":"qa-8a4f053bb37a","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2fd8ff65-01eb-4d01-b09b-c1ecedb2e154
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 292
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2fd8ff65-01eb-4d01-b09b-c1ecedb2e154"}
```
