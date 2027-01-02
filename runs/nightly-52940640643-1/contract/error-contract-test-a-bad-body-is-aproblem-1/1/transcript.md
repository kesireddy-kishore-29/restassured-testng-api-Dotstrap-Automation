# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[1]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 596 | `qa-27633ec5-c283-4b81-b8e3-5f4615d3da52` |
| 2 | `POST /v1/accounts` | 201 | 116 | `qa-d17b0440-137f-4b21-8df7-1a1d4027e885` |
| 3 | `POST /v1/auth/token` | 200 | 87 | `qa-a3f2346b-dd01-452e-a228-6f8776fcdbe0` |
| 4 | `POST /v1/conversations` | 201 | 82 | `qa-5f09195d-660b-446d-b981-87db75edb2b7` |
| 5 | `POST /v1/auth/token` | 415 | 50 | `qa-d8808f67-7bba-4ffb-9072-a9328c58fb2e` |
| 6 | `POST /v1/auth/token` | 200 | 44 | `qa-a2f3f409-1d4a-4b8f-801f-35d6b02c9a4a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-bb68b927-fa18-4d88-8a86-a9d78c8a2930` |
| 8 | `POST /v1/auth/token` | 401 | 31 | `qa-08708e17-9428-4e7e-b451-98bb00244763` |
| 9 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-2cb8a7e4-6e6d-498d-9e46-b3788356b18c` |
| 10 | `POST /v1/auth/token` | 401 | 22 | `qa-416e5ac9-7f71-470e-83c5-a2a0fba9bde0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-27633ec5-c283-4b81-b8e3-5f4615d3da52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27633ec5-c283-4b81-b8e3-5f4615d3da52
Content-Type: application/json

--- request body ---
{"handle":"qa-a2bfa91e6a67","displayName":"QA a2bfa91e6a67","password":"****","region":"eu"}

--- response: 201 in 596 ms ---
Date: Thu, 31 Dec 2026 09:35:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-27633ec5-c283-4b81-b8e3-5f4615d3da52
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Location: /v1/accounts/qa-a2bfa91e6a67
X-Served-Region: eu
Content-Length: 181

{"id":"acc_85a09d8e-d0cd-497f-b77e-f0035c81e10c","handle":"qa-a2bfa91e6a67","displayName":"QA a2bfa91e6a67","region":"eu","role":"user","createdAt":"2026-12-31T09:35:23.580108409Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d17b0440-137f-4b21-8df7-1a1d4027e885

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d17b0440-137f-4b21-8df7-1a1d4027e885
Content-Type: application/json

--- request body ---
{"handle":"qa-a653973d5edc","displayName":"QA a653973d5edc","password":"****","region":"eu"}

--- response: 201 in 116 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-d17b0440-137f-4b21-8df7-1a1d4027e885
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
Location: /v1/accounts/qa-a653973d5edc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f150ee34-6a13-4e83-bcc4-ff8697c6d59b","handle":"qa-a653973d5edc","displayName":"QA a653973d5edc","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.045103475Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a3f2346b-dd01-452e-a228-6f8776fcdbe0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3f2346b-dd01-452e-a228-6f8776fcdbe0
Content-Type: application/json

--- request body ---
{"handle":"qa-a2bfa91e6a67","password":"****"}

--- response: 200 in 87 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3f2346b-dd01-452e-a228-6f8776fcdbe0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_85a09d8e-d0cd-497f-b77e-f0035c81e10c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5f09195d-660b-446d-b981-87db75edb2b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f09195d-660b-446d-b981-87db75edb2b7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a653973d5edc","subject":"Error contract","message":"Hi"}

--- response: 201 in 82 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f09195d-660b-446d-b981-87db75edb2b7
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
Location: /v1/conversations/cnv_c4196d5b-7f95-48bf-897a-0c42c2c03772
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c4196d5b-7f95-48bf-897a-0c42c2c03772","subject":"Error contract","status":"open","region":"eu","participants":["qa-a2bfa91e6a67","qa-a653973d5edc"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:24.316058245Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-d8808f67-7bba-4ffb-9072-a9328c58fb2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8808f67-7bba-4ffb-9072-a9328c58fb2e
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 50 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d8808f67-7bba-4ffb-9072-a9328c58fb2e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 548
RateLimit-Reset: 9
Content-Length: 254

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/auth/token","correlationId":"qa-d8808f67-7bba-4ffb-9072-a9328c58fb2e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a2f3f409-1d4a-4b8f-801f-35d6b02c9a4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2f3f409-1d4a-4b8f-801f-35d6b02c9a4a
Content-Type: application/json

--- request body ---
{"handle":"qa-a653973d5edc","password":"****"}

--- response: 200 in 44 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2f3f409-1d4a-4b8f-801f-35d6b02c9a4a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 547
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f150ee34-6a13-4e83-bcc4-ff8697c6d59b"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bb68b927-fa18-4d88-8a86-a9d78c8a2930

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb68b927-fa18-4d88-8a86-a9d78c8a2930
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bb68b927-fa18-4d88-8a86-a9d78c8a2930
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
correlation: qa-08708e17-9428-4e7e-b451-98bb00244763

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08708e17-9428-4e7e-b451-98bb00244763
Content-Type: application/json

--- request body ---
{"handle":"qa-a653973d5edc","password":"****"}

--- response: 401 in 31 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-08708e17-9428-4e7e-b451-98bb00244763
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 535
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-08708e17-9428-4e7e-b451-98bb00244763"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2cb8a7e4-6e6d-498d-9e46-b3788356b18c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cb8a7e4-6e6d-498d-9e46-b3788356b18c
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2cb8a7e4-6e6d-498d-9e46-b3788356b18c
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
correlation: qa-416e5ac9-7f71-470e-83c5-a2a0fba9bde0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-416e5ac9-7f71-470e-83c5-a2a0fba9bde0
Content-Type: application/json

--- request body ---
{"handle":"qa-a2bfa91e6a67","password":"****"}

--- response: 401 in 22 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-416e5ac9-7f71-470e-83c5-a2a0fba9bde0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 522
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-416e5ac9-7f71-470e-83c5-a2a0fba9bde0"}
```
