# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[6]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 40 | `qa-a2ff133f-f981-4d4b-b4d7-7b59039774c5` |
| 2 | `POST /v1/accounts` | 201 | 46 | `qa-da074f0f-49a8-47e3-9c9e-436372b40fda` |
| 3 | `POST /v1/auth/token` | 200 | 52 | `qa-da2daff4-3261-423f-9428-b569887d5ad7` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-7a6659b1-9976-47a1-95bf-79ff05387362` |
| 5 | `POST /v1/conversations` | 503 | 28 | `qa-4086068a-c44c-4cea-bbac-02a13a45e386` |
| 6 | `POST /v1/auth/token` | 200 | 44 | `qa-9ac34677-dd58-4f1d-9f4f-9d34982cb5ca` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-e0f9a645-b869-45e5-8088-5634590082cf` |
| 8 | `POST /v1/auth/token` | 401 | 57 | `qa-88e46182-154b-41ff-b660-73976beeaf59` |
| 9 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-d7078ea6-a083-4b97-928d-0d977308b37b` |
| 10 | `POST /v1/auth/token` | 401 | 27 | `qa-0a072cf1-f812-4c7e-8b4e-125b8d5f05d0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a2ff133f-f981-4d4b-b4d7-7b59039774c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2ff133f-f981-4d4b-b4d7-7b59039774c5
Content-Type: application/json

--- request body ---
{"handle":"qa-a61215682bdf","displayName":"QA a61215682bdf","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2ff133f-f981-4d4b-b4d7-7b59039774c5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 474
RateLimit-Reset: 7
Location: /v1/accounts/qa-a61215682bdf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4c1796fc-966a-417c-9eb9-e7a39c113169","handle":"qa-a61215682bdf","displayName":"QA a61215682bdf","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.619474152Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-da074f0f-49a8-47e3-9c9e-436372b40fda

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da074f0f-49a8-47e3-9c9e-436372b40fda
Content-Type: application/json

--- request body ---
{"handle":"qa-e2f5eda580b3","displayName":"QA e2f5eda580b3","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-da074f0f-49a8-47e3-9c9e-436372b40fda
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 462
RateLimit-Reset: 7
Location: /v1/accounts/qa-e2f5eda580b3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7f8ad8aa-9055-406f-9b4d-74cdd3491d82","handle":"qa-e2f5eda580b3","displayName":"QA e2f5eda580b3","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.690654134Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-da2daff4-3261-423f-9428-b569887d5ad7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da2daff4-3261-423f-9428-b569887d5ad7
Content-Type: application/json

--- request body ---
{"handle":"qa-a61215682bdf","password":"****"}

--- response: 200 in 52 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-da2daff4-3261-423f-9428-b569887d5ad7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 459
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4c1796fc-966a-417c-9eb9-e7a39c113169"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7a6659b1-9976-47a1-95bf-79ff05387362

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a6659b1-9976-47a1-95bf-79ff05387362
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e2f5eda580b3","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a6659b1-9976-47a1-95bf-79ff05387362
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
Location: /v1/conversations/cnv_3ff9a16b-05fd-4e36-b3c0-aa6d9a5e65dd
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3ff9a16b-05fd-4e36-b3c0-aa6d9a5e65dd","subject":"Error contract","status":"open","region":"eu","participants":["qa-a61215682bdf","qa-e2f5eda580b3"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:54.799773218Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-4086068a-c44c-4cea-bbac-02a13a45e386

--- request headers ---
Accept: application/json
X-Fault-Key: bbf886e7-e470-453e-b9c6-839aec51f09c
X-Fault: unavailable-once
X-Correlation-Id: qa-4086068a-c44c-4cea-bbac-02a13a45e386
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a61215682bdf","subject":"Probe","message":"Hi"}

--- response: 503 in 28 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4086068a-c44c-4cea-bbac-02a13a45e386
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-4086068a-c44c-4cea-bbac-02a13a45e386"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9ac34677-dd58-4f1d-9f4f-9d34982cb5ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ac34677-dd58-4f1d-9f4f-9d34982cb5ca
Content-Type: application/json

--- request body ---
{"handle":"qa-e2f5eda580b3","password":"****"}

--- response: 200 in 44 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ac34677-dd58-4f1d-9f4f-9d34982cb5ca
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7f8ad8aa-9055-406f-9b4d-74cdd3491d82"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e0f9a645-b869-45e5-8088-5634590082cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0f9a645-b869-45e5-8088-5634590082cf
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e0f9a645-b869-45e5-8088-5634590082cf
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
correlation: qa-88e46182-154b-41ff-b660-73976beeaf59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88e46182-154b-41ff-b660-73976beeaf59
Content-Type: application/json

--- request body ---
{"handle":"qa-e2f5eda580b3","password":"****"}

--- response: 401 in 57 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-88e46182-154b-41ff-b660-73976beeaf59
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 428
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-88e46182-154b-41ff-b660-73976beeaf59"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d7078ea6-a083-4b97-928d-0d977308b37b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7078ea6-a083-4b97-928d-0d977308b37b
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d7078ea6-a083-4b97-928d-0d977308b37b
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
correlation: qa-0a072cf1-f812-4c7e-8b4e-125b8d5f05d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a072cf1-f812-4c7e-8b4e-125b8d5f05d0
Content-Type: application/json

--- request body ---
{"handle":"qa-a61215682bdf","password":"****"}

--- response: 401 in 27 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0a072cf1-f812-4c7e-8b4e-125b8d5f05d0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 418
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0a072cf1-f812-4c7e-8b4e-125b8d5f05d0"}
```
