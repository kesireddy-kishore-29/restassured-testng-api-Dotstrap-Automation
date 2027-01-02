# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[8]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-abe0b777-09b4-47a5-a710-8def43730810` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-190c9b67-305d-4926-87af-1bf87c89363c` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-6aaaac19-674f-4585-ac6b-81600f39125a` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-cb5f85c7-3fc4-41f1-a5b8-4a2e614d3a6e` |
| 5 | `GET /v1/conversations/{id}` | 503 | 19 | `qa-55b42a0e-acf2-4916-b897-cbc6555cde9e` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-0059f979-18a5-49a7-92de-7eb252541083` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-327b0744-68e7-4029-9dbe-4efd856dcf8e` |
| 8 | `POST /v1/auth/token` | 401 | 33 | `qa-b674db7b-cb29-40f2-9f89-42cdf91f1483` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-f00e3228-d716-4357-a9af-477a0b73671b` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-44aa16a7-5d82-44ee-8b9c-06b0c1e5bfe5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-abe0b777-09b4-47a5-a710-8def43730810

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abe0b777-09b4-47a5-a710-8def43730810
Content-Type: application/json

--- request body ---
{"handle":"qa-6c8f71d8021e","displayName":"QA 6c8f71d8021e","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-abe0b777-09b4-47a5-a710-8def43730810
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 446
RateLimit-Reset: 8
Location: /v1/accounts/qa-6c8f71d8021e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a6fc3052-a04e-4b7b-b1ce-a95fef845deb","handle":"qa-6c8f71d8021e","displayName":"QA 6c8f71d8021e","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.500916161Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-190c9b67-305d-4926-87af-1bf87c89363c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-190c9b67-305d-4926-87af-1bf87c89363c
Content-Type: application/json

--- request body ---
{"handle":"qa-674f31754102","displayName":"QA 674f31754102","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-190c9b67-305d-4926-87af-1bf87c89363c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 436
RateLimit-Reset: 8
Location: /v1/accounts/qa-674f31754102
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5da2b184-0550-4dd3-bf95-ab9cdedbb8df","handle":"qa-674f31754102","displayName":"QA 674f31754102","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.570702370Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6aaaac19-674f-4585-ac6b-81600f39125a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6aaaac19-674f-4585-ac6b-81600f39125a
Content-Type: application/json

--- request body ---
{"handle":"qa-6c8f71d8021e","password":"****"}

--- response: 200 in 37 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-6aaaac19-674f-4585-ac6b-81600f39125a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 425
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a6fc3052-a04e-4b7b-b1ce-a95fef845deb"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-cb5f85c7-3fc4-41f1-a5b8-4a2e614d3a6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb5f85c7-3fc4-41f1-a5b8-4a2e614d3a6e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-674f31754102","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb5f85c7-3fc4-41f1-a5b8-4a2e614d3a6e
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
Location: /v1/conversations/cnv_4f2b1629-05ae-457c-aa11-1dc9d9ebbdb3
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4f2b1629-05ae-457c-aa11-1dc9d9ebbdb3","subject":"Error contract","status":"open","region":"eu","participants":["qa-6c8f71d8021e","qa-674f31754102"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:18.639965919Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_4f2b1629-05ae-457c-aa11-1dc9d9ebbdb3
correlation: qa-55b42a0e-acf2-4916-b897-cbc6555cde9e

--- request headers ---
Accept: application/json
X-Fault-Key: e627cf94-5317-45e4-9c15-1820501b9203
X-Fault: unavailable-once
X-Correlation-Id: qa-55b42a0e-acf2-4916-b897-cbc6555cde9e
Content-Type: application/json

--- response: 503 in 19 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-55b42a0e-acf2-4916-b897-cbc6555cde9e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 302

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_4f2b1629-05ae-457c-aa11-1dc9d9ebbdb3","correlationId":"qa-55b42a0e-acf2-4916-b897-cbc6555cde9e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0059f979-18a5-49a7-92de-7eb252541083

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0059f979-18a5-49a7-92de-7eb252541083
Content-Type: application/json

--- request body ---
{"handle":"qa-674f31754102","password":"****"}

--- response: 200 in 28 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-0059f979-18a5-49a7-92de-7eb252541083
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 408
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5da2b184-0550-4dd3-bf95-ab9cdedbb8df"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-327b0744-68e7-4029-9dbe-4efd856dcf8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-327b0744-68e7-4029-9dbe-4efd856dcf8e
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-327b0744-68e7-4029-9dbe-4efd856dcf8e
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
correlation: qa-b674db7b-cb29-40f2-9f89-42cdf91f1483

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b674db7b-cb29-40f2-9f89-42cdf91f1483
Content-Type: application/json

--- request body ---
{"handle":"qa-674f31754102","password":"****"}

--- response: 401 in 33 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b674db7b-cb29-40f2-9f89-42cdf91f1483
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b674db7b-cb29-40f2-9f89-42cdf91f1483"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f00e3228-d716-4357-a9af-477a0b73671b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f00e3228-d716-4357-a9af-477a0b73671b
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f00e3228-d716-4357-a9af-477a0b73671b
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
correlation: qa-44aa16a7-5d82-44ee-8b9c-06b0c1e5bfe5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44aa16a7-5d82-44ee-8b9c-06b0c1e5bfe5
Content-Type: application/json

--- request body ---
{"handle":"qa-6c8f71d8021e","password":"****"}

--- response: 401 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-44aa16a7-5d82-44ee-8b9c-06b0c1e5bfe5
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-44aa16a7-5d82-44ee-8b9c-06b0c1e5bfe5"}
```
