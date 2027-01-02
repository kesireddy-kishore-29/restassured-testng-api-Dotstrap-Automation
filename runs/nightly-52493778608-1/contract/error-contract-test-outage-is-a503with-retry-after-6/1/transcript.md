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
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-deb68f38-6402-4779-92a6-29d65589b318` |
| 2 | `POST /v1/accounts` | 201 | 47 | `qa-b425661f-316d-4da9-a888-d8be67d2e78b` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-c3bad505-2068-4eb7-ad0a-041c20a59c31` |
| 4 | `POST /v1/conversations` | 201 | 23 | `qa-6f2d2576-b517-4107-a2aa-e9673a06b8cb` |
| 5 | `POST /v1/conversations` | 503 | 17 | `qa-80965bc1-d982-43ca-aa86-a7160a3ef5f7` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-4ff749db-1efb-49f3-a3ac-218be7965a02` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-135bbfa7-6445-4e4d-9ad5-2ec3ede5c8a3` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-4d2ba9f8-dcd3-4438-8535-5e91ab996397` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-6c943713-a36a-4d91-a7fb-e58bf2b8e06b` |
| 10 | `POST /v1/auth/token` | 401 | 22 | `qa-117beb77-15ed-4b98-bdc8-0fda4ac4f29a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-deb68f38-6402-4779-92a6-29d65589b318

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-deb68f38-6402-4779-92a6-29d65589b318
Content-Type: application/json

--- request body ---
{"handle":"qa-a4e3a907f73a","displayName":"QA a4e3a907f73a","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-deb68f38-6402-4779-92a6-29d65589b318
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
Location: /v1/accounts/qa-a4e3a907f73a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_075e7b2c-f2e3-40ab-895e-d6f928225498","handle":"qa-a4e3a907f73a","displayName":"QA a4e3a907f73a","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.165252280Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b425661f-316d-4da9-a888-d8be67d2e78b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b425661f-316d-4da9-a888-d8be67d2e78b
Content-Type: application/json

--- request body ---
{"handle":"qa-778b4bc89a76","displayName":"QA 778b4bc89a76","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-b425661f-316d-4da9-a888-d8be67d2e78b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 493
RateLimit-Reset: 8
Location: /v1/accounts/qa-778b4bc89a76
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d08b353c-d83b-4333-967d-0a5ab208da0a","handle":"qa-778b4bc89a76","displayName":"QA 778b4bc89a76","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.221266781Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c3bad505-2068-4eb7-ad0a-041c20a59c31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3bad505-2068-4eb7-ad0a-041c20a59c31
Content-Type: application/json

--- request body ---
{"handle":"qa-a4e3a907f73a","password":"****"}

--- response: 200 in 31 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3bad505-2068-4eb7-ad0a-041c20a59c31
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 486
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_075e7b2c-f2e3-40ab-895e-d6f928225498"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6f2d2576-b517-4107-a2aa-e9673a06b8cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f2d2576-b517-4107-a2aa-e9673a06b8cb
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-778b4bc89a76","subject":"Error contract","message":"Hi"}

--- response: 201 in 23 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f2d2576-b517-4107-a2aa-e9673a06b8cb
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
Location: /v1/conversations/cnv_5cb99095-09db-4075-b23d-1afdd7b7f327
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5cb99095-09db-4075-b23d-1afdd7b7f327","subject":"Error contract","status":"open","region":"eu","participants":["qa-a4e3a907f73a","qa-778b4bc89a76"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:22.331757545Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-80965bc1-d982-43ca-aa86-a7160a3ef5f7

--- request headers ---
Accept: application/json
X-Fault-Key: 2c252068-0418-49aa-acb7-b3871ad9207c
X-Fault: unavailable-once
X-Correlation-Id: qa-80965bc1-d982-43ca-aa86-a7160a3ef5f7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a4e3a907f73a","subject":"Probe","message":"Hi"}

--- response: 503 in 17 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-80965bc1-d982-43ca-aa86-a7160a3ef5f7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-80965bc1-d982-43ca-aa86-a7160a3ef5f7"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4ff749db-1efb-49f3-a3ac-218be7965a02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ff749db-1efb-49f3-a3ac-218be7965a02
Content-Type: application/json

--- request body ---
{"handle":"qa-778b4bc89a76","password":"****"}

--- response: 200 in 33 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ff749db-1efb-49f3-a3ac-218be7965a02
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 466
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d08b353c-d83b-4333-967d-0a5ab208da0a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-135bbfa7-6445-4e4d-9ad5-2ec3ede5c8a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-135bbfa7-6445-4e4d-9ad5-2ec3ede5c8a3
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-135bbfa7-6445-4e4d-9ad5-2ec3ede5c8a3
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
correlation: qa-4d2ba9f8-dcd3-4438-8535-5e91ab996397

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d2ba9f8-dcd3-4438-8535-5e91ab996397
Content-Type: application/json

--- request body ---
{"handle":"qa-778b4bc89a76","password":"****"}

--- response: 401 in 21 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4d2ba9f8-dcd3-4438-8535-5e91ab996397
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 458
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4d2ba9f8-dcd3-4438-8535-5e91ab996397"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6c943713-a36a-4d91-a7fb-e58bf2b8e06b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c943713-a36a-4d91-a7fb-e58bf2b8e06b
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6c943713-a36a-4d91-a7fb-e58bf2b8e06b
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
correlation: qa-117beb77-15ed-4b98-bdc8-0fda4ac4f29a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-117beb77-15ed-4b98-bdc8-0fda4ac4f29a
Content-Type: application/json

--- request body ---
{"handle":"qa-a4e3a907f73a","password":"****"}

--- response: 401 in 22 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-117beb77-15ed-4b98-bdc8-0fda4ac4f29a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 451
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-117beb77-15ed-4b98-bdc8-0fda4ac4f29a"}
```
