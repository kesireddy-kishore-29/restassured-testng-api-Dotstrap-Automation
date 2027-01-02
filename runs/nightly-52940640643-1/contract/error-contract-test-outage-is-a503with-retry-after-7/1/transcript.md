# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[7]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 39 | `qa-b700be72-dc25-4fcd-8dcc-aa19f2347f27` |
| 2 | `POST /v1/accounts` | 201 | 55 | `qa-4c1eb80d-7080-4d58-9a50-9ced7a6af95c` |
| 3 | `POST /v1/auth/token` | 200 | 44 | `qa-d4d9e869-3f44-4858-afd0-3ea233e968c7` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-4eb74e35-8190-439c-9b7e-c0fafffb211c` |
| 5 | `GET /v1/conversations` | 503 | 31 | `qa-0047671a-e6a2-47d1-9bfa-f79986b47ebc` |
| 6 | `POST /v1/auth/token` | 200 | 42 | `qa-04128fde-a57f-4522-add5-56a223f3066f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-28f60d3a-bde2-4820-8c17-3574d8cc53ad` |
| 8 | `POST /v1/auth/token` | 401 | 27 | `qa-e13578c9-0951-4332-9de2-e56620579b4b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-1a8be549-92d6-48b0-85f2-7cf40d4f939a` |
| 10 | `POST /v1/auth/token` | 401 | 25 | `qa-646cbbc3-b234-4f53-a276-9d54ba801f56` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b700be72-dc25-4fcd-8dcc-aa19f2347f27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b700be72-dc25-4fcd-8dcc-aa19f2347f27
Content-Type: application/json

--- request body ---
{"handle":"qa-d8c8a4dc15f0","displayName":"QA d8c8a4dc15f0","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-b700be72-dc25-4fcd-8dcc-aa19f2347f27
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 503
RateLimit-Reset: 8
Location: /v1/accounts/qa-d8c8a4dc15f0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7cbc1ae7-35c1-45c2-af6f-9e2d980a05ce","handle":"qa-d8c8a4dc15f0","displayName":"QA d8c8a4dc15f0","region":"eu","role":"user","createdAt":"2026-12-31T09:35:25.790667745Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4c1eb80d-7080-4d58-9a50-9ced7a6af95c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c1eb80d-7080-4d58-9a50-9ced7a6af95c
Content-Type: application/json

--- request body ---
{"handle":"qa-d48bf33a0fd2","displayName":"QA d48bf33a0fd2","password":"****","region":"eu"}

--- response: 201 in 55 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c1eb80d-7080-4d58-9a50-9ced7a6af95c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 488
RateLimit-Reset: 8
Location: /v1/accounts/qa-d48bf33a0fd2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d0c35c89-a32f-4fb0-b20a-fe3adc1fe9ce","handle":"qa-d48bf33a0fd2","displayName":"QA d48bf33a0fd2","region":"eu","role":"user","createdAt":"2026-12-31T09:35:25.875553824Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d4d9e869-3f44-4858-afd0-3ea233e968c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4d9e869-3f44-4858-afd0-3ea233e968c7
Content-Type: application/json

--- request body ---
{"handle":"qa-d8c8a4dc15f0","password":"****"}

--- response: 200 in 44 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-d4d9e869-3f44-4858-afd0-3ea233e968c7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 477
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7cbc1ae7-35c1-45c2-af6f-9e2d980a05ce"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4eb74e35-8190-439c-9b7e-c0fafffb211c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4eb74e35-8190-439c-9b7e-c0fafffb211c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d48bf33a0fd2","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-4eb74e35-8190-439c-9b7e-c0fafffb211c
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
Location: /v1/conversations/cnv_d4b9814a-c8f5-472a-89af-5b09a214b148
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d4b9814a-c8f5-472a-89af-5b09a214b148","subject":"Error contract","status":"open","region":"eu","participants":["qa-d8c8a4dc15f0","qa-d48bf33a0fd2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:26.074946013Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-0047671a-e6a2-47d1-9bfa-f79986b47ebc

--- request headers ---
Accept: application/json
X-Fault-Key: bf95d1da-2a34-4b9e-9e9a-bfcab49dd42e
X-Fault: unavailable-once
X-Correlation-Id: qa-0047671a-e6a2-47d1-9bfa-f79986b47ebc
Content-Type: application/json

--- response: 503 in 31 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0047671a-e6a2-47d1-9bfa-f79986b47ebc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-0047671a-e6a2-47d1-9bfa-f79986b47ebc"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-04128fde-a57f-4522-add5-56a223f3066f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04128fde-a57f-4522-add5-56a223f3066f
Content-Type: application/json

--- request body ---
{"handle":"qa-d48bf33a0fd2","password":"****"}

--- response: 200 in 42 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-04128fde-a57f-4522-add5-56a223f3066f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 455
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d0c35c89-a32f-4fb0-b20a-fe3adc1fe9ce"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-28f60d3a-bde2-4820-8c17-3574d8cc53ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28f60d3a-bde2-4820-8c17-3574d8cc53ad
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-28f60d3a-bde2-4820-8c17-3574d8cc53ad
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
correlation: qa-e13578c9-0951-4332-9de2-e56620579b4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e13578c9-0951-4332-9de2-e56620579b4b
Content-Type: application/json

--- request body ---
{"handle":"qa-d48bf33a0fd2","password":"****"}

--- response: 401 in 27 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e13578c9-0951-4332-9de2-e56620579b4b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 443
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e13578c9-0951-4332-9de2-e56620579b4b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1a8be549-92d6-48b0-85f2-7cf40d4f939a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a8be549-92d6-48b0-85f2-7cf40d4f939a
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1a8be549-92d6-48b0-85f2-7cf40d4f939a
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
correlation: qa-646cbbc3-b234-4f53-a276-9d54ba801f56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-646cbbc3-b234-4f53-a276-9d54ba801f56
Content-Type: application/json

--- request body ---
{"handle":"qa-d8c8a4dc15f0","password":"****"}

--- response: 401 in 25 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-646cbbc3-b234-4f53-a276-9d54ba801f56
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 429
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-646cbbc3-b234-4f53-a276-9d54ba801f56"}
```
