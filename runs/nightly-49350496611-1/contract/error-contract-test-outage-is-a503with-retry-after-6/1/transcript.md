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
| 1 | `POST /v1/accounts` | 201 | 41 | `qa-7d184a12-bde5-4231-99ad-5fc549565e6a` |
| 2 | `POST /v1/accounts` | 201 | 50 | `qa-327c9d04-507a-4f71-b47c-7e1b0e7a78d8` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-fa09fb2d-c3a1-4b14-8003-56685ae7bc0e` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-0b94e1ff-289e-4c03-9687-c39bda65ca00` |
| 5 | `POST /v1/conversations` | 503 | 14 | `qa-962c09d5-d448-4b40-bee2-a30edee6a9b5` |
| 6 | `POST /v1/auth/token` | 200 | 25 | `qa-baaed855-658b-4cc3-9758-55bc7bd534aa` |
| 7 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-775fdf16-0fb6-48b4-8ee6-5160c1c742be` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-4de8d83d-7c25-441f-8579-891abb73ab07` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-a45076c7-0e43-4f22-9055-12066df521d5` |
| 10 | `POST /v1/auth/token` | 401 | 5 | `qa-b4d0ead1-e482-49a6-8e89-e9a06f95c0c0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7d184a12-bde5-4231-99ad-5fc549565e6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d184a12-bde5-4231-99ad-5fc549565e6a
Content-Type: application/json

--- request body ---
{"handle":"qa-abaadab76e3b","displayName":"QA abaadab76e3b","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d184a12-bde5-4231-99ad-5fc549565e6a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 472
RateLimit-Reset: 9
Location: /v1/accounts/qa-abaadab76e3b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_658cacf9-7c36-4a9c-b94c-7215d06168e1","handle":"qa-abaadab76e3b","displayName":"QA abaadab76e3b","region":"eu","role":"user","createdAt":"2026-12-14T17:40:23.970550817Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-327c9d04-507a-4f71-b47c-7e1b0e7a78d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-327c9d04-507a-4f71-b47c-7e1b0e7a78d8
Content-Type: application/json

--- request body ---
{"handle":"qa-ca26e55341ab","displayName":"QA ca26e55341ab","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-327c9d04-507a-4f71-b47c-7e1b0e7a78d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 458
RateLimit-Reset: 9
Location: /v1/accounts/qa-ca26e55341ab
X-Served-Region: eu
Content-Length: 181

{"id":"acc_72e8a7cd-3933-45e6-96fe-4cd7ffaeb0a5","handle":"qa-ca26e55341ab","displayName":"QA ca26e55341ab","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.026530229Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-fa09fb2d-c3a1-4b14-8003-56685ae7bc0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa09fb2d-c3a1-4b14-8003-56685ae7bc0e
Content-Type: application/json

--- request body ---
{"handle":"qa-abaadab76e3b","password":"****"}

--- response: 200 in 27 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa09fb2d-c3a1-4b14-8003-56685ae7bc0e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 452
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_658cacf9-7c36-4a9c-b94c-7215d06168e1"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0b94e1ff-289e-4c03-9687-c39bda65ca00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b94e1ff-289e-4c03-9687-c39bda65ca00
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ca26e55341ab","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b94e1ff-289e-4c03-9687-c39bda65ca00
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
Location: /v1/conversations/cnv_c8b4ecf6-e08f-43bb-831b-763735939611
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c8b4ecf6-e08f-43bb-831b-763735939611","subject":"Error contract","status":"open","region":"eu","participants":["qa-abaadab76e3b","qa-ca26e55341ab"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:24.110621970Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-962c09d5-d448-4b40-bee2-a30edee6a9b5

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: c04e0bc2-dac8-4391-959b-b80ea5e29d82
X-Correlation-Id: qa-962c09d5-d448-4b40-bee2-a30edee6a9b5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-abaadab76e3b","subject":"Probe","message":"Hi"}

--- response: 503 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-962c09d5-d448-4b40-bee2-a30edee6a9b5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-962c09d5-d448-4b40-bee2-a30edee6a9b5"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-baaed855-658b-4cc3-9758-55bc7bd534aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-baaed855-658b-4cc3-9758-55bc7bd534aa
Content-Type: application/json

--- request body ---
{"handle":"qa-ca26e55341ab","password":"****"}

--- response: 200 in 25 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-baaed855-658b-4cc3-9758-55bc7bd534aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 426
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_72e8a7cd-3933-45e6-96fe-4cd7ffaeb0a5"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-775fdf16-0fb6-48b4-8ee6-5160c1c742be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-775fdf16-0fb6-48b4-8ee6-5160c1c742be
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-775fdf16-0fb6-48b4-8ee6-5160c1c742be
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
correlation: qa-4de8d83d-7c25-441f-8579-891abb73ab07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4de8d83d-7c25-441f-8579-891abb73ab07
Content-Type: application/json

--- request body ---
{"handle":"qa-ca26e55341ab","password":"****"}

--- response: 401 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4de8d83d-7c25-441f-8579-891abb73ab07
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 414
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4de8d83d-7c25-441f-8579-891abb73ab07"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a45076c7-0e43-4f22-9055-12066df521d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a45076c7-0e43-4f22-9055-12066df521d5
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a45076c7-0e43-4f22-9055-12066df521d5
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
correlation: qa-b4d0ead1-e482-49a6-8e89-e9a06f95c0c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4d0ead1-e482-49a6-8e89-e9a06f95c0c0
Content-Type: application/json

--- request body ---
{"handle":"qa-abaadab76e3b","password":"****"}

--- response: 401 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b4d0ead1-e482-49a6-8e89-e9a06f95c0c0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 405
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b4d0ead1-e482-49a6-8e89-e9a06f95c0c0"}
```
