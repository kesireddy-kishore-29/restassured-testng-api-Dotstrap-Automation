# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/accounts]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[1]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 532 | `qa-9e66ad4a-b3f1-4882-a3c5-0c6f4256e41a` |
| 2 | `POST /v1/accounts` | 201 | 78 | `qa-ad087e10-fd18-4779-980f-8858058c1259` |
| 3 | `POST /v1/auth/token` | 200 | 52 | `qa-5f560d15-2b2e-412d-903a-3b075c4d4c59` |
| 4 | `POST /v1/conversations` | 201 | 58 | `qa-9c51f786-a330-4960-9f44-d8ea52d57563` |
| 5 | `POST /v1/accounts` | 503 | 13 | `qa-7f385ca4-7422-4fa1-8e5c-8c1d70eb65a8` |
| 6 | `POST /v1/auth/token` | 200 | 82 | `qa-a748ca9e-cd70-4b7e-98a2-8da06435973c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-72071e53-57cb-4f43-9327-0e32a39bac5a` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-4b6508f2-101c-4c1b-beae-9a3f9d5cdd6c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 34 | `qa-218a663a-5580-48b0-9f59-984f568fa6ba` |
| 10 | `POST /v1/auth/token` | 401 | 22 | `qa-502d2536-d8c3-4068-a46f-0d040bc75b8b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9e66ad4a-b3f1-4882-a3c5-0c6f4256e41a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e66ad4a-b3f1-4882-a3c5-0c6f4256e41a
Content-Type: application/json

--- request body ---
{"handle":"qa-eb7a7d35d0e5","displayName":"QA eb7a7d35d0e5","password":"****","region":"eu"}

--- response: 201 in 532 ms ---
Date: Thu, 17 Dec 2026 08:35:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e66ad4a-b3f1-4882-a3c5-0c6f4256e41a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Location: /v1/accounts/qa-eb7a7d35d0e5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4d8c413a-4c13-4501-b7be-435ed77927b3","handle":"qa-eb7a7d35d0e5","displayName":"QA eb7a7d35d0e5","region":"eu","role":"user","createdAt":"2026-12-17T08:35:56.101848450Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ad087e10-fd18-4779-980f-8858058c1259

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad087e10-fd18-4779-980f-8858058c1259
Content-Type: application/json

--- request body ---
{"handle":"qa-bbafe59479fa","displayName":"QA bbafe59479fa","password":"****","region":"eu"}

--- response: 201 in 78 ms ---
Date: Thu, 17 Dec 2026 08:35:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad087e10-fd18-4779-980f-8858058c1259
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Location: /v1/accounts/qa-bbafe59479fa
X-Served-Region: eu
Content-Length: 181

{"id":"acc_233993fa-a40a-443d-b8cc-49cba94fb5f5","handle":"qa-bbafe59479fa","displayName":"QA bbafe59479fa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:56.806445525Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5f560d15-2b2e-412d-903a-3b075c4d4c59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f560d15-2b2e-412d-903a-3b075c4d4c59
Content-Type: application/json

--- request body ---
{"handle":"qa-eb7a7d35d0e5","password":"****"}

--- response: 200 in 52 ms ---
Date: Thu, 17 Dec 2026 08:35:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f560d15-2b2e-412d-903a-3b075c4d4c59
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4d8c413a-4c13-4501-b7be-435ed77927b3"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9c51f786-a330-4960-9f44-d8ea52d57563

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c51f786-a330-4960-9f44-d8ea52d57563
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bbafe59479fa","subject":"Error contract","message":"Hi"}

--- response: 201 in 58 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c51f786-a330-4960-9f44-d8ea52d57563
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
Location: /v1/conversations/cnv_c4ca3e39-c500-453b-85cd-c1ffc5c54ed2
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c4ca3e39-c500-453b-85cd-c1ffc5c54ed2","subject":"Error contract","status":"open","region":"eu","participants":["qa-eb7a7d35d0e5","qa-bbafe59479fa"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:57.049803209Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-7f385ca4-7422-4fa1-8e5c-8c1d70eb65a8

--- request headers ---
Accept: application/json
X-Fault-Key: 7f1921e6-6afc-4dbc-b802-0b889d600a88
X-Fault: unavailable-once
X-Correlation-Id: qa-7f385ca4-7422-4fa1-8e5c-8c1d70eb65a8
Content-Type: application/json

--- request body ---
{"handle":"qa-7a9358696c03","displayName":"QA 7a9358696c03","password":"****","region":"eu"}

--- response: 503 in 13 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7f385ca4-7422-4fa1-8e5c-8c1d70eb65a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 256

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts","correlationId":"qa-7f385ca4-7422-4fa1-8e5c-8c1d70eb65a8"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a748ca9e-cd70-4b7e-98a2-8da06435973c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a748ca9e-cd70-4b7e-98a2-8da06435973c
Content-Type: application/json

--- request body ---
{"handle":"qa-bbafe59479fa","password":"****"}

--- response: 200 in 82 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-a748ca9e-cd70-4b7e-98a2-8da06435973c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 545
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_233993fa-a40a-443d-b8cc-49cba94fb5f5"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-72071e53-57cb-4f43-9327-0e32a39bac5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72071e53-57cb-4f43-9327-0e32a39bac5a
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: text/plain
X-Correlation-Id: qa-72071e53-57cb-4f43-9327-0e32a39bac5a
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
correlation: qa-4b6508f2-101c-4c1b-beae-9a3f9d5cdd6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b6508f2-101c-4c1b-beae-9a3f9d5cdd6c
Content-Type: application/json

--- request body ---
{"handle":"qa-bbafe59479fa","password":"****"}

--- response: 401 in 21 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4b6508f2-101c-4c1b-beae-9a3f9d5cdd6c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 532
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4b6508f2-101c-4c1b-beae-9a3f9d5cdd6c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-218a663a-5580-48b0-9f59-984f568fa6ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-218a663a-5580-48b0-9f59-984f568fa6ba
Content-Type: application/json

--- response: 204 in 34 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: text/plain
X-Correlation-Id: qa-218a663a-5580-48b0-9f59-984f568fa6ba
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
correlation: qa-502d2536-d8c3-4068-a46f-0d040bc75b8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-502d2536-d8c3-4068-a46f-0d040bc75b8b
Content-Type: application/json

--- request body ---
{"handle":"qa-eb7a7d35d0e5","password":"****"}

--- response: 401 in 22 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-502d2536-d8c3-4068-a46f-0d040bc75b8b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 519
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-502d2536-d8c3-4068-a46f-0d040bc75b8b"}
```
