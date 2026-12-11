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
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-783c891a-0ae7-4898-9146-95392462dfd1` |
| 2 | `POST /v1/accounts` | 201 | 36 | `qa-dbf7261e-e301-4bb7-9123-a0ab440c6eb8` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-3ab870d2-4868-4cb8-adaf-f0c0e63b2fc1` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-df26a10d-9417-456c-98d0-ac7c95187610` |
| 5 | `POST /v1/conversations/{id}/close` | 503 | 19 | `qa-5a647a26-e6f3-42a6-9344-1b1c5b3a3c7e` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-196b68a1-89b1-4a73-b409-45e176470c45` |
| 7 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-2bc460e9-1c15-4b6a-ab79-25a158cdfa90` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-63b67115-6caa-4c36-ab1d-3758e893dccc` |
| 9 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-68e4320c-4887-4929-b8a6-92c403c279dd` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-7e5a377b-3b00-4459-bdc1-42ba499b9323` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-783c891a-0ae7-4898-9146-95392462dfd1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-783c891a-0ae7-4898-9146-95392462dfd1
Content-Type: application/json

--- request body ---
{"handle":"qa-795c35277d6e","displayName":"QA 795c35277d6e","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-783c891a-0ae7-4898-9146-95392462dfd1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 353
RateLimit-Reset: 7
Location: /v1/accounts/qa-795c35277d6e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5b704f90-8da4-46e7-a6dc-62a510cc68a2","handle":"qa-795c35277d6e","displayName":"QA 795c35277d6e","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.212429950Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-dbf7261e-e301-4bb7-9123-a0ab440c6eb8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dbf7261e-e301-4bb7-9123-a0ab440c6eb8
Content-Type: application/json

--- request body ---
{"handle":"qa-edb5f9daf5a4","displayName":"QA edb5f9daf5a4","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-dbf7261e-e301-4bb7-9123-a0ab440c6eb8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 344
RateLimit-Reset: 7
Location: /v1/accounts/qa-edb5f9daf5a4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_918b5485-a510-47e8-9255-afd0bc56454b","handle":"qa-edb5f9daf5a4","displayName":"QA edb5f9daf5a4","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.259047240Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3ab870d2-4868-4cb8-adaf-f0c0e63b2fc1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ab870d2-4868-4cb8-adaf-f0c0e63b2fc1
Content-Type: application/json

--- request body ---
{"handle":"qa-795c35277d6e","password":"****"}

--- response: 200 in 33 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ab870d2-4868-4cb8-adaf-f0c0e63b2fc1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 341
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5b704f90-8da4-46e7-a6dc-62a510cc68a2"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-df26a10d-9417-456c-98d0-ac7c95187610

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df26a10d-9417-456c-98d0-ac7c95187610
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-edb5f9daf5a4","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-df26a10d-9417-456c-98d0-ac7c95187610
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
Location: /v1/conversations/cnv_848a405b-1c91-4f33-b755-cb4795721b4f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_848a405b-1c91-4f33-b755-cb4795721b4f","subject":"Error contract","status":"open","region":"eu","participants":["qa-795c35277d6e","qa-edb5f9daf5a4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:03.330239946Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_848a405b-1c91-4f33-b755-cb4795721b4f/close
correlation: qa-5a647a26-e6f3-42a6-9344-1b1c5b3a3c7e

--- request headers ---
Accept: application/json
X-Fault-Key: ce3f29c2-a774-4cd2-acb9-2a35e3c2106d
X-Fault: unavailable-once
X-Correlation-Id: qa-5a647a26-e6f3-42a6-9344-1b1c5b3a3c7e
Content-Type: application/json

--- response: 503 in 19 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5a647a26-e6f3-42a6-9344-1b1c5b3a3c7e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 308

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_848a405b-1c91-4f33-b755-cb4795721b4f/close","correlationId":"qa-5a647a26-e6f3-42a6-9344-1b1c5b3a3c7e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-196b68a1-89b1-4a73-b409-45e176470c45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-196b68a1-89b1-4a73-b409-45e176470c45
Content-Type: application/json

--- request body ---
{"handle":"qa-edb5f9daf5a4","password":"****"}

--- response: 200 in 23 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-196b68a1-89b1-4a73-b409-45e176470c45
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 324
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_918b5485-a510-47e8-9255-afd0bc56454b"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2bc460e9-1c15-4b6a-ab79-25a158cdfa90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2bc460e9-1c15-4b6a-ab79-25a158cdfa90
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2bc460e9-1c15-4b6a-ab79-25a158cdfa90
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
correlation: qa-63b67115-6caa-4c36-ab1d-3758e893dccc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63b67115-6caa-4c36-ab1d-3758e893dccc
Content-Type: application/json

--- request body ---
{"handle":"qa-edb5f9daf5a4","password":"****"}

--- response: 401 in 14 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-63b67115-6caa-4c36-ab1d-3758e893dccc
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-63b67115-6caa-4c36-ab1d-3758e893dccc"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-68e4320c-4887-4929-b8a6-92c403c279dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68e4320c-4887-4929-b8a6-92c403c279dd
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-68e4320c-4887-4929-b8a6-92c403c279dd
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
correlation: qa-7e5a377b-3b00-4459-bdc1-42ba499b9323

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e5a377b-3b00-4459-bdc1-42ba499b9323
Content-Type: application/json

--- request body ---
{"handle":"qa-795c35277d6e","password":"****"}

--- response: 401 in 19 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7e5a377b-3b00-4459-bdc1-42ba499b9323
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 309
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7e5a377b-3b00-4459-bdc1-42ba499b9323"}
```
