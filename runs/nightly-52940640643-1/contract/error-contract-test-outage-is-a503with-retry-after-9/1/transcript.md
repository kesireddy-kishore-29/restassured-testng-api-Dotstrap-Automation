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
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-114f28fb-bebf-4dd7-b0ce-c1fb47266d7d` |
| 2 | `POST /v1/accounts` | 201 | 34 | `qa-8cdee74e-6e27-4b34-9fe9-9dc266fa19ef` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-172a1f39-6858-4bb9-bdf5-374efccc89f8` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-ab7118db-717b-48b3-bfa8-8ad853238f7e` |
| 5 | `GET /v1/conversations/{id}/messages` | 503 | 23 | `qa-a503f788-9964-4da0-a298-a5b9ad305c2f` |
| 6 | `POST /v1/auth/token` | 200 | 42 | `qa-0dccf93a-e05f-41fd-9778-5cd61cf71767` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-077b4a66-c92c-4474-863e-cef0413ee298` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-170c635b-544d-44d9-b370-83b3ada0c9ff` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-22529483-3f3f-43fb-bc6a-ff1626fae5eb` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-06814317-f691-4ade-ba25-e6c66fbce9aa` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-114f28fb-bebf-4dd7-b0ce-c1fb47266d7d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-114f28fb-bebf-4dd7-b0ce-c1fb47266d7d
Content-Type: application/json

--- request body ---
{"handle":"qa-e7bd333ba4dd","displayName":"QA e7bd333ba4dd","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-114f28fb-bebf-4dd7-b0ce-c1fb47266d7d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 433
RateLimit-Reset: 7
Location: /v1/accounts/qa-e7bd333ba4dd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bce68a8c-8c32-4670-b8c2-27761cdb51fb","handle":"qa-e7bd333ba4dd","displayName":"QA e7bd333ba4dd","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.551334370Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8cdee74e-6e27-4b34-9fe9-9dc266fa19ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8cdee74e-6e27-4b34-9fe9-9dc266fa19ef
Content-Type: application/json

--- request body ---
{"handle":"qa-34e34c33ffce","displayName":"QA 34e34c33ffce","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-8cdee74e-6e27-4b34-9fe9-9dc266fa19ef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 426
RateLimit-Reset: 7
Location: /v1/accounts/qa-34e34c33ffce
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b203a5b9-d981-4d3b-b9c3-f602421b8587","handle":"qa-34e34c33ffce","displayName":"QA 34e34c33ffce","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.598945829Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-172a1f39-6858-4bb9-bdf5-374efccc89f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-172a1f39-6858-4bb9-bdf5-374efccc89f8
Content-Type: application/json

--- request body ---
{"handle":"qa-e7bd333ba4dd","password":"****"}

--- response: 200 in 37 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-172a1f39-6858-4bb9-bdf5-374efccc89f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 421
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bce68a8c-8c32-4670-b8c2-27761cdb51fb"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ab7118db-717b-48b3-bfa8-8ad853238f7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab7118db-717b-48b3-bfa8-8ad853238f7e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-34e34c33ffce","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab7118db-717b-48b3-bfa8-8ad853238f7e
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
Location: /v1/conversations/cnv_36a45a1f-243d-48c5-a54a-0b9747b6854d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_36a45a1f-243d-48c5-a54a-0b9747b6854d","subject":"Error contract","status":"open","region":"eu","participants":["qa-e7bd333ba4dd","qa-34e34c33ffce"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:26.696660853Z"}
```

## 5. GET /v1/conversations/{id}/messages

```text
#5 GET http://localhost:7070/v1/conversations/cnv_36a45a1f-243d-48c5-a54a-0b9747b6854d/messages
correlation: qa-a503f788-9964-4da0-a298-a5b9ad305c2f

--- request headers ---
Accept: application/json
X-Fault-Key: 85c7c22b-32b5-4ce3-a129-66efd104f5e2
X-Fault: unavailable-once
X-Correlation-Id: qa-a503f788-9964-4da0-a298-a5b9ad305c2f
Content-Type: application/json

--- response: 503 in 23 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a503f788-9964-4da0-a298-a5b9ad305c2f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_36a45a1f-243d-48c5-a54a-0b9747b6854d/messages","correlationId":"qa-a503f788-9964-4da0-a298-a5b9ad305c2f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0dccf93a-e05f-41fd-9778-5cd61cf71767

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0dccf93a-e05f-41fd-9778-5cd61cf71767
Content-Type: application/json

--- request body ---
{"handle":"qa-34e34c33ffce","password":"****"}

--- response: 200 in 42 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-0dccf93a-e05f-41fd-9778-5cd61cf71767
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 403
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b203a5b9-d981-4d3b-b9c3-f602421b8587"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-077b4a66-c92c-4474-863e-cef0413ee298

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-077b4a66-c92c-4474-863e-cef0413ee298
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-077b4a66-c92c-4474-863e-cef0413ee298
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
correlation: qa-170c635b-544d-44d9-b370-83b3ada0c9ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-170c635b-544d-44d9-b370-83b3ada0c9ff
Content-Type: application/json

--- request body ---
{"handle":"qa-34e34c33ffce","password":"****"}

--- response: 401 in 18 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-170c635b-544d-44d9-b370-83b3ada0c9ff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 397
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-170c635b-544d-44d9-b370-83b3ada0c9ff"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-22529483-3f3f-43fb-bc6a-ff1626fae5eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22529483-3f3f-43fb-bc6a-ff1626fae5eb
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-22529483-3f3f-43fb-bc6a-ff1626fae5eb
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
correlation: qa-06814317-f691-4ade-ba25-e6c66fbce9aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06814317-f691-4ade-ba25-e6c66fbce9aa
Content-Type: application/json

--- request body ---
{"handle":"qa-e7bd333ba4dd","password":"****"}

--- response: 401 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-06814317-f691-4ade-ba25-e6c66fbce9aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 390
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-06814317-f691-4ade-ba25-e6c66fbce9aa"}
```
