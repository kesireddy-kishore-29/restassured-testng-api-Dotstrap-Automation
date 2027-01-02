# Transcript: Every operation answers an outage with a 503 problem and Retry-After [PATCH /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[3]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 572 | `qa-3c746d91-2c80-471e-a64a-716c93cca173` |
| 2 | `POST /v1/accounts` | 201 | 56 | `qa-c27d6b60-4a71-4fee-830a-1f69003c3ba9` |
| 3 | `POST /v1/auth/token` | 200 | 103 | `qa-4fd31daa-2988-4dfd-9c3d-f68306ddec97` |
| 4 | `POST /v1/conversations` | 201 | 88 | `qa-4e599fb3-93e8-4c00-8fac-d03abe7b3801` |
| 5 | `PATCH /v1/accounts/me` | 503 | 38 | `qa-7ab3cb2b-f1dc-41dc-a143-021ba69568b5` |
| 6 | `POST /v1/auth/token` | 200 | 43 | `qa-93168d36-7f88-4cc6-a239-11c706f16d2d` |
| 7 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-1b4958c4-8026-4526-b3e7-42f35bfe1121` |
| 8 | `POST /v1/auth/token` | 401 | 25 | `qa-de87e17b-0b45-45ae-8ff6-6188687ac9f0` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-dfe4aee8-c4e4-4717-bee1-c3abb5fa1032` |
| 10 | `POST /v1/auth/token` | 401 | 33 | `qa-72889440-c84c-4c91-899a-4513e3128348` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3c746d91-2c80-471e-a64a-716c93cca173

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c746d91-2c80-471e-a64a-716c93cca173
Content-Type: application/json

--- request body ---
{"handle":"qa-ac6587e15544","displayName":"QA ac6587e15544","password":"****","region":"eu"}

--- response: 201 in 572 ms ---
Date: Thu, 31 Dec 2026 09:35:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c746d91-2c80-471e-a64a-716c93cca173
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Location: /v1/accounts/qa-ac6587e15544
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a26955c8-7bd8-4daf-9d5a-068f312787b6","handle":"qa-ac6587e15544","displayName":"QA ac6587e15544","region":"eu","role":"user","createdAt":"2026-12-31T09:35:23.574667279Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c27d6b60-4a71-4fee-830a-1f69003c3ba9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c27d6b60-4a71-4fee-830a-1f69003c3ba9
Content-Type: application/json

--- request body ---
{"handle":"qa-bbc4b70b6dfb","displayName":"QA bbc4b70b6dfb","password":"****","region":"eu"}

--- response: 201 in 56 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-c27d6b60-4a71-4fee-830a-1f69003c3ba9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Location: /v1/accounts/qa-bbc4b70b6dfb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_90981393-1c56-4ce0-9ef6-feda832c90e6","handle":"qa-bbc4b70b6dfb","displayName":"QA bbc4b70b6dfb","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.028340231Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4fd31daa-2988-4dfd-9c3d-f68306ddec97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fd31daa-2988-4dfd-9c3d-f68306ddec97
Content-Type: application/json

--- request body ---
{"handle":"qa-ac6587e15544","password":"****"}

--- response: 200 in 103 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-4fd31daa-2988-4dfd-9c3d-f68306ddec97
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a26955c8-7bd8-4daf-9d5a-068f312787b6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4e599fb3-93e8-4c00-8fac-d03abe7b3801

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e599fb3-93e8-4c00-8fac-d03abe7b3801
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bbc4b70b6dfb","subject":"Error contract","message":"Hi"}

--- response: 201 in 88 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e599fb3-93e8-4c00-8fac-d03abe7b3801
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
Location: /v1/conversations/cnv_a904ded0-3160-449e-9d13-4b7d8838a08b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a904ded0-3160-449e-9d13-4b7d8838a08b","subject":"Error contract","status":"open","region":"eu","participants":["qa-ac6587e15544","qa-bbc4b70b6dfb"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:24.310368722Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-7ab3cb2b-f1dc-41dc-a143-021ba69568b5

--- request headers ---
Accept: application/json
X-Fault-Key: 1a4d6a46-d09b-464c-9ea8-593ae1726d25
X-Fault: unavailable-once
X-Correlation-Id: qa-7ab3cb2b-f1dc-41dc-a143-021ba69568b5
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 503 in 38 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7ab3cb2b-f1dc-41dc-a143-021ba69568b5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-7ab3cb2b-f1dc-41dc-a143-021ba69568b5"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-93168d36-7f88-4cc6-a239-11c706f16d2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93168d36-7f88-4cc6-a239-11c706f16d2d
Content-Type: application/json

--- request body ---
{"handle":"qa-bbc4b70b6dfb","password":"****"}

--- response: 200 in 43 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-93168d36-7f88-4cc6-a239-11c706f16d2d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 544
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_90981393-1c56-4ce0-9ef6-feda832c90e6"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1b4958c4-8026-4526-b3e7-42f35bfe1121

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b4958c4-8026-4526-b3e7-42f35bfe1121
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1b4958c4-8026-4526-b3e7-42f35bfe1121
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
correlation: qa-de87e17b-0b45-45ae-8ff6-6188687ac9f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de87e17b-0b45-45ae-8ff6-6188687ac9f0
Content-Type: application/json

--- request body ---
{"handle":"qa-bbc4b70b6dfb","password":"****"}

--- response: 401 in 25 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-de87e17b-0b45-45ae-8ff6-6188687ac9f0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 529
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-de87e17b-0b45-45ae-8ff6-6188687ac9f0"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dfe4aee8-c4e4-4717-bee1-c3abb5fa1032

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dfe4aee8-c4e4-4717-bee1-c3abb5fa1032
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dfe4aee8-c4e4-4717-bee1-c3abb5fa1032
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
correlation: qa-72889440-c84c-4c91-899a-4513e3128348

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72889440-c84c-4c91-899a-4513e3128348
Content-Type: application/json

--- request body ---
{"handle":"qa-ac6587e15544","password":"****"}

--- response: 401 in 33 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-72889440-c84c-4c91-899a-4513e3128348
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-72889440-c84c-4c91-899a-4513e3128348"}
```
