# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[9]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-65f7b2c6-8ebe-403f-bd44-ace62b15a318` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-9c855776-ae62-4f77-bc3e-d02b60cfd457` |
| 3 | `POST /v1/auth/token` | 200 | 17 | `qa-d87250cd-8122-437f-9e12-f299b1afcca7` |
| 4 | `POST /v1/conversations` | 201 | 6 | `qa-9e1ef97f-e38a-41c2-abeb-0e890c8e8bf4` |
| 5 | `GET /v1/conversations/{id}/messages` | 503 | 19 | `qa-5ae5434d-427b-4167-826b-0db119fab89f` |
| 6 | `POST /v1/auth/token` | 200 | 40 | `qa-6ac9cece-3b53-46bb-a31d-f66f5809e858` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-89ed9cd6-64b0-493e-bc1a-cdb08a882ae8` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-5e5f3591-c4fc-4279-a8b2-97ef86f9f648` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-45388a4a-e6cc-4864-af5b-1105ba2fd44a` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-205c6dbc-8c7e-48e1-a930-47e887f47a29` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-65f7b2c6-8ebe-403f-bd44-ace62b15a318

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65f7b2c6-8ebe-403f-bd44-ace62b15a318
Content-Type: application/json

--- request body ---
{"handle":"qa-838836b88829","displayName":"QA 838836b88829","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-65f7b2c6-8ebe-403f-bd44-ace62b15a318
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 401
RateLimit-Reset: 8
Location: /v1/accounts/qa-838836b88829
X-Served-Region: eu
Content-Length: 181

{"id":"acc_72794090-e4bc-488a-910b-b2b49997b79d","handle":"qa-838836b88829","displayName":"QA 838836b88829","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.806805939Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9c855776-ae62-4f77-bc3e-d02b60cfd457

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c855776-ae62-4f77-bc3e-d02b60cfd457
Content-Type: application/json

--- request body ---
{"handle":"qa-6994ff13c779","displayName":"QA 6994ff13c779","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c855776-ae62-4f77-bc3e-d02b60cfd457
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 397
RateLimit-Reset: 8
Location: /v1/accounts/qa-6994ff13c779
X-Served-Region: eu
Content-Length: 181

{"id":"acc_88f60e9b-95fc-496d-b24a-19cdf34c6ef1","handle":"qa-6994ff13c779","displayName":"QA 6994ff13c779","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.845601448Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d87250cd-8122-437f-9e12-f299b1afcca7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d87250cd-8122-437f-9e12-f299b1afcca7
Content-Type: application/json

--- request body ---
{"handle":"qa-838836b88829","password":"****"}

--- response: 200 in 17 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-d87250cd-8122-437f-9e12-f299b1afcca7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 392
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_72794090-e4bc-488a-910b-b2b49997b79d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9e1ef97f-e38a-41c2-abeb-0e890c8e8bf4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e1ef97f-e38a-41c2-abeb-0e890c8e8bf4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6994ff13c779","subject":"Error contract","message":"Hi"}

--- response: 201 in 6 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e1ef97f-e38a-41c2-abeb-0e890c8e8bf4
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
Location: /v1/conversations/cnv_d5cd70ea-5e62-479a-8eee-90c27785201a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d5cd70ea-5e62-479a-8eee-90c27785201a","subject":"Error contract","status":"open","region":"eu","participants":["qa-838836b88829","qa-6994ff13c779"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:02.884101255Z"}
```

## 5. GET /v1/conversations/{id}/messages

```text
#5 GET http://localhost:7070/v1/conversations/cnv_d5cd70ea-5e62-479a-8eee-90c27785201a/messages
correlation: qa-5ae5434d-427b-4167-826b-0db119fab89f

--- request headers ---
Accept: application/json
X-Fault-Key: a89e9182-8592-49e4-a9ed-c0c17169fc96
X-Fault: unavailable-once
X-Correlation-Id: qa-5ae5434d-427b-4167-826b-0db119fab89f
Content-Type: application/json

--- response: 503 in 19 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5ae5434d-427b-4167-826b-0db119fab89f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_d5cd70ea-5e62-479a-8eee-90c27785201a/messages","correlationId":"qa-5ae5434d-427b-4167-826b-0db119fab89f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6ac9cece-3b53-46bb-a31d-f66f5809e858

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ac9cece-3b53-46bb-a31d-f66f5809e858
Content-Type: application/json

--- request body ---
{"handle":"qa-6994ff13c779","password":"****"}

--- response: 200 in 40 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ac9cece-3b53-46bb-a31d-f66f5809e858
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 375
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_88f60e9b-95fc-496d-b24a-19cdf34c6ef1"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-89ed9cd6-64b0-493e-bc1a-cdb08a882ae8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89ed9cd6-64b0-493e-bc1a-cdb08a882ae8
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-89ed9cd6-64b0-493e-bc1a-cdb08a882ae8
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
correlation: qa-5e5f3591-c4fc-4279-a8b2-97ef86f9f648

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e5f3591-c4fc-4279-a8b2-97ef86f9f648
Content-Type: application/json

--- request body ---
{"handle":"qa-6994ff13c779","password":"****"}

--- response: 401 in 18 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5e5f3591-c4fc-4279-a8b2-97ef86f9f648
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 365
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5e5f3591-c4fc-4279-a8b2-97ef86f9f648"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-45388a4a-e6cc-4864-af5b-1105ba2fd44a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45388a4a-e6cc-4864-af5b-1105ba2fd44a
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-45388a4a-e6cc-4864-af5b-1105ba2fd44a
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
correlation: qa-205c6dbc-8c7e-48e1-a930-47e887f47a29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-205c6dbc-8c7e-48e1-a930-47e887f47a29
Content-Type: application/json

--- request body ---
{"handle":"qa-838836b88829","password":"****"}

--- response: 401 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-205c6dbc-8c7e-48e1-a930-47e887f47a29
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-205c6dbc-8c7e-48e1-a930-47e887f47a29"}
```
