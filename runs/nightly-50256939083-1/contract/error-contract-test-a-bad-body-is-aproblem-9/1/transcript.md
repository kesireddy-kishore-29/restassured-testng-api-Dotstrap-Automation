# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[9]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 58 | `qa-7cfae59f-6c4b-41a7-b679-7660f4c30da1` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-43e96b0f-d3ce-4fc4-9122-832d3ba06456` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-a7f41151-c14d-44b2-8760-85bef591ed59` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-96fef2ea-ecb0-4551-800f-c60702af6b2f` |
| 5 | `POST /v1/conversations` | 400 | 4 | `qa-bf6caccd-a94e-4a51-8585-dd261e8f6966` |
| 6 | `POST /v1/auth/token` | 200 | 44 | `qa-1510e4df-c9f2-4b56-9e95-3cb0034e2392` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-f142ef2a-052b-4f16-a31d-56dcdf191462` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-7f2b519a-de42-44e3-859c-9e2ec3c67750` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-4d9bf851-52cf-4cdf-a221-a49fb5c4c079` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-9b3bce5f-e927-40cd-b4d9-9928554f7bb6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7cfae59f-6c4b-41a7-b679-7660f4c30da1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7cfae59f-6c4b-41a7-b679-7660f4c30da1
Content-Type: application/json

--- request body ---
{"handle":"qa-28bfdcb3ea25","displayName":"QA 28bfdcb3ea25","password":"****","region":"eu"}

--- response: 201 in 58 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-7cfae59f-6c4b-41a7-b679-7660f4c30da1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 431
RateLimit-Reset: 8
Location: /v1/accounts/qa-28bfdcb3ea25
X-Served-Region: eu
Content-Length: 181

{"id":"acc_522f2e3d-7ebe-4061-889b-a00999340bf6","handle":"qa-28bfdcb3ea25","displayName":"QA 28bfdcb3ea25","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.141167669Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-43e96b0f-d3ce-4fc4-9122-832d3ba06456

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43e96b0f-d3ce-4fc4-9122-832d3ba06456
Content-Type: application/json

--- request body ---
{"handle":"qa-0bb4967c934d","displayName":"QA 0bb4967c934d","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-43e96b0f-d3ce-4fc4-9122-832d3ba06456
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 422
RateLimit-Reset: 8
Location: /v1/accounts/qa-0bb4967c934d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_db8c10e9-3be1-4ea1-ab83-de4aa11bb6ef","handle":"qa-0bb4967c934d","displayName":"QA 0bb4967c934d","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.199998188Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a7f41151-c14d-44b2-8760-85bef591ed59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7f41151-c14d-44b2-8760-85bef591ed59
Content-Type: application/json

--- request body ---
{"handle":"qa-28bfdcb3ea25","password":"****"}

--- response: 200 in 31 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7f41151-c14d-44b2-8760-85bef591ed59
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 412
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_522f2e3d-7ebe-4061-889b-a00999340bf6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-96fef2ea-ecb0-4551-800f-c60702af6b2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96fef2ea-ecb0-4551-800f-c60702af6b2f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0bb4967c934d","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-96fef2ea-ecb0-4551-800f-c60702af6b2f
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
Location: /v1/conversations/cnv_4f1fe08d-bdef-457d-8ada-93638df02b81
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4f1fe08d-bdef-457d-8ada-93638df02b81","subject":"Error contract","status":"open","region":"eu","participants":["qa-28bfdcb3ea25","qa-0bb4967c934d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:19.295115358Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-bf6caccd-a94e-4a51-8585-dd261e8f6966

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf6caccd-a94e-4a51-8585-dd261e8f6966
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bf6caccd-a94e-4a51-8585-dd261e8f6966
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
Content-Length: 258

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations","correlationId":"qa-bf6caccd-a94e-4a51-8585-dd261e8f6966"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1510e4df-c9f2-4b56-9e95-3cb0034e2392

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1510e4df-c9f2-4b56-9e95-3cb0034e2392
Content-Type: application/json

--- request body ---
{"handle":"qa-0bb4967c934d","password":"****"}

--- response: 200 in 44 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-1510e4df-c9f2-4b56-9e95-3cb0034e2392
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 398
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_db8c10e9-3be1-4ea1-ab83-de4aa11bb6ef"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f142ef2a-052b-4f16-a31d-56dcdf191462

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f142ef2a-052b-4f16-a31d-56dcdf191462
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f142ef2a-052b-4f16-a31d-56dcdf191462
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
correlation: qa-7f2b519a-de42-44e3-859c-9e2ec3c67750

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f2b519a-de42-44e3-859c-9e2ec3c67750
Content-Type: application/json

--- request body ---
{"handle":"qa-0bb4967c934d","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7f2b519a-de42-44e3-859c-9e2ec3c67750
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 390
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7f2b519a-de42-44e3-859c-9e2ec3c67750"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4d9bf851-52cf-4cdf-a221-a49fb5c4c079

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d9bf851-52cf-4cdf-a221-a49fb5c4c079
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4d9bf851-52cf-4cdf-a221-a49fb5c4c079
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-9b3bce5f-e927-40cd-b4d9-9928554f7bb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b3bce5f-e927-40cd-b4d9-9928554f7bb6
Content-Type: application/json

--- request body ---
{"handle":"qa-28bfdcb3ea25","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9b3bce5f-e927-40cd-b4d9-9928554f7bb6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 383
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9b3bce5f-e927-40cd-b4d9-9928554f7bb6"}
```
