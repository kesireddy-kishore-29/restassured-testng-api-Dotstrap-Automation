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
| 1 | `POST /v1/accounts` | 201 | 63 | `qa-34df34ca-db6f-4079-af43-60b4a27a6810` |
| 2 | `POST /v1/accounts` | 201 | 102 | `qa-91457c92-d007-4417-802e-ec73c6bfd637` |
| 3 | `POST /v1/auth/token` | 200 | 73 | `qa-68cbb519-429c-4ce6-a7e2-1bccf654396c` |
| 4 | `POST /v1/conversations` | 201 | 52 | `qa-68dfa52c-9d55-43d7-88b8-23940cdf5148` |
| 5 | `POST /v1/conversations` | 503 | 42 | `qa-eece630b-9549-4822-9619-e3d549e7ad97` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-9f2144df-93ad-4847-8df7-c80ed72e41cb` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-e7ed85ca-92e3-4659-8b97-6dd8b477ebd2` |
| 8 | `POST /v1/auth/token` | 401 | 29 | `qa-f654f9d9-74dd-4e4c-8739-81a45047a144` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-cdd42d16-a2f3-4928-995c-87211693d8fa` |
| 10 | `POST /v1/auth/token` | 401 | 24 | `qa-03227e6b-f899-4cdd-90c7-6201a763c96f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-34df34ca-db6f-4079-af43-60b4a27a6810

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34df34ca-db6f-4079-af43-60b4a27a6810
Content-Type: application/json

--- request body ---
{"handle":"qa-435e1961c0b1","displayName":"QA 435e1961c0b1","password":"****","region":"eu"}

--- response: 201 in 63 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-34df34ca-db6f-4079-af43-60b4a27a6810
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 496
RateLimit-Reset: 8
Location: /v1/accounts/qa-435e1961c0b1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e7b12682-f41c-49d7-8294-ca1e3bfa5202","handle":"qa-435e1961c0b1","displayName":"QA 435e1961c0b1","region":"eu","role":"user","createdAt":"2026-12-17T08:35:58.612500805Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-91457c92-d007-4417-802e-ec73c6bfd637

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91457c92-d007-4417-802e-ec73c6bfd637
Content-Type: application/json

--- request body ---
{"handle":"qa-fb8e4c5d157d","displayName":"QA fb8e4c5d157d","password":"****","region":"eu"}

--- response: 201 in 102 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-91457c92-d007-4417-802e-ec73c6bfd637
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 487
RateLimit-Reset: 8
Location: /v1/accounts/qa-fb8e4c5d157d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e1c4946b-381a-490c-98fb-8c552590a8d2","handle":"qa-fb8e4c5d157d","displayName":"QA fb8e4c5d157d","region":"eu","role":"user","createdAt":"2026-12-17T08:35:58.730127828Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-68cbb519-429c-4ce6-a7e2-1bccf654396c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68cbb519-429c-4ce6-a7e2-1bccf654396c
Content-Type: application/json

--- request body ---
{"handle":"qa-435e1961c0b1","password":"****"}

--- response: 200 in 73 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-68cbb519-429c-4ce6-a7e2-1bccf654396c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 474
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e7b12682-f41c-49d7-8294-ca1e3bfa5202"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-68dfa52c-9d55-43d7-88b8-23940cdf5148

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68dfa52c-9d55-43d7-88b8-23940cdf5148
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fb8e4c5d157d","subject":"Error contract","message":"Hi"}

--- response: 201 in 52 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-68dfa52c-9d55-43d7-88b8-23940cdf5148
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
Location: /v1/conversations/cnv_67d3c360-672d-4d6b-9c6c-fde469914ebc
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_67d3c360-672d-4d6b-9c6c-fde469914ebc","subject":"Error contract","status":"open","region":"eu","participants":["qa-435e1961c0b1","qa-fb8e4c5d157d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:58.959343595Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-eece630b-9549-4822-9619-e3d549e7ad97

--- request headers ---
Accept: application/json
X-Fault-Key: b04a118b-8562-41ae-a1f3-b7543427438f
X-Fault: unavailable-once
X-Correlation-Id: qa-eece630b-9549-4822-9619-e3d549e7ad97
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-435e1961c0b1","subject":"Probe","message":"Hi"}

--- response: 503 in 42 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eece630b-9549-4822-9619-e3d549e7ad97
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-eece630b-9549-4822-9619-e3d549e7ad97"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9f2144df-93ad-4847-8df7-c80ed72e41cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f2144df-93ad-4847-8df7-c80ed72e41cb
Content-Type: application/json

--- request body ---
{"handle":"qa-fb8e4c5d157d","password":"****"}

--- response: 200 in 35 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f2144df-93ad-4847-8df7-c80ed72e41cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 454
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e1c4946b-381a-490c-98fb-8c552590a8d2"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e7ed85ca-92e3-4659-8b97-6dd8b477ebd2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7ed85ca-92e3-4659-8b97-6dd8b477ebd2
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e7ed85ca-92e3-4659-8b97-6dd8b477ebd2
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
correlation: qa-f654f9d9-74dd-4e4c-8739-81a45047a144

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f654f9d9-74dd-4e4c-8739-81a45047a144
Content-Type: application/json

--- request body ---
{"handle":"qa-fb8e4c5d157d","password":"****"}

--- response: 401 in 29 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f654f9d9-74dd-4e4c-8739-81a45047a144
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 442
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f654f9d9-74dd-4e4c-8739-81a45047a144"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cdd42d16-a2f3-4928-995c-87211693d8fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cdd42d16-a2f3-4928-995c-87211693d8fa
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cdd42d16-a2f3-4928-995c-87211693d8fa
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
correlation: qa-03227e6b-f899-4cdd-90c7-6201a763c96f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03227e6b-f899-4cdd-90c7-6201a763c96f
Content-Type: application/json

--- request body ---
{"handle":"qa-435e1961c0b1","password":"****"}

--- response: 401 in 24 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-03227e6b-f899-4cdd-90c7-6201a763c96f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 430
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-03227e6b-f899-4cdd-90c7-6201a763c96f"}
```
