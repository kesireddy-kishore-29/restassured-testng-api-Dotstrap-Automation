# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/admin/stats]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[16]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-53446721-4ecd-413e-b394-3785c2dc31aa` |
| 2 | `POST /v1/accounts` | 201 | 15 | `qa-e8cfc309-d70d-4ddf-a5b5-99fe65cf5857` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-1cb1fe94-30f7-45f4-885e-04bfd06caf29` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-a0c4fc05-026d-4297-ab38-ee815971a70e` |
| 5 | `GET /v1/admin/stats` | 503 | 13 | `qa-50d2cb63-5973-42b0-9872-a67d4f270eb5` |
| 6 | `POST /v1/auth/token` | 200 | 14 | `qa-93858ee6-cac1-4586-aa7e-d97b2c312796` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-a30c88da-bcad-4a77-a99f-3436989d53b7` |
| 8 | `POST /v1/auth/token` | 401 | 8 | `qa-02905bdc-9b82-40b1-818b-8789c76f49c5` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-45f628a0-e88e-44bc-a72b-0cb3a49407a4` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-271e4302-faa2-48b1-ad75-ece8190faa26` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-53446721-4ecd-413e-b394-3785c2dc31aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53446721-4ecd-413e-b394-3785c2dc31aa
Content-Type: application/json

--- request body ---
{"handle":"qa-61d9b1295f6a","displayName":"QA 61d9b1295f6a","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-53446721-4ecd-413e-b394-3785c2dc31aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 321
RateLimit-Reset: 7
Location: /v1/accounts/qa-61d9b1295f6a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d3e8430b-abd6-4b29-a793-72603dbd1e06","handle":"qa-61d9b1295f6a","displayName":"QA 61d9b1295f6a","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.416694495Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e8cfc309-d70d-4ddf-a5b5-99fe65cf5857

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8cfc309-d70d-4ddf-a5b5-99fe65cf5857
Content-Type: application/json

--- request body ---
{"handle":"qa-d621b0d5a688","displayName":"QA d621b0d5a688","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-e8cfc309-d70d-4ddf-a5b5-99fe65cf5857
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
Location: /v1/accounts/qa-d621b0d5a688
X-Served-Region: eu
Content-Length: 181

{"id":"acc_04267f16-740c-4bba-b9ec-cca83058f038","handle":"qa-d621b0d5a688","displayName":"QA d621b0d5a688","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.451585323Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1cb1fe94-30f7-45f4-885e-04bfd06caf29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1cb1fe94-30f7-45f4-885e-04bfd06caf29
Content-Type: application/json

--- request body ---
{"handle":"qa-61d9b1295f6a","password":"****"}

--- response: 200 in 22 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-1cb1fe94-30f7-45f4-885e-04bfd06caf29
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d3e8430b-abd6-4b29-a793-72603dbd1e06"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a0c4fc05-026d-4297-ab38-ee815971a70e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0c4fc05-026d-4297-ab38-ee815971a70e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d621b0d5a688","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-a0c4fc05-026d-4297-ab38-ee815971a70e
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
Location: /v1/conversations/cnv_6756c56b-e958-409c-8ee5-4d778152c356
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_6756c56b-e958-409c-8ee5-4d778152c356","subject":"Error contract","status":"open","region":"eu","participants":["qa-61d9b1295f6a","qa-d621b0d5a688"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:21.497259337Z"}
```

## 5. GET /v1/admin/stats

```text
#5 GET http://localhost:7070/v1/admin/stats
correlation: qa-50d2cb63-5973-42b0-9872-a67d4f270eb5

--- request headers ---
Accept: application/json
X-Fault-Key: d818ac26-ef03-4300-bf6a-c845b559cb4c
X-Fault: unavailable-once
X-Correlation-Id: qa-50d2cb63-5973-42b0-9872-a67d4f270eb5
Content-Type: application/json

--- response: 503 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-50d2cb63-5973-42b0-9872-a67d4f270eb5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/admin/stats","correlationId":"qa-50d2cb63-5973-42b0-9872-a67d4f270eb5"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-93858ee6-cac1-4586-aa7e-d97b2c312796

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93858ee6-cac1-4586-aa7e-d97b2c312796
Content-Type: application/json

--- request body ---
{"handle":"qa-d621b0d5a688","password":"****"}

--- response: 200 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-93858ee6-cac1-4586-aa7e-d97b2c312796
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 304
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_04267f16-740c-4bba-b9ec-cca83058f038"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a30c88da-bcad-4a77-a99f-3436989d53b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a30c88da-bcad-4a77-a99f-3436989d53b7
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a30c88da-bcad-4a77-a99f-3436989d53b7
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
correlation: qa-02905bdc-9b82-40b1-818b-8789c76f49c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02905bdc-9b82-40b1-818b-8789c76f49c5
Content-Type: application/json

--- request body ---
{"handle":"qa-d621b0d5a688","password":"****"}

--- response: 401 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-02905bdc-9b82-40b1-818b-8789c76f49c5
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-02905bdc-9b82-40b1-818b-8789c76f49c5"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-45f628a0-e88e-44bc-a72b-0cb3a49407a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45f628a0-e88e-44bc-a72b-0cb3a49407a4
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-45f628a0-e88e-44bc-a72b-0cb3a49407a4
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
correlation: qa-271e4302-faa2-48b1-ad75-ece8190faa26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-271e4302-faa2-48b1-ad75-ece8190faa26
Content-Type: application/json

--- request body ---
{"handle":"qa-61d9b1295f6a","password":"****"}

--- response: 401 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-271e4302-faa2-48b1-ad75-ece8190faa26
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 295
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-271e4302-faa2-48b1-ad75-ece8190faa26"}
```
